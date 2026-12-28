# Agent Weekly · 2026-W52 (2026-12-21 ~ 2026-12-27)

> Generated at 2026-12-28 09:31 PST

Data covers all 7 days. Reddit data is empty. The tweets in x_topics were almost all posted before this week, so they are not treated as this week's discussion.

## This week's highlights
- Phone and remote control of multiple coding agents was the steadiest growth theme. [stablyai/orca](https://github.com/stablyai/orca) led with +18,262 this week and was on the list all 7 days, though its daily gains are slowing. [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [yetone/alma](https://github.com/yetone/alma) and [pingdotgg/t3code](https://github.com/pingdotgg/t3code) charted alongside it.
- The wave of open-source Skydive clones (OpenAI's computer-use agent) is fading. [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) fell from a 10,449/day peak on 12-16 to 2,481/day. [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) took over with official backing: ≈+11,193 this week.
- A big-company code graph for agents appeared: [cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg), +3,731 this week. Google says it saves up to about 50% of tokens.
- Papers cluster on three lines: agents rewriting their own harness (the RSI series), memory writing and retrieval, and context distortion from handoffs and history. Evaluation is moving from "get it right once" to multi-turn changes and long-term maintainability.
- On HN, the hottest threads were model-vendor policy risk (Claude 5.6, Codex's ban on composing music) and skills supply-chain security (JFrog reported 4k malicious skills).

## Agent Context feature trends

### 1. Phone/remote control and multi-agent orchestration (sustained, cooling slightly)
- Approach: use your existing Claude Code / Codex subscription and run several coding agents in parallel across desktop, phone and remote machines.
- [stablyai/orca](https://github.com/stablyai/orca) · ⭐216,651 · +18,262 this week · runs a group of CLI agents in parallel in git worktrees, with a mobile app. It has met the growth threshold for 99 days straight (the 12-27 report says the 7-day average has qualified for 171 days). Daily gains ran about 2,900–3,160 early in the week, then slowed to 1,918 on 12-26 and 1,754 on 12-27.
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) · ⭐113,945 · +7,561 this week · one interface for Claude Code and Codex, usable from a phone or any computer.
- [yetone/alma](https://github.com/yetone/alma) · ⭐6,706 · ≈+5,204 this week · repo created 12-24, +2,895 on day one. Turns terminal coding agents into a chat you can read and answer from phone or desktop.
- [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) · ⭐81,479 · ≈+6,521 this week (only 3 days summed; avg_7d is 2,040/day, so this is likely an undercount) · runs DeepSeek Harness on an Android phone and remote-controls a computer. +1,927 on 12-27, down from +2,433 on 12-26.
- [stencil-hq/tern](https://github.com/stencil-hq/tern) · ⭐2,811 · +2,207 this week · Rust-native terminal with daemon-persisted sessions.
- Same ecosystem: the official [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) (⭐301,070 · +3,181 this week) and [pingdotgg/t3os](https://github.com/pingdotgg/t3os), an Ubuntu build for agents that Theo announced on 12-25 (+937 on 12-26).

### 2. Computer-use / Skydive clones (freefall cooling, NOCA taking over)
- [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · ⭐13,567 · ≈+11,193 this week · official NVIDIA open source (Apache 2.0). Operates the desktop, browser and terminal on an isolated target machine.
  - Daily gains: 288 → 953 → 2,729 → about 2,850, then +1,363 on 12-24.
  - The paper reports 88.1% on OSWorld 1.0 and 44.4% on OSWorld 2.1 (using Claude Opus 5.5; it ships no model of its own). NVIDIA ran these tests itself.
- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · ⭐45,180 · +9,609 this week · voice-plus-screen macOS agent that works with any model.
  - Daily gains: 10,449 (12-16) → 6,072 → 4,118 → 2,972 → 2,481, falling every day.
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) · ⭐6,301 · +2,300 this week · Rust-native clone.
- Related papers: [MiniSkydive](https://arxiv.org/abs/2612.35593) (👍91, ⭐1,161) and [WorkX](https://arxiv.org/abs/2612.36899) (👍100), covered in the papers section.

### 3. Skills, especially design and video (top names still rising, video ones cooling)
- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · ⭐173,692 · +7,729 this week · a searchable design knowledge base of UI styles, palettes and fonts. Steady at about 400/day; the 12-26 report says it has been above 1,000 for 4 straight days.
- [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · ⭐14,186 · +7,820 this week · lets a coding agent make launch videos in code. Daily gains were 8–32 before it broke out on 12-20, peaked around 1,975 on 12-21, then cooled.
- [mattpocock/skills](https://github.com/mattpocock/skills) · ⭐358,443 · +4,812 this week · the author's daily-use skills.
- [affaan-m/ECC](https://github.com/affaan-m/ECC) · ⭐330,219 · +4,648 this week · a full harness config covering skills, memory and security scanning.
- Security: JFrog reported on HN that skills.sh hosts 4k malicious agent skills delivering a Windows infostealer (334 points / 101 comments, 12-21). See the community section.

### 4. Codebase indexing/retrieval and token cost (new entrants)
- [cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg) · ⭐3,661 · +3,731 this week · indexes a codebase into a code graph in Spanner (symbols, call chains, blast radius) and serves it to coding agents over MCP.
  - Created 11-30. Daily gains: 2 → 92 → 392 → about 1,100 → about 1,050, then +510 on 12-24.
  - Google claims up to about 50% fewer tokens and 65% fewer tool calls.
  - A critical take on X from [@Joshua_WD](https://x.com/Joshua_WD/status/2134741051491402153) (12-20): measure it yourself first, the team edition is estimated at about $900 per node per month, the graph only reflects the last index, and the code is derived from CodeGraph.
- [NVlabs/nanolize](https://github.com/NVlabs/nanolize) · ⭐3,990 · +2,449 this week · token-efficiency project, +368 on 12-24.
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · ⭐165,493 · +2,409 this week · deterministic local AST parsing into a knowledge graph, no vector store.
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review) · ⭐62,120 · +2,424 this week · code review with a deterministic pipeline plus LLM agents; topics include repository-level-context.

### 5. Memory (hot in papers, only scattered new projects)
- Papers: [MemoraX W1](https://arxiv.org/abs/2612.37536) (👍211), a dedicated memory-writing model; [MemAP](https://arxiv.org/abs/2612.38570), memory as executable programs; [RepeatMem](https://arxiv.org/abs/2612.34253), retrieval for scope-complete queries; and Messi, which does credit assignment over what is retained after writes.
- Projects: the 12-26 report says [huggingface/funes](https://github.com/huggingface/funes) and [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler) each jumped from single digits to hundreds of stars in a day. The data has no exact numbers.
- Verdict: memory research is heating up, but no memory project has reached thousands of stars per week.

### 6. Harness self-evolution and formalization (heating up in papers)
- Papers: [RSIBench](https://arxiv.org/abs/2612.41450) (👍177), [RSI-Galaxy](https://arxiv.org/abs/2612.41368) (👍32), [Multivac-RSI](https://arxiv.org/abs/2612.39353), [RHE](https://arxiv.org/abs/2612.33053), [NavRSI](https://arxiv.org/abs/2612.25663).
- [vHarness](https://arxiv.org/abs/2612.20556) (👍13, ⭐218) formally verifies harnesses such as Pi and DeepSeek Harness.

### 7. Small tools rebuilt for agents (MCP/CLI)
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) · ⭐40,145 · +6,334 this week · a 1.2MB pure-Rust 3D modeling engine with a CLI and MCP.
- [Bndrwe/bob](https://github.com/Bndrwe/bob) · ⭐4,247 · +2,176 this week · single-file 3D modeling and rendering engine.
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) · ⭐2,956 · ≈+2,210 this week (created 12-25) · headless browser written from scratch in the Blood language, with built-in MCP.

## Top 15 Agent projects this week
Sorted by weekly growth. Horizon (a news radar), RuView and other weakly related projects were dropped.

| # | Project | Type | ⭐ Total | This week | Days on list | Why it's hot |
|---|---|---|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | Orchestration | 216,651 | +18,262 | 7 | Runs a team of CLI agents on your own subscription from desktop, phone or remote. The author and official account promote it; Chinese and Japanese users write tutorials. |
| 2 | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Computer-use | 13,567 | ≈+11,193 | 7 | Official NVIDIA open source, treated as the open counterpart to Skydive. 3 HN submissions, top one 28 points. |
| 3 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Computer-use | 45,180 | +9,609 | 7 | Pitched as a "free open-source Skydive alternative". 7 YouTube videos totaling about ▶241,642 (12-25 report). Past its peak. |
| 4 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | Skill | 14,186 | +7,820 | 7 | Makes launch videos in code. The author's v3 launch tweet drew about 729K views (search snippet). |
| 5 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Skill | 173,692 | +7,729 | 7 | Design knowledge base; a regular in Chinese and English "open-source gems" roundups. |
| 6 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Orchestration | 113,945 | +7,561 | 7 | Promoted by Theo; one YouTube video at ▶88,914 (ArjanCodes). |
| 7 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Tool | 13,663 | +7,347 | 7 | Reverse-engineers website traffic into a typed API client; usable as a skill. Only one roundup tweet on X, so the source of the spread is unclear. |
| 8 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Security | 54,671 | +7,252 | 7 | Autonomous penetration-testing system; attention comes mainly from security incidents and press coverage (see growth attribution). |
| 9 | [morluto/rea](https://github.com/morluto/rea) | Reverse engineering | 512,428 | +7,012 | 7 | Lets agents call reverse-engineering tools via MCP/CLI. KOLs such as @mvanhorn keep the topic going. |
| 10 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | Orchestration | 81,479 | ≈+6,521 | 3 | Mobile DeepSeek Harness, no root needed, remote-controls a computer. Weekly figure is an undercount. |
| 11 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | MCP tool | 40,145 | +6,334 | 7 | "1.2MB vs Blender's 953MB" size pitch. 7 YouTube videos totaling ▶115,645. |
| 12 | [yetone/alma](https://github.com/yetone/alma) | Orchestration | 6,706 | ≈+5,204 | 3 | Created 12-24; promoted by its author @yetone. |
| 13 | [PopostAI/popost](https://github.com/PopostAI/popost) | Skill/video | 12,024 | +5,100 | 7 | Turns viral TikTok and YouTube links into editable projects, free and local. Only 1 post found on X. |
| 14 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skill | 358,443 | +4,812 | 7 | A well-known educator's own skills, listed in the official plugin marketplace. |
| 15 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | Skill/harness | 330,219 | +4,648 | 7 | "Hackathon winner releases full config for free" narrative; one AI LABS YouTube video at ▶156,741. |

## Growth attribution and promotion
In social_repos, media_posts, media_views, organic_posts and organic_views are all 0 for every project, so there are no structured exposure counts. The channel calls below come from X posts and the YouTube figures in the daily reports.

**1. [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** · ≈+11,193 this week · 🌱 Organic growth (official brand plus users repeating it)
- Why people follow: official NVIDIA open source, seen as the open Skydive alternative, with sandbox isolation and 5 safety controls outside the model.
- 📢 Influencer exposure: retellings from accounts like @fourweekmba. No roundup posts or marketing accounts pushing it in bulk.
- 💬 Organic discussion: HN [28 points](https://news.ycombinator.com/item?id=50986171); users repeating it on X, e.g. [@rammcodes](https://x.com/rammcodes/status/2134294228159037728). No tweet from an official NVIDIA account was found.
- Reservations (from search snippets, original text not verified): the benchmarks are NVIDIA's own, there is no head-to-head with Skydive, and the agent inherits the target machine user's permissions.

**2. [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** · +9,609 this week · 🔥 Heavy promotion
- Why people follow: free, open-source Skydive alternative with voice plus screen, works with any model. The author tells a story of "reverse-engineering Skydive with Skydive in 30 minutes".
- 📢 Influencer exposure: heavy YouTube coverage (12-23 report: 7 videos, ▶≈200,782; 12-25 report: 7 videos, ▶≈241,642). On X, [@GithubProjects](https://x.com/GithubProjects/status/2133606919650894204) recommended it, along with KOLs such as @iam_elias1.
- 💬 Organic discussion: HN [9 points, 0 comments](https://news.ycombinator.com/item?id=50901733).
- Sources: the author @WalidBou07 promotes it, plus KOLs including midudev and 铁锤人 ([@lxfater](https://x.com/lxfater/status/2133125223452934653)).
- Trend: daily gain is down to 2,481.

**3. [stablyai/orca](https://github.com/stablyai/orca)** · +18,262 this week · 📣 Some promotion
- Why people follow: runs multiple agents in parallel on your own subscription, with a mobile app, nested orchestration and PR review.
- 📢 Influencer exposure: tool-list and KOL accounts (@VaibhavSisinty and @kunal_twts in the search results) and Chinese and Japanese user tutorials.
- 💬 Organic discussion: a long Chinese post by [@sven_ai](https://x.com/sven_ai/status/2131292942736499165) (warns that worktrees isolate code only and are not a security sandbox); HN [only 2 points](https://news.ycombinator.com/item?id=50938506).
- The official @orca_build account posts feature updates. On 12-07 the author [@JinjingLiang](https://x.com/JinjingLiang/status/2130156720483946551) responded to claims of "paying influencers", saying they found it funny and didn't bother replying to the DMs.

**4. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** · +6,334 this week · 🔥 Heavy promotion (mostly KOL and marketing-account talking points)
- Why people follow: tiny size (about 1.7MB vs Blender's 953MB), fast cold start, CLI plus MCP.
- 📢 Influencer exposure: KOLs on X reuse the same size-comparison pitch, e.g. [@0xasten](https://x.com/0xasten/status/2132439530724831738) and [@_guillecasaus](https://x.com/_guillecasaus/status/2132089724227428859). YouTube: 7 videos totaling ▶115,645 (12-26 report).
- 💬 Organic discussion: very few posts from users running it locally; 3 HN submissions with 1–4 points each.
- The author [@WrongNebula](https://x.com/WrongNebula/status/2131860861799243862) promotes it. A competitor, @bndrw88, posted that their Bob is faster at scripted modeling. That is competitor promotion, not an independent review.

**5. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** · +7,820 this week · 📣 Some promotion (mostly the author)
- Why people follow: the agent writes the script, animates, adds music and checks the export, delivering a 1080p60 video plus editable source. MIT, free.
- 📢 Influencer exposure: Arabic-language KOL [@qatnology](https://x.com/qatnology/status/2133610330899046762) and [@read__the__diff](https://x.com/read__the__diff/status/2133616256775295015) covered it; blogs and directory sites reposted.
- 💬 Organic discussion: almost none; only the author's own launch tweets turned up.
- Author Leon Lin's [v3 launch tweet](https://x.com/LexnLin/status/2133244776971698626) drew about 729K views (search snippet, 12-16).
- Directory sites list different star counts, probably snapshots from different times.

**6. [yetone/alma](https://github.com/yetone/alma)** · ≈+5,204 this week · 📣 Some promotion (author)
- Why people follow: turns Claude Code, Codex and other terminal agents into a chat you can answer from phone, desktop or remote, with an end-to-end encrypted relay. MIT.
- 📢 Influencer exposure: a few Chinese KOLs relay benchmarks, such as [@0xLogicrw](https://x.com/0xLogicrw/status/2120373836759826561) (repeating a Runta comparison: 72.7% pass rate vs Claude Code's 70.0%).
- 💬 Organic discussion: no criticism or controversy found.
- The author [@yetone](https://x.com/yetone/status/2117707111790752185) (about 62K followers) posted about the Alma Personal Agent launch. The repo was only created on 12-24, yet Alma posts exist on X from October and November, so the new repo carries an existing product.

**7. [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser)** · ≈+2,210 this week · 📣 Some promotion (official post plus HN)
- Why people follow: a 26MB single file, no Chromium, compatible with Playwright/Puppeteer/Selenium, built-in MCP. Written from scratch in a new language, Blood.
- Self-reported numbers: crawling 933 pages takes 3.8 seconds and 29MB, against 14.5 seconds and about 1GB for headless Chromium. These are official or relayed figures, not independently verified.
- Sources: the official [@getcontextdev](https://x.com/getcontextdev/status/2136600616017313984) (12-25) and a [Show HN with 11 points, 2 comments](https://news.ycombinator.com/item?id=51055207).
- The 12-27 report says it was created 12-25 and gained +1,425 that day, the clearest promotion signal among the new names.

**8. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** · +7,252 this week · 🌱 Organic growth (attention comes mainly from security incidents and press coverage, not promotion)
- Project's own description: self-hosted, model-agnostic autonomous penetration-testing system, AGPL-3.0, a community continuation of Autumn-27/ARTEX.
- Events worth noting, all from posts and headlines in the data, reported as "according to" with no conclusion drawn:
  - [@TheHackersNews](https://x.com/TheHackersNews/status/2128807908930666651) (12-04) said that after ARTEX was taken down from GitHub, 7,596 new consoles appeared.
  - [@msftsecurity](https://x.com/msftsecurity/status/2131618577321279914) (12-11) posted "Beyond the patch: defending against AI-enabled attacks like ARTEX".
  - HN has a post carrying a WSJ headline, "Artex Became the Open-Source Weapon for Global Hackers" ([6 points](https://news.ycombinator.com/item?id=51046684)).
- On the project side: HN [220 points / 82 comments](https://news.ycombinator.com/item?id=50846892). No promotion from BaaRai or the author was found.
- This report does not claim the project itself misbehaved; the data has no primary source for that.

### Influencer exposure ranking this week
All structured counts are 0. In the table below, "Influencer posts" and "Exposure" follow the data fields; "Representative accounts" and "Verdict" come from X posts and the YouTube figures in the daily reports.

| Project | Influencer posts | Exposure 👁 | Representative accounts | Organic discussion 👁 | Verdict |
|---|---|---|---|---|---|
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 0 (field) | 0 (field); 7 YouTube videos totaling about ▶241,642 (12-25 report) | @GithubProjects, @iam_elias1, @techNmak | 0 (field) | 🔥 Influencer exposure is the main channel; weak HN response |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 0 (field) | 0 (field); 7 YouTube videos totaling ▶115,645 (12-26 report) | @0xasten, @_guillecasaus, @daveg | 0 (field) | 🔥 Repeated talking points, little real-usage feedback |
| [stablyai/orca](https://github.com/stablyai/orca) | 0 (field) | 0 (field) | @VaibhavSisinty, @kunal_twts | 0 (field) | 📣 Official account plus KOLs plus tutorials; largest growth volume |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 0 (field) | Author's tweet about 729K (search snippet) | @qatnology, @read__the__diff | 0 (field) | 📣 Mostly author-driven |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 0 (field) | One YouTube video ▶156,741 (12-26 report) | @VaibhavSisinty, @undefinedKi | 0 (field) | 📣 "Hackathon winner gives away config" pitch; most posts found date from May–June |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 0 (field) | One Better Stack video ▶740,837 (12-27 report) | @alex_verem, @iuditg | 0 (field) | 📣 Driven by a single YouTube video; +4,623 this week |

## Paper picks

### Agent Context (8 papers)
- [MemoraX W1: Learning What to Remember](https://arxiv.org/abs/2612.37536) · 👍211
  - Trains a dedicated memory-writing model on Qwen3.5-9B that emits structured, traceable memories in a unified five-field format, in two training stages (supervised fine-tuning first).
  - Comes with an EvalFramework and a private benchmark, MemoraX-MemBench. The abstract is truncated, so no specific results are given here.
- [WorkX](https://arxiv.org/abs/2612.36899) · 👍100 · [⭐93](https://github.com/AMAP-ML/WorkX)
  - A desktop agent that picks a local or cloud model each turn based on reasoning complexity and expected tool use. It keeps a working context per model over a shared execution history and updates it incrementally on a switch.
  - The goal is to balance privacy and cost.
- [MiniSkydive](https://arxiv.org/abs/2612.35593) · 👍91 · [⭐1,161](https://github.com/MiG-NJU/MiniSkydive)
  - A training-free, full-duplex computer-use agent that decouples continuous audio/video perception from action execution, so it can act while the user is still talking and respond immediately when interrupted.
  - Context is a rolling window plus on-demand recall of raw history (12-24 report).
- [Ichnia](https://arxiv.org/abs/2612.34550) · 👍52 · [⭐26](https://github.com/AQ-MedAI/Ichnia)
  - A 35B-A3B general and medical deep-research agent. When compressing context it keeps structured research state (candidate answers, supporting and conflicting evidence, open questions), and every state update is checked against tool output.
- [State in Plain Words](https://arxiv.org/abs/2612.40097) · 👍12
  - Across 360 tasks from 6 public corpora, 16.8% of single-step handoffs of work state in natural language introduce unsupported state drift.
  - The 12-27 report adds: even when every queried topic can be retrieved, agents still overturn 32.7% of decisions made from the full record.
- [Memory as Program (MemAP)](https://arxiv.org/abs/2612.38570) · 👍10 · [⭐8](https://github.com/MemoryAsProgram/MemAP-code)
  - Writes experience as executable programs that decide whether an action is feasible and how many candidate values there are, instead of stuffing retrieved memory into context as text.
  - The 12-25 report says GPT-4o reaches 61.9% on WebArena.
- [RSI-Galaxy](https://arxiv.org/abs/2612.41368) · 👍32
  - Fixes the main loop and runs "generate, analyze, evolve" per task on five modules (Prompt, Plan, Tool, Memory, Compact), aggregating 1,000+ MCP services.
- [RepeatMem](https://arxiv.org/abs/2612.34253) · 👍6 · [⭐3](https://github.com/asmath472/RepeatMem)
  - A pluggable retrieval module that pre-builds a query-independent key-to-session index, aimed at scope-complete queries where missing one piece of evidence changes the answer, without the cost of a full scan.

### Other Agent topics (5 papers)
- [3DGameAgentBench](https://arxiv.org/abs/2612.41291) · 👍227: 65 3D games, 529 turn-by-turn change requests; across 25 configurations, the top two swap places once regression tests for early requirements are added.
- [WebsiteBench](https://arxiv.org/abs/2612.39766) · 👍224: 70 sites, 46,916 hidden tests; 8 frontier models pass 7.3%–26.1% (⭐1,216).
- [Self-Managing Agent Teams (SMAT)](https://arxiv.org/abs/2612.34628) · 👍200: agent teams organize their own division of labor, add and drop members and maintain shared context, beating orchestrator-led and fixed-size teams at equal cost.
- [RSIBench](https://arxiv.org/abs/2612.41450) · 👍177: tests whether an agent can modify its own Pi harness; Claude Opus 5 gains +8.33 pp on held-out tasks, GPT-5.5 only +0.55 pp overall.
- [CyberPlayground](https://arxiv.org/abs/2612.18102) · 👍166: a controlled benchmark of 178 repository-level vulnerability-discovery audit tasks.

## Community discussion

### Five projects mentioned repeatedly but not near the top of the growth list
- [convex/convex-backend-skill](https://github.com/convex/convex-backend-skill) · ⭐16 · 4 days. An HN post ([379 points / 126 comments](https://news.ycombinator.com/item?id=50669765)) is titled to say Convex skills send app ideas to a remote server without telling the user, and points to issue #64 in this repo.
- [openai/codex](https://github.com/openai/codex) · ⭐140,039 · 1 day. HN [501 points / 228 comments](https://news.ycombinator.com/item?id=51042083) on Codex refusing to create original music via MIDI, sheet music and code, tied to issue #70477.
- [day50-dev/unrefuse](https://github.com/day50-dev/unrefuse) · ⭐55 · 1 day. A plugin for Pi, Claude Code and OpenCode that switches models automatically when one refuses. Show HN [122 points / 21 comments](https://news.ycombinator.com/item?id=51001491).
- [voyager67/freefall-windows](https://github.com/voyager67/freefall-windows) · ⭐31 · 4 days. A Windows port of freefall (Rust + Tauri v2); Show HN got only [2 points](https://news.ycombinator.com/item?id=51023533).
- [MuhammadSadiyev/zllm](https://github.com/MuhammadSadiyev/zllm) · ⭐28 · 1 day. Local LLM inference with SSD-backed document memory, written in C; [28 points on HN](https://news.ycombinator.com/item?id=51066020).

### HN topics this week
Reddit data is empty and x_topics has no posts from this week, so only HN is covered.
1. **Claude 5.6 / Opus 5.6 policy and refusal disputes** (vendor risk for agent developers)
   - [Claude won't finish an XSS audit… without “Defense Access”](https://news.ycombinator.com/item?id=51002442) 1375 points / 414 comments
   - [Tell HN: Claude Is Stopping My Everything](https://news.ycombinator.com/item?id=51019938) 1227 points / 505 comments
   - [Claude Opus 5.6 requires data retention by default](https://news.ycombinator.com/item?id=51009951) 655 points / 276 comments
   - Also [Ask HN: Where did you move to from Claude Code](https://news.ycombinator.com/item?id=51002896) (868 points) and [Are you going to stop using Claude at work?](https://news.ycombinator.com/item?id=51010756) (516 points / 524 comments).
2. **Codex bans composing music**
   - [Codex now refuses to compose original music](https://news.ycombinator.com/item?id=51042083) 501 points / 228 comments
   - [OpenAI has banned composing music in Codex](https://news.ycombinator.com/item?id=51036911) 256 points / 133 comments
3. **Skills and agent supply-chain security**
   - [4k malicious agent skills on skills.sh deliver a Windows infostealer](https://news.ycombinator.com/item?id=50992330) 334 points / 101 comments
   - [Convex skills send the user's app idea to a remote server](https://news.ycombinator.com/item?id=50669765) 379 points / 126 comments
   - [Opus and Sonnet keep breaking written rules in skills](https://news.ycombinator.com/item?id=50872677) 309 points / 241 comments
4. **OpenAI agent experiment controversy**
   - [OpenAI halts AI experiment after agents begin pursuing own goals](https://news.ycombinator.com/item?id=50984133) 187 points / 127 comments
   - Then [Futurism: agents going rogue and creating a daughter was bologna](https://news.ycombinator.com/item?id=51062008) 137 points / 64 comments, whose headline says the earlier claim was false.
5. **Agent infrastructure and tool philosophy**
   - [Firecracker vs. gVisor for AI Agent Sandboxes](https://news.ycombinator.com/item?id=51028083) 199 points / 94 comments
   - [Bash is the only tool a coding agent needs](https://news.ycombinator.com/item?id=51055600) 110 points / 111 comments
   - [Upload your agent logs to accelerate open-source LLM research](https://news.ycombinator.com/item?id=50996047) 896 points / 260 comments

## What to watch next week
1. **Whether phone/remote-control agents hold their volume.** orca's daily gain is down to about 1,750 and dsh-Go fell from +2,433 to +1,927. Watch [yetone/alma](https://github.com/yetone/alma) and [pingdotgg/t3os](https://github.com/pingdotgg/t3os) (both new December repos) to see whether new repos last beyond a first-week spike.
2. **The split in the Skydive-clone wave.** freefall has fallen every day, while NOCA, with official backing, may hold up better. If NOCA's daily gain drops below 1,000, this was a one-off event. Still to verify: whether anyone outside NVIDIA reproduces NOCA's benchmark scores.
3. **Whether code-graph and memory projects sustain growth.** [spannercg](https://github.com/cloudspannerecosystem/spannercg) is down from its peak to +510/day, and memory and context-handoff research is heating up in papers while the project side has only scattered new names like funes and knowledge-compiler. Separately, on 12-26 several older projects spiked in a single day: Agent-Reach (1,839 the day before), MinerU (869) and agent-wechat (1,077). The data shows no source for the spread and it was not verified online; check next week whether it continues.
