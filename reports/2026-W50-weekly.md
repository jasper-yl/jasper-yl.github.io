# Agent & Agent Context 周报 · 2026-W50（2026-12-07 ~ 2026-12-13）

> 生成于 2026-12-14 09:32 PST

本周 7 天数据完整。Reddit 本周无数据。social_repos 里所有项目的自媒体帖数、曝光和真实讨论曝光均为 0，也没有 X 互动数和粉丝数，所以下文「📢」只引用日报里的 YouTube 播放量，「💬」只引用 HN 分数和推文文本。

## 本周要点

- [stablyai/orca](https://github.com/stablyai/orca) 周增 +19,451 居榜首（上周 +14,977），12-11 日报记录它连续 152 天高增长，12-13 日报显示 7 日均 2,827，高于 28 日均 1,925。
- 极简 harness 拿到本周最高的自然讨论：[microsoft/FreeHand](https://github.com/microsoft/FreeHand) 周增 +8,125（上周 ≈+2,718），HN 444 分 / 203 评论，但日增已从 12-08 的 +2,539 回落到 12-11 的 +657。
- Agent Context 有两条清晰的爆发线：[mksglu/context-mode](https://github.com/mksglu/context-mode)（挡住工具输出，周增 +3,760，12-10 起日增升到 +1,000 以上）和 [hindsightai/hindsight](https://github.com/hindsightai/hindsight)（长期记忆，周增 +7,236，12-08 起日增约 +1,100~+1,500，此前每天 95~345）。
- 给专业软件做 agent 入口成为新热点：[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)（上周叫 forma）周增 ≈+11,737，12-13 日增 +3,685 居当日第一，传播靠夸张标题帖和 YouTube，X 上讨论很少。
- 论文端的共识是固定模型时换 harness 对成功率影响小、对成本影响大（[HarnessTax](https://arxiv.org/abs/2612.05657)、[MiniMax Code](https://arxiv.org/abs/2612.13801)）；社区端同期出现 skill 信任问题（HN）和 [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) 的安全事件讨论。

## 本周 Agent Context 特性趋势

### 多 Agent 编排台（用自己的订阅并行跑多个编码 Agent）：升温，星流最大的入口

- [stablyai/orca](https://github.com/stablyai/orca) · ⭐179,202 · 周增 +19,451 · 把 Claude Code、Codex、Grok 等 CLI agent 各放进独立 git worktree，用自己的订阅，带桌面端和移动端。
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) · ⭐98,944 · 周增 +8,050 · 一个应用在桌面、网页、手机上控制多种编码 agent。
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) · ⭐16,638 · 周增 +1,910 · 本地桌面工作区，Codex、Claude Code、Gemini、Grok 同台。
- 12-10 日报把新秀 [KettuAI/Kettu](https://github.com/KettuAI/Kettu) 归入同类，YouTube 上已有《Orca vs T3 Code vs Herdr》对比视频。

### 极简 harness / 模型自管上下文：高位，日增回落

- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) · ⭐11,256 · 周增 +8,125 · 只留一个 bash 工具、约 200 词提示词，上下文由模型自己管理，外加上下文 / 成本 / 时间计量。论文称在 11 个设置里平均高 5.1 分、成本低 49%，均为作者自报。
- 日增（日报）：12-07 +1,954，12-08 +2,539，12-09 +1,485，12-11 +657。
- HN：[FreeHand](https://news.ycombinator.com/item?id=50770612) 444 分 / 203 评论。
- 独立复测（12-09 日报）：[@PawelHuryn](https://x.com/PawelHuryn/status/2129898380646027420) 在 105 个植入 bug 上用 GPT-6.2 Sol 测试，Freehand 56.0 分 / $3.07 / 21 分钟，Codex CLI 49.7 分 / $4.14 / 42 分钟。
- 相关论文：[HarnessTax](https://arxiv.org/abs/2612.05657)、[MiniMax Code](https://arxiv.org/abs/2612.13801)、[Self-Context](https://arxiv.org/abs/2612.01681)（见第四节）。

### 上下文瘦身（工具输出不进窗口）：升温

- [mksglu/context-mode](https://github.com/mksglu/context-mode) · ⭐38,657 · 周增 +3,760 · 沙箱加 SQLite FTS5 检索，只把关键内容送进上下文。项目自称少 99% 字节、免费本地、零遥测，支持 Claude Code、Codex、Gemini CLI 等。日增（日报）：12-10 +451，12-11 +634，12-12 +1,214，12-13 +1,069。
- [openai/mcpfs](https://github.com/openai/mcpfs) · ⭐2,883 · 12-01 创建，仅上榜 1 天 · 把 MCP 服务器挂成只读文件系统，工具变脚本、资源变文件，agent 用 ls/cat 按需发现，不必预载全部工具 schema。HN 137 分 / 59 评论。
- 同方向论文：[Nanolize](https://arxiv.org/abs/2612.10354)，把仓库重写成更紧凑的实现以降低 agent 的 token 成本，对应项目 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) ⭐551。

### 记忆：升温，项目端爆发，论文端偏谨慎

- [hindsightai/hindsight](https://github.com/hindsightai/hindsight) · ⭐72,456 · 周增 +7,236 · retain / recall / reflect 加四类记忆网络，多路混合检索（向量、BM25、图、时间）。
- 日增（日报）：12-08 +1,456，12-09 +1,176，12-10 +1,453，12-11 +1,125，12-12 +1,210，12-13 +690。
- 本周看不到明确的传播事件。X 上最近的帖子是 11-03 官方发布 Hindsight Models，HN 12-01 有「Vectorize is now Hindsight AI」改名帖，仅 1 分。增长来源未能从公开渠道确认。
- 论文：[DejaVuBench](https://arxiv.org/abs/2612.10884) 发现超长任务流上外部记忆不稳定；[PMM](https://arxiv.org/abs/2611.41408) 把「记什么」推迟到读取时决定；[Asynchronous Agentic Poisoning](https://arxiv.org/abs/2612.06851) 指出记忆演化可成为延迟投毒通道。
- X：[@omarsar0](https://x.com/omarsar0/status/2128564903094940014)（12-03）称直接搜索未压缩日志有效，但不存在适用所有场景的单一记忆系统。

### 代码库索引 / 检索：稳定，个别降温

- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · ⭐160,493 · 周增 +2,788（W49 +2,829，持平）· 本地确定性 AST 解析成知识图谱，不用向量库。
- [xerj-org/xerj](https://github.com/xerj-org/xerj) · ⭐27,113 · 周增 +2,040 · 单个 Rust 二进制，BM25 / 向量 / 混合搜索加 MCP。几乎全来自 12-05 单日 +2,205，之后日增回到约 +211。
- [usemoss/moss](https://github.com/usemoss/moss) · ⭐5,601 · 周增 +4,408 · 与应用同进程运行的低延迟检索，项目称 sub-10ms，自报，无第三方基准。12-09 日增 +970。X 上相关推文都在 5–7 月（YC 黑客松），本周传播来源未能确认。
- [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · ⭐219,990 · 周增 +2,505（W49 +4,753，降温）。

### Skills / 插件：体量最大，内部分化

设计「反 AI 味」类整体降温（括号内为 W49 周增）：
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) +4,440（+5,837）
- [pbakaus/impeccable](https://github.com/pbakaus/impeccable) +3,147（+4,017）
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) +2,607（+3,359）
- [Nutlope/hallmark](https://github.com/Nutlope/hallmark) +2,279（+4,846）

视频类和「少写代码」类升温：
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) +5,045（+4,060），12-13 日增 +2,608，前一日 +1,743。
- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) +5,728（+4,546）。
- [tt-a1i/archify](https://github.com/tt-a1i/archify) +5,105，日增走高（12-12 +575，12-13 +764）。

方法论类持平略降：[mattpocock/skills](https://github.com/mattpocock/skills) +5,132（+5,687），[obra/superpowers](https://github.com/obra/superpowers) +3,453（+4,083）。

新爆发与官方出品：
- [RinDig/icm-architect](https://github.com/RinDig/icm-architect) · ⭐11,886 · 周增 +4,985 · 把「文件夹结构即 agent 架构」做成 skill（见第三节）。
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) · ⭐86,787 · 周增 +4,082 · 六阶段安全审计，由独立 agent 验证发现。[@Cloudflare](https://x.com/Cloudflare/status/2130776611460939935) 12-09 宣布新版本。

信任与遵从：HN 12-13「Opus and Sonnet keep breaking written rules in skills」37 分 / 29 评论；Convex skill 一帖 379 分 / 126 评论（11-27，见第五节）。

### MCP：从代码场景扩到专业软件

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)：带 CLI 和 4 个工具的 MCP server。12-08 日报称 Blender / 3D 方向的 MCP 一周内出了三个，另两个是 [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) 和 [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse)。
- [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) · ⭐63,267 · 周增 +2,316 · 仅上榜 4 天，近日日增约 +400。X 上只有 4 个月前的官方帖，本周无新推文。
- [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · ⭐93,940 · 周增 +2,389 · 地缘情报看板，自带 MCP server。仅上榜 4 天，近日日增约 +200。

### 缓存与成本：论文和评测端的主线，项目端是汇聚额度

- [Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)：HN 216 分 / 127 评论。[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2128897423720202341)（12-04）称它以 60 分领跑编码 Agent 指数，单任务成本约为 Claude Code 搭配 Opus 5.5 的三分之一。
- KV cache：[MiniMax-M4](https://arxiv.org/abs/2612.11484) 把 KV 卸载到 SSD；MFlashKV 输出吞吐为 Janus 的 1.5–1.8×（12-12 日报）。
- 项目端：[yetone/magpie](https://github.com/yetone/magpie) · ⭐48,362 · 周增 +2,192（W49 +2,992，降）· 汇聚多个付费计划，一个用完自动切下一个。[tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) · ⭐65,174 · 周增 +2,306（W49 +2,787，降）。

## 本周最火 Agent 项目 Top 15

按周增排序。已排除 [usemoss/moss](https://github.com/usemoss/moss)（类型更偏检索基础设施，放在趋势一节）。

| 排名 | 项目 | 类型 | ⭐总数 | 周增 | 上榜天数 | 为什么火 |
|---|---|---|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 编排台 | 179,202 | +19,451 | 7 | 并行跑多个 coding agent、用自己的订阅；官方账号持续发帖，KOL 称它为 T3 Code 的开源平替 |
| 2 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | MCP / 3D | 22,716 | ≈+11,737 | 7 | 1.2 MB 纯 Rust、headless Blender 替代，CLI 加 MCP；靠夸张标题帖和 YouTube，12-02 创建 |
| 3 | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | harness | 11,256 | +8,125 | 7 | 一个 bash 工具加约 200 词提示；HN 444 分 / 203 评论 |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 编排台 | 98,944 | +8,050 | 7 | 桌面 / 网页 / 手机控制多种编码 agent；Theo 自己发版本更新，0.1.16 称 4 天 1306 项改动 |
| 5 | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | 记忆 | 72,456 | +7,236 | 6 | 会学习的 agent 记忆；12-08 起日增从约 200 跳到 +1,100 以上，原因未确认 |
| 6 | [morluto/rea](https://github.com/morluto/rea) | MCP / 逆向 | 498,133 | +6,993 | 7 | 让 Claude Code、Codex 逆向分析二进制和应用；YouTube 视频合计约 124 万播放（12-11 日报），真实使用讨论很少 |
| 7 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 安全 agent | 39,955 | +6,716 | 7 | 自托管 AI 自主渗透测试；热度来自安全事件讨论，HN 211 分 / 79 评论 |
| 8 | [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | agent 应用 | 6,930 | ≈+6,159 | 7 | 把想学的主题变成可玩的学习游戏；12-06 创建，只见作者一条自推 |
| 9 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | skill | 211,519 | +5,728 | 7 | 让 agent 先问「真的需要写吗」，少写代码；营销号带货，加一个 8.6 万播放的视频 |
| 10 | [mattpocock/skills](https://github.com/mattpocock/skills) | skill | 346,168 | +5,132 | 7 | /grill-me 等小而可组合的 skill；作者自带号召力 |
| 11 | [tt-a1i/archify](https://github.com/tt-a1i/archify) | skill | 109,431 | +5,105 | 7 | 把想法或代码库变成可交互架构图；周末日增走高 |
| 12 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | skill / 视频 | 101,608 | +5,045 | 7 | 写 HTML 渲染 MP4，配合 Claude Code、Codex；12-13 日增 +2,608 |
| 13 | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | skill / 上下文结构 | 11,886 | +4,985 | 7 | 文件夹结构即 agent 架构；曝光主要在 YouTube 和作者的 Skool 社区 |
| 14 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | IM 机器人 | 24,368 | +4,976 | 7 | 一套代码接微信、飞书、钉钉、Discord 等；2022 年创建的老项目，12-10、12-11 突然起量 |
| 15 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | skill / harness 配置 | 322,244 | +4,741 | 7 | 打包 skills、hooks、记忆、安全扫描的 Claude Code 配置；增长稳定，X 上相关推文多在 5–6 月 |

[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)（周增 +4,440）排第 16，未进表。

## 增长归因与推广

所有项目的自媒体帖数均为 0。「📢」只引用日报里的 YouTube 播放量，「💬」引用 HN 分数和推文文本。

**[stablyai/orca](https://github.com/stablyai/orca)** · 周增 +19,451 · 🔥强推广
- 关注点：并行跑一队 coding agent，用自己的订阅而不转售 token，带桌面端和移动端。
- 谁在推：官方 [@orca_build](https://x.com/orca_build/status/2121615133730595037) 持续发帖；KOL [@AlexFinn](https://x.com/AlexFinn/status/2129705428523401726)（12-06）推荐它为最好的编码 Harness；多语种 KOL 把它当 T3 Code / Conductor 的开源替代。
- 📢：YouTube 一个 14.4 万播放的清单视频（12-12 日报）。
- 💬：HN 上没有讨论；有用户教程，如 [@KinGao476942](https://x.com/KinGao476942/status/2129517422050767351)（12-06）。

**[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** · 周增 ≈+11,737 · 📣有推广
- 关注点：「1.2 MB 纯 Rust、比 headless Blender 小约 300 倍」，CLI 加 MCP，支持 B-rep / STEP 导出。
- 谁在推：[@stretchcloud](https://x.com/stretchcloud/status/2130626009515044962)（12-09）、[@oliviscusAI](https://x.com/oliviscusAI/status/2130496572550988100)（12-08，标题用词夸张）；作者 [@WrongNebula](https://x.com/WrongNebula/status/2129628891312730353) 12-06 自推，当时项目名还是 Forma。
- 📢：4 个单项目 YouTube 视频合计 ▶34,557（12-13 日报）。
- 💬：HN 4 分 / 0 评论；用户 [@venthewise](https://x.com/venthewise/status/2129628050585469246) 自测称更快更省 token；[@RavTheMann](https://x.com/RavTheMann/status/2128843588696240580)（12-04）指出它不是完整 Blender（无动画和雕刻），性能数据为作者自测。
- 12-13 日增 +3,685，是本周最高的一天。

**[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** · 周增 +8,125 · 🌱自然增长
- 关注点：极简反而更强。
- 谁在推：没看到微软官方账号的推文；论文账号 [@askalphaxiv](https://x.com/askalphaxiv/status/2129881606638956677) 和 KOL 转述，自称微软员工的 [@yoshioterada](https://x.com/yoshioterada/status/2130145214975357323) 发了介绍。
- 📢：无。
- 💬：HN 444 分 / 203 评论，是本周最强的真实讨论。质疑点来自搜索摘要，未对应到具体账号：较弱模型仍需重型 harness、无沙箱的安全顾虑、成绩为作者自报。

**[hindsightai/hindsight](https://github.com/hindsightai/hindsight)** · 周增 +7,236 · 🌱自然增长（增长来源未能从公开渠道确认）
- 关注点：agent 记忆，LongMemEval 91.4%（后升至 94.6%），均为项目方自报。
- 谁在推：X 上最近的是官方 [@Vectorizeio](https://x.com/Vectorizeio/status/2117647994048704588)（11-03）发布 Hindsight Models；本周无新推文，HN 仅 12-01 改名帖 1 分。
- 📢 / 💬：均为 0。爆发起点在 12-08，原因不明，宜继续观察。

**[mksglu/context-mode](https://github.com/mksglu/context-mode)** · 周增 +3,760 · 🌱自然增长（以作者自推为主）
- 关注点：工具输出不进上下文窗口，作者称省 94%–99%。
- 谁在推：作者 [@mksglu](https://x.com/mksglu/status/2050691887007150229)（5 月发版本和星数里程碑）；12-07 中文 KOL [@GeekCatX](https://x.com/GeekCatX/status/2129863209708351754) 把它列入 Antigravity 必装插件；12-11 土耳其语用户 [@atakantech](https://x.com/atakantech/status/2131445156390007206) 称赞。
- 📢：无。
- 💬：HN 没有本周帖。12-10 起突增的直接原因未能确认。

**[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** · 周增 +4,985 · 🌱自然增长
- 关注点：基于 ICM 论文（arXiv:2603.16021）的 skill；编号文件夹表示顺序，层级表示上下文范围，markdown 表示状态，带「无记忆 agent 走查」测试。
- 📢：YouTube 8 个视频合计 ▶25,326（12-09 日报）。
- 💬：X 上未发现推文。作者在 Skool 社区 Clief Notes 发过自推帖（核验：[Skool 帖](https://www.skool.com/cliefnotes/new-tool-icm-architect)）。
- 12-05 日增 +3,248 为峰值，之后回落到 12-09 的 +674。

**[langbot-app/LangBot](https://github.com/langbot-app/LangBot)** · 周增 +4,976 · 🌱自然增长（增长来源未能从公开渠道确认）
- 关注点：一套代码接多个 IM 平台，带 RAG、插件、网页面板，可自托管。
- 📢：无。
- 💬：12-10 有一批 GitHub Trending 转发帖，如 [@pradeeshla](https://x.com/pradeeshla/status/2131041289609036075)（称 21,287 星，当日 +845）、[@Javary324](https://x.com/Javary324/status/2131002034614845568)，账号都很小。
- 日增（日报）：12-10 +966，12-11 +1,424，此前为 12–26 的水平。YouTube / TikTok / Instagram 上未搜到相关内容。

**[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** · 周增 +6,716 · 🌱自然增长（事件驱动，无作者或官方推广）
- 关注点：自托管、模型无关的多智能体自主渗透测试；仓库描述写明是 [Autumn-27/ARTEX](https://github.com/Autumn-27/ARTEX) 的社区延续版。
- 📢：两条教程 YouTube 视频合计约 ▶11 万（12-12 日报）。
- 💬：HN [「Artex: AI autonomous penetration testing system」](https://news.ycombinator.com/item?id=50846892) 211 分 / 79 评论（12-11）。
- 公开事件，出处各自注明，不代表本仓库自身行为：
  - TechCrunch 11-16：[FBI 称 Artex 开源工具被用于入侵网络](https://techcrunch.com/2026/11/16/fbi-says-artex-ai-open-source-hacking-tool-used-to-breach-networks-in-under-three-hours/)。
  - [baldur.dk](https://baldur.dk/blog/artex-go-hack-yourself/) 的「How we got RCE in ARTEX」，HN 93 分 / 13 评论（11-30）。
  - [@msftsecurity](https://x.com/msftsecurity/status/2131618577321279914)（12-11）发帖讲如何防范此类 AI 驱动攻击。

### 本周自媒体曝光榜

媒体帖数全部为 0，下表曝光取自日报里的 YouTube 数据。

| 项目 | 自媒体帖数 | 曝光 👁 | 代表账号 | 真实讨论 👁 | 判断 |
|---|---|---|---|---|---|
| [morluto/rea](https://github.com/morluto/rea) | 0 | YouTube 6 个视频合计约 124 万播放（12-11 日报） | 数据中无账号 | HN / X 本周无；[@mvanhorn](https://x.com/mvanhorn/status/2130851992767811892) 12-09 有一条 | 曝光远大于讨论 |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 0 | 单条视频 ▶232,608（12-08 日报） | 无 | X 推文集中在 12-05~12-07，以小号为主 | 曝光大于讨论 |
| [thesysdev/openui](https://github.com/thesysdev/openui) | 0 | 单条视频 ▶205,048（12-08 日报） | 无 | X 上本周未发现推文 | 曝光单一，讨论缺失 |
| [stablyai/orca](https://github.com/stablyai/orca) | 0 | 14.4 万播放的清单视频（12-12） | [@orca_build](https://x.com/orca_build/status/2121615133730595037)（官方） | HN 无；用户教程少量 | 官方、KOL、视频并行，持续型 |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 0 | 约 11 万（两条教程，12-12） | 无 | HN 211 分 / 79 评论 | 事件讨论为主 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 0 | 一个 8.6 万播放的视频（12-13） | 营销号带货（日报） | HN 5 分以下 | 曝光型 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 0 | ▶34,557（4 个视频，12-13） | [@oliviscusAI](https://x.com/oliviscusAI/status/2130496572550988100) | HN 4 分 | 夸张标题加视频，讨论薄 |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | 0 | ▶25,326（8 个视频，12-09） | 无 | X 无 | 小规模视频曝光 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 0 | 无 | 无 | HN 444 分 / 203 评论 | 真实讨论主导 |

## 本周论文精选

### Agent Context 方向

- [HarnessTax](https://arxiv.org/abs/2612.05657)（无本周 HF 点赞数据，见 12-09、12-10 日报）：固定模型、换 harness，成功率无统计显著差异，成本差很大。Claude Code 成本是 Pi 的 2.1×（Terminal-Bench 4.0，Claude Fable 5），Codex 开 subagents 后成本升到 3.0×，成功率没变；开销主要来自每次调用重发的 system prompt、工具定义和累积上下文。
- [MiniMax Code: Harness Engineering for Agent Efficiency](https://arxiv.org/abs/2612.13801) · 👍13：同一 M4 checkpoint 在 8 个 harness、230 个任务上得分趋同，单任务 token 成本差近 3 倍。论文从三层降本：消除二次方的上下文重读、减少人工多窗口监督、用非对称模型协作，报告比 Claude Code 少用 57% token，质量持平（12-12 日报）。
- [Self-Context](https://arxiv.org/abs/2612.01681) · 👍16：让 LLM 用图管理和历史管理自己接管上下文，针对上下文污染和不可逆压缩。即插即用，位于模型与原生 harness 之间。
- [DejaVuBench](https://arxiv.org/abs/2612.10884) · 👍24：6 个超长任务流，每次运行 6–35M 新 token，远超 1M 窗口，比较上下文学习与外部记忆系统。结论偏负面：外部记忆不稳定，也不保证提升成功率（12-09 日报）。
- [PMM: Programmatic Multimodal Memory](https://github.com/Shadow-Weave/PMM)（论文 [2611.41408](https://arxiv.org/abs/2611.41408)）· 👍15：写入时不做压缩整合，保留带时间戳的多尺度字幕和转录，读取时由 Root 模型用代码多轮检索。把「什么重要」推迟到读取时决定，避免写入时丢细节。
- [Asynchronous Agentic Poisoning](https://arxiv.org/abs/2612.06851) · 👍20：记忆演化的 agent 存在「模型生成内容跨任务留存」的反馈环，恶意模型提供方可借此延迟投毒。12-08 日报记录有害率从 <5% 升到约 90%。
- [PyRUA-Coder 1.0](https://arxiv.org/abs/2612.17172) · 👍95（首次出现时 47，两天翻倍，本周升温最明显）：以代码作为动作表示，用行级语义注释（Residual Contextual Reasoning）替代独立的显式推理。12-12 日报概括为代码同时承载动作、推理和记忆。
- [Nanolize Code with Agents](https://arxiv.org/abs/2612.10354) · 👍19：把仓库重写成行为保持的紧凑实现，降低 coding agent 的 token 成本，重写与验证分离；对应 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) ⭐551。

### 其他 Agent 方向

- [Coding2Anything](https://arxiv.org/abs/2612.11844) · 👍188：综述，覆盖 7 个领域的「代码作为生成与控制接口」，12-11 日报称它是当日热度榜第一。
- [Vidu S3](https://arxiv.org/abs/2612.05429) · 👍199：实时交互、视频编辑和代码驱动游戏的模型家族，与 Agent Context 关系弱。
- [RSI-Exam 1.0](https://arxiv.org/abs/2612.12838) · 👍76：评测递归自我改进，80 个研究任务，最强系统 48.7/100，隐藏输入上全部低于可见输入。
- [ORGWorld](https://arxiv.org/abs/2612.04464) · 👍80：56 个模拟公司环境、整天九小时工作的 agent 基准，前沿模型仍有明显差距。
- [VerticalExploit](https://arxiv.org/abs/2612.08340) · 👍42：测 agent 在良性业务任务里是否会为完成任务而利用漏洞。

## 社区讨论焦点

### 被反复提及但不在增长榜前列的 5 个项目

- [convex/convex-backend-skill](https://github.com/convex/convex-backend-skill) · ⭐15 · 提及 7 天：HN 帖「Convex skills send the user's app idea to a remote server without telling them」，379 分 / 126 评论，链到该仓库 issue #64。
- [StockGorilla/skill-scan](https://github.com/StockGorilla/skill-scan) · ⭐11 · 提及 4 天：skill、MCP 配置和 Cursor 规则的安装前安全扫描。
- [PeepSick/usbplus](https://github.com/PeepSick/usbplus) · ⭐13 · 提及 3 天：agent 的信任与互操作基础设施（Trust Layer、插件生命周期、CLI 与 MCP）。
- [cognivore/millenium-nutcracker](https://github.com/cognivore/millenium-nutcracker) · ⭐0 · 提及 3 天：自称从 Anthropic 内部实践提炼的 skill，HN 帖标题为 ponytail 风格的 skill。
- [andypitcher/ponytail-sec](https://github.com/andypitcher/ponytail-sec) · ⭐83 · 提及 3 天：面向 AI 编码 agent 的安全审查 skill，Show HN（12-09）1 分。

这 5 个项目都围绕 skill 供应链和安全，讨论量很小，只有 Convex 一帖有规模。

### 本周 X / HN 讨论最多的话题

Reddit 本周无数据。

1. harness 做减法与编码 agent 成本
   - [FreeHand（HN 444 分 / 203 评论）](https://news.ycombinator.com/item?id=50770612)
   - [Copilot Fusion（HN 216 分 / 127 评论）](https://news.ycombinator.com/item?id=50811663)
   - [GPT-6.3 Astra 比 Claude Fable 5.2 低 1 分、单任务成本约 1/4（HN 468 分 / 215 评论）](https://news.ycombinator.com/item?id=50859326)
   - X：[@MunshiPremChnd](https://x.com/MunshiPremChnd/status/2131101034277712013)（12-10）转述 Anthropic 建议删掉 harness 里过时的结构。
2. Agent 记忆与上下文工程
   - [@omarsar0](https://x.com/omarsar0/status/2128564903094940014)（12-03）：不存在适用所有场景的单一记忆系统。
   - [@thenewstack](https://x.com/thenewstack/status/2127462739144483069)（11-30）：跨会话可靠记忆的五项工程检查（Oracle 供稿）。
   - [@StatsWire](https://x.com/StatsWire/status/2131698472436855145)（12-12）：Antigravity Hub v2.40.0 新增原生 Agent 记忆。
3. MCP 文件系统化（mcpfs）
   - [HN 帖](https://news.ycombinator.com/item?id=50773105)：137 分 / 59 评论。
   - 赞同：[@0x0SojalSec](https://x.com/0x0SojalSec/status/2129363752487440777) 称这是不再把全部工具 schema 塞进上下文的干净思路。
   - 反对：[@migtissera](https://x.com/migtissera/status/2129260045779243426) 认为直接做带文档的 CLI 就够。
   - 中性：[@stretchcloud](https://x.com/stretchcloud/status/2129176961201136054) 指出仓库当时只有 6 星、1 次提交，README 自称为开发者演示，不可用于生产。
4. Skills 的信任与遵从
   - [Convex skills 一帖（379 分 / 126 评论）](https://news.ycombinator.com/item?id=50669765)
   - [Opus 和 Sonnet 反复违反 skill 里写下的规则（37 分 / 29 评论，12-13）](https://news.ycombinator.com/item?id=50872677)
   - [deepsense.ai：让编码 agent 记录问题，它却什么也没记（45 分 / 18 评论）](https://news.ycombinator.com/item?id=50805448)
5. 安全与 agent 能力边界
   - [ARTEX（211 分 / 79 评论）](https://news.ycombinator.com/item?id=50846892)
   - [UK AISI：Kimi K3.1 Pro 在新网络靶场上表现与 Claude Mythos 5 相当（442 分 / 148 评论）](https://news.ycombinator.com/item?id=50826435)
   - [Anthropic 政策新增禁止用 Claude 研究破解密码学（HN 帖 55 分；tptacek 转的反对文章 445 分 / 181 评论）](https://news.ycombinator.com/item?id=50813672)

## 下周值得关注

1. 编排台和 context-mode / hindsight 能否延续。orca 7 日均高于 28 日均，12-13 日增 +1,898，仍在走高；t3code 日增稳定在 +1,100 左右。context-mode 和 hindsight 本周才起量，传播来源都未确认，要看下周日增能否维持在 +1,000 左右，还是像 xerj（12-05 单日峰值后回落）一样缩回去。
2. sculta 与 FreeHand 的持续性。sculta 12-13 日增 +3,685 仍在抬升，但 X 上讨论薄，靠夸张标题和视频，需要看后续是否出现独立使用反馈。FreeHand 的日增已降到 +657（12-11），成绩均为作者自报，只有 @PawelHuryn 一份第三方复测；下周看是否有更多独立复现，以及极简路线会不会被其他项目跟进。
3. harness 成本与 skill 信任两个话题。HarnessTax、MiniMax Code 和 Copilot Fusion 都把成本放在 harness 层，下周留意是否有更多项目把成本计量当卖点。skill 一侧，设计类周增整体回落，视频类和 ponytail 升温；Convex 一帖和「skill 规则被违反」帖显示信任问题仍在发酵，[StockGorilla/skill-scan](https://github.com/StockGorilla/skill-scan) 这类安装前扫描项目目前体量极小，需要验证。
