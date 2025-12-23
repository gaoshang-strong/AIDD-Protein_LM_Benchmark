# 项目1（0–6个月）：Protein Language Model（PLM）+ Benchmark 套件（自监督→监督）
> 目标：用 **一个可复现的 protein LM 训练/微调 + 统一评测 + 误差剖析** 项目，把你从“会训练模型”提升到“能在生物研发环境里做出可用模型与可用评测制度”。  
> 典型定位：**benchmark/tool paper**、内部平台能力、面试展示（demo + 报告）。  
> 资源假设：你有 1×H800（或等价 GPU），本项目以“单机可复现”为优先。

---

## 0. 你最终要交付的东西（6个月末清单）
**交付物 A：PLM 训练与微调框架**
- 支持两类预训练：
  - MLM（BERT-like）
  - Causal LM（GPT-like，可选）
- 支持下游任务：
  - 线性探针（frozen encoder）
  - 全量/LoRA 微调（可配置）
- 支持多种长度策略：packing / chunking / sliding window
- 训练日志与复现实验：wandb（或 tensorboard）+ 固定 seed + 版本锁定（requirements/conda）

**交付物 B：统一 Benchmark + 报告生成器**
- 数据拆分（重点）：同源/家族泄漏检查、cluster split（避免“见过相似序列”）
- 统一评测任务（至少 3 类）：
  1) 变异效应/fitness 预测（ProteinGym 类任务思想）  
  2) 功能/性质预测（稳定性/溶解性/表达量等公开数据）  
  3) 结构 proxy（如二级结构/接触图简化任务）
- 自动生成：
  - 主表（SOTA/baseline/你的方法）
  - 分层误差分析（按家族、同源深度、位点类别、无序区等）
  - 失败案例集（Top-N worst cases 的可视化/解释材料）

**交付物 C：一个“可写成文章/报告”的核心贡献点**
- 不是“我训练了个模型”，而是 **可论证的增益点**，比如：
  - 更严格的数据拆分与泄漏控制 → 解释为什么以前评测偏乐观
  - 新的训练/采样策略（例如按同源簇重加权、hard negative、对比学习）
  - 长序列处理改进（更稳的 pooling、窗口聚合）
  - 校准与不确定性（能告诉 wet-lab 哪些预测不可靠）

---

## 1. 本项目要训练的核心能力（对齐 JD）
1) **自监督 + 监督模型开发**：能自己训练/微调并说明设计选择  
2) **大规模生物数据处理与治理**：版本化、可追溯、可复现  
3) **benchmark 体系**：可比较、可解释、可防止数据泄漏  
4) **跨团队沟通输出**：用图表/案例让“实验同事看得懂”

---

## 2. 技术路线总览（你要做的“系统架构”）
### 2.1 Repo 结构建议
```
plm-benchmark/
  README.md
  pyproject.toml / requirements.txt
  configs/
    pretrain_mlm.yaml
    finetune_linearprobe.yaml
    finetune_lora.yaml
  data/
    raw/                # 只放原始下载元数据（不放大文件）
    processed/
    splits/
  src/
    datasets/
    models/
    train/
    eval/
    utils/
  scripts/
    00_download_metadata.py
    01_prepare_sequences.py
    02_make_splits.py
    03_pretrain.py
    04_finetune.py
    05_eval.py
    06_make_report.py
  reports/
    run_YYYYMMDD/
      metrics.json
      tables.csv
      figures/
  tests/
  docs/
```

### 2.2 数据流（强制版本化）
- raw → processed（去重/过滤/标准化）→ splits（固定的 split 文件）  
- 每次训练输出：
  - config（完整拷贝）
  - git commit hash
  - 环境（pip freeze）
  - 随机种子与数据版本号
  - metrics + 预测结果（可复现）

---

## 3. 6个月计划（按月里程碑）
> 建议节奏：每月一个“可展示的阶段成果”，避免半年后才看到结果。

### Month 1：打地基（数据与最小可跑通模型）
**目标**
- 能从 FASTA/UniProt/UniRef 风格数据抽取序列
- 能跑通一个“小 PLM”（例如 50–100M 参数）预训练 1–3 天得到合理 loss 曲线
- 能做基础评测：perplexity/MLM accuracy + 一个简单分类任务

**任务清单**
1) 建立数据 schema：sequence_id、sequence、length、taxonomy、source、cluster_id（如果做去冗余）
2) 清洗规则：非法字符、太短/太长、低复杂度（可选）
3) 训练骨架：AMP/bfloat16、梯度累积、断点续训、checkpoint 管理
4) 日志系统：每 N steps 记录 loss、lr、throughput、GPU util、显存

**验收标准**
- 在固定 seed 下可复现曲线
- 有清晰的“数据统计报告”（长度分布、去重比例、过滤比例）

### Month 2：把“评测制度”搭起来（split + baseline）
**目标**
- 做出严格 split：随机 split + cluster split（防止同源泄漏）
- 跑通 2–3 个 baseline（例如简单 CNN/Transformer encoder，或公开 embedding + 线性模型）
- 自动生成第一版 benchmark 报告（表+图）

