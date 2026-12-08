# Public Health Research Skills

面向医学、公共卫生和流行病学的个人科研工作流。三大模块记录个人的习惯与经验，按任务扬长避短地调用 [nature-skills](https://github.com/Yuan1z0825/nature-skills)、[academic-research-skills](https://github.com/Imbad0202/academic-research-skills)、[scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)、[medical-research-skills](https://github.com/aipoch/medical-research-skills) 等上游技能完成研究。

## 模块

| 模块 | 覆盖 | 个人经验沉淀 | 主要调用的上游技能 |
| --- | --- | --- | --- |
| [literature-review](skills/literature-review/SKILL.md) | 检索策略、筛选、证据表、综合 | 可复现检索记录、研究级证据表、未报告边界 | nature-academic-search、K-Dense database-lookup、aipoch 检索策略 |
| [statistics](skills/statistics/SKILL.md) | 方法审查与统计核对 | 混杂偏倚核对、效应量口径、审稿意见表述 | nature-statistics、K-Dense 统计技能、aipoch 偏倚量表 |
| [paper-coding](skills/paper-coding/SKILL.md) | 写作、润色 | 保留主线、直接替换文本 | nature-writing/polishing/paper2word、Imbad0202 管线、aipoch 写作类目 |
| [peer-review](skills/peer-review/SKILL.md) | 正式审稿与返修回复 | 证据锚点、严重度与建议一致、逐点回复三方对应 | nature-reviewer/response、K-Dense peer-review、Imbad0202 reviewer、aipoch 返修类目 |

## 设计原则

- 个人习惯为骨架。三个模块固定个人的偏好与核对口径，不随上游变化。
- 上游技能为工具。各模块的路由表给出何时调用哪个上游技能及其优势与限制，不重复收录重型实现。
- 许可合规。Apache-2.0 与 MIT 内容复用时保留声明；CC BY-NC 仅借鉴思路并署名；许可未核实的仓库不复制其内容。

## 使用

在支持 `SKILL.md` 的研究助手中指定对应模块文件，并提供任务所需材料。检索新文献需要可用的文献数据库或搜索工具；审稿、写作和返修任务可直接处理用户提供的稿件与意见。

## 来源

- [上游仓库核对与取舍](docs/upstream-review.md)
- [围产流行病学试跑](examples/pm25-preterm-birth.md)
