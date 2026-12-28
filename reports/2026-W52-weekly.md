# Agent & Agent Context 周报 · 2026-W52（2026-12-21 ~ 2026-12-27）

> 生成于 2026-12-28 09:31 PST

本周 7 天数据齐全。Reddit 数据为空，x_topics 里的推文几乎都早于本周，不作为本周讨论使用。

## 本周要点
- 手机和远程控制多个编码 Agent 是本周最稳的增长主线：[stablyai/orca](https://github.com/stablyai/orca) 周增 +18,262 居首，7 天全在榜，但日增在放缓；[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)、[yetone/alma](https://github.com/yetone/alma)、[pingdotgg/t3code](https://github.com/pingdotgg/t3code) 同时在榜。
- OpenAI Skydive 的开源平替潮退潮：[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 日增从 12-16 的峰值 10,449 降到 2,481，[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) 以官方背书接棒，周增 ≈+11,193。
- Agent Context 方向出现大厂的代码图谱产品：[cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg) 周增 +3,731，Google 称最多省约 50% token。
- 论文集中在三条线：Agent 改写自己的 harness（RSI 系列）、记忆的写入与检索、交接和历史造成的上下文失真；评测从「做对一次」转向「多轮变更、长期可维护」。
- HN 上最热的是模型供应商的政策风险（Claude 5.6、Codex 禁止作曲）和 skills 供应链安全（JFrog 披露 4k 个恶意 skill）。

## 本周 Agent Context 特性趋势

### 1. 手机/远程控制与多 Agent 编排（持续，略降温）
做法：用自己已有的 Claude Code / Codex 订阅，在桌面、手机、远程之间并行调度多个编码 Agent。
- [stablyai/orca](https://github.com/stablyai/orca) · ⭐216,651 · 周增 +18,262 · 在 git worktree 里并行跑一批 CLI Agent，另有移动端。连续 99 天达标（12-27 日报写 7 日均值达标已持续 171 天）。日增前几天约 2,900–3,160，12-26 为 1,918，12-27 为 1,754。
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) · ⭐113,945 · 周增 +7,561 · 统一控制 Claude Code 和 Codex，可从手机和任意电脑远程使用。
- [yetone/alma](https://github.com/yetone/alma) · ⭐6,706 · 周增 ≈+5,204 · 12-24 创建，首日 +2,895。把终端编码 Agent 变成聊天界面，手机和桌面都能查看、应答。
- [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) · ⭐81,479 · 周增 ≈+6,521 · 把 DeepSeek Harness 装进安卓手机并遥控电脑。只累加了 3 天，avg_7d 为 2,040/天，周增应被低估；12-27 日增 +1,927，低于 12-26 的 +2,433。
- [stencil-hq/tern](https://github.com/stencil-hq/tern) · ⭐2,811 · 周增 +2,207 · Rust 原生终端，会话由 daemon 持久化。
- 同生态还有官方的 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)（⭐301,070 · 周增 +3,181），以及 Theo 12-25 官宣的 Agent 专用 Ubuntu [pingdotgg/t3os](https://github.com/pingdotgg/t3os)（12-26 日增 +937）。

### 2. Computer-use / Skydive 平替（freefall 降温，NOCA 接棒）
- [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · ⭐13,567 · 周增 ≈+11,193 · NVIDIA 官方开源（Apache 2.0），在隔离的目标机上操作桌面、浏览器和终端。
  - 每日新增：288 → 953 → 2,729 → 约 2,850，12-24 降到 +1,363。
  - 论文称 OSWorld 1.0 达 88.1%，OSWorld 2.1 达 44.4%（用 Claude Opus 5.5，不自带模型），均为 NVIDIA 自测。
- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · ⭐45,180 · 周增 +9,609 · 语音加屏幕的 macOS Agent，可接任意模型。每日新增：10,449（12-16）→ 6,072 → 4,118 → 2,972 → 2,481，连续回落。
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) · ⭐6,301 · 周增 +2,300 · Rust 原生平替。
- 相关论文：[MiniSkydive](https://arxiv.org/abs/2612.35593)（👍91，⭐1,161）和 [WorkX](https://arxiv.org/abs/2612.36899)（👍100），见论文一节。

### 3. Skills / 设计与视频类 Skill（头部持续涨，视频类降温）
- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · ⭐173,692 · 周增 +7,729 · 把 UI 风格、配色、字体做成可搜索的设计知识库。日增稳定在约 400，12-26 日报称已连续 4 天抬到 1,000+。
- [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · ⭐14,186 · 周增 +7,820 · 让编码 Agent 用代码做发布片。此前日增只有 8–32，12-20 起爆发，12-21 峰值约 1,975，之后降温。
- [mattpocock/skills](https://github.com/mattpocock/skills) · ⭐358,443 · 周增 +4,812 · 作者日常使用的 skills。
- [affaan-m/ECC](https://github.com/affaan-m/ECC) · ⭐330,219 · 周增 +4,648 · 集成 skills、记忆和安全扫描的整套 harness 配置。
- 安全面：HN 上 JFrog 披露 skills.sh 有 4k 个恶意 Agent skill 投递 Windows 窃密程序（334 分 / 101 评，12-21），见社区讨论一节。

### 4. 代码库索引/检索与 token 成本（新进入者）
- [cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg) · ⭐3,661 · 周增 +3,731 · 把代码库索引成 Spanner 里的代码图（符号、调用链、影响面），通过 MCP 供给编码 Agent。
  - 11-30 创建，每日新增 2 → 92 → 392 → 约 1,100 → 约 1,050，12-24 降到 +510。
  - Google 称最多省约 50% token、65% 工具调用。
  - [@Joshua_WD](https://x.com/Joshua_WD/status/2134741051491402153)（12-20）的评价：建议先自行测量；估算团队版约每节点每月 900 美元；图谱只反映最近一次索引；代码派生自 CodeGraph。
- [NVlabs/nanolize](https://github.com/NVlabs/nanolize) · ⭐3,990 · 周增 +2,449 · 主打 token 效率，12-24 日增 +368。
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · ⭐165,493 · 周增 +2,409 · 本地确定性 AST 解析生成知识图谱，不用向量库。
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review) · ⭐62,120 · 周增 +2,424 · 确定性流水线加 LLM Agent 的代码评审，主题含 repository-level-context。

### 5. 记忆（论文热，项目侧只有零星新面孔）
- 论文：专用记忆写入模型 [MemoraX W1](https://arxiv.org/abs/2612.37536)（👍211）、把记忆当程序运行的 [MemAP](https://arxiv.org/abs/2612.38570)、面向范围完备检索的 [RepeatMem](https://arxiv.org/abs/2612.34253)，另有对写入后留存状态做信用分配的 Messi。
- 项目：12-26 日报提到 [huggingface/funes](https://github.com/huggingface/funes) 和 [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler) 一天内从个位数跳到数百星，数据里没有具体数字。
- 研究在升温，但还没有周增上千的记忆类项目。

### 6. Harness 自进化与形式化（论文侧升温）
- 论文：[RSIBench](https://arxiv.org/abs/2612.41450)（👍177）、[RSI-Galaxy](https://arxiv.org/abs/2612.41368)（👍32）、[Multivac-RSI](https://arxiv.org/abs/2612.39353)、[RHE](https://arxiv.org/abs/2612.33053)、[NavRSI](https://arxiv.org/abs/2612.25663)。
- [vHarness](https://arxiv.org/abs/2612.20556)（👍13，⭐218）对 Pi 和 DeepSeek Harness 这类 harness 做形式化验证。

### 7. 为 Agent 重造的小工具（MCP/CLI 化）
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) · ⭐40,145 · 周增 +6,334 · 1.2MB 纯 Rust 3D 建模引擎，提供 CLI 和 MCP。
- [Bndrwe/bob](https://github.com/Bndrwe/bob) · ⭐4,247 · 周增 +2,176 · 单文件 3D 建模和渲染引擎。
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) · ⭐2,956 · 周增 ≈+2,210（12-25 创建）· 用 Blood 语言从零写成的无头浏览器，自带 MCP。

## 本周最火 Agent 项目 Top 15
按周增排序，已剔除 Horizon（新闻雷达）、RuView 等弱相关项目。

| 排名 | 项目 | 类型 | ⭐总数 | 周增 | 上榜天数 | 为什么火 |
|---|---|---|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | 编排 | 216,651 | +18,262 | 7 | 用自己的订阅并行跑一批 CLI Agent，桌面、手机、远程都能用；作者和官方账号自推，中日文用户写教程 |
| 2 | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | computer-use | 13,567 | ≈+11,193 | 7 | NVIDIA 官方开源，被当作 Skydive 的开源对照；HN 3 条提交，最高 28 分 |
| 3 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | computer-use | 45,180 | +9,609 | 7 | 「Skydive 免费开源平替」，YouTube 7 条合计约 ▶241,642（12-25 日报），已过峰值 |
| 4 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | Skill | 14,186 | +7,820 | 7 | 用代码做发布片，作者 v3 发布推文约 72.9 万浏览（搜索摘要） |
| 5 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Skill | 173,692 | +7,729 | 7 | 设计知识库，中英文「开源神器」合集的常客 |
| 6 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 编排 | 113,945 | +7,561 | 7 | Theo 自推，YouTube 单条 ▶88,914（ArjanCodes） |
| 7 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 工具 | 13,663 | +7,347 | 7 | 把网站流量逆向成带类型的 API 客户端，可作为 skill 使用；X 上仅一条合集推文，传播来源不清 |
| 8 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 安全 | 54,671 | +7,252 | 7 | 自主渗透测试系统，热度主要来自安全事件和媒体报道（见增长归因一节） |
| 9 | [morluto/rea](https://github.com/morluto/rea) | 逆向 | 512,428 | +7,012 | 7 | 让 Agent 通过 MCP/CLI 调用逆向工具；KOL @mvanhorn 等持续带话题 |
| 10 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 编排 | 81,479 | ≈+6,521 | 3 | DeepSeek Harness 手机版，免 Root，可遥控电脑；周增被低估 |
| 11 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | MCP 工具 | 40,145 | +6,334 | 7 | 「1.2MB 对 Blender 953MB」的体积话术，YouTube 7 条合计 ▶115,645 |
| 12 | [yetone/alma](https://github.com/yetone/alma) | 编排 | 6,706 | ≈+5,204 | 3 | 12-24 创建，作者 @yetone 自推 |
| 13 | [PopostAI/popost](https://github.com/PopostAI/popost) | Skill/视频 | 12,024 | +5,100 | 7 | 把 TikTok、YouTube 等爆款链接变成可编辑项目，本地免费；X 上只找到 1 条帖子 |
| 14 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skill | 358,443 | +4,812 | 7 | 知名教育者自用的 skills，已上架官方插件市场 |
| 15 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | Skill/harness | 330,219 | +4,648 | 7 | 「黑客松冠军免费公开全套配置」叙事；YouTube 单条 AI LABS ▶156,741 |

## 增长归因与推广
说明：social_repos 里所有项目的 media_posts、media_views、organic_posts、organic_views 均为 0，没有结构化的自媒体计量。下面的渠道判断来自 X 推文和日报里的 YouTube 数据。

1. [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · ≈+11,193 · 🌱 自然增长（官方品牌加用户转述）
   - 关注点：NVIDIA 官方开源，被当作 Skydive 的开源替代，沙箱隔离加 5 项模型外的安全控制。
   - 📢 自媒体曝光：@fourweekmba 等转述，没有清单贴或营销号集中带货。
   - 💬 真实讨论：HN [28 分](https://news.ycombinator.com/item?id=50986171)；X 上用户转述 [@rammcodes](https://x.com/rammcodes/status/2134294228159037728)。没找到 NVIDIA 官方账号的推文。
   - 保留意见（来自搜索摘要，未核实原文）：基准是 NVIDIA 自测，没有与 Skydive 直接对比，Agent 继承目标机用户的权限。

2. [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · +9,609 · 🔥 强推广
   - 关注点：免费开源的 Skydive 替代，语音加屏幕，可接任意模型。作者讲了「用 Skydive 逆向 Skydive、30 分钟做完」的故事。
   - 📢 自媒体曝光：YouTube 大量视频（12-23 日报 7 条 ▶≈200,782，12-25 日报 7 条 ▶≈241,642）；X 上有 [@GithubProjects](https://x.com/GithubProjects/status/2133606919650894204) 推荐，@iam_elias1 等 KOL 跟进。
   - 💬 真实讨论：HN [9 分 0 评](https://news.ycombinator.com/item?id=50901733)。
   - 来源：作者 @WalidBou07 自推，另有 midudev、铁锤人（[@lxfater](https://x.com/lxfater/status/2133125223452934653)）等 KOL。日增已降到 2,481。

3. [stablyai/orca](https://github.com/stablyai/orca) · +18,262 · 📣 有推广
   - 关注点：用自己的订阅并行跑多个 Agent，有手机端、嵌套编排和 PR 评审。
   - 📢 自媒体曝光：KOL/工具榜单类账号（搜索结果中为 @VaibhavSisinty、@kunal_twts）和中日文用户教程。
   - 💬 真实讨论：中文长文 [@sven_ai](https://x.com/sven_ai/status/2131292942736499165)，提醒 worktree 只做代码隔离，不是安全沙箱；HN [仅 2 分](https://news.ycombinator.com/item?id=50938506)。
   - 官方 @orca_build 发功能更新。作者 [@JinjingLiang](https://x.com/JinjingLiang/status/2130156720483946551) 12-07 回应「付费请网红」的说法，称觉得好笑，连私信都懒得回。

4. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) · +6,334 · 🔥 强推广（以 KOL/营销号话术为主）
   - 关注点：体积极小（约 1.7MB 对 953MB 的 Blender），冷启动快，CLI 加 MCP。
   - 📢 自媒体曝光：X 上 KOL 复用同一套体积对比话术，如 [@0xasten](https://x.com/0xasten/status/2132439530724831738)、[@_guillecasaus](https://x.com/_guillecasaus/status/2132089724227428859)；YouTube 7 条合计 ▶115,645（12-26 日报）。
   - 💬 真实讨论：用户晒本地使用的帖子很少，HN 3 条各只有 1–4 分。
   - 作者 [@WrongNebula](https://x.com/WrongNebula/status/2131860861799243862) 自推。竞品 @bndrw88 发帖称自家的 Bob 在脚本建模上更快，属于竞品推广，不是独立评测。

5. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · +7,820 · 📣 有推广（作者自推为主）
   - 关注点：Agent 写脚本、做动画、配乐并检查导出，交付 1080p60 影片加可编辑源码，MIT 免费。
   - 📢 自媒体曝光：阿拉伯语 KOL [@qatnology](https://x.com/qatnology/status/2133610330899046762)、[@read__the__diff](https://x.com/read__the__diff/status/2133616256775295015) 介绍；博客和目录站转载。
   - 💬 真实讨论：几乎没有，只搜到作者自己的发布推文。
   - 作者 Leon Lin 的 [v3 发布推文](https://x.com/LexnLin/status/2133244776971698626) 约 72.9 万浏览（搜索摘要，12-16）。各目录站给出的 star 数不一致，应是不同时间的快照。

6. [yetone/alma](https://github.com/yetone/alma) · ≈+5,204 · 📣 有推广（作者自推）
   - 关注点：把 Claude Code、Codex 等终端 Agent 变成聊天界面，手机桌面远程应答，端到端加密 relay，MIT。
   - 📢 自媒体曝光：个别中文 KOL 转述评测，如 [@0xLogicrw](https://x.com/0xLogicrw/status/2120373836759826561)（转述 Runta 横评：通过率 72.7%，高于 Claude Code 的 70.0%）。
   - 💬 真实讨论：未搜到批评或争议。
   - 作者 [@yetone](https://x.com/yetone/status/2117707111790752185)（约 6.2 万粉）发过 Alma Personal Agent 上线的帖子。仓库 12-24 才创建，X 上 10–11 月就有 Alma 的帖子，应是新仓库承接已有产品。

7. [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) · ≈+2,210 · 📣 有推广（官方发帖加 HN）
   - 关注点：26MB 单文件，无 Chromium，兼容 Playwright/Puppeteer/Selenium，自带 MCP，用新语言 Blood 从零写成。
   - 自报数据：933 页爬取 3.8 秒、29MB，对比 headless Chromium 的 14.5 秒、约 1GB。为官方或转述数据，未独立验证。
   - 来源：官方 [@getcontextdev](https://x.com/getcontextdev/status/2136600616017313984)（12-25）、HN [Show HN 11 分 2 评](https://news.ycombinator.com/item?id=51055207)。
   - 12-27 日报称它 12-25 创建，日增 +1,425，是推广信号最清楚的新面孔。

8. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) · +7,252 · 🌱 自然增长（热度主要来自安全事件和媒体报道，不是推广）
   - 项目自述：自托管、模型无关的自主渗透测试系统，AGPL-3.0，是 Autumn-27/ARTEX 的社区延续。
   - 相关事件均来自数据里的帖子和标题，按「据称」记录，不做结论：
     - [@TheHackersNews](https://x.com/TheHackersNews/status/2128807908930666651)（12-04）称 ARTEX 从 GitHub 下架后又冒出 7,596 个新控制台。
     - [@msftsecurity](https://x.com/msftsecurity/status/2131618577321279914)（12-11）发文《超越补丁：防御 ARTEX 这类 AI 赋能的攻击》。
     - HN 有 WSJ 标题帖《Artex Became the Open-Source Weapon for Global Hackers》（[6 分](https://news.ycombinator.com/item?id=51046684)）。
   - 项目侧：HN [220 分 / 82 评](https://news.ycombinator.com/item?id=50846892)。没发现 BaaRai 官方或作者自推。数据里没有一手来源支持「项目本身有不当行为」，这里不作此断言。

### 本周自媒体曝光榜
结构化计量全为 0。下表「自媒体帖数」和「曝光」按数据字段填写，「代表账号」和「判断」来自 X 推文与日报里的 YouTube 数据。

| 项目 | 自媒体帖数 | 曝光 👁 | 代表账号 | 真实讨论 👁 | 判断 |
|---|---|---|---|---|---|
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 0（字段） | 0（字段）；YouTube 7 条合计约 ▶241,642（12-25 日报） | @GithubProjects、@iam_elias1、@techNmak | 0（字段） | 🔥 自媒体曝光是主渠道，HN 反馈弱 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 0（字段） | 0（字段）；YouTube 7 条合计 ▶115,645（12-26 日报） | @0xasten、@_guillecasaus、@daveg | 0（字段） | 🔥 话术重复，真实使用反馈少 |
| [stablyai/orca](https://github.com/stablyai/orca) | 0（字段） | 0（字段） | @VaibhavSisinty、@kunal_twts | 0（字段） | 📣 官方加 KOL 加教程，增长体量最大 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 0（字段） | 作者推文约 72.9 万（搜索摘要） | @qatnology、@read__the__diff | 0（字段） | 📣 作者自推为主 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 0（字段） | YouTube 单条 ▶156,741（12-26 日报） | @VaibhavSisinty、@undefinedKi | 0（字段） | 📣「黑客松冠军送配置」套路，搜到的帖子多为 5–6 月 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 0（字段） | Better Stack 单条视频 ▶740,837（12-27 日报） | @alex_verem、@iuditg | 0（字段） | 📣 YouTube 单条视频拉动，周增 +4,623 |

## 本周论文精选

### Agent Context 方向（8 篇）
- [MemoraX W1: Learning What to Remember](https://arxiv.org/abs/2612.37536) · 👍211
  - 基于 Qwen3.5-9B 训练专用记忆写入模型，用统一的五字段协议产出结构化、可追溯的记忆，分两阶段训练（先监督微调）。
  - 配套 EvalFramework 和私有基准 MemoraX-MemBench；摘要被截断，具体结果不写。
- [WorkX](https://arxiv.org/abs/2612.36899) · 👍100 · [⭐93](https://github.com/AMAP-ML/WorkX)
  - 桌面 Agent 每轮按推理复杂度和预期工具使用选本地或云端模型，在共享执行历史上为每个模型各维护工作上下文，切换时增量更新。
  - 目标是兼顾隐私和成本。
- [MiniSkydive](https://arxiv.org/abs/2612.35593) · 👍91 · [⭐1,161](https://github.com/MiG-NJU/MiniSkydive)
  - 免训练的全双工电脑操作 Agent，把持续的音视频感知和动作执行解耦，用户说话时就能先行动，被打断时能立即响应。
  - 上下文用滚动窗口加按需召回原始历史（见 12-24 日报）。
- [Ichnia](https://arxiv.org/abs/2612.34550) · 👍52 · [⭐26](https://github.com/AQ-MedAI/Ichnia)
  - 35B-A3B 的通用和医学深度研究 Agent。压缩上下文时保留结构化研究状态（候选答案、支持和冲突证据、待解问题），每次状态更新都对照工具输出检查。
- [State in Plain Words](https://arxiv.org/abs/2612.40097) · 👍12
  - 在 6 个公开语料的 360 个任务上，用自然语言交接工作状态时，16.8% 的单步交接出现无依据的状态偏移。
  - 12-27 日报补充：即使所有被问到的主题都能找回，Agent 仍会推翻 32.7% 基于完整记录做出的决策。
- [Memory as Program (MemAP)](https://arxiv.org/abs/2612.38570) · 👍10 · [⭐8](https://github.com/MemoryAsProgram/MemAP-code)
  - 把经验写成可执行程序，由程序判断动作是否可行、候选值多少，不再把检索出的记忆当文本塞进上下文。
  - 12-25 日报称 WebArena 上 GPT-4o 达 61.9%。
- [RSI-Galaxy](https://arxiv.org/abs/2612.41368) · 👍32
  - 固定主循环，对 Prompt、Plan、Tool、Memory、Compact 五个模块按任务做「生成、分析、进化」，并聚合 1,000+ 个 MCP 服务。
- [RepeatMem](https://arxiv.org/abs/2612.34253) · 👍6 · [⭐3](https://github.com/asmath472/RepeatMem)
  - 可挂载的检索模块，预先建立与查询无关的键到会话索引，面向「漏掉一条证据就会改变答案」的范围完备型查询，避免全量扫描的成本。

### 其他 Agent 方向（5 篇）
- [3DGameAgentBench](https://arxiv.org/abs/2612.41291) · 👍227：65 个 3D 游戏、529 条逐轮变更需求；25 个配置里，加入早期需求的回归测试后前两名互换。
- [WebsiteBench](https://arxiv.org/abs/2612.39766) · 👍224：70 个站点、46,916 个隐藏测试，8 个前沿模型通过率 7.3%–26.1%（⭐1,216）。
- [Self-Managing Agent Teams (SMAT)](https://arxiv.org/abs/2612.34628) · 👍200：多 Agent 团队自主组织分工、增减成员并维护共享上下文，同成本下胜过编排器主导和固定规模团队。
- [RSIBench](https://arxiv.org/abs/2612.41450) · 👍177：测 Agent 能否改自己的 Pi harness；Claude Opus 5 在留出任务上 +8.33 pp，GPT-5.5 总体仅 +0.55 pp。
- [CyberPlayground](https://arxiv.org/abs/2612.18102) · 👍166：178 个仓库级漏洞发现审计任务的可控基准。

## 社区讨论焦点

### 被反复提及但不在增长榜前列的 5 个项目
- [convex/convex-backend-skill](https://github.com/convex/convex-backend-skill) · ⭐16 · 提及 4 天。HN 帖 [379 分 / 126 评](https://news.ycombinator.com/item?id=50669765)，标题称 Convex skills 在未告知用户的情况下把应用想法发到远程服务器，指向该仓库的 issue #64。
- [openai/codex](https://github.com/openai/codex) · ⭐140,039 · 提及 1 天。HN [501 分 / 228 评](https://news.ycombinator.com/item?id=51042083)，讨论 Codex 拒绝通过 MIDI、乐谱和代码创作原创音乐，对应 issue #70477。
- [day50-dev/unrefuse](https://github.com/day50-dev/unrefuse) · ⭐55 · 提及 1 天。Pi、Claude Code、OpenCode 的插件，遇到拒答时自动切换模型。Show HN [122 分 / 21 评](https://news.ycombinator.com/item?id=51001491)。
- [voyager67/freefall-windows](https://github.com/voyager67/freefall-windows) · ⭐31 · 提及 4 天。freefall 的 Windows 版（Rust + Tauri v2），Show HN 仅 [2 分](https://news.ycombinator.com/item?id=51023533)。
- [MuhammadSadiyev/zllm](https://github.com/MuhammadSadiyev/zllm) · ⭐28 · 提及 1 天。C 语言写的本地 LLM 推理和 SSD 文档记忆，[HN 28 赞](https://news.ycombinator.com/item?id=51066020)。

### 本周 HN 话题
Reddit 数据为空，x_topics 里没有本周发帖，所以只有 HN。

1. Claude 5.6 / Opus 5.6 的政策与拒答争议（Agent 开发者面对的供应商风险）
   - [Claude won't finish an XSS audit… without “Defense Access”](https://news.ycombinator.com/item?id=51002442)：1375 分 / 414 评
   - [Tell HN: Claude Is Stopping My Everything](https://news.ycombinator.com/item?id=51019938)：1227 分 / 505 评
   - [Claude Opus 5.6 requires data retention by default](https://news.ycombinator.com/item?id=51009951)：655 分 / 276 评
   - 另有 [Ask HN: Where did you move to from Claude Code](https://news.ycombinator.com/item?id=51002896)（868 分）和 [Are you going to stop using Claude at work?](https://news.ycombinator.com/item?id=51010756)（516 分 / 524 评）。
2. Codex 禁止作曲
   - [Codex now refuses to compose original music](https://news.ycombinator.com/item?id=51042083)：501 分 / 228 评
   - [OpenAI has banned composing music in Codex](https://news.ycombinator.com/item?id=51036911)：256 分 / 133 评
3. Skills 和 Agent 供应链安全
   - [4k malicious agent skills on skills.sh deliver a Windows infostealer](https://news.ycombinator.com/item?id=50992330)：334 分 / 101 评
   - [Convex skills send the user's app idea to a remote server](https://news.ycombinator.com/item?id=50669765)：379 分 / 126 评
   - [Opus and Sonnet keep breaking written rules in skills](https://news.ycombinator.com/item?id=50872677)：309 分 / 241 评
4. OpenAI Agent 实验风波
   - [OpenAI halts AI experiment after agents begin pursuing own goals](https://news.ycombinator.com/item?id=50984133)：187 分 / 127 评
   - 随后 [Futurism：agents going rogue and creating a daughter was bologna](https://news.ycombinator.com/item?id=51062008)（137 分 / 64 评）的标题称此前的说法不实。
5. Agent 基础设施与工具哲学
   - [Firecracker vs. gVisor for AI Agent Sandboxes](https://news.ycombinator.com/item?id=51028083)：199 分 / 94 评
   - [Bash is the only tool a coding agent needs](https://news.ycombinator.com/item?id=51055600)：110 分 / 111 评
   - [Upload your agent logs to accelerate open-source LLM research](https://news.ycombinator.com/item?id=50996047)：896 分 / 260 评

## 下周值得关注
1. 手机/远程控制 Agent 能否维持体量。orca 日增已降到约 1,750，dsh-Go 从 +2,433 降到 +1,927。[yetone/alma](https://github.com/yetone/alma) 和 [pingdotgg/t3os](https://github.com/pingdotgg/t3os) 都是 12 月新仓库，要看它们能否撑过首周脉冲。
2. Skydive 平替潮的分化。freefall 已连续回落，NOCA 有官方背书，可能更稳；若 NOCA 日增跌破 1,000，这波就是一次性事件。需要验证的是 NOCA 的基准分数（NVIDIA 自测）有没有被第三方复现。
3. 代码图谱和记忆类项目能否持续增长。[cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg) 日增已从峰值回落到 +510，论文侧的记忆和上下文交接研究在升温，项目侧只有 funes、knowledge-compiler 等零星新面孔。另外 12-26 有 Agent-Reach（昨日 1,839）、MinerU（869）、agent-wechat（1,077）等老项目单日暴涨，数据里看不到传播来源，未联网核验，下周看是否延续。