**任务清单**
1) split 生成器：
   - random split
   - cluster split（按序列相似性簇；如果没有簇工具，先用简单的去重/阈值替代）
2) baseline runner：
   - 统一接口：fit → predict → metrics → artifacts
3) 报告生成：
   - 任务级别 metrics（AUROC/AUPRC/Spearman/MSE）
   - 分层 metrics（按长度/家族/位点类型）

**验收标准**
- 同一个任务在 random vs cluster split 性能显著差异能被你解释（这是亮点）

### Month 3：中等规模 PLM + 线性探针/LoRA 微调
**目标**
- 训练/微调一个“够强但仍可控”的 PLM（例如 200M–600M）
- 在至少 2 个下游任务上超过 baseline

**任务清单**
1) 训练：更大的 batch/packing、更长序列策略
2) Fine-tune：
   - linear probe
   - LoRA（可选）
3) 模型输出：embedding dump 工具（用于下游快速实验）

**验收标准**
- 有一张主对比表：baseline vs PLM（不同 split）
- 有一张误差分析图：哪些区域/蛋白类别更难

### Month 4：做出一个“可写成贡献”的方法点
**目标**
- 选定一个明确可写的贡献点（只选一个，避免分散）
- 做消融：证明为什么有效

**候选贡献点（选 1 个）**
A) 数据泄漏与评测校正：提出标准化 cluster split + 报告模板  
B) 采样/重加权：按家族/簇平衡训练，提升跨家族泛化  
C) 校准与不确定性：预测置信度用于“实验优先级排序”  
D) 长序列聚合：窗口聚合/attention pooling 提升长蛋白任务

**验收标准**
- 贡献点在 2 个以上任务上有一致收益
- 消融完整（去掉贡献点 → 性能回落）

### Month 5：工程化与可视化（让它像“内部平台”）
**目标**
- 一键复现：`make train`、`make eval`、`make report`
- 出一套可给 wet-lab 的解释材料（Top cases + 可视化）

**任务清单**
1) 预测解释：
   - 位点重要性（简单版本：attention/gradient/perturbation）
   - 输出“建议实验的候选突变列表”（示例）
2) 文档：
   - 如何新增一个任务
   - 如何新增一个数据集
3) 性能优化：吞吐、显存、训练稳定性

**验收标准**
- 一个新同事按照 README 能跑出与你一致的主表

### Month 6：论文/报告级别包装 + 外部/内部可展示 Demo
**目标**
- 形成“论文结构”的材料（即便你先不投稿，也按论文标准写）
- Demo：15 分钟讲清楚问题→方法→评测→结论→下一步实验

**任务清单**
1) 写技术报告（结构类似论文）：
   - Motivation（真实工程痛点：泄漏/泛化/不确定性）
   - Method（你的贡献点）
   - Experiments（严格对比）
   - Discussion（失败模式、适用边界）
2) 做 10–20 个“结构/功能案例卡片”用于面试展示

**验收标准**
- 你能在 1 张 slide 上讲清楚“为什么你的 benchmark 比别人可信”

---

## 4. 关键设计选择建议（减少踩坑）
### 4.1 训练规模建议（H800 单卡）
- 优先保证：数据/评测正确 → 再追求更大参数
- 推荐策略：先 100M 跑通 → 再 300–600M 做主实验
- 用 bf16 + gradient checkpointing + flash-attn（若可用）

### 4.2 评测指标（按任务）
- 变异效应/fitness：Spearman、Pearson、AUROC/AUPRC（分类任务）
- 回归性质：MSE/MAE + rank-based（Spearman）
- 校准：ECE、reliability diagram（可选）

### 4.3 “泄漏”是你最容易做出亮点的地方
- 同家族/同 scaffold 泄漏会让很多结果虚高
- 你把 split 做严谨了，就已经是一个强贡献

---

## 5. 风险与备选方案
- **风险：预训练耗时** → 备选：先用公开 PLM embedding 做基线，重点做评测制度与贡献点  
- **风险：数据集太杂** → 备选：收敛到 2 个核心任务做深（一个 fitness，一个 developability proxy）  
- **风险：贡献点不显著** → 备选：把贡献点转向“更可信的评测与泄漏诊断工具”

---

## 6. 你可以如何把它写进简历（模板）
- Built a reproducible protein language model training & benchmarking platform with leakage-controlled splits and automated reporting across X tasks.  
- Demonstrated improved cross-family generalization via <your method>, validated by ablation and stratified error analysis.  
- Delivered model confidence and candidate prioritization outputs to guide experimental selection in protein engineering.

---

## 7. 你启动这个项目的第一周（最小执行清单）
1) 建 repo + 环境锁定（conda + pip freeze）  
2) 选定 1 个公开任务数据集（先小）+ 写 loader  
3) 做 random split + 训练一个 tiny baseline  
4) 生成第一份报告（哪怕很丑）  
> 第一周只要能“跑通 + 产出报告”，后面就会非常顺。  
