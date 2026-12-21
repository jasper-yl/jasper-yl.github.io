# Agent & Agent Context 周报 · 2026-W51（2026-12-14 ~ 2026-12-20）

> 生成于 2026-12-21 09:31 PST

数据覆盖 7 天，齐全；Reddit 本周无数据。

## 本周要点

- OpenAI 12-14 发布 Skydive（ChatGPT macOS 端的语音加屏幕电脑操作）。次日创建的 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 周增 ≈+32188，⭐35,571，列本周第一。日增已从 12-16 的峰值回落到 12-20 的 +2,419。
- 多 Agent 并行与远程控制需求最稳：[stablyai/orca](https://github.com/stablyai/orca) 周增 +19187，⭐198,389，7 天日增都在 1,950–3,390；[pingdotgg/t3code](https://github.com/pingdotgg/t3code) 周增 +7440，每天约 1,100–1,300。
- 让编码 Agent 做视频的项目成簇上榜：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) +9279、[PopostAI/popost](https://github.com/PopostAI/popost) +6731、[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) +4524。
- 自主红队与渗透 Agent 集中上榜：[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) +9373、[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) +7464；12-18 [openhackai/OpenHack](https://github.com/openhackai/OpenHack) 宣布完全开源。
- 上下文方向的重心从省 token 转向 skills 与记忆的可信度，以及 harness 成本。HN 上讨论 skill 可靠性的帖子 309 分 240 评，论文端的 HarnessTax、CertMem 也在这条线上。

## 本周 Agent Context 特性趋势

**1. 上下文瘦身与工具输出隔离：爆发后回落**
- [mksglu/context-mode](https://github.com/mksglu/context-mode) · ⭐43,115 · 周增 +4458。工具输出留在沙箱，用 SQLite FTS5 检索，自称 99% 字节不进上下文。日增 12-13 冲到峰值 1,444，12-19 回落到 +363。
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) · ⭐13,806 · 周增 +2550。只保留一个 bash 工具和约 200 词 prompt，上下文由模型自己管理，附成本与时间对比表。峰值在 12-07（+2,636），本周已过爆发期。
- 降温：两者日增都明显低于峰值。
- HN：Google 开源了一个工具，用 Spanner 上的 code graph 降低编码 Agent 的 token 用量，[109 分 31 评](https://news.ycombinator.com/item?id=50967147)（12-19）。

**2. Skills 与插件：存量最大，官方库跳涨，可信度出问题**
- [mattpocock/skills](https://github.com/mattpocock/skills) · ⭐353,631 · 周增 +7463。作者把个人工作流拆成小而可组合的 skills，日增稳定在 600–1,100。
- [obra/superpowers](https://github.com/obra/superpowers) · ⭐341,195 · 周增 +4027。流程型 skill 框架，日增缓降，12-14 约 548。
- 官方库跳涨：[openai/plugins](https://github.com/openai/plugins) ⭐12,235 · 周增 +3634（Trending 本周口径），此前每天只有 9–77，12-15 起跳涨；[google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) ⭐7,393 · 周增 +2086，此前每天约 20，12-16 起升到 200–650。两者的增长来源在数据里查不到。
- 升温，同时信任问题在发酵。HN 上 [Opus and Sonnet keep breaking written rules in skills](https://news.ycombinator.com/item?id=50872677)（12-13）309 分 240 评；[Convex skill 的帖子](https://news.ycombinator.com/item?id=50669765)379 分 126 评，标题是 Convex skills send the user's app idea to a remote server without telling them。
- 论文：B-MEM、SkillRefiner、SACD 分别研究 skill 的选择、离线精炼和有害片段的识别。

**3. 记忆：讨论持续，项目端有爆发但没成主线**
- [hindsightai/hindsight](https://github.com/hindsightai/hindsight) · ⭐75,312 · 周增 +2856。定位是会学习的 Agent 记忆，12-08 前后跳涨到每天 1,000–2,000，12-20 回落到 670。
- X：[@garrytan](https://x.com/garrytan/status/2132152952639152238)（12-13）说自己痴迷 gbrain 的记忆与检索，认为更好的上下文内学习是个人用户最快的护城河。[@danshipper](https://x.com/danshipper/status/2131416178601951588)（12-11）转述《Agent 记忆的苦涩教训》，观点是直接检索原始日志可能胜过专门的记忆系统。
- 论文：[CertMem](https://arxiv.org/abs/2612.24625) 等，见论文精选。
- 关注度稳定偏高，项目端靠单点事件驱动。

**4. 代码库索引与检索：平稳**
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · ⭐163,084 · 周增 +2591。把代码库、文档、SQL schema 解析成可查询的知识图谱，本地 AST 解析，不用向量库。日增约 330–510。
- 本周没有新的催化。Google 的 code graph 工具是同方向的大厂动作。

**5. MCP：被大量项目当接口采用，本身不是卖点**
- 带 MCP 的上榜项目：[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 周增 +11095，[morluto/rea](https://github.com/morluto/rea) 周增 +7283，[lymvista/DeskDive](https://github.com/lymvista/DeskDive) 周增 ≈+3709，[Hithink-Tech-Org/Financial-API](https://github.com/Hithink-Tech-Org/Financial-API) 周增 +1784（同花顺 A 股数据，MCP/CLI/API，⭐7,037）。
- HN：[Nubank 将提供 MCP server](https://news.ycombinator.com/item?id=50899739)（108 分）。

**6. 缓存、成本与 harness 开销：论文和 X 上最集中，升温**
- 论文 [HarnessTax](https://arxiv.org/abs/2612.05657)：固定模型时，harness 对成功率影响小，对成本影响大。
- X：[@melissapan](https://x.com/melissapan/status/2130469964654227925)（12-08）称在 Codex 和 Claude Code 里开 subagent，成本升到 3–24 倍，准确率没有提升（据搜索摘要）。
- X：[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2125069725977968935)（11-23）的 Coding Agent Index 新增 harness 对比，结论同样是 harness 对成本的影响大于对得分的影响。
- HN：[Don't pay Claude API rates](https://news.ycombinator.com/item?id=50971112)，917 分 410 评（12-19）。
- 论文：ESPA、PEAR-Go、ToolKV、Prefix-Cache Thrashing 处理 KV cache 与上下文调度。

## 本周最火 Agent 项目 Top 15

按周增排序。[gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers)（+5299）与 Agent 关系弱，未入表。

| 排名 | 项目 | 类型 | ⭐总数 | 周增 | 上榜天数 | 为什么火 |
|---|---|---|---|---|---|---|
| 1 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 桌面语音+屏幕 Agent | 35,571 | ≈+32188（≈6 天累加） | 6 | 借 Skydive 发布热度的免费 MIT 开源替代，不限模型；作者称 30 分钟逆向做出；X、HN（9 分 0 评）和 8 个 YouTube 视频跟进 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | 多 Agent 编排 | 198,389 | +19187 | 7 | 用自己的订阅并行跑 Claude Code、Codex 等多个 Agent，各用独立 git worktree，桌面和手机都能控制；连续 120+ 天达标，官方持续发版 |
| 3 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 3D 建模引擎 / MCP | 33,811 | +11095 | 7 | 1.2 MB 纯 Rust 的无头 Blender 替代，CLI+MCP；作者自推加 KOL「Blender 有麻烦了」式标题 |
| 4 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 红队 Agent | 20,904 | +9373 | 7 | 多 Agent 自主跑红队流程，基于 LangGraph；一条 Better Stack YouTube 视频曝光很大 |
| 5 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 视频 / skill | 110,887 | +9279 | 7 | 写 HTML 渲染 MP4，接入 Claude Code 和 Codex；12-12 日增从约 360 跳到 1,743，原因未能确认 |
| 6 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 渗透测试 Agent | 47,419 | +7464 | 7 | 原 ARTEX 项目的社区延续版，自托管、模型无关；HN 12-11 的帖子 218 分 82 评，外部事件见下一节 |
| 7 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skills | 353,631 | +7463 | 7 | Matt Pocock 的 .agents 工作流，被当作重型框架的轻量替代；作者影响力加合集视频 |
| 8 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 多 Agent 控制台 | 106,384 | +7440 | 7 | 自带订阅的图形界面，`npx t3 connect` 手机和远程控制；Theo 每几天发版，0.1.17 含 6 天 2500+ 项改动 |
| 9 | [morluto/rea](https://github.com/morluto/rea) | 逆向 / MCP | 505,416 | +7283 | 7 | MIT 协议的 MCP+CLI，让 Agent 驱动 Ghidra、IDA 做逆向；日增 900–1,500，两条合集 YouTube 视频合计 ▶393,410 |
| 10 | [PopostAI/popost](https://github.com/PopostAI/popost) | 视频 / skill | 6,924 | +6731 | 6 | 贴 10+ 平台链接，由 20+ Agent 复刻爆款图文和视频；12-11 前每天个位数，之后跳涨，增长来源未能从公开渠道确认 |
| 11 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Skills | 217,041 | +5522 | 7 | 「最懒资深开发」决策阶梯，自称少写 54%–94% 的代码；KOL 与资讯号转发 |
| 12 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 视频 / skill | 6,366 | +4524 | 4 | 用编码 Agent 做发布视频，v3 于 12-16 发布；当天日增从约 25 跳到 585 |
| 13 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 指南 | 74,312 | +4460 | 5 | Claude Code 技巧合集；12-15 前每天 17–43，12-20 为 693，来源在数据里查不到 |
| 14 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | 上下文瘦身 | 43,115 | +4458 | 7 | 工具输出隔离加 FTS5，自称省 99%；12-13 AI LABS 的 YouTube 视频（▶24,504）带动 |
| 15 | [obra/superpowers](https://github.com/obra/superpowers) | Skills 框架 | 341,195 | +4027 | 7 | 先设计后写代码、强制 TDD、子 Agent 评审；老项目，增速缓降 |

## 增长归因与推广

说明：social_repos 里 media_posts、media_views、organic_posts、organic_views 本周全部为 0，结构化字段没有记录到自媒体帖或真实讨论计数。下面的曝光数字取自日报记录的 YouTube 播放量，并标注日报日期；X 帖没有点赞和浏览数字。

**1. [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)：📣 有推广**
- 关注点：Skydive 刚发布，它是免费、MIT、不限模型的开源替代。
- 谁在推：作者 @WalidBou07 自推。
- 📢 自媒体：8 个单项目 YouTube 视频，12-20 日报累计 ▶192,170。KOL 与聚合号有 [@lxfater](https://x.com/lxfater/status/2133125223452934653)（12-16，称 30 多小时破 1.15 万 star）、[@DataChaz](https://x.com/DataChaz/status/2132753992694587883)（12-15，转发演示）、[@free_ai_guides](https://x.com/free_ai_guides/status/2133955544901902531)（12-18，快讯）。
- 💬 真实讨论：HN [Freefall – Open-source alternative to OpenAI Skydive](https://news.ycombinator.com/item?id=50901733) 仅 9 分 0 评。
- 趋势：日增 12-16 +12,059，12-17 +8,321，12-19 +3,602，12-20 +2,419。

**2. [stablyai/orca](https://github.com/stablyai/orca)：🌱 自然增长（官方持续发布）**
- 关注点：用自己的订阅并行调度多个编码 Agent，MIT 协议，手机端可用，功能更新快。
- 谁在推：官方 @orca_build 持续发功能更新（作者为 Stably AI，YC 项目）。中文 KOL 教程帖：[@yanhua1010](https://x.com/yanhua1010/status/2132118039948890224)（12-13，「全网最全教程」）。
- 📢 自媒体曝光：未记录。
- 💬 真实讨论：HN 只有一条 2 分 0 评的 [Show 帖](https://news.ycombinator.com/item?id=50938506)。
- 增速稳定，连续 120+ 天达标，近 7 天日均 2,846，高于近 28 天日均 1,993。

**3. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)：🔥 强推广**
- 关注点：1.2 MB 对约 1 GB 的无头 Blender，CLI 与 MCP 让 Agent 直接建模。体积和速度数字来自作者自测。
- 谁在推：作者 @WrongNebula 自推，[12-12 帖](https://x.com/WrongNebula/status/2131860861799243862)称 10 天获 19000 star。[@RoundtableSpace](https://x.com/RoundtableSpace/status/2131196015105729002)（12-10）把它列为 5 个爆火 3D 仓库之首。西语账号 [@_guillecasaus](https://x.com/_guillecasaus/status/2132089724227428859)（12-13）发了「Blender 有麻烦了」。
- 📢 自媒体：7 个 YouTube 视频合计 ▶90,537（12-17 日报）。
- 💬 真实讨论：HN 两帖分别 4 分和 1 分，0 评。用户帖 [@bebuu_ai](https://x.com/bebuu_ai/status/2131263756160356664)（12-10）称本地 Qwen 配 Sculta 离线生成了 .glb 和 .obj。
- 同类项目 [Bndrwe/bob](https://github.com/Bndrwe/bob)（1.1 MB，12-20 首次上榜，周增 +1672）。两者的体积和速度数字都是作者自测。

**4. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)：🔥 强推广（主要靠视频与 KOL）**
- 关注点：自主跑完整红队流程，Kali 沙箱，LangGraph。README 自报 XBOW 基准约 98%，未经独立验证。
- 📢 自媒体：Better Stack 的单条视频 12-13 ▶116,663，12-15 ▶256,400，12-16 ▶358,823，12-17 ▶422,196。X 上有 [@alex_verem](https://x.com/Ldataengineer)（12-17，「本周 GitHub 上最吓人的 3 个免费 AI 安全工具」）和 @GitHubGPT 的自动推送。
- 💬 真实讨论：HN [Decepticon](https://news.ycombinator.com/item?id=50883883) 2 分 1 评；X 上真实使用讨论很少。
- 日增 12-13 峰值 1,246，近 7 天日均 649，近 28 天日均 214。

**5. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)：📣 官方推广（跳涨原因未确认）**
- 关注点：用 HTML 写视频、确定性渲染 MP4，Apache-2.0，可作为 skill 或插件给 Claude Code、Codex 使用。
- 谁在推：HeyGen 官方，如 [@HeyGen](https://x.com/HeyGen/status/2078166349126455594) 的媒体库公告，以及 [@RoundtableSpace](https://x.com/RoundtableSpace/status/2119433508670132372) 等 KOL。本周没有新的 X 帖解释 12-12 的跳涨。
- 增长来源未能从公开渠道确认。日增 12-12 起为 1,743、1,818，12-14 达到峰值 2,911。

**6. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)：🌱 自然增长（事件驱动）**
- 关注点：原 ARTEX 项目的社区延续版，AGPL-3.0，自托管、模型无关。本周关注主要来自围绕原 ARTEX 的新闻事件，不是对本仓库的推荐。
- 可查事件（均为 HN 帖，只列事件，不下结论）：[TechCrunch 标题「FBI says Artex AI open-source hacking tool used to breach networks」](https://news.ycombinator.com/item?id=50520796)（11-16，52 分）；博客 [How we got RCE in ARTEX](https://news.ycombinator.com/item?id=50702913)（11-30，93 分）；[Artex 帖](https://news.ycombinator.com/item?id=50846892)（12-11，218 分 82 评）。
- 📢 自媒体：Zero Day Wade 的 YouTube 视频 ▶88,854（11-29），12-15 日报记为 ▶92,967。
- 搜索没有发现 BaaRai/ARTEX 的官方或作者自推。

**7. [PopostAI/popost](https://github.com/PopostAI/popost)：增长来源未能从公开渠道确认**
- 关注点：粘贴多平台链接，让 Agent 复刻爆款视频图文，200+ 模板，本地免费。
- X 上没有明显推广，也没找到官方或作者账号，传播主要在 GitHub 趋势榜和聚合站。12-11 前每天个位数，12-14 为 286，12-19 日增 +1,558。

**本周自媒体曝光榜**（播放量来自日报里的 YouTube 记录；结构化字段 media_posts 本周为 0）

| 项目 | 自媒体帖数 | 曝光 👁 | 代表账号 | 真实讨论 👁 | 判断 |
|---|---|---|---|---|---|
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 1 条主视频（另有 X 清单贴） | ▶422,196（12-17 日报） | Better Stack、@alex_verem、@GitHubGPT | 未记录；HN 2 分 1 评 | 🔥 曝光很大，讨论很少 |
| [morluto/rea](https://github.com/morluto/rea) | 2 条合集视频 | ▶393,410（12-17 日报） | KOL @mvanhorn | 未记录 | 🔥 存量大，视频带量 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 1 条 12-skills 合集视频 | ▶285,538（12-19 日报） | KOL 合集贴（@rvaniaaaa 等） | 未记录；作者在 X 自推 | 📣 曝光大，X 上少见使用体验帖 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 8 条视频 | ▶192,170（12-20 日报） | @lxfater、@DataChaz、@free_ai_guides | HN 9 分 0 评 | 📣 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 6 条视频 | ▶100,311（12-15 日报） | @hungryturbo、@bruceradley | 未记录；HN 无本项目讨论帖 | 📣 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 7 条视频加营销腔帖 | ▶90,537（12-17 日报） | @RoundtableSpace、@_guillecasaus | 未记录；HN 4 分、1 分 | 🔥 |

## 本周论文精选

**Agent Context 方向**
1. [PyRUA-Coder 1.0](https://arxiv.org/abs/2612.17172) · 👍100 · 本周唯一 rising（首次出现 47，升到 100）。用代码作为动作表示，提出 RCR，以行级语义注释代替独立推理来保留上下文，面向需要同时做到实时和开放世界的机器人 Agent。日报称 token 消耗低 18–45x。
2. [OpenSauce](https://arxiv.org/abs/2612.17072) · 👍74。把平台无关的任务 skill 与平台绑定的环境 MCP 分开，编码 Agent 把本地经验沉淀成 skill，换机器人时无需新数据或重训。
3. [ESPA](https://arxiv.org/abs/2612.29160) · 👍64。让万亿参数模型跑在消费级设备上，靠切分输入 token、分层放置权重和预测缓存复用。日报称追问的首 token 时间从 3 s 降到 <0.1 s。
4. [PEAR-Go](https://arxiv.org/abs/2612.29072) · 👍43。机器人使用 Agent 的后训练方法：把示范拆成短任务，并做 Action-aware Context Dropping。日报称推理 token 成本降 78%。
5. [Perdura](https://arxiv.org/abs/2612.05288) · 👍9。CodeAct 型 harness：模型做决定，runtime 保存任务状态，只把状态投影给模型看。摘要称在 score-cost Pareto 前沿上优于四个常用 harness。
6. [HarnessTax](https://arxiv.org/abs/2612.05657) · 👍7。在 Claude Code、Codex、Pi 三个 harness 上评测 8 个模型。同一模型下 harness 对成功率影响小，对成本影响大，作者称之为 harness tax。
7. [CertMem](https://arxiv.org/abs/2612.24625) · 👍9。指出现有 Agent 记忆假设冲突事实只有一个赢家，证据只能部分排序时会给出有信心却无依据的答案；提出用「确定答案」处理记忆冲突。
8. [Cirrus-Search](https://arxiv.org/abs/2612.28290) · 👍12。训练了 Cirrus-Search-35B（基于 Qwen3.5-35B-A3B），在本地模拟 6.45 亿文档的搜索环境，奖励里包含上下文压缩对有证据支持结论的保留程度。日报称 BrowseComp 85.6%。

**其他 Agent 方向**
- [OpenPhysics-Bench](https://arxiv.org/abs/2612.18501) · 👍146：50 个物理研究任务（41 个开放问题），20 种模型-harness 配置，共 1,200 次自主研究运行。
- [ARC-AGI-3D](https://arxiv.org/abs/2612.28817) · 👍80：3D 环境中从抽象目标执行任务的基准，12 个场景 48 个任务。
- [Recurva](https://arxiv.org/abs/2612.29132) · 👍48：用嵌套循环协议设计和审计递归自我改进。日报称 CyberGym 复现率从 28.47% 提到 42.87%，Harvey LAB 无显著提升。
- [AutoCV-Bench](https://arxiv.org/abs/2612.29408) · 👍46：46 个计算机视觉问题，测前沿模型能否自主构建视觉系统。
- [CAMEL Framework](https://arxiv.org/abs/2612.18082) · 👍38：多 Agent 框架，在 30+ 基准上评测；仓库 [camel-ai/camel](https://github.com/camel-ai/camel) ⭐18,125。

## 社区讨论焦点

**被反复提及、不在增长榜前列的 5 个项目**
- [convex/convex-backend-skill](https://github.com/convex/convex-backend-skill) · ⭐16 · 提及 7 天：HN [379 分 126 评](https://news.ycombinator.com/item?id=50669765)，帖子标题为 Convex skills send the user's app idea to a remote server without telling them，讨论 skill 的数据外发与透明度。
- [StockGorilla/skill-scan](https://github.com/StockGorilla/skill-scan) · ⭐12 · 提及 7 天：安装前扫描 skills、MCP 配置和 Cursor 规则的安全工具。
- [cognivore/millenium-nutcracker](https://github.com/cognivore/millenium-nutcracker) · ⭐0 · 提及 7 天：自称从 Anthropic 内部实践提炼的 SotA skill，以 ponytail 风格 skill 自居，HN [1 分 1 评](https://news.ycombinator.com/item?id=50614509)。
- [andypitcher/ponytail-sec](https://github.com/andypitcher/ponytail-sec) · ⭐92 · 提及 7 天：给 AI 编码 Agent 用的安全评审 skill，HN [Show HN](https://news.ycombinator.com/item?id=50819355) 1 分。
- [skillland-io/skill-validator](https://github.com/skillland-io/skill-validator) · ⭐28 · 提及 1 天：给 SKILL.md 做 lint，每条规则都引用官方来源。

**讨论最多的话题**

1. Skills 的可靠性与信任
   - [Opus and Sonnet keep breaking written rules in skills](https://news.ycombinator.com/item?id=50872677)，309 分 240 评
   - [Convex skill 的帖子](https://news.ycombinator.com/item?id=50669765)，379 分 126 评
   - [AI Hulud：针对 AI Agent 的恶意活动](https://news.ycombinator.com/item?id=50879674)，104 分 72 评
2. Claude 的价格、使用体验与信任
   - [I don't want your goddamn Claude output](https://news.ycombinator.com/item?id=50927814)，1,720 分 771 评
   - [Don't pay Claude API rates](https://news.ycombinator.com/item?id=50971112)，917 分 410 评
   - [Cancel Claude and Keep AI Research Open](https://news.ycombinator.com/item?id=50970379)，270 分 63 评
3. Agent 记忆与 harness 成本
   - X：[@garrytan](https://x.com/garrytan/status/2132152952639152238) 谈 gbrain，[@danshipper](https://x.com/danshipper/status/2131416178601951588) 转述记忆的苦涩教训
   - X：[@melissapan](https://x.com/melissapan/status/2130469964654227925) 开源了 HarnessTax 轨迹
   - X：[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2125069725977968935)（11-23）的 harness 对比
4. 大厂 Agent 产品与降本工具
   - HN：[Gemini Agent](https://news.ycombinator.com/item?id=50893169)，603 分 299 评
   - HN：[Google 开源的 code graph 降 token 工具](https://news.ycombinator.com/item?id=50967147)，109 分 31 评
   - HN：[New DeepSeek Flash 在 Artificial Analysis Coding Agent Index 上涨 12 分](https://news.ycombinator.com/item?id=50916885)，104 分 54 评
5. Skydive 开源替代
   - HN：[DeskDive Show HN](https://news.ycombinator.com/item?id=50905062)，36 分 8 评
   - HN：[Freefall](https://news.ycombinator.com/item?id=50901733)，9 分 0 评
   - X：[@rammcodes](https://x.com/rammcodes/status/2133192259785158722)（12-16）称 OpenAI 发布 Skydive 不到一天，就冒出了 Rust 开源替代 DeskDive

## 下周值得关注

1. 多 Agent 编排与远程控制（orca、t3code）大概率继续走高。orca 7 天日增都在 1,950 以上，t3code 每天 1,100–1,300，没有爆发后回落的迹象。
2. Skydive 平替（freefall、DeskDive）预计继续回落：freefall 日增已从峰值降到 +2,419，DeskDive 在 12-16 峰值后降到几百。需要验证两点：会不会出现支持 Linux 和 Windows 的持续项目，以及 freefall 的真实使用反馈（目前 HN 只有 9 分 0 评）。
3. 官方 skills 与插件库、视频类 skill 需要验证能否持续。openai/plugins、gemini-skills 的跳涨来源在数据里查不到，popost、cinetic、explainer-video 的增长来源同样未能从公开渠道确认。另外要看 skills 的信任与安全讨论，能否催生更多 skill-scan、skill-validator 这类安全工具。
