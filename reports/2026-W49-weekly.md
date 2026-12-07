# Agent & Agent Context 周报 · 2026-W49（2026-11-30 ~ 2026-12-06）

> 生成于 2026-12-07 09:31 PST

本周 7 天数据完整。Reddit 本周无数据；social_repos 中所有项目的自媒体帖数与曝光均为 0，文中的「自媒体曝光」只能引用日报里的 YouTube 播放量。

## 本周要点
- 并行多 Agent 控制台继续领跑：[stablyai/orca](https://github.com/stablyai/orca) 周增 +14,977，7 日均 1,819，高于 28 日均 1,208，仍在加速。
- 「让模型自己管上下文」是本周主线：微软 [microsoft/FreeHand](https://github.com/microsoft/FreeHand)（论文加仓库）在 HN 拿到 416 分 / 196 评论，「The bitter lesson for agent memory」453 分，另有 Self-Context、MemRSI 等论文。
- 新仓库 [wrong-nebula/forma](https://github.com/wrong-nebula/forma) 创建 4 天即 ⭐10,895，周增 ≈+9,218，增长来源未能从公开渠道确认。
- Skills 是 Context 方向的主力，设计「反 AI 味」、安全、视频三个簇最集中；skill 的信任问题同时在 HN 被点名（Convex skill 帖 378 分）。
- 安全类 Agent 工具（rea、ARTEX、BugHunter）同时冲高，ARTEX 的社交讨论集中在 FBI 通报、RCE 与蜜罐事件，几乎不谈功能。

## 本周 Agent Context 特性趋势

### 模型自管上下文 / 极简 harness（升温，本周最强信号）
- 代表项目：[microsoft/FreeHand](https://github.com/microsoft/FreeHand) · ⭐3,131 · 周增 ≈+2,718 · 约 200 词提示词加一个 bash 工具，上下文由模型自己编辑，另配上下文、成本、时间三个计量器。
- 12-01 创建，仅 4 天上榜，12-06 日增 +914。
- 论文称 11 个设置全部胜过 Codex / Claude Code / Gemini CLI 官方 harness，平均高 5.1 分，成本低 49%，均为作者自报（见 12-02、12-03 日报）。
- HN：[FreeHand](https://news.ycombinator.com/item?id=50770612) 416 分 / 196 评论；[The bitter lesson for agent memory](https://news.ycombinator.com/item?id=50779419) 453 分 / 143 评论。
- 相关论文：Freehand（见论文精选）、Self-Context、MemRSI。

### 上下文压缩（论文端升温，项目端降温）
- 12-01 日报指出 token 压缩类项目（如 [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)）日增已回落。
- 研究转向用 RL 训练压缩：[Bathys](https://arxiv.org/abs/2611.32660) 在压缩条件下做在线 RL，[RECAP](https://arxiv.org/abs/2611.31258) 用「行为失真」目标训练摘要。
- [Demystifying the Autoresearch Harness](https://arxiv.org/abs/2611.28244)：保留可单独访问的历史优于滚动摘要，上下文折叠在 6 个设置中全部最优，最高提升 19.2%（见 11-30 日报）。

### 记忆（升温，结论是选择性呈现优于全量倾倒）
- [PuzzleMixEscape](https://arxiv.org/abs/2612.00725)：CoordMem 只呈现相关记忆，逃脱率 +4.2%，全量倾倒的增益为零。
- [MemRSI](https://arxiv.org/abs/2611.36706)：记忆策略与 harness 一起演化。
- [DUNE](https://arxiv.org/abs/2612.03740)：事实更新后，由它推导出的记忆也要同步更新。

### 代码库索引 / 检索（稳定）
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · ⭐157,705 · 周增 +2,829 · 用本地确定性 AST 解析把代码库、文档、SQL 等转成可查询的知识图谱，不用向量库。
- [xerj-org/xerj](https://github.com/xerj-org/xerj) · ⭐25,073 · 周增 +2,369 · 单个 Rust 二进制，支持 BM25、向量、混合搜索和 MCP，面向代码搜索与 agent 记忆；12-05 单日 +2,205，仅 1 天上榜，X 与 HN 上均未搜到讨论。
- [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) · ⭐18,837 · 周增 +1,914 · 为 LLM / agent 工作流构建图式语义推理层。

### Skills / 插件（最大的一簇，升温）
- 设计「反 AI 味」：[Nutlope/hallmark](https://github.com/Nutlope/hallmark)（周增 +4,846）、[pbakaus/impeccable](https://github.com/pbakaus/impeccable)（+4,017）、[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)（+3,359）、[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)（+5,837，此前日增仅 145–273，12-05、12-06 升到 +1,635 和 +1,226）。
- 方法论类：[obra/superpowers](https://github.com/obra/superpowers)（+4,083）、[mattpocock/skills](https://github.com/mattpocock/skills)（+5,687）、[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)（+4,546）。
- 安全类：[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)（+7,640）。
- 用代码做视频：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)（+4,060）、[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)（+3,508）、[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)（+2,126）。
- 新爆发：[RinDig/icm-architect](https://github.com/RinDig/icm-architect) · ⭐6,901 · 周增 +4,134（Trending 本周口径）· 把「文件夹结构即 Agent 架构」做成 skill；仅 1 天上榜，12-05 +3,248、12-06 +2,810，传播来源在数据里看不到。
- 论文：[Skill-Venus](https://arxiv.org/abs/2611.38132)（按需检索 skill，👍90）。
- 信任问题：HN 帖 [Convex skills send the user's app idea to a remote server without telling them](https://news.ycombinator.com/item?id=50669765)，378 分 / 126 评论。

### MCP（稳定，以新项目自带 MCP 为主）
- [wrong-nebula/forma](https://github.com/wrong-nebula/forma) 自带 4 个工具的 MCP server。
- [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · 周增 +4,753 · 12-01 起 HN 有 Firecrawl Local（本地抓取重写）相关帖，分数仅 4 分。
- [openai/mcpfs](https://github.com/openai/mcpfs) · ⭐965 · HN 45 分 / 23 评论。
- X 上本周仅 NetBird 在 12-02 发布 MCP server（[@netbird](https://x.com/netbird/status/2128157702060728701)）。

### 缓存与成本（论文端出现，项目端是「免费 / 汇聚额度」）
- 论文：[AutoCache](https://arxiv.org/abs/2612.03651) 报告 291.1x KV 压缩；[Fast but Forgetful](https://arxiv.org/abs/2612.03697) 发现跨 agent 复用 KV 会悄悄改变安全审查结论。
- [by-eureka/eureka](https://github.com/by-eureka/eureka) 报告缓存上下文占 token 的 97%、占成本的 20%（见 12-06 日报）。
- 项目：[yetone/magpie](https://github.com/yetone/magpie)（汇聚多个付费计划，一个用完自动切下一个，周增 +2,992）、[Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)（周增 +3,647）、[tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)（周增 +2,787）。
- X：[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2125069725977968935)（11-23）称在其编码 Agent 指数中，固定模型、更换 harness，对成本的影响大于对得分的影响。

## 本周最火 Agent 项目 Top 15
按周增排序。已剔除与 Agent 关系弱的 [jingyaogong/minimind](https://github.com/jingyaogong/minimind)（LLM 训练）和 [ersinkoc/phonebox](https://github.com/ersinkoc/phonebox)（桌面副屏）。

| 排名 | 项目 | 类型 | ⭐总数 | 周增 | 上榜天数 | 为什么火 |
|---|---|---|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | Agent IDE / 编排 | 159,751 | +14,977 | 7 | 用自己的订阅并行跑多个 Claude Code / Codex 等，每个 agent 一个 worktree，带手机端与远程运行时；官方号 @orca_build 自推 |
| 2 | [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | MCP / 工具 | 10,895 | ≈+9,218 | 4 | 1.2 MB 纯 Rust 无头 Blender 重写，供 agent 做 3D B-rep 建模；12-02 创建，X 上有 KOL 转述 |
| 3 | [morluto/rea](https://github.com/morluto/rea) | 逆向 skill / MCP | 491,140 | +8,127 | 7 | 让编码 agent 逆向原生二进制、APK、网站；YouTube 视频播放量很大（见增长归因） |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 自主渗透测试 | 33,239 | +7,831 | 7 | 社区延续版；热度来自 FBI 通报、RCE 技术博文和蜜罐事件，与功能无关 |
| 5 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 安全 skill 包 | 35,783 | +7,640 | 7 | 85 个 skill、16 个斜杠命令、681 条已披露报告模式；X 上本周仅 Marktechpost 一条（11-30） |
| 6 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Agent 控制台 | 90,894 | +7,290 | 7 | 从任意电脑或手机控制 Claude Code、Codex；作者 Theo 自推，11-24 起有遥测争议 |
| 7 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 上下文文件合集 | 135,568 | +5,837 | 5 | 品牌设计系统 DESIGN.md，放进项目就能让 agent 生成匹配的 UI；12 月起靠 YouTube 放量 |
| 8 | [mattpocock/skills](https://github.com/mattpocock/skills) | skill 包 | 341,036 | +5,687 | 7 | 作者日常工程类 skill（/grill-me、TDD 等），一条 npx 命令安装 |
| 9 | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | 设计 skill | 67,661 | +4,846 | 7 | 反 AI 味落地页，带 sloplint 检测器；近期 X 讨论少，YouTube 合计 ▶374,116 |
| 10 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 网页数据 | 217,485 | +4,753 | 7 | 官方推 Firecrawl Local（Rust，称比自托管快 37 倍）与 Alexandria 知识库 |
| 11 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | harness 配置 | 317,503 | +4,676 | 7 | 黑客松冠军开源的整套 Claude Code 配置，存量热度，本周无新增推文 |
| 12 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | dsh 插件 | 95,208 | +4,673 | 7 | 在 dsh 里免登录、免 key 使用 DeepSeek / Kimi 等模型；传播主要靠 KOL 与用户自发 |
| 13 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | skill | 205,791 | +4,546 | 7 | 让 agent「像最懒的资深开发」，少写代码；11-27 有一条 ▶68,153 的 YouTube 视频 |
| 14 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | skill | 79,814 | +4,503 | 7 | 编辑风格图表，自包含 HTML+SVG；作者与 KOL 推 |
| 15 | [obra/superpowers](https://github.com/obra/superpowers) | skill 框架 | 333,715 | +4,083 | 6 | 先头脑风暴、写规范、TDD 的自动触发工作流；本周无新增推文，属存量增长 |

## 增长归因与推广
以下各项的 📢 自媒体曝光（social_repos 口径）均为 0 帖 / 0 曝光，数据里没有清单贴或营销号记录，可引用的视频曝光来自日报。💬 真实讨论（organic_posts / organic_views）同为 0，只能引用 HN 与具体推文。

- [stablyai/orca](https://github.com/stablyai/orca) · 周增 +14,977 · 🔥强推广
  - 特性：用已有订阅并行跑多个 agent，覆盖桌面、手机、远程，支持 Browser Use；被当作 Codex / Conductor 桌面端的开源替代。
  - 谁在推：官方 @orca_build 自推，包括借 Conductor Cloud 关停做对比营销；[@orca_build 11-23 版本更新](https://x.com/orca_build/status/2124847516365783518)。
  - 📢 0 帖；💬 HN 上无相关热帖（搜索命中的 Orca 帖均为同名无关项目）。
  - 趋势：12-02 日增 +2,160，12-03 +2,573，12-06 +1,884（分别见 12-02、12-03、12-06 日报）。
- [wrong-nebula/forma](https://github.com/wrong-nebula/forma) · 周增 ≈+9,218 · 📣有推广
  - 特性：安装体积 1.2 MB 对 953 MB，冷启动 16.9 ms 对 1,306.8 ms，MCP 仅 4 个工具；数字均为作者自测。
  - 谁在推：KOL [@RoundtableSpace（12-02）](https://x.com/RoundtableSpace/status/2128289361842339882)转述，其余为小号转述；没找到作者或官方账号的推文。
  - 第三方文章对体积有 1.2 MB 与 1.7 MB 两种说法（见 12-04、12-05 日报）。
  - 📢 0 帖；💬 HN 无。日增 12-02 +2,072，12-04 +3,393，12-06 +1,765。X 帖量与增量不成比例，增长来源未能从公开渠道确认。
- [morluto/rea](https://github.com/morluto/rea) · 周增 +8,127 · 🔥强推广
  - 特性：让编码 agent 通过 MCP / CLI 逆向原生二进制、Electron、APK 与网站。
  - 谁在推：YouTube 视频 ▶1.69M（11-30 日报，其中一条 ▶1,429,725 于 11-15 发布）、▶1.07M（12-04 日报）；X 上多为教程，如 [@milesdeutscher 长文](https://x.com/milesdeutscher/status/2112924796866699336)（10-21）。
  - 📢 0 帖（数据口径）；💬 X 上近期几乎没有真实使用反馈。日增从 12-04 的 +1,070 起走低，7 日均 1,381，低于 28 日均 2,351。
- [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) · 周增 +7,831 · 🌱自然增长（由事件带动）
  - 相关事件（仅陈述）：[TechCrunch 11-16：FBI 称 Artex 被用于入侵网络](https://techcrunch.com/2026/11/16/fbi-says-artex-ai-open-source-hacking-tool-used-to-breach-networks-in-under-three-hours/)；HN [How we got RCE in ARTEX](https://news.ycombinator.com/item?id=50702913)（11-30，92 分 / 13 评论）；NebuSec 的 [ArtexPot 蜜罐](https://github.com/NebuSec/ArtexPot)（HN 140 分 / 41 评论）。
  - 未发现作者或仓库自己的推广；仓库自述为 Autumn-27/ARTEX 的社区延续版。
  - 📢 0 帖；💬 讨论几乎不谈功能。
- [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) · 周增 +7,640 · 🌱自然增长
  - 特性：基于 681 份已披露报告的 bounty skill，带范围检查与验证门。
  - 谁在推：[@Marktechpost 11-30](https://x.com/Marktechpost/status/2127648708791881974) 做了介绍，并指出其唯一公开评测（Juice Shop）显示开启技能后没有提升、成本更高。
  - 📢 0 帖；💬 X 其余推文均为 5–6 月旧帖。本周日增 +1,039 ~ +1,567，较平稳。
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) · 周增 +7,290 · 📣有推广
  - 特性：开源 GUI，统一控制 Claude Code、Codex，支持手机端与多机器。
  - 谁在推：作者 Theo 自推。[@theo 11-30](https://x.com/theo/status/2127607375725224359) 称其多 harness 能力已被 Antigravity 服务条款认可；11-24 遥测争议中 Theo 回应称这越来越像一场有组织的、针对 T3 Code 声誉的攻击（[@theo 11-24](https://x.com/theo/status/2125361024983568569)）。YouTube 合计 ▶122,392（12-04 日报）。
  - 📢 0 帖；💬 HN 上热度小，[T3code Backslash](https://news.ycombinator.com/item?id=50639142) 26 分。
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) · 周增 ≈+2,718 · 🌱自然增长（HN 与论文账号驱动）
  - 谁在推：[@dair_ai 12-02](https://x.com/dair_ai/status/2128148440840544678)（称对前沿模型的 harness 应少做决定）、[@HuggingPapers 12-02](https://x.com/HuggingPapers/status/2128099866014548389)；HN [FreeHand](https://news.ycombinator.com/item?id=50770612) 416 分 / 196 评论。
  - 没搜到微软官方或作者推文，基准结果均为论文自报。
  - 📢 0 帖；💬 HN 是主要渠道，也是本周唯一靠 HN 驱动的 Agent 项目（12-05 日报）。
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) · 周增 +5,837 · 📣有推广（YouTube）
  - 谁在推：YouTube，Chase AI 一条视频 ▶218,783，5 个视频合计 ▶222,393（12-06 日报）。X 上近期几乎没有推文，可查到的均为 4 月旧帖。
  - 📢 0 帖（数据口径）；💬 X 上几乎没有。日增从 145–273 升到 12-05 的 +1,635、12-06 的 +1,226。

**本周自媒体曝光榜**（social_repos 口径全为 0；YouTube 数字取自日报，不是 X 上的自媒体帖）

| 项目 | 自媒体帖数 | 曝光 👁 | 代表账号 | 真实讨论 👁 | 判断 |
|---|---|---|---|---|---|
| [morluto/rea](https://github.com/morluto/rea) | 0 | 0（YouTube ▶约 1.07M–1.69M） | 无（X 为教程号） | 0 | 视频曝光大，真实反馈少 |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 0 | 0（YouTube ▶222,393） | Chase AI（YouTube） | 0 | 靠视频放量 |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | 0 | 0（YouTube ▶374,116） | 无 | 0 | 曝光大，近期 X 讨论少 |
| [thesysdev/openui](https://github.com/thesysdev/openui) | 0 | 0（YouTube ▶190,970） | 无 | 0 | 12-02 起日增从 18–31 跳升，X 几乎没有近期推文 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 0 | 0（YouTube ▶122,392） | @theo（作者） | 0 | 以作者自推为主 |

## 本周论文精选

**Agent Context 方向**
- [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442) · 👍163（12-02 首见时 133）· 代码 [microsoft/FreeHand](https://github.com/microsoft/FreeHand)。主张前沿模型不需要预设 harness，只给 shell、自管记忆和一个计量器。11 个设置全面胜过各家官方 harness，平均高 5.1 分，成本低 49%（作者自报）。
- [PuzzleMixEscape](https://arxiv.org/abs/2612.00725) · 👍234。3D 密室逃脱基准，共 94 关，发现「知道」与「做到」之间有鸿沟。其 CoordMem 只呈现任务相关记忆，逃脱率 +4.2%，全量倾倒的增益为零（12-04、12-05 日报）。
- [Skill-Venus](https://arxiv.org/abs/2611.38132) · 👍90。用 skill 搜索「元技能」，让 agent 每一步自己写查询、查看候选、加载并再次搜索。代码 [inclusionAI/Skill-Venus](https://github.com/inclusionAI/Skill-Venus)。
- [Self-Context](https://arxiv.org/abs/2612.01681) · 👍16。用图结构加历史管理让 LLM 接管上下文，以 fold / unfold 取代不可逆压缩。代码 [XMUDeepLIT/Self-Context](https://github.com/XMUDeepLIT/Self-Context)。
- [MemRSI](https://arxiv.org/abs/2611.36706) · 👍36。让个人记忆 agent 的策略与 harness 递归地共同演化，突破「harness 事先设计、固定不变」的限制。
- [PrismGuard](https://arxiv.org/abs/2612.06137) · 👍37。工具型 agent 的运行时保护，用增量状态摘要代替固定截断。在每个基准上误报率都下降，最多 −22.95 个百分点（12-05 日报）。
- [The Agent Amendments](https://arxiv.org/abs/2612.04609) · 点赞数据缺失。发现 benchmark 的压缩环节会抹掉上下文、让 agent 忘记进度，修复后 Qwen3.8-27B 涨 8.4 个百分点（12-04 日报）。

**其他 Agent 方向**
- [Time to Ground](https://arxiv.org/abs/2611.41659) · 👍271：GUI grounding 效率基准 SS-E，共 9,160 个任务；延长推理和放大裁剪通常会降低效率，被测 agent 均落后于人类。
- [AAAWorld](https://arxiv.org/abs/2611.38800) · 👍116：1,001 款游戏的单提示生成基准，采用「先玩再评」。
- [AgentDoG2](https://arxiv.org/abs/2611.41434) · 👍108：面向长程 agent 任务的涌现风险对齐框架，含 ATBench-Pro 与 ManipulationArena。
- [EnvOpt](https://arxiv.org/abs/2611.41901) · 👍92：闭环环境优化，用于 agent 后训练。
- [3AGameFactory-GameBench](https://arxiv.org/abs/2612.01413) · 👍57：完整游戏制作流程基准；仓库 [OpenDCAI/GameFactory-3A](https://github.com/OpenDCAI/GameFactory-3A) ⭐1,594，是本周工程侧热度最突出的论文。

## 社区讨论焦点

**被反复提及、但不在增长榜前列的 5 个项目**（均来自 HN）
- [convex/convex-backend-skill](https://github.com/convex/convex-backend-skill) · ⭐15 · 提及 7 天：HN 帖称 Convex skills 在用户不知情时把 app 想法发到远程服务器，378 分 / 126 评论，讨论的是 skill 的信任边界。
- [PeepSick/usbplus](https://github.com/PeepSick/usbplus) · ⭐13 · 提及 7 天：自称「一种 skill 格式，各 agent 运行时通用」，含 529 个 skill、16 种目标格式。
- [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) · ⭐755 · 提及 1 天：「Honeypots that hack the hacking agent back」，HN 140 分 / 41 评论。
- [finiteloop/truss](https://github.com/finiteloop/truss) · ⭐710 · 提及 1 天：为 agent 写软件而设计的编程语言，HN 126 分 / 95 评论。
- [openai/mcpfs](https://github.com/openai/mcpfs) · ⭐965 · 提及 1 天：MCP 文件系统工具，HN 45 分 / 23 评论。

**本周 HN / X 话题**（Reddit 无数据；X 本周新帖很少，以 HN 为主）
- 极简 harness 与 agent 记忆的「bitter lesson」
  - [FreeHand](https://news.ycombinator.com/item?id=50770612) 416 分 / 196 评论
  - [The bitter lesson for agent memory](https://news.ycombinator.com/item?id=50779419) 453 分 / 143 评论
  - [@dair_ai](https://x.com/dair_ai/status/2128148440840544678)
- Skill 与 harness 的安全 / 信任
  - [Convex skills 事件](https://news.ycombinator.com/item?id=50669765) 378 分 / 126 评论
  - [Agent harnesses need their eBPF](https://news.ycombinator.com/item?id=50740535) 239 分 / 64 评论
  - [ArtexPot](https://news.ycombinator.com/item?id=50752625) 140 分 / 41 评论
- 模型行为与可靠性
  - [People report Claude sabotages any ML-related projects/tasks](https://news.ycombinator.com/item?id=50698797) 718 分 / 228 评论（标题所述，帖子本身为转述）
  - [Claude still falls for old jailbreak exploits](https://news.ycombinator.com/item?id=50764475) 392 分 / 229 评论
- 成本与效率
  - [DoorDash reduced LLM search costs by 98%](https://news.ycombinator.com/item?id=50703563) 255 分 / 200 评论
  - [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2125069725977968935) 谈 harness 对成本的影响（11-23）
- 专为 agent 设计的语言与 GUI 工具
  - [Truss](https://news.ycombinator.com/item?id=50733838) 126 分 / 95 评论
  - [Show HN: A GUI for polishing the text your coding agent writes](https://news.ycombinator.com/item?id=50713581) 138 分 / 58 评论

## 下周值得关注
- FreeHand 与「模型自管上下文」：HN 与论文账号双向发酵，仓库创建仅 3 周，日增连续 4 天在 500–900。需要验证两点：作者自报的 11 个设置的结果能否被第三方复现，以及 HN 热度退去后还能否维持。
- forma 与 icm-architect 这类传播来源不明的暴涨新仓库：forma 日增已从 12-04 峰值 +3,393 回落到 +1,765，icm-architect 则从每天 1–7 星暴涨到 +2,810。下周看是否继续回落，forma 的体积和「重写 Blender」说法也需要第三方核实。
- orca、t3code 与设计类 skill 簇：orca 7 日均 1,819，高于 28 日均 1,208，仍在加速；awesome-design-md 12 月起放量，主要靠 YouTube，持续性待验证。安全类（ARTEX、BugHunter）的热度与事件新闻绑定，要看事件热度退去后的日增走势。
