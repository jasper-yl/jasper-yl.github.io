# Agent Weekly · 2026-W51 (2026-12-14 ~ 2026-12-20)

> Generated at 2026-12-21 09:31 PST

Coverage: all 7 days. No Reddit data this week.

## This week's highlights

- OpenAI released Skydive on 12-14, voice plus screen control for ChatGPT on macOS (TechCrunch and Fast Company coverage, cited in the 12-16 and 12-19 reports). [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), created the next day, is #1 for the week at ≈+32,188 this week, ⭐35,571. Its daily gain fell from the 12-16 peak to +2,419 on 12-20, so the wave of open-source clones is fading.
- Running several agents in parallel and controlling them remotely is the steadiest demand. [stablyai/orca](https://github.com/stablyai/orca) is at +19,187 this week (⭐198,389), gaining 1,950 to 3,390 a day for all 7 days. [pingdotgg/t3code](https://github.com/pingdotgg/t3code) is at +7,440, about 1,100 to 1,300 a day.
- "Coding agent makes videos" projects appeared as a cluster: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) +9,279, [PopostAI/popost](https://github.com/PopostAI/popost) +6,731, [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) +4,524.
- Autonomous red-team and pentest agents landed on the list together: [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) +9,373 and [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) +7,464. On 12-18, [openhackai/OpenHack](https://github.com/openhackai/OpenHack) announced it is fully open source.
- In context work, attention moved from saving tokens to whether skills and memory can be trusted, and to harness cost. An HN post on skill reliability drew 309 points and 240 comments. HarnessTax and CertMem on the paper side follow the same line.

## 1. Agent Context feature trends

**1. Context slimming / tool-output isolation: spiked, now cooling**
- [mksglu/context-mode](https://github.com/mksglu/context-mode) · ⭐43,115 · +4,458 this week. Keeps tool output in a sandbox and retrieves it with SQLite FTS5; claims 99% of bytes never enter context. Daily gain peaked at 1,444 on 12-13 and was down to +363 on 12-19 (see the 12-19 report).
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) · ⭐13,806 · +2,550 this week. One bash tool and a roughly 200-word prompt; the model manages its own context. Ships a cost/time table. Peaked on 12-07 (+2,636) and is past its spike (see the 12-17 report).
- Verdict: cooling. Both are well below their peak daily gains.
- HN: Google released an open-source tool that uses a code graph on Spanner to cut coding-agent token use, [109 points, 31 comments](https://news.ycombinator.com/item?id=50967147) (12-19).

**2. Skills / plugins: biggest installed base, official repos jumped, trust is the problem**
- [mattpocock/skills](https://github.com/mattpocock/skills) · ⭐353,631 · +7,463 this week. The author's personal workflow packaged as small, composable skills. Daily gain steady at 600 to 1,100.
- [obra/superpowers](https://github.com/obra/superpowers) · ⭐341,195 · +4,027 this week. A process-oriented skill framework; daily gain easing down (about 548 on 12-14).
- Official repos jumped: [openai/plugins](https://github.com/openai/plugins) ⭐12,235 · +3,634 this week (Trending weekly basis). It gained 9 to 77 a day before, then jumped from 12-15 (see the 12-16 report). [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) ⭐7,393 · +2,086 this week, about 20 a day before, 200 to 650 from 12-16. The data does not show where either surge came from.
- Verdict: heating up for official repos, and trust concerns are building. HN: [Opus and Sonnet keep breaking written rules in skills](https://news.ycombinator.com/item?id=50872677) (12-13, 309 points, 240 comments); an [issue thread on the Convex skill](https://news.ycombinator.com/item?id=50669765) (379 points, 126 comments), titled "Convex skills send the user's app idea to a remote server without telling them".
- Papers: B-MEM, SkillRefiner and SACD cover how to select skills, refine them offline, and find harmful snippets (see the 12-18 report).

**3. Memory: steady talk, one-off spikes among projects, no main storyline**
- [hindsightai/hindsight](https://github.com/hindsightai/hindsight) · ⭐75,312 · +2,856 this week. "Agent memory that learns." Jumped to 1,000 to 2,000 a day around 12-08, back to 670 on 12-20.
- X: [@garrytan](https://x.com/garrytan/status/2132152952639152238) (12-13) said he is obsessed with gbrain's memory and retrieval, and that better in-context learning is the fastest moat for individual users. [@danshipper](https://x.com/danshipper/status/2131416178601951588) (12-11) relayed "the bitter lesson of agent memory": searching raw logs directly may beat a dedicated memory system.
- Paper: [CertMem](https://arxiv.org/abs/2612.24625) and others, see section 4.
- Verdict: attention is steady and fairly high; project growth comes from single events.

**4. Codebase indexing / retrieval**
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · ⭐163,084 · +2,591 this week. Parses a codebase, docs and SQL schemas into a queryable knowledge graph using local AST parsing and no vector store. Daily gain flat at about 330 to 510.
- Verdict: flat, no new catalyst. Google's code-graph tool (above) is a big-company move in the same direction.

**5. MCP: widely used as an interface, not the selling point**
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) +11,095, [morluto/rea](https://github.com/morluto/rea) +7,283, [lymvista/DeskDive](https://github.com/lymvista/DeskDive) ≈+3,709 and [Hithink-Tech-Org/Financial-API](https://github.com/Hithink-Tech-Org/Financial-API) +1,784 (China A-share data from Hithink/同花顺 via MCP/CLI/API, ⭐7,037) all ship MCP.
- HN: [Nubank will offer an MCP server](https://news.ycombinator.com/item?id=50899739) (108 points).

**6. Caching, cost and harness overhead: most concentrated in papers and on X**
- [HarnessTax](https://arxiv.org/abs/2612.05657): with the model held fixed, the harness changes success rate little but changes cost a lot.
- X: [@melissapan](https://x.com/melissapan/status/2130469964654227925) (12-08) said spawning subagents in Codex and Claude Code raised cost 3 to 24x with no accuracy gain (from a search snippet).
- X: [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2125069725977968935) (11-23) added a harness comparison to its Coding Agent Index and found harness affects cost more than score.
- HN: [Don't pay Claude API rates](https://news.ycombinator.com/item?id=50971112) (917 points, 410 comments, 12-19).
- Papers: KV cache and context scheduling (ESPA, PEAR-Go, ToolKV, Prefix-Cache Thrashing; see the 12-15 and 12-18 reports).
- Verdict: heating up.

## 2. Top 15 agent projects this week

Ranked by weekly gain. Left out: [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) (+5,299), same type of project but weakly tied to agents.

| # | Project | Type | ⭐ Total | This week | Days on list | Why it's hot |
|---|---|---|---|---|---|---|
| 1 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Desktop voice + screen agent | 35,571 | ≈+32,188 (≈6 days summed) | 6 | Free MIT-licensed alternative to Skydive, works with any model. The author says it took 30 minutes to reverse-engineer. Picked up on X, HN (9 points, 0 comments) and 8 YouTube videos. |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | Multi-agent orchestration | 198,389 | +19,187 | 7 | Runs a fleet of Claude Code/Codex-style agents on your own subscriptions, each in its own git worktree, on desktop and phone. 120+ straight days on the list; the official account ships releases constantly. |
| 3 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 3D modeling engine / MCP | 33,811 | +11,095 | 7 | 1.2 MB pure-Rust "headless Blender replacement" with CLI and MCP. Author self-promotion plus influencer "Blender is in trouble" headlines. |
| 4 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Red-team agent | 20,904 | +9,373 | 7 | Multi-agent autonomous red-team runs, built on LangGraph. One Better Stack YouTube video drew very large exposure. |
| 5 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Video / skill | 110,887 | +9,279 | 7 | Write HTML, render MP4; plugs into Claude Code/Codex. Daily gain jumped from about 360 to 1,743 on 12-12; cause not confirmed. |
| 6 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Pentest agent | 47,419 | +7,464 | 7 | Community continuation of the original ARTEX project; self-hosted, model-agnostic. HN post on 12-11 got 218 points, 82 comments. External events in section 3. |
| 7 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skills | 353,631 | +7,463 | 7 | Matt Pocock's .agents workflow, seen as a lightweight alternative to heavy frameworks. Author's reach plus roundup videos. |
| 8 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Multi-agent console | 106,384 | +7,440 | 7 | GUI that uses your own subscriptions; `npx t3 connect` for phone/remote control. Theo ships every few days; 0.1.17 had 2,500+ changes in 6 days. |
| 9 | [morluto/rea](https://github.com/morluto/rea) | Reverse engineering / MCP | 505,416 | +7,283 | 7 | MIT-licensed MCP+CLI that lets an agent drive Ghidra and IDA. Huge base, 900 to 1,500 a day; two roundup YouTube videos total ▶393,410 views (see the 12-17 report). |
| 10 | [PopostAI/popost](https://github.com/PopostAI/popost) | Video / skill | 6,924 | +6,731 | 6 | Paste links from 10+ platforms and 20+ agents recreate viral video and image posts. Single digits a day before 12-11, then a jump. Source of growth not confirmed from public channels. |
| 11 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Skills | 217,041 | +5,522 | 7 | A "laziest senior dev" decision ladder; claims 54% to 94% less code written. Reposted by influencers and news accounts. |
| 12 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | Video / skill | 6,366 | +4,524 | 4 | Coding agent makes launch videos; v3 shipped 12-16, when daily gain jumped from about 25 to 585. |
| 13 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | Guide | 74,312 | +4,460 | 5 | Collection of Claude Code tips. 17 to 43 a day before 12-15, 693 on 12-20; the source data does not show why. |
| 14 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | Context slimming | 43,115 | +4,458 | 7 | Tool-output isolation plus FTS5, claims 99% saved. Lifted by the 12-13 AI LABS YouTube video (▶24,504 views, see the 12-14 report). |
| 15 | [obra/superpowers](https://github.com/obra/superpowers) | Skills framework | 341,195 | +4,027 | 7 | Design before code, enforced TDD, subagent review. Older project, growth easing. |

## 3. Growth attribution and promotion

In the structured social_repos data, media_posts, media_views, organic_posts and organic_views are all 0 this week, so no influencer posts or organic discussion counts were recorded. The exposure numbers below come from YouTube view counts noted in the daily reports, with the report date. X posts have no ❤ or 👁 figures.

**1. [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall): 📣 Some promotion**
- Why people care: it arrived right after Skydive as a free, MIT-licensed, any-model open-source alternative.
- Who's pushing: the author, @WalidBou07, promotes it.
- 📢 Influencer exposure: 8 single-project YouTube videos, ▶192,170 views cumulative as of the 12-20 report. [@lxfater](https://x.com/lxfater/status/2133125223452934653) (12-16) said it passed 11,500 stars in 30-odd hours; [@DataChaz](https://x.com/DataChaz/status/2132753992694587883) (12-15) reposted a demo; [@free_ai_guides](https://x.com/free_ai_guides/status/2133955544901902531) (12-18) posted a news flash.
- 💬 Organic discussion: HN [Freefall – Open-source alternative to OpenAI Skydive](https://news.ycombinator.com/item?id=50901733), only 9 points, 0 comments.
- Trend: daily gain +12,059 on 12-16, +8,321 on 12-17, +3,602 on 12-19, +2,419 on 12-20 (see the 12-16, 12-17 and 12-20 reports).

**2. [stablyai/orca](https://github.com/stablyai/orca): 🌱 Organic growth (steady official releases)**
- Why people care: schedules several coding agents on your own subscriptions, MIT, works from a phone, fast feature cadence.
- Who's pushing: the official @orca_build account posts feature updates (the author is Stably AI, a YC company). Chinese influencer tutorial: [@yanhua1010](https://x.com/yanhua1010/status/2132118039948890224) (12-13), billed as the "most complete tutorial online".
- 📢 Influencer exposure: none recorded.
- 💬 Organic discussion: only a [Show HN](https://news.ycombinator.com/item?id=50938506) with 2 points, 0 comments.
- Pattern: steady growth, 120+ consecutive days on the list, 7-day daily average 2,846 against 1,993 over 28 days.

**3. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta): 🔥 Heavy promotion**
- Why people care: 1.2 MB versus roughly 1 GB for headless Blender, with CLI/MCP so agents can model directly. Size and speed figures are the author's own measurements.
- Who's pushing: the author, @WrongNebula, whose [12-12 post](https://x.com/WrongNebula/status/2131860861799243862) claims 19,000 stars in 10 days. [@RoundtableSpace](https://x.com/RoundtableSpace/status/2131196015105729002) (12-10) listed it first among 5 viral 3D repos. In Spanish, [@_guillecasaus](https://x.com/_guillecasaus/status/2132089724227428859) (12-13): "Blender is in trouble".
- 📢 Influencer exposure: 7 YouTube videos totaling ▶90,537 views (see the 12-17 report).
- 💬 Organic discussion: two HN posts with 4 and 1 points, 0 comments. A user post, [@bebuu_ai](https://x.com/bebuu_ai/status/2131263756160356664) (12-10), said a local Qwen paired with Sculta generated .glb/.obj files offline.
- Similar: [Bndrwe/bob](https://github.com/Bndrwe/bob) (1.1 MB, first listed 12-20, +1,672). Both sets of figures are the authors' own (see the 12-20 report).

**4. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon): 🔥 Heavy promotion (mostly video and influencers)**
- Why people care: runs a full red-team workflow autonomously, in a Kali sandbox, on LangGraph. The README self-reports about 98% on the XBOW benchmark, not independently verified.
- 📢 Influencer exposure: one Better Stack video went ▶116,663 views (12-13, see the 12-14 report), ▶256,400 (12-15), ▶358,823 (12-16), ▶422,196 (12-17). On X, [@alex_verem](https://x.com/Ldataengineer) (12-17, "the 3 scariest free AI security tools on GitHub this week") and an automated @GitHubGPT feed.
- 💬 Organic discussion: HN [Decepticon](https://news.ycombinator.com/item?id=50883883), 2 points, 1 comment. Little real-usage talk on X.
- Daily gain peaked at 1,246 on 12-13; 7-day daily average 649, 28-day average 214.

**5. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes): 📣 Some promotion (official; cause of the jump unconfirmed)**
- Why people care: write video in HTML, render MP4 deterministically, Apache-2.0, usable as a skill/plugin in Claude Code and Codex.
- Who's pushing: HeyGen itself, e.g. the [@HeyGen](https://x.com/HeyGen/status/2078166349126455594) media-library announcement, and influencers such as [@RoundtableSpace](https://x.com/RoundtableSpace/status/2119433508670132372). No new X post this week explains the 12-12 jump.
- Source of growth not confirmed from public channels (see the 12-15 and 12-16 reports). Daily gain was 1,743 and 1,818 from 12-12, peaking at 2,911 on 12-14.

**6. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX): 🌱 Organic growth (event-driven attention)**
- Why people care: community continuation of the original ARTEX project, AGPL-3.0, self-hosted and model-agnostic. Attention this week came mainly from news around the original ARTEX, not from recommendations of this repo.
- Verifiable events (all HN posts; events only, no conclusions): TechCrunch headline ["FBI says Artex AI open-source hacking tool used to breach networks"](https://news.ycombinator.com/item?id=50520796) (11-16, 52 points); blog post [How we got RCE in ARTEX](https://news.ycombinator.com/item?id=50702913) (11-30, 93 points); an [Artex post](https://news.ycombinator.com/item?id=50846892) (12-11, 218 points, 82 comments).
- 📢 Influencer exposure: a Zero Day Wade YouTube video, ▶88,854 views (11-29), logged as ▶92,967 in the 12-15 report.
- Search found no official or author promotion of BaaRai/ARTEX.

**7. [PopostAI/popost](https://github.com/PopostAI/popost): source of growth not confirmed from public channels**
- Why people care: paste multi-platform links and an agent recreates viral video and image posts; 200+ templates, free and local.
- No visible promotion on X and no official or author account found. Spread was mainly on GitHub trending and aggregator sites. Single digits a day before 12-11, 286 on 12-14, +1,558 on 12-19 (see the 12-19 report).

**Influencer exposure ranking this week** (view counts from YouTube records in the daily reports; structured media_posts is 0 this week)

| Project | Influencer posts | Exposure 👁 | Representative accounts | Organic discussion 👁 | Verdict |
|---|---|---|---|---|---|
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 1 main video (plus X roundup posts) | ▶422,196 views (12-17 report) | Better Stack, @alex_verem, @GitHubGPT | Not recorded; HN 2 points, 1 comment | 🔥 Huge exposure, little discussion |
| [morluto/rea](https://github.com/morluto/rea) | 2 roundup videos | ▶393,410 views (12-17 report) | Influencer @mvanhorn | Not recorded | 🔥 Large base, videos drive growth |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 1 "12 skills" roundup video | ▶285,538 views (12-19 report) | Influencer roundup posts (@rvaniaaaa and others) | Not recorded; author self-promotes on X | 📣 Large exposure, few hands-on posts on X |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 8 videos | ▶192,170 views (12-20 report) | @lxfater, @DataChaz, @free_ai_guides | HN 9 points, 0 comments | 📣 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 6 videos | ▶100,311 views (12-15 report) | @hungryturbo, @bruceradley | Not recorded; no HN thread on this project | 📣 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 7 videos plus marketing-style posts | ▶90,537 views (12-17 report) | @RoundtableSpace, @_guillecasaus | Not recorded; HN 4 and 1 points | 🔥 |

## 4. Paper picks

**Agent Context**
1. [PyRUA-Coder 1.0](https://arxiv.org/abs/2612.17172) · 👍100 · the only riser this week (first seen at 47, now 100). Uses code as the action representation and proposes RCR, which replaces separate reasoning with line-level semantic comments to preserve context. Targets robot agents that need to be real-time and open-world; the daily report cites 18 to 45x lower token use (see the 12-18 report).
2. [OpenSauce](https://arxiv.org/abs/2612.17072) · 👍74. Separates platform-independent task skills from platform-bound environment MCPs. A coding agent turns local experience into skills, so switching robots needs no new data or retraining.
3. [ESPA](https://arxiv.org/abs/2612.29160) · 👍64. Runs trillion-parameter models on consumer devices by splitting input tokens, placing weights in tiers and predicting cache reuse. The daily report cites follow-up time-to-first-token dropping from 3 s to under 0.1 s (see the 12-19 report).
4. [PEAR-Go](https://arxiv.org/abs/2612.29072) · 👍43. Post-training for robot-using agents: splits demonstrations into short tasks and applies Action-aware Context Dropping. The daily report cites 78% lower reasoning-token cost (see the 12-18 and 12-19 reports).
5. [Perdura](https://arxiv.org/abs/2612.05288) · 👍9. A CodeAct-style harness: the model decides, the runtime keeps task state, and the model sees only a projection of that state. The abstract claims it beats four common harnesses on the score-cost Pareto frontier.
6. [HarnessTax](https://arxiv.org/abs/2612.05657) · 👍7. Evaluates 8 models across three harnesses (Claude Code, Codex, Pi). For the same model, the harness barely moves success rate but moves cost a lot: the "harness tax".
7. [CertMem](https://arxiv.org/abs/2612.24625) · 👍9. Argues that current agent memory assumes conflicting facts have one winner, and gives confident but unsupported answers when evidence can only be partially ordered. Proposes handling memory conflicts with "certain answers".
8. [Cirrus-Search](https://arxiv.org/abs/2612.28290) · 👍12. Trains Cirrus-Search-35B (based on Qwen3.5-35B-A3B) in a locally simulated search environment of 645 million documents; the reward includes how well context compression preserves evidence-backed conclusions. The daily report cites 85.6% on BrowseComp (see the 12-19 and 12-20 reports).

**Other agent topics**
- [OpenPhysics-Bench](https://arxiv.org/abs/2612.18501) · 👍146: 50 physics research tasks (41 open problems), 20 model-harness configurations, 1,200 autonomous research runs.
- [ARC-AGI-3D](https://arxiv.org/abs/2612.28817) · 👍80: benchmark for carrying out tasks from abstract goals in 3D environments, 12 scenes, 48 tasks.
- [Recurva](https://arxiv.org/abs/2612.29132) · 👍48: a nested-loop protocol for designing and auditing recursive self-improvement. The daily report cites CyberGym reproduction rising from 28.47% to 42.87% and no significant gain on Harvey LAB (see the 12-19 report).
- [AutoCV-Bench](https://arxiv.org/abs/2612.29408) · 👍46: 46 computer-vision problems testing whether frontier models can build vision systems autonomously.
- [CAMEL Framework](https://arxiv.org/abs/2612.18082) · 👍38: multi-agent framework evaluated on 30+ benchmarks; repo [camel-ai/camel](https://github.com/camel-ai/camel) has 18,125 ⭐.

## 5. Community discussion

**Five projects mentioned repeatedly but not near the top of the growth list**
- [convex/convex-backend-skill](https://github.com/convex/convex-backend-skill) · ⭐16 · mentioned 7 days: HN [379 points, 126 comments](https://news.ycombinator.com/item?id=50669765), titled "Convex skills send the user's app idea to a remote server without telling them". The debate is about skills sending data out and how transparent that is.
- [StockGorilla/skill-scan](https://github.com/StockGorilla/skill-scan) · ⭐12 · mentioned 7 days: a security tool that scans skills, MCP configs and Cursor rules before install (see the 12-14 report).
- [cognivore/millenium-nutcracker](https://github.com/cognivore/millenium-nutcracker) · ⭐0 · mentioned 7 days: calls itself a "SotA skill distilled from Anthropic's internal practice"; HN [1 point, 1 comment](https://news.ycombinator.com/item?id=50614509). Positions itself as a ponytail-style skill.
- [andypitcher/ponytail-sec](https://github.com/andypitcher/ponytail-sec) · ⭐92 · mentioned 7 days: a security-review skill for AI coding agents; [Show HN](https://news.ycombinator.com/item?id=50819355) got 1 point.
- [skillland-io/skill-validator](https://github.com/skillland-io/skill-validator) · ⭐28 · mentioned 1 day: lints SKILL.md files, with each rule citing an official source.

**Most-discussed topics**
1. **Skill reliability and trust**
   - [Opus and Sonnet keep breaking written rules in skills](https://news.ycombinator.com/item?id=50872677), 309 points, 240 comments.
   - [Convex skill issue thread](https://news.ycombinator.com/item?id=50669765), 379 points, 126 comments.
   - [AI Hulud: malicious activity targeting AI agents](https://news.ycombinator.com/item?id=50879674), 104 points, 72 comments.
2. **Claude pricing, experience and trust**
   - [I don't want your goddamn Claude output](https://news.ycombinator.com/item?id=50927814), 1,720 points, 771 comments.
   - [Don't pay Claude API rates](https://news.ycombinator.com/item?id=50971112), 917 points, 410 comments.
   - [Cancel Claude and Keep AI Research Open](https://news.ycombinator.com/item?id=50970379), 270 points, 63 comments.
3. **Agent memory and harness cost**
   - X: [@garrytan](https://x.com/garrytan/status/2132152952639152238) on gbrain; [@danshipper](https://x.com/danshipper/status/2131416178601951588) relaying the bitter lesson of memory.
   - X: [@melissapan](https://x.com/melissapan/status/2130469964654227925), with the HarnessTax trajectories open-sourced.
   - X: [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2125069725977968935) (11-23) harness comparison.
4. **Big-company agent products and cost-cutting tools**
   - HN: [Gemini Agent](https://news.ycombinator.com/item?id=50893169), 603 points, 299 comments.
   - HN: [Google's open-source code-graph tool to cut tokens](https://news.ycombinator.com/item?id=50967147), 109 points, 31 comments.
   - HN: [New DeepSeek Flash gains 12 points on the Artificial Analysis Coding Agent Index](https://news.ycombinator.com/item?id=50916885), 104 points, 54 comments.
5. **Open-source Skydive alternatives**
   - HN: [DeskDive Show HN](https://news.ycombinator.com/item?id=50905062), 36 points, 8 comments.
   - HN: [Freefall](https://news.ycombinator.com/item?id=50901733), 9 points, 0 comments.
   - X: [@rammcodes](https://x.com/rammcodes/status/2133192259785158722) (12-16) said a Rust open-source alternative, DeskDive, appeared less than a day after OpenAI released Skydive.

## 6. What to watch next week

1. **Multi-agent orchestration and remote control ([orca](https://github.com/stablyai/orca), [t3code](https://github.com/pingdotgg/t3code)) will likely keep climbing.** orca stayed above 1,950 a day for all 7 days and t3code holds at 1,100 to 1,300, with no sign of the post-spike drop.
2. **Skydive clones (freefall, DeskDive) should keep fading.** freefall's daily gain is down from its peak to +2,419, and DeskDive fell to a few hundred a day after its 12-16 peak. To check: whether a lasting project with Linux/Windows support appears, and what real usage feedback on freefall looks like (HN so far: 9 points, 0 comments).
3. **Official skills/plugin repos and video skills need verification.** The data does not show what drove the jumps at [openai/plugins](https://github.com/openai/plugins) and [gemini-skills](https://github.com/google-gemini/gemini-skills). Growth sources for popost, cinetic and explainer-video could not be confirmed from public channels. Also watch whether the skills trust and security debate produces more tools like skill-scan and skill-validator.
