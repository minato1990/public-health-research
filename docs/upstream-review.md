# 上游仓库核对与取舍

核对日期为 2026-12-07。前三个 SHA 取自可访问的 GitHub 提交历史快照，可固定后续复核版本。下表的 README 及部分技能页来自 GitHub 默认分支展示，尚未逐文件与对应 SHA 比对。AIPOCH 的 SHA 来自 GitHub 连接器对 `main` 的查询。Imbad0202 和 AIPOCH 的根许可证已按所列 SHA 核对。

| 上游仓库 | 已识别提交 | 根许可及复用条件 | 对本项目的取舍 |
| --- | --- | --- | --- |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | [f1a57bbcabf5cf3da9654ac4d54d056dc6b4b7ea](https://github.com/Imbad0202/academic-research-skills/commit/f1a57bbcabf5cf3da9654ac4d54d056dc6b4b7ea) | [CC BY-NC 4.0](https://github.com/Imbad0202/academic-research-skills/blob/f1a57bbcabf5cf3da9654ac4d54d056dc6b4b7ea/LICENSE)。该许可下的再分发和改编受非商业限制，须保留署名、许可及改动信息。另见 [NOTICE](https://github.com/Imbad0202/academic-research-skills/blob/main/NOTICE.md) 和第三方许可说明。 | [deep-research](https://github.com/Imbad0202/academic-research-skills/blob/main/deep-research/SKILL.md) 和全流程编排适合评估阶段交付和证据核验。与现有写作和审稿技能重叠，完整编排还涉及 Claude Code 命令、代理及 hooks。首版梳理自己的证据表流程。 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | [515742b7ed522c78f19bb9b61f346a0435785302](https://github.com/K-Dense-AI/scientific-agent-skills/commit/515742b7ed522c78f19bb9b61f346a0435785302) | [根目录 MIT](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/LICENSE.md)。README 要求逐项看技能许可。[database-lookup](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/database-lookup/SKILL.md) 在所读默认分支页面标为 MIT。再发布 MIT 覆盖的材料应保留版权及许可声明，第三方数据库访问另看服务条款。 | 优先参考其数据库选择和检索溯源思路。已有检索技能时，直接使用已有渠道。按具体分析需求再评估统计模块和运行依赖。 |
| [FreedomIntelligence/OpenClaw-Medical-Skills](https://github.com/FreedomIntelligence/OpenClaw-Medical-Skills) | [b1f9b6e3306f8d870e23b2023057bf730090036f](https://github.com/FreedomIntelligence/OpenClaw-Medical-Skills/commit/b1f9b6e3306f8d870e23b2023057bf730090036f) | 在默认分支和所列 SHA 的根目录页面均未找到可核验的许可证。README 中的开源表述无法确定逐文件的再发布条件。 | README 列出 PubMed 搜索和 E-utilities 接入。链接到的单项实现与许可未核齐，保留为候选目录。 |
| [aipoch/medical-research-skills](https://github.com/aipoch/medical-research-skills) | [e12621d6a3bdc8ef2def65d467bcf0590cbf761a](https://github.com/aipoch/medical-research-skills/commit/e12621d6a3bdc8ef2def65d467bcf0590cbf761a) | [该 SHA 下根目录 MIT](https://github.com/aipoch/medical-research-skills/blob/e12621d6a3bdc8ef2def65d467bcf0590cbf761a/LICENSE)。具体目录、模板、脚本及依赖的许可需随入选文件逐项核对。 | Evidence Insights 的[生物医学检索式设计](https://github.com/aipoch/medical-research-skills/tree/main/awesome-med-research-skills/Evidence%20Insight/biomedical-search-strategy-builder)和筛选适合优先对照。固定 SHA 的该技能正文未取到。方案设计、统计分析及写作可按任务需要复核，首版把队列重叠、效应量口径和证据定位作为必填核验项。 |
| [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) | [497aced63d4e31d4f433c63ba28fd5d217e3378e](https://github.com/Yuan1z0825/nature-skills/commit/497aced63d4e31d4f433c63ba28fd5d217e3378e) | [Apache-2.0](https://github.com/Yuan1z0825/nature-skills/blob/main/LICENSE)。允许使用、修改和再发布，须保留版权与许可声明并注明修改。2026-12-08 补录。 | 24 个技能加共享支持包，覆盖写作、润色、审稿回复、统计、引文核对、绘图和文献管线。本机已安装其中 22 个（缺 `nature-paper2word`、`nature-rockmech`）。与本仓库 5 个技能存在功能重叠，本仓库保留轻量独立版本，完整功能版本以该上游为准，不重复收录。 |

首版融合的是工作流思路，本项目的技能正文、表格字段和试跑均单独编写。直接复用的上游文件为零。今后纳入上游文件时，在本页记录仓库、完整 SHA、文件路径、适用许可、修改内容和随附声明。对 CC BY-NC 内容的使用范围及第三方条款各自核对，避免用项目级许可覆盖其原有条件。

## v0.3.0 重构为三大模块

v0.3.0 将首版五个技能合并重构为 literature-review、statistics、paper-coding 三大模块。模块记录个人习惯与经验作为骨架，各模块 SKILL.md 的"调用上游"表给出按任务扬长避短调用上游技能的路由。OpenClaw-Medical-Skills 许可未核实，仅作候选目录参考；Imbad0202 为 CC BY-NC，仅借鉴编排思路并署名；K-Dense 逐技能核对 license 字段；nature-skills 为 Apache-2.0，本机安装完整副本直接调用。

## v0.4.0 新增 peer-review 模块

v0.4.0 新增 peer-review 模块，收录 SCI 期刊审稿工作流的个人规则（证据锚点、"未报告"与"未实施"区分、大修与拒稿写法、修回逐条对照、系统建议与严重度一致）。完整基准保存在本地 `~/Documents/Codex/Review/SCI_REVIEW_WORKFLOW.md`，模块内注明可获得时先读取。作者侧返修仍归 paper-coding，审稿人侧意见归本模块。

## v0.5.0 审稿与返修合并

v0.5.0 将作者侧返修回复从 paper-coding 并入 peer-review，审稿人侧意见与作者侧逐点回复同处一个模块，便于修回轮次中对照使用。paper-coding 专注写作与润色。返修回复保留三方对应（意见、回复、修改位置）、回复与修改稿一致性等个人规则。v0.7.1 起追踪改动署名统一为"实际操作者的名字"，不写固定姓名。

## v0.6.0 路由落地与可用性检查

v0.6.0 将路由所需的 6 个上游技能安装到本机 `~/.codex/skills`：K-Dense 的 database-lookup、statistical-analysis、statistical-power、statsmodels（BSD-3-Clause）、scikit-survival，以及 aipoch 的 biomedical-search-strategy-builder。各模块路由表标注"本机已装 / 未安装"状态，并在个人规则中加入可用性检查：调用上游技能前确认其存在于本机技能目录，未安装时如实说明并按模块自身流程执行。K-Dense 的 peer-review 与本仓库模块同名，暂不安装，需要调用时先解决命名冲突。

## v0.7.0 项目更名

v0.7.0 项目更名为 Public Health Research，README 标题同步更新。GitHub 仓库重命名在网页端操作，本地 remote 地址随后更新。aipoch 上游仓库名 `medical-research-skills` 保持不变，本文中该名称均指上游。

## v0.2.0 新增技能的来源对应

以下技能均为独立编写，功能定位参考了上游目录分类，未复制上游文件内容。

| 本项目技能 | 上游对应 | 说明 |
| --- | --- | --- |
| literature-search-strategy（已并入 literature-review） | aipoch Evidence Insights 的 Biomedical Search Strategy Builder；K-Dense database-lookup（MIT） | 借鉴概念组拆分、MeSH 与字段限定、多库改写和检索记录的思路 |
| epi-methods-audit（已并入 statistics） | aipoch Protocol Design / Risk of bias 分类；Imbad0202 academic-paper-reviewer（CC BY-NC） | 聚焦流行病学设计的混杂、偏倚与统计报告核对 |
| manuscript-drafting（已并入 paper-coding） | aipoch Academic Writing 分类；Imbad0202 academic-paper 管线（CC BY-NC） | 采用报告规范驱动的分段写作与证据边界要求 |
| peer-review-response（已并入 paper-coding） | aipoch Peer review preparation 分类；Imbad0202 全流程编排（CC BY-NC） | 采用意见-回复-修改位置三方对应的组织方式 |
