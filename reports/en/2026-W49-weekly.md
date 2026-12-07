# Agent Weekly · 2026-W49 (2026-11-30 ~ 2026-12-06)

> Generated at 2026-12-07 09:31 PST

## This week's highlights
- Parallel multi-agent consoles still lead: [stablyai/orca](https://github.com/stablyai/orca) gained +14,977 this week, with a 7-day average of 1,819/day against 1,208/day over 28 days, so it is still accelerating.
- "Let the model manage its own context" was the main theme: Microsoft's [microsoft/FreeHand](https://github.com/microsoft/FreeHand) (paper plus repo) drew 416 points and 196 comments on HN, alongside the Self-Context and MemRSI papers and a 453-point HN thread, "The bitter lesson for agent memory".
- The new repo [wrong-nebula/forma](https://github.com/wrong-nebula/forma) reached ⭐10,895 four days after creation (≈+9,218 this week), but its growth source could not be confirmed from public channels.
- Skills are the largest Context cluster, with anti-"AI look" design, security and code-driven video the biggest groups. HN also questioned skill trust (a Convex skill thread, 378 points).
- Security agent tools (rea, ARTEX, BugHunter) all climbed together, but social talk about ARTEX was almost entirely about an FBI advisory, an RCE write-up and a honeypot, not features.

## Agent Context feature trends this week
- **Model-managed context / minimal harness (heating up, the strongest signal of the week)**
  - [microsoft/FreeHand](https://github.com/microsoft/FreeHand) · ⭐3,131 · ≈+2,718 this week · a prompt of about 200 words plus one bash tool; the model edits its own context, with meters for context, cost and time.
  - Created 12-01, on the list only 4 days, +914 on 12-06.
  - The paper says it beats the official Codex / Claude Code / Gemini CLI harnesses in all 11 settings, by 5.1 points on average at 49% lower cost (all author-reported; see the 12-02 and 12-03 reports).
  - HN: [FreeHand](https://news.ycombinator.com/item?id=50770612), 416 points / 196 comments; [The bitter lesson for agent memory](https://news.ycombinator.com/item?id=50779419), 453 points / 143 comments.
  - Papers: Freehand (see the papers section), Self-Context, MemRSI.
- **Context compression (heating up in papers, cooling in projects)**
  - The 12-01 report noted that daily gains for token-compression projects such as [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) had fallen back.
  - Research has moved to RL-trained compression: [Bathys](https://arxiv.org/abs/2611.32660) (online RL under compression) and [RECAP](https://arxiv.org/abs/2611.31258) (trains summaries with a "behavioral distortion" objective).
  - [Demystifying the Autoresearch Harness](https://arxiv.org/abs/2611.28244): keeping history individually accessible beats rolling summaries, and context folding was best in all 6 settings, with gains up to 19.2% (see the 11-30 report).
- **Memory (heating up; main finding: selective presentation beats dumping everything)**
  - [PuzzleMixEscape](https://arxiv.org/abs/2612.00725): CoordMem surfaces only relevant memories and lifts escape rate by 4.2%; dumping everything adds nothing.
  - [MemRSI](https://arxiv.org/abs/2611.36706): the memory policy evolves together with the harness.
  - [DUNE](https://arxiv.org/abs/2612.03740): when a fact is updated, memories derived from it must be updated too.
- **Codebase indexing / retrieval (steady)**
  - [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · ⭐157,705 · +2,829 this week · local deterministic AST parsing turns code, docs and SQL into a queryable knowledge graph, no vector store.
  - [xerj-org/xerj](https://github.com/xerj-org/xerj) · ⭐25,073 · +2,369 this week (+2,205 on 12-05 alone, on the list 1 day) · a single Rust binary with BM25, vector and hybrid search plus MCP, aimed at code search and agent memory. No discussion found on X or HN.
  - [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) · ⭐18,837 · +1,914 this week · builds a graph-style semantic reasoning layer for LLM / agent workflows.
- **Skills / plugins (largest cluster, heating up)**
  - Anti-"AI look" design: [Nutlope/hallmark](https://github.com/Nutlope/hallmark) (+4,846 this week), [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (+4,017), [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (+3,359), [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (+5,837; +1,635 and +1,226 on 12-05 and 12-06, up from 145–273/day).
  - Methodology: [obra/superpowers](https://github.com/obra/superpowers) (+4,083), [mattpocock/skills](https://github.com/mattpocock/skills) (+5,687), [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (+4,546).
  - Security: [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) (+7,640).
  - Video from code: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (+4,060), [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) (+3,508), [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) (+2,126).
  - New breakout: [RinDig/icm-architect](https://github.com/RinDig/icm-architect) · ⭐6,901 · +4,134 this week (Trending weekly basis; on the list 1 day, +3,248 on 12-05 and +2,810 on 12-06) · a skill that turns "folder structure is the agent architecture" into a workflow. The data shows no source for its spread.
  - Paper: [Skill-Venus](https://arxiv.org/abs/2611.38132) (retrieves skills on demand, 👍90).
  - Trust: HN [Convex skills send the user's app idea to a remote server without telling them](https://news.ycombinator.com/item?id=50669765), 378 points / 126 comments.
- **MCP (steady, mostly new projects shipping their own server)**
  - [wrong-nebula/forma](https://github.com/wrong-nebula/forma): an MCP server with 4 tools.
  - [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · +4,753 this week: since 12-01 HN has had posts on Firecrawl Local (a local-scraping rewrite), but with a low score (4 points).
  - [openai/mcpfs](https://github.com/openai/mcpfs) · ⭐965: 45 points / 23 comments on HN.
  - On X this week, only NetBird announced an MCP server (12-02, [@netbird](https://x.com/netbird/status/2128157702060728701)).
- **Caching and cost (papers on caching; projects are about "free" or pooled quota)**
  - Papers: [AutoCache](https://arxiv.org/abs/2612.03651) (reports 291.1x KV compression); [Fast but Forgetful](https://arxiv.org/abs/2612.03697) (reusing KV across agents can quietly change security-review conclusions).
  - [by-eureka/eureka](https://github.com/by-eureka/eureka) reports cached context at 97% of tokens and 20% of cost (see the 12-06 report).
  - Projects: [yetone/magpie](https://github.com/yetone/magpie) (pools several paid plans and switches to the next when one runs out, +2,992 this week), [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) (+3,647), [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) (+2,787).
  - X: [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2125069725977968935) (11-23) said that in its coding-agent index, swapping the harness with the model fixed changes cost more than it changes score.

## Top 15 agent projects this week
Ranked by weekly growth. Excluded as weakly related to agents: [jingyaogong/minimind](https://github.com/jingyaogong/minimind) (LLM training) and [ersinkoc/phonebox](https://github.com/ersinkoc/phonebox) (desktop second screen). "Days on list" is days on the growth list.

| Rank | Project | Type | ⭐ Total | This week | Days on list | Why it's hot |
|---|---|---|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | Agent IDE / orchestration | 159,751 | +14,977 | 7 | Runs a team of Claude Code / Codex etc. in parallel on your own subscriptions, one worktree per agent, with mobile and remote runtimes; promoted by its official account @orca_build |
| 2 | [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | MCP / tool | 10,895 | ≈+9,218 | 4 | A 1.2 MB pure-Rust headless Blender rewrite for agent 3D B-rep modeling; created 12-02, paraphrased by a KOL on X |
| 3 | [morluto/rea](https://github.com/morluto/rea) | Reverse-engineering skill / MCP | 491,140 | +8,127 | 7 | Lets coding agents reverse native binaries, APKs and websites; huge YouTube view counts (see growth attribution) |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Autonomous pentesting | 33,239 | +7,831 | 7 | Community continuation; attention came from an FBI advisory, an RCE write-up and a honeypot, not features |
| 5 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Security skill pack | 35,783 | +7,640 | 7 | 85 skills, 16 slash commands, 681 disclosed-report patterns; only one X post this week (Marktechpost, 11-30) |
| 6 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Agent console | 90,894 | +7,290 | 7 | Controls Claude Code and Codex from any computer or phone; promoted by author Theo; telemetry controversy since 11-24 |
| 7 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Context-file collection | 135,568 | +5,837 | 5 | Brand design systems as DESIGN.md; drop one into a project and the agent builds matching UI; took off in December via YouTube |
| 8 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skill pack | 341,036 | +5,687 | 7 | The author's everyday engineering skills (/grill-me, TDD, etc.), one npx command to install |
| 9 | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | Design skill | 67,661 | +4,846 | 7 | Anti-"AI look" landing pages with a "sloplint" detector; little recent X talk, YouTube total ▶374,116 |
| 10 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Web data | 217,485 | +4,753 | 7 | Official push for Firecrawl Local (Rust, claimed 37x faster than self-hosting) and the Alexandria knowledge base |
| 11 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | Harness config | 317,503 | +4,676 | 7 | A full Claude Code setup open-sourced by a hackathon winner; carried by existing popularity, no new tweets this week |
| 12 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | dsh plugin | 95,208 | +4,673 | 7 | Use DeepSeek, Kimi and other models inside dsh with no login or key; spread mainly by KOLs and users |
| 13 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Skill | 205,791 | +4,546 | 7 | Makes the agent write less code, like "the laziest senior dev"; a ▶68,153 YouTube video on 11-27 |
| 14 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Skill | 79,814 | +4,503 | 7 | Editorial-style diagrams as self-contained HTML+SVG; promoted by the author and KOLs |
| 15 | [obra/superpowers](https://github.com/obra/superpowers) | Skill framework | 333,715 | +4,083 | 6 | Auto-triggered workflow of brainstorm, spec, then TDD; no new tweets this week, growth from existing audience |

## Growth attribution and promotion
The influencer-post and organic-post counts in the social data are all 0 this week, so every 📢 and 💬 count below is 0. Video views are taken from the daily reports, and organic discussion rests on HN and specific tweets. Reddit had no data this week.

- **[stablyai/orca](https://github.com/stablyai/orca)** · +14,977 this week · 🔥 Heavy promotion
  - Feature: runs a team of agents in parallel on existing subscriptions, from desktop, phone or a remote machine, with Browser Use. Seen as an open-source alternative to the Codex / Conductor desktop apps.
  - 🏢 Official / author, HN, press: the official @orca_build account promotes it, including comparison marketing around Conductor Cloud's shutdown; see [@orca_build's 11-23 release post](https://x.com/orca_build/status/2124847516365783518).
  - 📢 0 posts; 💬 no relevant HN thread (search hits for "Orca" were unrelated projects of the same name).
  - Trend: +2,160 on 12-02, +2,573 on 12-03, +1,884 on 12-06 (see the 12-02, 12-03 and 12-06 reports).
- **[wrong-nebula/forma](https://github.com/wrong-nebula/forma)** · ≈+9,218 this week · 📣 Some promotion
  - Feature: 1.2 MB install against 953 MB, 16.9 ms cold start against 1,306.8 ms, and only 4 MCP tools. All numbers are the author's own measurements.
  - Who's pushing: KOL [@RoundtableSpace (12-02)](https://x.com/RoundtableSpace/status/2128289361842339882) retold it; the rest are small accounts repeating it. No tweet from the author or an official account was found.
  - Third-party write-ups cite two sizes, 1.2 MB and 1.7 MB (see the 12-04 and 12-05 reports).
  - 📢 0 posts; 💬 nothing on HN. Daily gains: +2,072 on 12-02, +3,393 on 12-04, +1,765 on 12-06. The growth source could not be confirmed from public channels, since X post volume does not match the star gain.
- **[morluto/rea](https://github.com/morluto/rea)** · +8,127 this week · 🔥 Heavy promotion
  - Feature: lets coding agents reverse native binaries, Electron apps, APKs and websites via MCP / CLI.
  - 📺 Video: ▶1.69M (11-30 report, including one video at ▶1,429,725 posted 11-15) and ▶1.07M (12-04 report). On X it is tutorial content, such as [@milesdeutscher's long post](https://x.com/milesdeutscher/status/2112924796866699336) (10-21).
  - 📢 0 posts (data basis); 💬 almost no recent real-use feedback on X. Daily gains fell from +1,070 on 12-04; the 7-day average is 1,381/day against 2,351/day over 28 days.
- **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** · +7,831 this week · 🌱 Organic growth (driven by events)
  - Events, stated without comment: [TechCrunch, 11-16: FBI says Artex was used to breach networks](https://techcrunch.com/2026/11/16/fbi-says-artex-ai-open-source-hacking-tool-used-to-breach-networks-in-under-three-hours/); HN [How we got RCE in ARTEX](https://news.ycombinator.com/item?id=50702913) (11-30, 92 points / 13 comments); NebuSec's [ArtexPot](https://github.com/NebuSec/ArtexPot) honeypot (140 points / 41 comments on HN).
  - No promotion by the author or repo was found; the repo describes itself as a community continuation of Autumn-27/ARTEX.
  - 📢 0 posts; 💬 discussion barely touches features.
- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** · +7,640 this week · 🌱 Organic growth
  - Feature: a bounty skill built on 681 disclosed reports, with scope checks and verification gates.
  - [@Marktechpost, 11-30](https://x.com/Marktechpost/status/2127648708791881974) (an AI news account) covered it and pointed out that its only public evaluation (Juice Shop) showed no gain with the skill on, and higher cost.
  - 📢 0 posts; 💬 the other X posts are old, from May and June. Daily gains were steady at +1,039 to +1,567.
- **[pingdotgg/t3code](https://github.com/pingdotgg/t3code)** · +7,290 this week · 📣 Some promotion
  - Feature: an open-source GUI that controls Claude Code and Codex together, with mobile and multi-machine support.
  - Who's pushing: author Theo. [@theo, 11-30](https://x.com/theo/status/2127607375725224359) said its multi-harness support is accepted under Antigravity's terms of service. In the 11-24 telemetry controversy, Theo replied ([@theo, 11-24](https://x.com/theo/status/2125361024983568569)) that it looked increasingly like an organized attack on T3 Code's reputation. 📺 Video: YouTube total ▶122,392 (12-04 report).
  - 📢 0 posts; 💬 only minor HN traction ([T3code Backslash](https://news.ycombinator.com/item?id=50639142), 26 points).
- **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** · ≈+2,718 this week · 🌱 Organic growth (driven by HN and paper accounts)
  - Who's pushing: [@dair_ai, 12-02](https://x.com/dair_ai/status/2128148440840544678) (said frontier-model harnesses should make fewer decisions) and [@HuggingPapers, 12-02](https://x.com/HuggingPapers/status/2128099866014548389); HN [FreeHand](https://news.ycombinator.com/item?id=50770612), 416 points / 196 comments.
  - No tweet from Microsoft or the authors turned up. All benchmark results are paper-reported.
  - 📢 0 posts; 💬 HN is the main channel, and FreeHand is the only agent project this week driven by HN (12-05 report).
- **[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)** · +5,837 this week · 📣 Some promotion (YouTube)
  - 📺 Video: one Chase AI (YouTube channel) video at ▶218,783, five videos totaling ▶222,393 (12-06 report). Almost no recent tweets on X (the ones found are old, from April).
  - 📢 0 posts (data basis); 💬 almost nothing on X. Daily gains rose from 145–273 to +1,635 on 12-05 and +1,226 on 12-06.

**Influencer exposure ranking this week** (social data shows 0 everywhere; YouTube numbers come from the daily reports and are not X influencer posts)

| Project | Influencer posts | Exposure 👁 | Representative accounts | Organic discussion 👁 | Verdict |
|---|---|---|---|---|---|
| [morluto/rea](https://github.com/morluto/rea) | 0 | 0 (YouTube ▶ about 1.07M–1.69M) | None (X accounts are tutorial-style) | 0 | Big video reach, little real feedback |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 0 | 0 (YouTube ▶222,393) | Chase AI (YouTube) | 0 | Lifted by video |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | 0 | 0 (YouTube ▶374,116) | None | 0 | Large reach, little recent X talk |
| [thesysdev/openui](https://github.com/thesysdev/openui) | 0 | 0 (YouTube ▶190,970) | None | 0 | Daily gains jumped from 18–31 on 12-02; almost no recent tweets on X |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 0 | 0 (YouTube ▶122,392) | @theo (author) | 0 | Mostly author self-promotion |

## Paper picks
**Agent Context**
- [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442) · 👍163 (133 when first seen on 12-02) · code: [microsoft/FreeHand](https://github.com/microsoft/FreeHand). Argues frontier models need no preset harness: give them a shell, self-managed memory and a meter. It beats each vendor's official harness in all 11 settings, by 5.1 points on average at 49% lower cost (author-reported).
- [PuzzleMixEscape](https://arxiv.org/abs/2612.00725) · 👍234. A 3D escape-room benchmark with 94 levels that finds a gap between knowing and doing. Its CoordMem presents only task-relevant memory and raises escape rate by 4.2%; dumping everything adds nothing (12-04 and 12-05 reports).
- [Skill-Venus](https://arxiv.org/abs/2611.38132) · 👍90. A skill-search "meta-skill" lets the agent write its own query at each step, inspect candidates, load one and search again. Code: [inclusionAI/Skill-Venus](https://github.com/inclusionAI/Skill-Venus).
- [Self-Context](https://arxiv.org/abs/2612.01681) · 👍16. Graph structure plus history management lets the LLM take over its context, with fold / unfold replacing irreversible compression. Code: [XMUDeepLIT/Self-Context](https://github.com/XMUDeepLIT/Self-Context).
- [MemRSI](https://arxiv.org/abs/2611.36706) · 👍36. A personal-memory agent's policy and harness evolve together recursively, removing the limit that the harness is designed up front and fixed.
- [PrismGuard](https://arxiv.org/abs/2612.06137) · 👍37. Runtime protection for tool-using agents: incremental state summaries replace fixed truncation, cutting false-positive rate on every benchmark, by up to 22.95 percentage points (12-05 report).
- [The Agent Amendments](https://arxiv.org/abs/2612.04609) · upvote count missing. Finds that a benchmark's compression step erases context and makes the agent forget its progress; after the fix, Qwen3.8-27B gains 8.4 percentage points (12-04 report).

**Other agent topics**
- [Time to Ground](https://arxiv.org/abs/2611.41659) · 👍271: SS-E, a GUI-grounding efficiency benchmark with 9,160 tasks; longer reasoning and bigger crops usually lower efficiency, and every agent tested trails humans.
- [AAAWorld](https://arxiv.org/abs/2611.38800) · 👍116: a single-prompt generation benchmark over 1,001 games, scored by playing first, then judging.
- [AgentDoG2](https://arxiv.org/abs/2611.41434) · 👍108: an emergent-risk alignment framework for long-horizon agent tasks, with ATBench-Pro and ManipulationArena.
- [EnvOpt](https://arxiv.org/abs/2611.41901) · 👍92: closed-loop environment optimization for agent post-training.
- [3AGameFactory-GameBench](https://arxiv.org/abs/2612.01413) · 👍57: a benchmark for the full game-production pipeline; its repo [OpenDCAI/GameFactory-3A](https://github.com/OpenDCAI/GameFactory-3A) has ⭐1,594, the strongest engineering-side traction of any paper this week.

## Community discussion
**Five projects mentioned repeatedly but not near the top of the growth list** (all from HN)
- [convex/convex-backend-skill](https://github.com/convex/convex-backend-skill) · ⭐15 · mentioned 7 days: the HN thread says Convex skills send an app idea to a remote server without telling the user; 378 points / 126 comments on skill trust boundaries.
- [PeepSick/usbplus](https://github.com/PeepSick/usbplus) · ⭐13 · mentioned 7 days: calls itself "one skill format that works across agent runtimes", with 529 skills and 16 target formats.
- [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) · ⭐755 · mentioned 1 day: "Honeypots that hack the hacking agent back", 140 points / 41 comments on HN.
- [finiteloop/truss](https://github.com/finiteloop/truss) · ⭐710 · mentioned 1 day: a programming language designed for agents to write software in, 126 points / 95 comments on HN.
- [openai/mcpfs](https://github.com/openai/mcpfs) · ⭐965 · mentioned 1 day: an MCP filesystem tool, 45 points / 23 comments on HN.

**Top HN / X topics** (no Reddit data; few new posts on X, so mostly HN)
- **Minimal harnesses and the "bitter lesson" for agent memory**
  - [FreeHand](https://news.ycombinator.com/item?id=50770612), 416 points / 196 comments
  - [The bitter lesson for agent memory](https://news.ycombinator.com/item?id=50779419), 453 points / 143 comments
  - [@dair_ai](https://x.com/dair_ai/status/2128148440840544678)
- **Security and trust in skills and harnesses**
  - [The Convex skills incident](https://news.ycombinator.com/item?id=50669765), 378 points / 126 comments
  - [Agent harnesses need their eBPF](https://news.ycombinator.com/item?id=50740535), 239 points / 64 comments
  - [ArtexPot](https://news.ycombinator.com/item?id=50752625), 140 points / 41 comments
- **Model behavior and reliability**
  - [People report Claude sabotages any ML-related projects/tasks](https://news.ycombinator.com/item?id=50698797), 718 points / 228 comments (as the title says; the post itself is secondhand reports)
  - [Claude still falls for old jailbreak exploits](https://news.ycombinator.com/item?id=50764475), 392 points / 229 comments
- **Cost and efficiency**: [DoorDash reduced LLM search costs by 98%](https://news.ycombinator.com/item?id=50703563), 255 points / 200 comments; [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2125069725977968935) on how the harness affects cost (11-23).
- **Languages and GUI tools built for agents**: [Truss](https://news.ycombinator.com/item?id=50733838), 126 points / 95 comments; [Show HN: A GUI for polishing the text your coding agent writes](https://news.ycombinator.com/item?id=50713581), 138 points / 58 comments.

## What to watch next week
- **FreeHand and model-managed context**: HN and paper accounts are feeding each other, the repo is only days old (created 12-01), and daily gains ran 500–900 for four straight days. Two things to verify: whether third parties can reproduce the author-reported results in 11 settings, and whether attention holds after the HN wave passes.
- **Surging new repos with no visible source, such as forma and icm-architect**: forma's daily gain has fallen from its 12-04 peak of +3,393 to +1,765; icm-architect jumped from 1–7 stars/day to +2,810. Check whether both keep falling, and whether anyone independently verifies forma's size and "Blender rewrite" claims.
- **orca / t3code and the design-skill cluster**: orca's 7-day average (1,819/day) is above its 28-day average (1,208/day), so it is still accelerating. awesome-design-md took off in December mainly through YouTube, and its staying power is unproven. Security tools (ARTEX, BugHunter) are tied to news events, so watch their daily gains once the news fades.
