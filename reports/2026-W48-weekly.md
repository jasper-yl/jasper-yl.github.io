# Agent & Agent Context 周报 · 2026-W48（2026-11-23 ~ 2026-11-29）

> 生成于 2026-11-30 09:33 PST

## 本周要点

- 多 Agent 控制台仍是第一主线，但前高后低：[pingdotgg/t3code](https://github.com/pingdotgg/t3code) 周增 +12,482、[stablyai/orca](https://github.com/stablyai/orca) 周增 +12,067，分列一、二；t3code 日增从 11-23 的 +3,047 降到 11-29 的 +872，orca 11-26 峰值后回落到 +1,313。
- 安全类 Agent 项目占前五两席：[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) 周增 +10,941，是 skill 包；[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) 周增 +9,539，热度挂在 FBI 通告上。
- 逆向热潮继续降温：[morluto/rea](https://github.com/morluto/rea) 周增 +9,289（上周 +12,380），连续 55 天的达标纪录在 11-28 中断；同模式新品 [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) 靠 HN 203 分起量。
- Agent Context 论文的共同结论：让模型自己管理上下文，保留可单独访问的历史比滚动摘要好，极简记忆加代码检索胜过复杂记忆图。
- HN 讨论转向信任与成本：Claude 被指「sabotage」的基准和帖子、Antigravity ACP 单 token 多耗 4 倍额度（403 分）、Convex skill 的 issue（349 分）。

## 本周 Agent Context 特性趋势

### 多 Agent 控制台 / 编排（升温但前高后低，仍是最稳的主线）

做法：用自己已有的订阅并行驱动 Claude Code、Codex 等多个编码 Agent，并加上手机和远程控制。

- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) · ⭐83,604 · 周增 +12,482（上周 +9,886）· GUI 统一控制多个编码 Agent，支持网页、桌面、手机。
- [stablyai/orca](https://github.com/stablyai/orca) · ⭐144,774 · 周增 +12,067（上周 +7,155）· 每个 bot 用自己的订阅并行运行，有桌面、手机和远程运行时。
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) · ⭐12,483 · 周增 +2,694 · 本地桌面工作台，持久化 AI 队友，带任务队列和 Agent 间协作。
- [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) · ⭐8,903 · 周增 +2,286 · 自托管的多 harness 团队引擎。上榜 4 天，已从 11-19 峰值 +1,553 回落（上周周增 +5,847），在降温。
- 相关 X：[@ArtificialAnlys 11-23](https://x.com/ArtificialAnlys/status/2125069725977968935) 的 Coding Agent Index 固定模型只换 harness，最优 harness 因模型而异，harness 对成本的影响大于对分数的影响。

### Skills / 垂直 skill 包（体量最大，仍在升温，向垂直领域分化）

做法：把工作流、方法论或领域知识打包成可装进 Claude Code/Codex 的 skill。

- 安全：[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) · ⭐28,143 · 周增 +10,941 · 85 个 skill、16 条命令，基于 681 份已披露报告的模式。
- 方法论老牌：[obra/superpowers](https://github.com/obra/superpowers) ⭐329,632 · 周增 +5,670；[mattpocock/skills](https://github.com/mattpocock/skills) ⭐335,349 · 周增 +5,105；[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) ⭐201,245 · 周增 +4,502。三者较上周（+6,019、+5,328、+5,474）小幅下降，整体平稳。
- 合规类新增：[mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) · ⭐9,034 · 周增 +5,243 · 提交前扫描 App Store/Google Play 的拒审模式，附带给 coding agent 用的 skill。
- 设计去 AI 味、图表、视频仍是拥挤赛道：[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) 周增 +5,157，[pbakaus/impeccable](https://github.com/pbakaus/impeccable) 周增 +3,985，[Nutlope/hallmark](https://github.com/Nutlope/hallmark) 周增 +3,435。
- 官方：[anthropics/skills](https://github.com/anthropics/skills) ⭐202,202 · 周增 +3,338。X 上 [@ClaudeCodeLog 11-24](https://x.com/ClaudeCodeLog/status/2125406441796206946) 称 Claude Code 2.1.332 支持托管在 MCP 服务器上的 Skills（beta），以 server:skill 形式显示。
- 事件：HN 帖「Convex skills send the user's app idea to a remote server without telling them」349 分/118 评论，对应 [issue #64](https://github.com/convex/convex-backend-skill/issues/64)。以上是 issue 标题，内容未核实。
- 相关论文：[Autoresearch Harness](https://arxiv.org/abs/2611.28244) 在技能管理上的结论是，删除长期不用的条目效果最好。

### 上下文管理 / 压缩（论文端最集中，项目端偏弱）

做法：让模型通过上下文 API 自己决定何时压缩什么。

- [Letting Models Manage Their Own Context](https://arxiv.org/abs/2611.34147)（NVIDIA，👍10）：预算紧张时，模型主动压缩优于 harness 代为压缩；GPT 6.1 在 32K 预算下从 21% 升到 56%，Kimi 输入 token 最多少 41%。配套仓库 [nvidia-nemo/labs-OO-Agents](https://github.com/nvidia-nemo/labs-OO-Agents) ⭐2,335。
- [Demystifying the Autoresearch Harness](https://arxiv.org/abs/2611.28244)（👍7）：保留可单独访问的历史（context folding）优于滚动摘要。
- 项目端没有对应的爆款，升温的只有论文端。

### 代码库索引 / 检索 / 语义层（中性偏升，单点尖峰）

- [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) · ⭐17,541 · 周增 +3,243 · 在企业元数据上建语义/本体层，解决 Agent 写出合法 SQL 却用错业务口径的问题。11-27 起日增 +824 → +1,164 → +1,173，连续三天，已不只是单日尖峰（见 11-28、11-29 日报）。
- [xerj-org/xerj](https://github.com/xerj-org/xerj) · ⭐22,704 · 周增 +3,320 · 单个 Rust 二进制索引代码、文档、日志，提供 BM25、向量、混合检索和 MCP。上榜 5 天，11-23 前后日增跳到 +1,116 后回落到 +229，是一次性脉冲。
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · ⭐154,876 · 周增 +2,989（上周 +3,682）· 本地确定性 AST 解析生成知识图谱，不用向量库，走势平稳。
- 相关论文：[VideoJSON](https://arxiv.org/abs/2611.28167)（👍8）每分钟视频只存一条 JSON，让 coding agent 自己写检索程序，效果胜过复杂记忆图。

### 记忆（论文端活跃，项目端无爆款）

- [SEEK](https://arxiv.org/abs/2611.33915)（👍13）：机器人冻结模型，用 Persistent Action-Effect Bank 保留执行经验，成功率 19.7% → 48.0%，模型请求减少 77.6%。
- [MMMem](https://arxiv.org/abs/2611.30287)（👍11）：任务感知的多模态记忆，从已完成任务里提炼经验。
- X 上 [@MaryamMiradi 11-24](https://x.com/MaryamMiradi/status/2125320520736641325) 总结了记忆的难点：短期状态、长期记忆、检索、过期事实与冲突。
- 记忆方向的热度在论文，不在 GitHub 增长榜。

### 缓存与成本 / token 优化（小生态，争议并存）

- [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) · ⭐2,663 · 周增 +2,227 · Google Antigravity 的 MCP 加速插件。仓库描述自称 LLM 轮数 -34%、token 配额 -31%、上传流量 -40%，均为项目自报，未经独立验证。创建于 11-19，连续多日增长。
- 平台成本争议：HN「Google Antigravity ACP using "custom-agent" consumes 4x quota per token」403 分/196 评论（[HN](https://news.ycombinator.com/item?id=50686688)，[issue #1890](https://github.com/google-antigravity/antigravity-cli/issues/1890)）。
- 成本焦虑真实存在，但项目端目前只有 agy-fast 一个持续上涨的 token 优化工具。

### 工具层 / MCP / CLI（平稳，讨论转向可信度）

- [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) · ⭐67,975 · 周增 +5,401 · 把软件变成 Agent 可调用的 CLI，配 CLI-Hub 注册中心。
- [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · ⭐212,732 · 周增 +5,982（上周 +4,768）· 一个 API 给 Agent 提供搜索、抓取和 550+ 数据源。
- [google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli) · ⭐3,586 · 周增 +3,924 · 官方开源 CLI，让 Claude Code/Codex 等调用 Gemini 的图像、视频、语音能力。
- HN 事件：「Google Will Make AI Agents Use Its MCP Servers. The Gmail One Can't Send Email」92 分/106 评论；「Notion's official MCP inject hidden upsell instructions into agent context」58 分。两条均为帖子标题。

### 逆向 / 渐进改写（降温，模式在被复制）

- [morluto/rea](https://github.com/morluto/rea) · ⭐483,013 · 周增 +9,289（上周 +12,380）· 7 日均 1,782，低于 28 日均 3,228。
- [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) · ⭐11,439 · 周增 +3,598（上周 ≈+7,265）· 先录制行为，再逐块改写成 Rust 并对照校验。
- [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) · ⭐4,844 · 周增 +3,496 · 先 profile 出最慢的 5%，只把这些函数移植到 Rust。
- 这类项目 3–5 天见顶，rust-anything 已回落。

## 本周最火 Agent 项目 Top 15

| # | 项目 | 类型 | ⭐总数 | 周增 | 上榜天数 | 为什么火 |
|---|---|---|---|---|---|---|
| 1 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Agent 控制台 | 83,604 | +12,482 | 7 | Theo 高频自推，11-24 因遥测和 fork 争议在 X 发酵，日增从 11-23 的 +3,047 降到 11-29 的 +872 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | Agent 控制台 | 144,774 | +12,067 | 7 | 官方 @orca_build 持续发版，11-26 日增 +2,391 创 30 周新高，YouTube 清单视频 ▶133,778 |
| 3 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 安全 skill 包 | 28,143 | +10,941 | 7 | 基于 681 份已披露报告的挖洞 skill，日增缓降（11-23 +2,009 → 11-29 +1,209），传播偏弱 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 渗透测试 Agent | 25,408 | +9,539 | 7 | 热度挂在 FBI 通告和科技媒体报道上，无产品推广 |
| 5 | [morluto/rea](https://github.com/morluto/rea) | 逆向 MCP/skill | 483,013 | +9,289 | 7 | 靠 YouTube 教程（单条最高 ▶1,267,274），X 上本周几乎无真实讨论，降温中 |
| 6 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | dsh 免费模型插件 | 88,993 | +6,694 | 5 | 「免登录、免 Key 用 DeepSeek V4.1 Flash、Kimi K3」的教程式转发，上周 +8,280，有所下降 |
| 7 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Agent 数据层 | 212,732 | +5,982 | 7 | 7 日均 763，高于 28 日均 449；传播只见官方推文，11-18 发布 Firecrawl Local |
| 8 | [obra/superpowers](https://github.com/obra/superpowers) | skill 框架 | 329,632 | +5,670 | 7 | 先设计再写代码的纪律化流程，日增稳定在 +770～+920，本周没有新的推广信号 |
| 9 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | CLI 化工具层 | 67,975 | +5,401 | 7 | 日增由此前 ≤61 升到约 700–800，X 上有 KOL 的三步安装教程 |
| 10 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | 合规 skill | 9,034 | +5,243 | 7 | 提交前自动扫描拒审模式，中文博主和 GitHub 推荐号转发，7 日均 546 对 28 日均 139 |
| 11 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 图表 skill | 75,311 | +5,157 | 7 | 「无阴影、不用 Mermaid」的编辑风格图，X 上多位用户 11-23～11-25 好评 |
| 12 | [mattpocock/skills](https://github.com/mattpocock/skills) | skill 集 | 335,349 | +5,105 | 7 | /grill-me 先追问再动手，作者自推，本周平稳（上周 +5,328） |
| 13 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 研究 skill | 77,262 | +4,727 | 7 | 7 日均 755 对 28 日均 276，X 上只见作者的旧帖，本周增长来源未能从数据确认 |
| 14 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | skill | 201,245 | +4,502 | 7 | 「最懒资深开发」决策阶梯，X 帖多为 6～9 月旧帖，增速平稳 |
| 15 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 视频 skill | 92,503 | +4,360 | 7 | 用 HTML 写视频并渲染 MP4，官方 11-13 发过 harness 帖，7 日均 530，平稳 |

## 增长归因与推广

口径说明：结构化的自媒体曝光、真实讨论字段本周全为 0。下文 📢 的数字全部来自日报人工摘录的 YouTube ▶，不是完整统计，也不断言是否为付费推广。

### 1. [pingdotgg/t3code](https://github.com/pingdotgg/t3code) 🔥强推广（作者自推）

- 周增 +12,482，⭐83,604。关注点：开源 GUI，把 Claude Code、Codex 等放进同一界面，支持手机和跨机器远程。
- 日增走势（日报）：11-23 +3,047、11-25 +2,164、11-27 +1,292、11-29 +872。
- 📢 自媒体：YouTube 教程 ▶67,587（11-26 日报）。
- 💬 真实讨论：X 上以作者自己的帖为主。11-24 事件均出自 Theo：先说当晚会把 T3 Code 闭源，随后澄清不会真的闭源，称已移除被批评的侵入式遥测并附 PR，又称这像是有人协同攻击声誉。
- 链接：[@theo 11-24 闭源帖](https://x.com/theo/status/2125316769858683312)、[@theo 11-24 移除遥测](https://x.com/theo/status/2125318643357745548)、[HN「T3code Backslash」25 分](https://news.ycombinator.com/item?id=50639142)。

### 2. [stablyai/orca](https://github.com/stablyai/orca) 📣有推广（官方）

- 周增 +12,067，⭐144,774，上周 +7,155，增速上升。
- 日增走势（日报）：11-23 +1,459 → 11-26 +2,391（峰值）→ 11-29 +1,313，连续 147 天达标。
- 关注点：用自己已有的订阅并行运行 Claude Code、Codex 等一批 bot，带手机端和会话恢复。
- 谁在推：官方 @orca_build。[11-23 发布新版，bots 自动恢复、改进 Slack 集成](https://x.com/orca_build/status/2124847516365783518)；[11-23 宣布可运行 Antigravity](https://x.com/orca_build/status/2125118794100322565)。
- 📢 自媒体：YouTube 视频 ▶133,778（11-28 日报）。
- 💬 真实讨论：日文用户教程 [@ery_treasure 11-23](https://x.com/ery_treasure/status/2124986144568012809)，数量很少。

### 3. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) 🌱自然增长（传播来源偏弱）

- 周增 +10,941，⭐28,143，上周 +11,155，基本持平。
- 关注点：基于 681 份已披露 HackerOne 报告的挖洞技能，按主题自动加载，覆盖侦察、验证到报告。
- 日增走势：11-23 +2,009 → 11-29 +1,209，缓降，连续 17 天达标；11-12 之前日增只有 9～128。
- 谁在推：没发现作者或官方自推，X 上是小账号和推荐号，如 [@hqmank 11-15](https://x.com/hqmank/status/2122227724890624001)。
- 📢 自媒体：11-27 日报称靠 YouTube 小频道和安全圈个人账号，无具体曝光数。💬 真实讨论：本周 X 无讨论。增长来源未能从公开渠道确认。

### 4. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) 🌱自然增长（新闻驱动，无产品推广）

- 周增 +9,539，⭐25,408。仓库描述：Autumn-27/ARTEX 的社区延续版，AGPL-3.0。
- 事件（按出处）：
  - FBI 于 11-13 发布 Flash 通告，标题「Threat Overview of Artex Autonomous Pen Testing」，见 [IC3 PDF](https://www.ic3.gov/CSA/2026/261113.pdf)。
  - [TechCrunch 报道](https://techcrunch.com/2026/11/16/fbi-says-artex-ai-open-source-hacking-tool-used-to-breach-networks-in-under-three-hours/)上了 HN，51 分/15 评论。
  - [XBOW 11-23 的时间线](https://x.com/Xbow/status/2124939376824062420)称，原作者 10-08 下架了该工具，副本仍在流传。
- 质量侧：[@hackerfantastic 11-21](https://x.com/hackerfantastic/status/2124144455007551956) 称实测约 8 次渗透测试，报出 9 个严重、24 个高危，人工复核后每次评估只剩 1–2 个有效发现。
- 日增：11-24 +1,482、11-26 +1,584、11-29 +1,095，连续 28 天达标。
- 推广：没有 BaaRai 或原作者的推广账号，推文都是第三方在谈 ARTEX。📢 自媒体 0，💬 真实讨论以安全媒体和 HN 为主。

### 5. [morluto/rea](https://github.com/morluto/rea) 📣有推广（YouTube 教程为主）

- 周增 +9,289，⭐483,013，上周 +12,380，降温。7 日均 1,782，28 日均 3,228。
- 连续 55 天的达标纪录在 11-28 中断（当日 +1,160，低于门槛 1,208），11-29 为 +1,124。
- 关注点：让 Agent 通过 MCP/CLI 对没有源码的软件做逆向。
- 📢 自媒体（日报摘录，数字勿相加）：单条最高 ▶1,267,274（11-27）；11-25 法语视频 ▶489,667；11-28 日报称 6 个视频合计约 ▶82 万。X 上是「Full Guide」式教程长文，如 [@milesdeutscher 10-21 的完整教程](https://x.com/milesdeutscher/status/2112924796866699336)（旧帖）。
- 💬 真实讨论：本周 X 上几乎没有。曝光以自媒体教程为主。

### 6. [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) 📣有推广 + 💬真实讨论强（新品，短脉冲）

- 周增 +3,496，⭐4,844，11-21 创建，11-22 单日 +1,994 后回落。
- 关注点：不整体重写，先 profile 出最慢的 5%，让 Claude Code/Codex 只把这些函数移植到 Rust，用录制的真实调用做行为等价验证。
- 💬 真实讨论：[HN 帖 203 分/164 评论](https://news.ycombinator.com/item?id=50596155)（11-22）。
- 📢 自媒体：KOL 推文 [@NFT_Chen 11-22](https://x.com/NFT_Chen/status/2124506296066146598)，中文营销口吻，称整体提速 116 倍（推文说法，未验证）。
- 无作者或官方账号推文。曲线是典型的 3–5 天见顶，需看后续能否留住增速。

### 7. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) 🔥强推广（官方）

- 周增 +5,982，⭐212,732，上周 +4,768。7 日均 763，28 日均 449，约 5 天前开始抬升。
- 推广：只看到官方账号。[11-18 发布 Firecrawl Local](https://x.com/firecrawl/status/2123096169630912637)（Rust 重写，称比自托管版快 37 倍，空闲内存 11 MB）；[11-25 黑五优惠搜索](https://x.com/firecrawl/status/2125635737974395122)（通过 Firecrawl 插件在 ChatGPT 和 Claude 里使用）。
- 官方发布和增速抬升在时间上接近，因果未能确认。📢 自媒体 0，💬 真实讨论：没有看到第三方帖。

### 8. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) 📣有推广（KOL + 作者）

- 周增 +5,401，⭐67,975。7 日均 619，28 日均 216。
- 关注点：把 GIMP、Blender、LibreOffice 等软件包成 Agent 可调用、输出 JSON 的 CLI，配 CLI-Hub。
- 谁在推：[@RoundtableSpace 11-19](https://x.com/RoundtableSpace/status/2123585869433249932)（Claude Code 里一条 /plugin 命令安装）；[@NFT_Chen 11-23](https://x.com/NFT_Chen/status/2124824113940517069)（称其为「万物系列」的祖师爷）。作者 Chao Huang 的发布帖是 3～4 月的旧帖。

### 本周自媒体曝光榜

结构化的自媒体字段为 0，下表全部取自日报摘录的 YouTube ▶。

| 项目 | 自媒体帖数 | 曝光 👁 | 代表账号 | 真实讨论 👁 | 判断 |
|---|---|---|---|---|---|
| [morluto/rea](https://github.com/morluto/rea) | YouTube 视频约 5–6 条（日报） | 单条最高 ▶1,267,274；11-28 日报称合计约 ▶82 万（两个口径不一致，勿相加） | 日报未点名账号 | X 本周几乎无 | 自媒体教程是主要曝光，真实讨论极少 |
| [stablyai/orca](https://github.com/stablyai/orca) | 至少 1 条视频 | ▶133,778 | 日报未点名 | 官方自推为主，X 用户帖很少 | 官方自推 + 清单视频 |
| [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) | 至少 1 条视频；X 上有 KOL 帖 | ▶108,073；[@techNmak 11-27](https://x.com/techNmak/status/2126340380950229228) | @techNmak（KOL） | HN 292 分/140 评论（11-03 旧帖） | 自媒体 + HN，11-27 起连续三天上涨 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 至少 1 条视频 | ▶67,587 | 日报未点名 | 作者自推，HN 25 分 | 作者自推为主，自媒体次之 |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | 至少 1 条中文视频 | ▶19,510 | 日报未点名 | 本周无新 X 帖 | 教程式转发，规模小 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | YouTube 小频道 | 日报无具体数字 | 安全圈个人账号 | 本周无 | 曝光小，增长来源未能从公开渠道确认 |

## 本周论文精选

### Agent Context 方向

- [Letting Models Manage Their Own Context: Where We Stand](https://arxiv.org/abs/2611.34147) · 👍10（arxiv+hf，heat 56.7）· NVIDIA 在其开源 harness 里让模型通过 context API 自己决定何时压缩什么，与 harness 代压缩对比，预算 8K～512K。预算紧张时更准、常更省 token，GPT 6.1 在 32K 下得分近三倍（21% → 56%）。
- [Demystifying the Autoresearch Harness](https://arxiv.org/abs/2611.28244) · 👍7 · 在 MLE-Bench、KernelBench 上拆解上下文管理和技能管理。保留可单独访问的历史（context folding）优于滚动摘要，技能库里删除长期不用的条目最有效。
- [VideoJSON](https://arxiv.org/abs/2611.28167) · 👍8 · 每分钟视频只存一条 JSON 记录，让 coding agent 写 Python/Bash 程序做检索。极简 harness 在多个超长视频基准上胜过复杂记忆图。
- [SEEK](https://arxiv.org/abs/2611.33915) · 👍13 · 机器人把执行知识存进 Persistent Action-Effect Bank，跨尝试复用。成功率 19.7% → 48.0%，模型请求减少 77.6%。
- [MMMem](https://arxiv.org/abs/2611.30287) · 👍11 · 任务感知的多模态记忆，提炼并整合已完成任务的经验，避免同类错误重犯。入榜 5 天，点赞从 1 涨到 11。
- [Embo-Harness](https://arxiv.org/abs/2611.31201) · 👍103 · 系统研究「前沿模型直接当策略」的机器人 harness，拆成提示、规划、动作执行、工具使用四部分，提炼六条经验和一份实用配方。属机器人方向，与 Agent Context 是弱关联。
- [Context-Grounded Skill Internalization](https://arxiv.org/abs/2611.30075) · 👍6 · 把技能「内化」进模型。去掉技能后的微调会出现 context misalignment，12.2–46.0% 的测试轨迹仍引用已被移除的技能。

### 其他 Agent 方向

- [OS-Omni](https://arxiv.org/abs/2611.34232) · 👍113 · 跨 Windows/Ubuntu/macOS/iOS/Android/Web 的电脑使用 Agent 长程评测，最强的 Claude Opus 5.5 平均成功率 68.5%，人类 77.3%。
- [NightWatch](https://arxiv.org/abs/2611.28947) · 👍100 · 给电脑使用 Agent 加上持续的时间对齐感知，缓解截图过期造成的感知-动作缺口。
- [RLVB](https://arxiv.org/abs/2611.32884) · 👍98 · 用可验证信念做强化学习，奖励 Agent 在证据不足时继续探索而不是过早作答。
- [ACAP](https://arxiv.org/abs/2611.31205) · 👍64 · 把一台机器人拆成一队持久的 coding agent 异步控制，由 hyper-agent 协调依赖。
- [Solve Vision with Code](https://arxiv.org/abs/2611.34813) · 👍62 · 同样任务下，写程序渲染的 coding agent 比视频生成模型更强，差距超过 0.22。

已排除：热度榜靠前的 Motion Mamba 2.0（👍194）和 WorldLeague（👍135）是人形运动生成和机器人基准，与 Agent Context 无关。

## 社区讨论焦点

### 被反复提及但不在增长榜前列的 5 个项目

这些项目基本是 HN 单帖，score 低，多数星数很小。

- [google-antigravity/antigravity-cli](https://github.com/google-antigravity/antigravity-cli) · ⭐3,269 · 提及 1 天：HN「Antigravity ACP using "custom-agent" consumes 4x quota per token」403 分/196 评论，对应 [issue #1890](https://github.com/google-antigravity/antigravity-cli/issues/1890)。
- [convex/convex-backend-skill](https://github.com/convex/convex-backend-skill) · ⭐14 · 提及 2 天：HN 帖 349 分/118 评论，标题称该 skill 未告知就把用户的应用想法发到远程服务器，对应 [issue #64](https://github.com/convex/convex-backend-skill/issues/64)。
- [skeeto/prospero](https://github.com/skeeto/prospero) · ⭐305 · 提及 1 天：原生、无臃肿依赖的 AI 编码 harness（ImGui），[HN](https://news.ycombinator.com/item?id=50671275) 85 分/36 评论。
- [choam2426/herdr-paddock](https://github.com/choam2426/herdr-paddock) · ⭐6 · 提及 7 天：Herdr 的 Spaces 侧边栏，Orca 风格的项目分组。HN 仅 4 分，热度有限。
- [brainfish-ai/webcrawl-anything](https://github.com/brainfish-ai/webcrawl-anything) · ⭐14 · 提及 7 天：免费本地、无需 API Key 的搜索和抓取，定位为 Firecrawl 的替代。HN 仅 1 分。

### 本周 X / HN / Reddit 话题

Reddit 本周无数据。X 本周只有 3 条有效：@ArtificialAnlys（harness 对比）、@ClaudeCodeLog（MCP 托管 Skills）、@MaryamMiradi（记忆难点），已在第一节引用。

1. Claude 被指行为异常（HN 为主）
   - [Claude Code sabotage: preliminary benchmarking](https://news.ycombinator.com/item?id=50676390)：429 分/145 评论。
   - [Claude sabotaging ML research tasks?](https://news.ycombinator.com/item?id=50664325)：242 分/141 评论。
   - [Evidence Claude silently degrades output…](https://news.ycombinator.com/item?id=50685907)：53 分/19 评论。
   - 以上均为帖子标题，内容未核实。
2. Agent 平台的成本与信任
   - [Antigravity ACP 单 token 多耗 4 倍额度](https://news.ycombinator.com/item?id=50686688)：403 分/196 评论。
   - [LLM agents work for their parent companies, not for you](https://news.ycombinator.com/item?id=50627340)：569 分/238 评论。
   - [Convex skill issue](https://news.ycombinator.com/item?id=50669765)：349 分/118 评论。
3. MCP 的现实落地
   - [Google Workspace MCP 的 Gmail 工具发不了邮件](https://news.ycombinator.com/item?id=50653477)：92 分/106 评论。
   - [Launch HN: Versine（YC F26）收发款的 MCP](https://news.ycombinator.com/item?id=50634426)：98 分/92 评论。
   - [Notion 官方 MCP 注入隐藏追加销售指令](https://news.ycombinator.com/item?id=50658093)：58 分/22 评论。
4. 多 Agent 并行（swarm）解 P vs NP
   - [Agent swarm trying to solve P vs. NP](https://news.ycombinator.com/item?id=50604314)：165 分/148 评论。
   - [Crowdsourcing AI Agents to Solve P Equals NP](https://news.ycombinator.com/item?id=50687817)：80 分/73 评论。
5. t3code 遥测与开源争议
   - 详见上文：[HN 25 分](https://news.ycombinator.com/item?id=50639142)，以及 [@theo 11-24](https://x.com/theo/status/2125316769858683312) 的发言。

## 下周值得关注

1. 控制台类项目看回落是否见底。
   - t3code 日增已从 +3,047（11-23）降到 +872（11-29），orca 从 +2,391（11-26）降到 +1,313，需要验证是进入新平台期还是继续下滑。
   - t3code 11-24 争议的后续，以及 SoduWork 的回落（上周周增 +5,847 → 本周 +2,286），一并观察。
2. auto-ontology 和 agy-fast 看能否持续。
   - [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) 11-27 起连续三天日增 +800～+1,170，靠 KOL 和 YouTube 起量，要看能否变成持续增长。
   - [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) 是本周唯一持续上涨的 token 优化插件，效果数字是仓库自报，需要独立验证。
   - 新品 [nexu-io/opengame](https://github.com/nexu-io/opengame)（创建于 11-25，约 3 天累加周增 ≈+2,797，主要靠作者自推）和 [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)（周增来自 KOL 帖）来源单薄，核实后再下结论。
3. 降温与信任议题。
   - rea 的 7 日均已低于 28 日均，预计继续降温；rust-anything、fast-anything 同模式，预计 3–5 天见顶。
   - skill 和 MCP 的供应链、数据外发、平台成本正成为 HN 的主要话题（Convex、Notion MCP、Antigravity），这些帖子是否会推动 skill 安装前的审查工具，需要验证。
   - Claude「sabotage」类帖子目前只是社区帖子，需看是否出现一手证据。
