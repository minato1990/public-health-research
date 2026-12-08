---
name: literature-review
description: 文献检索、筛选、证据提取与综述综合的个人工作流。用于医学、公共卫生和流行病学的选题摸底、综述准备和证据评估。记录个人的检索与提取口径，按任务扬长避短调用 nature-skills、scientific-agent-skills、medical-research-skills 等上游检索与阅读技能。
---

# 文献综述工作流

## 个人规则

- 循证优先。每个主张可回溯到具体文献与位置；区分"未报告"与"未执行"，如实标注核验缺口。
- 检索可复现。记录来源、运行日期、完整检索式和返回量；检索式改动保留旧版本并注明原因。
- 研究级管理。按 DOI、PMID 去重，识别同一队列的重叠报告并共用研究 ID。
- 效应量成组保留。增量、模型、结局、时间窗与区间不拆散，不跨口径直接比较。
- 调用上游技能前确认其已安装（如 `~/.codex/skills/<名称>/SKILL.md` 存在）。未安装时如实说明并按模块自身流程执行，不把未安装技能当作可用工具。

## 工作流

1. 界定问题。拆成人群、暴露或干预、对照、结局、设计的概念组，收集同义词与缩写；核对 MeSH 后组内 OR、组间 AND，按各数据库字段语法改写。
2. 筛选。先硬性条件（类型、时间、语言），再按样本评估查全查准；记录纳入、排除、待定及原因。
3. 提取。读取[证据表字段与交付格式](references/evidence-table.md)，按核验层级（全文、摘要、题录）标注。
4. 综合。按方向一致性与异质性归纳，说明人群、模型和核验范围对结论的限制。

## 调用上游

| 任务 | 首选 | 说明 |
| --- | --- | --- |
| 实际文献检索 | nature-academic-search（本机已装） | 完整 MCP 工作流，覆盖 PubMed、CrossRef、arXiv 等 |
| 检索式与多库扩展 | biomedical-search-strategy-builder（本机已装，源自 aipoch，MIT） | 概念组拆分与字段限定 |
| 数据库选择与溯源 | database-lookup（本机已装，源自 K-Dense，MIT） | 权威库选择、分页与 provenance |
| 大规模深研编排 | Imbad0202 deep-research（未安装，CC BY-NC） | 仅借鉴编排并署名，不复制内容 |
| 单篇精读 | nature-paper-card / nature-paper-xray（本机已装） | 结构化精读与证据链拆解 |
| 引文核对 | nature-ref-verifier（本机已装） | 逐字段多源交叉验证 |

OpenClaw-Medical-Skills 许可未核实，只作候选目录参考，不复制其内容再发布。
