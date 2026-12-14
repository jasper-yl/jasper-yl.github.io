# Agent Weekly · 2026-W50 (2026-12-07 ~ 2026-12-13)

> Generated at 2026-12-14 09:32 PST

## This week's highlights
- [stablyai/orca](https://github.com/stablyai/orca) leads with +19,451 this week (+14,977 last week, see the W49 report). The 12-11 report counts 152 straight days of high growth, and the 12-13 report puts its 7-day average at 2,827/day against a 28-day average of 1,925, so it is still accelerating.
- A minimalist harness drew the strongest organic discussion on HN. [microsoft/FreeHand](https://github.com/microsoft/FreeHand) has ⭐11,256 and +8,125 this week (≈+2,718 last week, see the W49 report), with 444 points and 203 comments on HN. Daily growth fell from +2,539 on 12-08 to +657 on 12-11.
- Two clear breakouts in agent context:
  - [mksglu/context-mode](https://github.com/mksglu/context-mode) keeps tool output out of the context window: +3,760 this week. The 12-13 report says it gained only +32 to +119/day for its first 10 days, then passed +1,000/day from 12-10.
  - [hindsightai/hindsight](https://github.com/hindsightai/hindsight) does long-term memory: +7,236 this week. It gained about +1,100 to +1,500/day from 12-08, versus 95 to 345/day before.
- Agent entry points for specialist software are the new hot spot. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) (called forma last week) gained ≈+11,737 this week and +3,685 on 12-13, the day's top gainer. X discussion is thin; it spreads through exaggerated-headline posts and YouTube videos.
- The papers agree: with the model fixed, swapping the harness barely moves success rate but changes cost a lot ([HarnessTax](https://arxiv.org/abs/2612.05657), [MiniMax Code](https://arxiv.org/abs/2612.13801)). On the community side, skill trust came up on HN, along with the security-incident discussion around [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX).

## Agent context feature trends

### Multi-agent orchestration desks (run several coding agents in parallel on your own subscriptions): heating up, biggest source of star flow
- [stablyai/orca](https://github.com/stablyai/orca) · ⭐179,202 · +19,451 this week · puts Claude Code, Codex, Grok and other CLI agents each in its own git worktree, runs on your own subscriptions, has desktop and mobile apps.
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) · ⭐98,944 · +8,050 this week · one app that controls several coding agents from desktop, web and phone.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) · ⭐16,638 · +1,910 this week · local desktop workspace with Codex, Claude Code, Gemini and Grok side by side.
- The 12-10 report files rising star [KettuAI/Kettu](https://github.com/KettuAI/Kettu) in the same category. A YouTube comparison, "Orca vs T3 Code vs Herdr", appeared (12-10 report).

### Minimalist harness / model-managed context: high, daily growth falling
- [microsoft/FreeHand](https://github.com/microsoft/FreeHand) · ⭐11,256 · +8,125 this week · a single bash tool, a prompt of about 200 words, context managed by the model itself, plus context/cost/time metering.
- The paper reports 5.1 points higher on average and 49% lower cost across 11 settings, both self-reported by the authors.
- Daily growth (daily reports): 12-07 +1,954 → 12-08 +2,539 → 12-09 +1,485 → 12-11 +657.
- HN: [FreeHand](https://news.ycombinator.com/item?id=50770612), 444 points / 203 comments.
- Independent retest, with mixed results (12-09 report): [@PawelHuryn](https://x.com/PawelHuryn/status/2129898380646027420) ran 105 planted bugs on GPT-6.2 Sol. Freehand scored 56.0 / $3.07 / 21 minutes; Codex CLI scored 49.7 / $4.14 / 42 minutes.
- Related papers: [HarnessTax](https://arxiv.org/abs/2612.05657), [MiniMax Code](https://arxiv.org/abs/2612.13801), [Self-Context](https://arxiv.org/abs/2612.01681) (see Paper picks).

### Context slimming (tool output stays out of the window): heating up
- [mksglu/context-mode](https://github.com/mksglu/context-mode) · ⭐38,657 · +3,760 this week · a sandbox plus SQLite FTS5 retrieval that sends only the relevant parts into context. The project claims 99% fewer bytes, free and local, zero telemetry, and supports Claude Code, Codex, Gemini CLI and others.
- Daily growth (daily reports): 12-10 +451, 12-11 +634, 12-12 +1,214, 12-13 +1,069.
- [openai/mcpfs](https://github.com/openai/mcpfs) · ⭐2,883 · created 12-01, on the list 1 day · mounts MCP servers as a read-only filesystem: tools become scripts, resources become files, and the agent discovers them with ls/cat instead of preloading every tool schema. HN: 137 points / 59 comments.
- Related paper: [Nanolize](https://arxiv.org/abs/2612.10354) rewrites a repo into a more compact implementation to cut an agent's token cost ([NVlabs/nanolize](https://github.com/NVlabs/nanolize) ⭐551).

### Memory: heating up, projects surging, papers cautious
- [hindsightai/hindsight](https://github.com/hindsightai/hindsight) · ⭐72,456 · +7,236 this week · four memory networks (retain / recall / reflect and more) with multi-path hybrid retrieval (vector, BM25, graph, time).
- Daily growth (daily reports): 12-08 +1,456, 12-09 +1,176, 12-10 +1,453, 12-11 +1,125, 12-12 +1,210, 12-13 +690.
- Cause: no clear trigger this week. The latest X post is the official Hindsight Models launch on 11-03, and HN has a 12-01 "Vectorize is now Hindsight AI" rename post with 1 point. The source of growth could not be confirmed from public channels.
- Papers:
  - [DejaVuBench](https://arxiv.org/abs/2612.10884): external memory is unstable on very long task streams.
  - [PMM](https://arxiv.org/abs/2611.41408): defers "what to remember" to read time.
  - [Asynchronous Agentic Poisoning](https://arxiv.org/abs/2612.06851): evolving memory can become a delayed-poisoning channel.
- X: [@omarsar0](https://x.com/omarsar0/status/2128564903094940014) (12-03) says searching raw logs directly works, and that no single memory system fits every case.

### Codebase indexing / retrieval: steady, some cooling
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · ⭐160,493 · +2,788 this week (W49 +2,829, flat) · deterministic local AST parsing into a knowledge graph, no vector store.
- [xerj-org/xerj](https://github.com/xerj-org/xerj) · ⭐27,113 · +2,040 this week · a single Rust binary with BM25 / vector / hybrid search plus MCP. Nearly all of it came from +2,205 on 12-05; daily growth has since dropped to about +211.
- [usemoss/moss](https://github.com/usemoss/moss) · ⭐5,601 · +4,408 this week · low-latency retrieval that runs in the same process as the app (project claims sub-10ms, self-reported, no third-party benchmark). +970 on 12-09. The related X posts all date from May to July (a YC hackathon); this week's source of attention could not be confirmed.
- [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · ⭐219,990 · +2,505 this week (W49 +4,753, cooling).

### Skills / plugins: largest volume, diverging inside
- "Anti-AI-look" design skills cooled overall (this week vs. W49 report):
  - [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) +4,440 (+5,837)
  - [pbakaus/impeccable](https://github.com/pbakaus/impeccable) +3,147 (+4,017)
  - [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) +2,607 (+3,359)
  - [Nutlope/hallmark](https://github.com/Nutlope/hallmark) +2,279 (+4,846)
- Video skills and "write less code" skills heated up:
  - [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) +5,045 (+4,060), +2,608 on 12-13 after +1,743 the day before.
  - [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) +5,728 (+4,546).
  - [tt-a1i/archify](https://github.com/tt-a1i/archify) +5,105, daily growth rising (12-12 +575, 12-13 +764).
- Methodology skills flat to slightly down: [mattpocock/skills](https://github.com/mattpocock/skills) +5,132 (+5,687), [obra/superpowers](https://github.com/obra/superpowers) +3,453 (+4,083).
- New breakout: [RinDig/icm-architect](https://github.com/RinDig/icm-architect) · ⭐11,886 · +4,985 this week · a skill that treats folder structure as agent architecture (see Growth attribution).
- Official: [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) · ⭐86,787 · +4,082 this week · six-stage security audit with a separate agent verifying findings. [@Cloudflare](https://x.com/Cloudflare/status/2130776611460939935) announced a new version on 12-09.
- Trust and compliance: HN on 12-13, "Opus and Sonnet keep breaking written rules in skills", 37 points / 29 comments; a Convex skill post, 379 points / 126 comments (11-27, see Community discussion).

### MCP: from code to specialist software
- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta): an MCP server with a CLI and 4 tools. The 12-08 report says three Blender/3D MCPs appeared in one week (the others are [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) and [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse)).
- [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) · ⭐63,267 · +2,316 this week · on the list 4 days, recent daily growth about +400. The only X post is an official one from four months ago; nothing new this week.
- [koala73/worldmonitor](https://github.com/koala73/worldmonitor) · ⭐93,940 · +2,389 this week · geopolitical intelligence dashboard with its own MCP server. On the list 4 days, recent daily growth about +200.

### Caching and cost: the main thread in papers and evals; in projects it shows up as pooled quotas
- [Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/): HN 216 points / 127 comments. [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2128897423720202341) (12-04) says it leads the coding agent index at 60, at about one third the per-task cost of Claude Code with Opus 5.5.
- KV cache:
  - [MiniMax-M4](https://arxiv.org/abs/2612.11484) offloads KV to SSD.
  - MFlashKV reaches 1.5 to 1.8× the output throughput of Janus (12-12 report).
- Projects: [yetone/magpie](https://github.com/yetone/magpie) · ⭐48,362 · +2,192 this week (W49 +2,992, down) pools several paid plans and switches to the next when one runs out. [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) · ⭐65,174 · +2,306 this week (W49 +2,787, down).

## Top 15 agent projects this week
Ranked by weekly growth. All entries were on the list all 7 days. [usemoss/moss](https://github.com/usemoss/moss) (⭐5,601) is excluded because it is closer to retrieval infrastructure and is covered under trends.

| Rank | Project | Type | ⭐ Total | Growth | Days on list | Why it's hot |
|---|---|---|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | Orchestration desk | ⭐179,202 | +19,451 this week | 7 | Runs several coding agents in parallel on your own subscriptions; the official account posts steadily, and KOLs call it the open-source alternative to T3 Code. |
| 2 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | MCP / 3D | ⭐22,716 | ≈+11,737 this week | 7 | 1.2 MB pure Rust, headless Blender replacement, CLI plus MCP; spread by exaggerated-headline posts and YouTube; created 12-02. |
| 3 | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | Harness | ⭐11,256 | +8,125 this week | 7 | One bash tool and a ~200-word prompt; HN 444 points / 203 comments. |
| 4 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Orchestration desk | ⭐98,944 | +8,050 this week | 7 | Controls several coding agents from desktop, web and phone; Theo posts the release updates himself, with 0.1.16 claiming 1,306 changes in 4 days. |
| 5 | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | Memory | ⭐72,456 | +7,236 this week | 6 | Agent memory that learns; daily growth jumped from about 200 to over +1,100 on 12-08, cause unconfirmed. |
| 6 | [morluto/rea](https://github.com/morluto/rea) | MCP / reverse engineering | ⭐498,133 | +6,993 this week | 7 | Lets Claude Code and Codex reverse-engineer binaries and apps; YouTube videos total about 1.24M views (12-11 report), with little real usage discussion. |
| 7 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Security agent | ⭐39,955 | +6,716 this week | 7 | Self-hosted autonomous AI pentesting; attention comes from security-incident discussion, HN 211 points / 79 comments. |
| 8 | [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | Agent app | ⭐6,930 | ≈+6,159 this week | 7 | Turns any topic you want to learn into a playable learning game; created 12-06, only one self-promotion post from the author. |
| 9 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Skill | ⭐211,519 | +5,728 this week | 7 | Makes the agent ask "do we really need to write this?" first, so less code gets written; promoted by marketing accounts plus an 86K-view video. |
| 10 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skill | ⭐346,168 | +5,132 this week | 7 | Small composable skills such as /grill-me; the author has a large following. |
| 11 | [tt-a1i/archify](https://github.com/tt-a1i/archify) | Skill | ⭐109,431 | +5,105 this week | 7 | Turns an idea or codebase into an interactive architecture diagram; daily growth rose at the weekend. |
| 12 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Skill / video | ⭐101,608 | +5,045 this week | 7 | Write HTML, render MP4, works with Claude Code and Codex; +2,608 on 12-13. |
| 13 | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | Skill / context structure | ⭐11,886 | +4,985 this week | 7 | Folder structure as agent architecture; exposure is mainly YouTube and the author's Skool community. |
| 14 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | IM bot | ⭐24,368 | +4,976 this week | 7 | One codebase connects WeChat, Feishu, DingTalk, Discord and more; created in 2022, suddenly took off on 12-10 and 12-11. |
| 15 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | Skill / harness config | ⭐322,244 | +4,741 this week | 7 | A Claude Code setup bundling skills, hooks, memory and security scanning; steady growth, related X posts mostly from May and June. |

[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (+4,440 this week) ranks 16th and missed the table.

## Growth attribution and promotion

Note: every project has media_posts = 0. The 📢 lines below cite only YouTube view counts from the daily reports; 💬 lines cite HN scores and tweet text.

- **[stablyai/orca](https://github.com/stablyai/orca)** · +19,451 this week · 🔥 Heavy promotion
  - What draws attention: a team of coding agents running in parallel on your own subscriptions (no token resale), with desktop and mobile apps.
  - Who is pushing: the official [@orca_build](https://x.com/orca_build/status/2121615133730595037) posts steadily; KOL [@AlexFinn](https://x.com/AlexFinn/status/2129705428523401726) (12-06) recommends it as the best coding harness; KOLs in several languages pitch it as an open-source alternative to T3 Code / Conductor.
  - 📢 Influencer exposure: one YouTube list video with 144K views (12-12 report).
  - 💬 Organic discussion: none on HN; user tutorials such as [@KinGao476942](https://x.com/KinGao476942/status/2129517422050767351) (12-06).
- **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** · ≈+11,737 this week · 📣 Some promotion
  - What draws attention: "1.2 MB pure Rust, about 300× smaller than headless Blender", CLI plus MCP, B-rep / STEP export.
  - Who is pushing: [@stretchcloud](https://x.com/stretchcloud/status/2130626009515044962) (12-09) and [@oliviscusAI](https://x.com/oliviscusAI/status/2130496572550988100) (12-08, exaggerated wording). The author, [@WrongNebula](https://x.com/WrongNebula/status/2129628891312730353), self-promoted on 12-06 (the project was still called Forma).
  - 📢 Influencer exposure: 4 single-project YouTube videos, ▶34,557 views combined (12-13 report).
  - 💬 Organic discussion: HN 4 points / 0 comments; user [@venthewise](https://x.com/venthewise/status/2129628050585469246) tested it and reports faster and fewer tokens. [@RavTheMann](https://x.com/RavTheMann/status/2128843588696240580) (12-04) points out it is not full Blender (no animation or sculpting) and that the performance numbers are the author's own.
  - +3,685 on 12-13 was its biggest day of the week.
- **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** · +8,125 this week · 🌱 Organic growth
  - What draws attention: "minimal turns out stronger".
  - Who is pushing: no tweets from an official Microsoft account; the paper account [@askalphaxiv](https://x.com/askalphaxiv/status/2129881606638956677) and KOL retellings; [@yoshioterada](https://x.com/yoshioterada/status/2130145214975357323), who says they work at Microsoft, posted an introduction.
  - 📢 Influencer exposure: none.
  - 💬 Organic discussion: HN 444 points / 203 comments, the strongest organic discussion of the week. Criticisms (from search snippets, not tied to specific accounts): weaker models still need a heavy harness; no sandbox is a security concern; results are self-reported.
- **[hindsightai/hindsight](https://github.com/hindsightai/hindsight)** · +7,236 this week · 🌱 Organic growth (source of growth could not be confirmed from public channels)
  - What draws attention: agent memory, LongMemEval 91.4% (later 94.6%), both self-reported by the project.
  - Who is pushing: the latest X post is the official [@Vectorizeio](https://x.com/Vectorizeio/status/2117647994048704588) (11-03) announcing Hindsight Models; nothing new this week, and HN has only the 12-01 rename post with 1 point.
  - 📢 / 💬: both 0.
  - The surge began on 12-08 for unknown reasons.
- **[mksglu/context-mode](https://github.com/mksglu/context-mode)** · +3,760 this week · 🌱 Organic growth (mostly self-promotion by the author)
  - What draws attention: tool output stays out of the context window; the author claims 94% to 99% savings.
  - Who is pushing: the author, [@mksglu](https://x.com/mksglu/status/2050691887007150229) (May release and star-milestone posts); on 12-07 Chinese-language KOL [@GeekCatX](https://x.com/GeekCatX/status/2129863209708351754) listed it among must-have Antigravity plugins; on 12-11 Turkish-language user [@atakantech](https://x.com/atakantech/status/2131445156390007206) praised it.
  - 📢 Influencer exposure: none.
  - 💬 Organic discussion: no HN post this week. The direct cause of the jump from 12-10 could not be confirmed.
- **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** · +4,985 this week · 🌱 Organic growth
  - What draws attention: a skill based on the ICM paper (arXiv:2603.16021); numbered folders express order, hierarchy expresses context scope, markdown expresses state; includes a "memoryless agent walkthrough" test.
  - 📢 Influencer exposure: 8 YouTube videos, ▶25,326 views combined (12-09 report).
  - 💬 Organic discussion: no tweets found on X. The author posted a self-promotion post in the Skool community Clief Notes (verified: [Skool post](https://www.skool.com/cliefnotes/new-tool-icm-architect)).
  - +3,248 on 12-05 was the peak, falling to +674 on 12-09.
- **[langbot-app/LangBot](https://github.com/langbot-app/LangBot)** · +4,976 this week · 🌱 Organic growth (source of growth could not be confirmed from public channels)
  - What draws attention: one codebase for many IM platforms, with RAG, plugins and a web panel, self-hostable.
  - 📢 Influencer exposure: none.
  - 💬 Organic discussion: a batch of GitHub Trending repost tweets on 12-10, such as [@pradeeshla](https://x.com/pradeeshla/status/2131041289609036075) (says 21,287 stars, +845 that day) and [@Javary324](https://x.com/Javary324/status/2131002034614845568); all small accounts.
  - Daily growth (daily reports): 12-10 +966, 12-11 +1,424, after a baseline of 12 to 26. Nothing found on YouTube, TikTok or Instagram.
- **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** · +6,716 this week · 🌱 Organic growth (event-driven, no promotion by the author or officially)
  - What draws attention: self-hosted, model-agnostic multi-agent autonomous pentesting; the repo description says it is a community continuation of [Autumn-27/ARTEX](https://github.com/Autumn-27/ARTEX).
  - 📢 Influencer exposure: two tutorial YouTube videos, about ▶110K views combined (12-12 report).
  - 💬 Organic discussion: HN ["Artex: AI autonomous penetration testing system"](https://news.ycombinator.com/item?id=50846892), 211 points / 79 comments (12-11).
  - Public incidents (each with its own source; they do not describe this repo's own behavior):
    - TechCrunch, 11-16: [FBI says Artex open-source tool was used to breach networks](https://techcrunch.com/2026/11/16/fbi-says-artex-ai-open-source-hacking-tool-used-to-breach-networks-in-under-three-hours/).
    - "How we got RCE in ARTEX" on [baldur.dk](https://baldur.dk/blog/artex-go-hack-yourself/), HN 93 points / 13 comments (11-30).
    - [@msftsecurity](https://x.com/msftsecurity/status/2131618577321279914) (12-11) posted about defending against this kind of AI-driven attack.

### Influencer exposure ranking
Influencer post counts are all 0. View counts below come from YouTube figures in the daily reports.

| Project | Influencer posts | Exposure 👁 | Representative accounts | Organic discussion 👁 | Verdict |
|---|---|---|---|---|---|
| [morluto/rea](https://github.com/morluto/rea) | 0 | 6 YouTube videos, about 1.24M views combined (12-11 report) | No accounts in the data | None (no HN / X this week); one post from [@mvanhorn](https://x.com/mvanhorn/status/2130851992767811892) on 12-09 | Exposure far exceeds discussion |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 0 | One video, ▶232,608 (12-08 report) | None | X posts from 12-05 to 12-07, mostly small accounts | Exposure exceeds discussion |
| [thesysdev/openui](https://github.com/thesysdev/openui) | 0 | One video, ▶205,048 (12-08 report) | None | No tweets found on X this week | Single source of exposure, no discussion |
| [stablyai/orca](https://github.com/stablyai/orca) | 0 | 144K-view list video (12-12) | [@orca_build](https://x.com/orca_build/status/2121615133730595037) (official) | No HN; a few user tutorials | Official plus KOL plus video, sustained |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 0 | About 110K (two tutorials, 12-12) | None | HN 211 points / 79 comments | Mostly incident discussion |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 0 | One 86K-view video (12-13) | Marketing accounts pushing it (daily report) | HN under 5 points | Exposure-driven |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 0 | ▶34,557 (4 videos, 12-13) | [@oliviscusAI](https://x.com/oliviscusAI/status/2130496572550988100) | HN 4 points | Exaggerated headlines plus videos, thin discussion |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | 0 | ▶25,326 (8 videos, 12-09) | None | None on X | Small-scale video exposure |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 0 | None | None | HN 444 points / 203 comments | Organic discussion dominates |

## Paper picks

### Agent context
- [HarnessTax](https://arxiv.org/abs/2612.05657) (no HF upvote data this week; see the 12-09 and 12-10 reports)
  - Fixed model, swapped harness: no statistically significant difference in success rate, large differences in cost.
  - Claude Code costs 2.1× Pi (Terminal-Bench 4.0, Claude Fable 5); with subagents on, Codex rises to 3.0× with no change in success rate.
  - The overhead comes mainly from the system prompt, tool definitions and accumulated context resent on every call.
- [MiniMax Code: Harness Engineering for Agent Efficiency](https://arxiv.org/abs/2612.13801) · 👍13
  - The same M4 checkpoint across 8 harnesses and 230 tasks scores about the same, while per-task token cost differs by nearly 3×.
  - It cuts cost at three layers: removing quadratic context rereading, reducing manual multi-window supervision, and asymmetric model collaboration. It reports 57% fewer tokens than Claude Code at equal quality (12-12 report).
- [Self-Context](https://arxiv.org/abs/2612.01681) · 👍16
  - Has the LLM take over its own context using graph and history management, to fix context pollution and irreversible compression.
  - Drop-in; sits between the model and the native harness.
- [DejaVuBench](https://arxiv.org/abs/2612.10884) · 👍24
  - Six very long task streams, 6 to 35M new tokens per run (far beyond a 1M window), comparing in-context learning with external memory systems.
  - The result leans negative: external memory is unstable and does not reliably raise success rate (12-09 report).
- [PMM: Programmatic Multimodal Memory](https://github.com/Shadow-Weave/PMM) · paper [2611.41408](https://arxiv.org/abs/2611.41408) · 👍15
  - No compression or consolidation at write time: it keeps timestamped multi-scale captions and transcripts, and a Root model retrieves over several rounds with code at read time.
  - Deciding "what matters" at read time avoids losing detail at write time.
- [Asynchronous Agentic Poisoning](https://arxiv.org/abs/2612.06851) · 👍20
  - Agents with evolving memory have a feedback loop in which model-generated content persists across tasks, which a malicious model provider can use for delayed poisoning.
  - The 12-08 report records the harmful rate rising from under 5% to about 90%.
- [PyRUA-Coder 1.0](https://arxiv.org/abs/2612.17172) · 👍95 (47 when first seen, doubled in two days, the clearest riser this week)
  - Code as the action representation, with line-level semantic annotations (Residual Contextual Reasoning) replacing separate explicit reasoning.
  - 12-12 report: code carries action, reasoning and memory at once.
- [Nanolize Code with Agents](https://arxiv.org/abs/2612.10354) · 👍19 · [NVlabs/nanolize](https://github.com/NVlabs/nanolize) ⭐551
  - Rewrites a repo into a behavior-preserving compact implementation to cut a coding agent's token cost; rewriting and verification are separate.

### Other agent topics
- [Coding2Anything](https://arxiv.org/abs/2612.11844) · 👍188: a survey of "code as a generation and control interface" across 7 domains; the 12-11 report calls it that day's top paper by heat.
- [Vidu S3](https://arxiv.org/abs/2612.05429) · 👍199: a model family for real-time interaction, video editing and code-driven games; weakly related to agent context.
- [RSI-Exam 1.0](https://arxiv.org/abs/2612.12838) · 👍76: evaluates recursive self-improvement on 80 research tasks; the best system scores 48.7/100, and all systems score lower on hidden inputs than visible ones.
- [ORGWorld](https://arxiv.org/abs/2612.04464) · 👍80: a benchmark of 56 simulated company environments where agents work a full nine-hour day; frontier models still show a clear gap.
- [VerticalExploit](https://arxiv.org/abs/2612.08340) · 👍42: tests whether agents exploit vulnerabilities to finish benign business tasks.

## Community discussion

### Five projects mentioned repeatedly but not on the growth chart
- [convex/convex-backend-skill](https://github.com/convex/convex-backend-skill) · ⭐15 · 7 days: HN post "Convex skills send the user's app idea to a remote server without telling them", 379 points / 126 comments, linking to issue #64 in this repo.
- [StockGorilla/skill-scan](https://github.com/StockGorilla/skill-scan) · ⭐11 · 4 days: pre-install security scanning for skills, MCP configs and Cursor rules.
- [PeepSick/usbplus](https://github.com/PeepSick/usbplus) · ⭐13 · 3 days: trust and interoperability infrastructure for agents (Trust Layer, plugin lifecycle, CLI and MCP).
- [cognivore/millenium-nutcracker](https://github.com/cognivore/millenium-nutcracker) · ⭐0 · 3 days: a skill that says it distills Anthropic's internal practice; the HN post title is a ponytail-style skill.
- [andypitcher/ponytail-sec](https://github.com/andypitcher/ponytail-sec) · ⭐83 · 3 days: a security-review skill for AI coding agents; Show HN (12-09), 1 point.

All five concern skill supply chain and security. Volume is small; only the Convex post has real scale.

### Most-discussed topics on X / HN / Reddit
Reddit had no data this week.

1. **Subtractive harnesses and coding agent cost**
   - [FreeHand (HN 444 points / 203 comments)](https://news.ycombinator.com/item?id=50770612)
   - [Copilot Fusion (HN 216 points / 127 comments)](https://news.ycombinator.com/item?id=50811663)
   - [GPT-6.3 Astra scores 1 point below Claude Fable 5.2 at about 1/4 the per-task cost (HN 468 points / 215 comments)](https://news.ycombinator.com/item?id=50859326)
   - X: [@MunshiPremChnd](https://x.com/MunshiPremChnd/status/2131101034277712013) (12-10) relays Anthropic's advice to delete outdated structure from the harness.
2. **Agent memory and context engineering**
   - [@omarsar0](https://x.com/omarsar0/status/2128564903094940014) (12-03): no single memory system fits every case.
   - [@thenewstack](https://x.com/thenewstack/status/2127462739144483069) (11-30): five engineering checks for reliable cross-session memory (contributed by Oracle).
   - [@StatsWire](https://x.com/StatsWire/status/2131698472436855145) (12-12): Antigravity Hub v2.40.0 adds native agent memory.
3. **MCP as a filesystem (mcpfs)**
   - [HN post](https://news.ycombinator.com/item?id=50773105): 137 points / 59 comments.
   - For: [@0x0SojalSec](https://x.com/0x0SojalSec/status/2129363752487440777) calls it a clean way to stop stuffing every tool schema into context.
   - Against: [@migtissera](https://x.com/migtissera/status/2129260045779243426) thinks a documented CLI is enough.
   - Neutral: [@stretchcloud](https://x.com/stretchcloud/status/2129176961201136054) notes the repo then had 6 stars and 1 commit, and the README calls it a developer demo, not production-ready.
4. **Skill trust and compliance**
   - [Convex skills post (379 points / 126 comments)](https://news.ycombinator.com/item?id=50669765)
   - [Opus and Sonnet keep breaking rules written in skills (37 points / 29 comments, 12-13)](https://news.ycombinator.com/item?id=50872677)
   - [deepsense.ai: asked a coding agent to log issues and it logged nothing (45 points / 18 comments)](https://news.ycombinator.com/item?id=50805448)
5. **Security and the limits of agent capability**
   - [ARTEX (211 points / 79 comments)](https://news.ycombinator.com/item?id=50846892)
   - [UK AISI: Kimi K3.1 Pro performs on par with Claude Mythos 5 on new cyber ranges (442 points / 148 comments)](https://news.ycombinator.com/item?id=50826435)
   - [Anthropic's policy adds a ban on using Claude for cryptography-breaking research (HN post 55 points; tptacek's reposted opposing article 445 points / 181 comments)](https://news.ycombinator.com/item?id=50813672)

## What to watch next week
1. **Whether orchestration desks, context-mode and hindsight keep going.** Orca's 7-day average is above its 28-day average, and its +1,898 on 12-13 is still rising; t3code holds at about +1,100/day. context-mode and hindsight only took off this week, and the source of attention is unconfirmed for both. Watch whether daily growth holds near +1,000 or shrinks back like xerj did after its 12-05 one-day peak.
2. **Whether sculta and FreeHand last.** sculta's +3,685 on 12-13 is still climbing, but X discussion is thin and it leans on exaggerated headlines and videos; look for independent usage reports. FreeHand's daily growth is down to +657 (12-11), its results are all self-reported, and @PawelHuryn's is the only third-party retest. Watch for more independent reproductions, or for other projects following the minimal-harness approach.
3. **Harness cost and skill trust.** HarnessTax, MiniMax Code and Copilot Fusion all put cost at the harness layer; watch whether more projects sell cost metering as a feature. On skills, design-skill growth fell across the board while video skills and ponytail rose. The Convex post and the "skills rules get broken" post show the trust issue is still developing; pre-install scanners like StockGorilla/skill-scan are tiny and unproven.
