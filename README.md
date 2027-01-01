# 蔡玄初 / Roger Cai

**AI 算法工程师候选人 · LLM 评测 / 模型微调 / 数据治理**

香港城市大学人工智能硕士，关注大模型应用落地、模型评测、Badcase 归因与机器学习基线。

- 方向：机器学习 / 算法工程、大模型应用（评测、微调、推理）、数据与风控算法
- 城市：深圳 / 大湾区，也考虑上海
- 邮箱：13818768682@163.com
- 旧作品集：https://cairoger-portfolio.cairoger0.workers.dev/ （历史述职站点，材料脱敏整理中）

> 把“模型看起来有效”拆成可复核的数据口径、留出集评估、分语言指标、Badcase 归因和可复现实验。

## 精选经历

### 多语种内容风控模型评测与微调

- 参与离线评测、数据预处理、批量推理、指标统计和 Badcase 报告。
- 对比基座模型、业务 LoRA 与全参微调，按语言和错误类型分析召回、误报与漏报。
- 检查训练/测试集重复、近重复和通用模板重合，避免把模板记忆当成泛化能力。
- 形成“评测—归因—数据/训练修正—复测”的工作闭环。

公开内容仅保留方法与合成示例，不含真实用户文本、内部词表、处罚样本、模型权重或接口信息。

### 风控数据治理与 ML 基线

- 做多表字段清洗、去重、缺失值统计和标签口径核对。
- 明确“词串/备注重合”不是模型召回率。
- 使用规则特征、文本统计和轻量 ML 基线做对照实验。
- 参与多人标注口径对齐、抽样复核和一致性统计。

以上为团队协作中的算法与数据分析工作，不等同于独立负责完整线上系统。

### AI 社交与互动叙事原型

- Yuki：参与 AI 辅助社交产品流程、兴趣画像、每日引荐、聊天辅助、额度与安全反馈设计。
- DearScene：团队互动叙事项目，参与调研、信息架构、剧情状态和交互原型。
- 原型用于流程验证，没有线上用户规模、收入或推荐排序模型结果。

## 技术栈

Python、SQL、pandas、NumPy、scikit-learn、LightGBM、PyTorch、Transformers、PEFT/LoRA、vLLM、Prompt Engineering、LLM-as-Judge、Git、Linux 基础。

## 教育与实习

- AI 算法方向校招管培生（内容安全 / 模型评测轮岗），2026.06–2026.12
- 大模型算法实习（偏好数据训练与评测），2026.03–2026.04
- 香港城市大学人工智能硕士，2025.09–2026.06
- 华东理工大学人工智能本科，2021.09–2025.06

## 公开项目

- [llm-evaluation-audit-kit](https://github.com/platformcxc/llm-evaluation-audit-kit)：合成数据上的分类指标、分语言评估、跨 split 泄漏审计和 Markdown 报告工具。
- [tabular-risk-ml-baselines](https://github.com/platformcxc/tabular-risk-ml-baselines)：合成风控表的数据质检、词表重合口径、规则基线与轻量 ML 对照。

## English Summary

Roger Cai is an AI/ML candidate with an MSc in Artificial Intelligence from City University of Hong Kong. He focuses on LLM evaluation, multilingual risk detection, LoRA/full fine-tuning experiments, data-quality audits, and practical ML baselines. His projects emphasize reproducible offline evaluation, clear metric definitions, and strict data-governance boundaries.
