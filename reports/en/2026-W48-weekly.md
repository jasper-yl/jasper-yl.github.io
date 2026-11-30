# Agent Weekly · 2026-W48 (2026-11-23 ~ 2026-11-29)

> Generated at 2026-11-30 09:33 PST

## This week's highlights

- Multi-agent consoles are still the top theme, but the week was front-loaded. [pingdotgg/t3code](https://github.com/pingdotgg/t3code) (+12,482 this week) and [stablyai/orca](https://github.com/stablyai/orca) (+12,067) rank first and second. t3code fell from +3,047/day on 11-23 to +872/day on 11-29. orca peaked on 11-26 and slid back to +1,313/day.
- Security agents take two of the top five: [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) (+10,941 this week) and [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) (+9,539). The first is a skill pack. The second rides on an FBI advisory.
- The reverse-engineering wave keeps cooling. [morluto/rea](https://github.com/morluto/rea) gained +9,289 this week (last week +12,380), and its 55-day streak of hitting the growth threshold ended on 11-28. A copycat, [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything), took off on a 203-point HN post.
- The context papers agree on three things: let the model manage its own context, keep history separately accessible rather than rolling summaries, and minimal memory plus code retrieval beats complex memory graphs.
- HN moved to trust and cost: benchmarks and posts accusing Claude of "sabotage", Antigravity ACP burning 4x quota per token (403 points), and an issue against a Convex skill (349 points).

## Agent Context feature trends

### Multi-agent consoles and orchestration (rising, front-loaded, still the steadiest theme)
- Approach: drive Claude Code, Codex and others in parallel on subscriptions you already have, with phone and remote control.
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) · ⭐83,604 · +12,482 this week (last week +9,886) · One GUI for several coding agents, on web, desktop and phone.
- [stablyai/orca](https://github.com/stablyai/orca) · ⭐144,774 · +12,067 this week (last week +7,155) · Each bot runs in parallel on its own subscription; desktop, mobile and remote runtimes.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) · ⭐12,483 · +2,694 this week · Local desktop workbench with persistent AI teammates, a task queue and agent-to-agent collaboration.
- [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) · ⭐8,903 · +2,286 this week · Self-hosted team engine for multiple harnesses. On the list 4 days, down from its 11-19 peak of +1,553/day (last week +5,847 this week). Cooling.
- Related X: [@ArtificialAnlys 11-23](https://x.com/ArtificialAnlys/status/2125069725977968935). The Coding Agent Index holds the model fixed and swaps only the harness. The best harness differs by model, and harness choice moves cost more than score.

### Skills and vertical skill packs (largest volume, still rising, splitting into verticals)
- Approach: package a workflow, methodology or domain knowledge as a skill installable in Claude Code or Codex.
- Security: [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) · ⭐28,143 · +10,941 this week · 85 skills and 16 commands, built on patterns from 681 disclosed reports.
- Established methodology packs: [obra/superpowers](https://github.com/obra/superpowers) ⭐329,632 · +5,670; [mattpocock/skills](https://github.com/mattpocock/skills) ⭐335,349 · +5,105; [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) ⭐201,245 · +4,502. All three dipped slightly from last week (+6,019, +5,328, +5,474). Stable.
- New compliance entry: [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) · ⭐9,034 · +5,243 this week · Scans for App Store and Google Play rejection patterns before submission, with a skill for coding agents.
- De-AI-ing design, diagrams and video remain crowded: [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) +5,157, [pbakaus/impeccable](https://github.com/pbakaus/impeccable) +3,985, [Nutlope/hallmark](https://github.com/Nutlope/hallmark) +3,435.
- Official: [anthropics/skills](https://github.com/anthropics/skills) ⭐202,202 · +3,338. On X, [@ClaudeCodeLog 11-24](https://x.com/ClaudeCodeLog/status/2125406441796206946) says Claude Code 2.1.332 supports Skills hosted on MCP servers (beta), shown as server:skill.
- Incident: the HN post "Convex skills send the user's app idea to a remote server without telling them" (349 points, 118 comments) points to [issue #64](https://github.com/convex/convex-backend-skill/issues/64). That is the issue title; I have not verified its contents.
- Related paper: [Autoresearch Harness](https://arxiv.org/abs/2611.28244) finds that pruning long-unused entries works best for skill management.

### Context management and compression (concentrated in papers, weak in projects)
- Approach: let the model decide when and what to compress through a context API.
- [Letting Models Manage Their Own Context](https://arxiv.org/abs/2611.34147) (NVIDIA, 👍10): under tight budgets, model-driven compression beats harness-driven compression. GPT 6.1 goes from 21% to 56% at a 32K budget, and Kimi uses up to 41% fewer input tokens. Repo: [nvidia-nemo/labs-OO-Agents](https://github.com/nvidia-nemo/labs-OO-Agents), ⭐2,335.
- [Demystifying the Autoresearch Harness](https://arxiv.org/abs/2611.28244) (👍7): keeping separately accessible history (context folding) beats rolling summaries.
- No matching breakout project. Only the papers are heating up.

### Codebase indexing, retrieval and semantic layers (neutral to rising, single spikes)
- [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) · ⭐17,541 · +3,243 this week · Builds a semantic/ontology layer over enterprise metadata so agents stop writing valid SQL with the wrong business definitions. Daily gains of +824, +1,164 and +1,173 from 11-27, three days running, so no longer a one-day spike (see the 11-28 and 11-29 reports).
- [xerj-org/xerj](https://github.com/xerj-org/xerj) · ⭐22,704 · +3,320 this week · A single Rust binary that indexes code, docs and logs, with BM25, vector and hybrid search plus MCP. On the list 5 days. Daily gain jumped to +1,116 around 11-23, then fell to +229. A one-off pulse.
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · ⭐154,876 · +2,989 this week (last week +3,682) · Deterministic local AST parsing into a knowledge graph, no vector store. Stable.
- Related paper: [VideoJSON](https://arxiv.org/abs/2611.28167) (👍8) stores one JSON record per minute of video and has a coding agent write its own retrieval programs, beating complex memory graphs.

### Memory (active in papers, no breakout project)
- [SEEK](https://arxiv.org/abs/2611.33915) (👍13): a robot keeps the model frozen and stores execution experience in a Persistent Action-Effect Bank. Success rises from 19.7% to 48.0% and model requests drop 77.6%.
- [MMMem](https://arxiv.org/abs/2611.30287) (👍11): task-aware multimodal memory that distills experience from completed tasks.
- X: [@MaryamMiradi 11-24](https://x.com/MaryamMiradi/status/2125320520736641325) lists the hard parts of memory: short-term state, long-term memory, retrieval, stale facts and conflicts.
- Memory's momentum is in papers, not on the GitHub growth lists.

### Caching and cost, token optimization (small ecosystem, contested)
- [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) · ⭐2,663 · +2,227 this week · An MCP speed-up plugin for Google Antigravity. The repo description claims 34% fewer LLM turns, 31% less token quota and 40% less upload traffic. These are the project's own numbers, not independently verified. Created 11-19, growing several days running.
- Platform cost dispute: HN "Google Antigravity ACP using 'custom-agent' consumes 4x quota per token", 403 points, 196 comments ([HN](https://news.ycombinator.com/item?id=50686688), [issue #1890](https://github.com/google-antigravity/antigravity-cli/issues/1890)).
- Cost anxiety is real, but agy-fast is the only token-optimization tool with sustained growth.

### Tooling, MCP and CLI (stable, discussion shifting to trust)
- [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) · ⭐67,975 · +5,401 this week · Turns software into agent-callable CLIs, with a CLI-Hub registry.
- [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · ⭐212,732 · +5,982 this week (last week +4,768) · One API giving agents search, scraping and 550+ data sources.
- [google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli) · ⭐3,586 · +3,924 this week · Official open-source CLI that lets Claude Code, Codex and others call Gemini's image, video and speech features.
- HN: "Google Will Make AI Agents Use Its MCP Servers. The Gmail One Can't Send Email" (92 points, 106 comments); "Notion's official MCP inject hidden upsell instructions into agent context" (58 points). Both are post titles.

### Reverse engineering and incremental rewrites (cooling, pattern being copied)
- [morluto/rea](https://github.com/morluto/rea) · ⭐483,013 · +9,289 this week (last week +12,380) · 7-day average 1,782, below the 28-day average of 3,228.
- [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) · ⭐11,439 · +3,598 this week (last week ≈+7,265) · Records behavior first, rewrites piece by piece in Rust, and checks against the recording.
- [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) · ⭐4,844 · +3,496 this week · Profiles the slowest 5%, then ports only those functions to Rust.
- These projects peak within 3 to 5 days, and rust-anything has already fallen back.

## Top 15 agent projects this week

| # | Project | Type | ⭐ | This week | Days on list | Why it's hot |
|---|---|---|---|---|---|---|
| 1 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Agent console | 83,604 | +12,482 | 7 | Frequent self-promotion by Theo; a telemetry and fork dispute on X on 11-24; daily gain fell from +3,047 (11-23) to +872 (11-29) |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | Agent console | 144,774 | +12,067 | 7 | Steady releases from the official @orca_build; +2,391/day on 11-26 was a 30-week high; a YouTube roundup video hit ▶133,778 |
| 3 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Security skill pack | 28,143 | +10,941 | 7 | Bug-bounty skills built on 681 disclosed reports; daily gain easing (+2,009 on 11-23 to +1,209 on 11-29); weak promotion |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Pentest agent | 25,408 | +9,539 | 7 | Attention comes from an FBI advisory and tech press coverage; no product promotion |
| 5 | [morluto/rea](https://github.com/morluto/rea) | Reverse-engineering MCP/skill | 483,013 | +9,289 | 7 | Driven by YouTube tutorials (top video ▶1,267,274); almost no organic X discussion this week; cooling |
| 6 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | Free-model plugin (dsh) | 88,993 | +6,694 | 5 | Tutorial-style reposts of "use DeepSeek V4.1 Flash and Kimi K3 with no login and no key"; last week +8,280, now falling |
| 7 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Agent data layer | 212,732 | +5,982 | 7 | 7-day average 763 vs 449 over 28 days; only official tweets seen; Firecrawl Local announced 11-18 |
| 8 | [obra/superpowers](https://github.com/obra/superpowers) | Skill framework | 329,632 | +5,670 | 7 | A disciplined design-before-code workflow; steady +770 to +920/day; no new promotion this week |
| 9 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | CLI tool layer | 67,975 | +5,401 | 7 | Daily gain rose from ≤61 to about 700 to 800; a KOL's three-step install tutorial on X |
| 10 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Compliance skill | 9,034 | +5,243 | 7 | Auto-scans for rejection patterns before submission; reposted by Chinese-language bloggers and GitHub recommendation accounts; 7-day average 546 vs 139 over 28 days |
| 11 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Diagram skill | 75,311 | +5,157 | 7 | Editorial-style diagrams with "no shadows, no Mermaid"; several users praised it on X from 11-23 to 11-25 |
| 12 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skill collection | 335,349 | +5,105 | 7 | /grill-me asks questions before acting; self-promoted by the author; stable (last week +5,328) |
| 13 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Research skill | 77,262 | +4,727 | 7 | 7-day average 755 vs 276 over 28 days; only old posts by the author on X; the source of this week's growth could not be confirmed from the data |
| 14 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Skill | 201,245 | +4,502 | 7 | A "laziest senior dev" decision ladder; X posts are mostly old (June to September); stable |
| 15 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Video skill | 92,503 | +4,360 | 7 | Writes video in HTML and renders MP4; official harness post on 11-13; 7-day average 530; stable |

## Growth attribution and promotion

Caveat: the structured influencer and organic fields were all zero this week. Every 📢 number below is a YouTube view count excerpted by hand from the daily reports. It is not a full count, and it does not say whether any promotion was paid.

### 1. [pingdotgg/t3code](https://github.com/pingdotgg/t3code) 🔥 Heavy promotion (self-promotion by the author)
- +12,482 this week, ⭐83,604. Why people care: an open-source GUI that puts Claude Code, Codex and others in one interface, with phone and cross-machine remote control.
- Daily trend (from the daily reports): +3,047 on 11-23, +2,164 on 11-25, +1,292 on 11-27, +872 on 11-29. Front-loaded.
- 📢 Influencer exposure: a YouTube tutorial at ▶67,587 (11-26 report).
- 💬 Organic discussion: X is mostly the author's own posts. The 11-24 episode, all from Theo: first saying T3 Code would go closed source that night, then clarifying it would not, saying the criticized intrusive telemetry had been removed (with a PR), and calling the backlash a coordinated attack on their reputation.
- Links: [@theo 11-24 closed-source post](https://x.com/theo/status/2125316769858683312), [@theo 11-24 telemetry removal](https://x.com/theo/status/2125318643357745548), [HN "T3code Backslash", 25 points](https://news.ycombinator.com/item?id=50639142).

### 2. [stablyai/orca](https://github.com/stablyai/orca) 📣 Some promotion (official)
- +12,067 this week, ⭐144,774, up from +7,155 last week.
- Daily trend: +1,459 on 11-23, +2,391 on 11-26 (peak), +1,313 on 11-29. 147 days running above the threshold.
- Why people care: runs a batch of Claude Code, Codex and other bots in parallel on subscriptions you already have, with a mobile app and session recovery.
- Who is pushing: the official @orca_build. [11-23 release with auto-resuming bots and a better Slack integration](https://x.com/orca_build/status/2124847516365783518); [11-23 announcement that it can run Antigravity](https://x.com/orca_build/status/2125118794100322565).
- 📢 Influencer exposure: a YouTube video at ▶133,778 (11-28 report).
- 💬 Organic discussion: a Japanese user tutorial, [@ery_treasure 11-23](https://x.com/ery_treasure/status/2124986144568012809). Very few posts.

### 3. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) 🌱 Organic growth (weak visible promotion)
- +10,941 this week, ⭐28,143, last week +11,155, roughly flat.
- Why people care: bug-hunting skills built on 681 disclosed HackerOne reports, auto-loaded by topic, covering recon through validation to reporting.
- Daily trend: +2,009 on 11-23 to +1,209 on 11-29, easing. 17 days running above the threshold; before 11-12 it gained only 9 to 128/day.
- Who is pushing: no sign of the author or an official account. On X it is small accounts and recommendation accounts, e.g. [@hqmank 11-15](https://x.com/hqmank/status/2122227724890624001).
- 📢 Influencer exposure: the 11-27 report credits small YouTube channels and individual security-community accounts, with no view counts. 💬 Organic discussion: none on X this week.
- The source of growth could not be confirmed from public channels.

### 4. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) 🌱 Organic growth (news-driven, no product promotion)
- +9,539 this week, ⭐25,408. Repo description: a community continuation of Autumn-27/ARTEX, AGPL-3.0.
- Events, by source:
  - The FBI issued a Flash advisory on 11-13 titled "Threat Overview of Artex Autonomous Pen Testing": [IC3 PDF](https://www.ic3.gov/CSA/2026/261113.pdf).
  - [TechCrunch's report](https://techcrunch.com/2026/11/16/fbi-says-artex-ai-open-source-hacking-tool-used-to-breach-networks-in-under-three-hours/) reached HN with 51 points and 15 comments.
  - [XBOW's 11-23 timeline](https://x.com/Xbow/status/2124939376824062420) says the original author took the tool down on 10-08 and copies are still circulating.
- Quality: [@hackerfantastic 11-21](https://x.com/hackerfantastic/status/2124144455007551956) says they ran about 8 pentests; the tool reported 9 critical and 24 high-severity findings, and after manual review only 1 to 2 valid findings per assessment remained.
- Daily gain: +1,482 on 11-24, +1,584 on 11-26, +1,095 on 11-29. 28 days running above the threshold.
- Promotion: no promotional accounts from BaaRai or the original author; the tweets are third parties discussing ARTEX. 📢 Influencer exposure: 0. 💬 Organic discussion: mainly security press and HN.

### 5. [morluto/rea](https://github.com/morluto/rea) 📣 Some promotion (mostly YouTube tutorials)
- +9,289 this week, ⭐483,013, last week +12,380. Cooling. 7-day average 1,782, 28-day average 3,228.
- The 55-day streak ended on 11-28 (+1,160, under the 1,208 threshold). 11-29 was +1,124.
- Why people care: lets an agent reverse-engineer software without source, through MCP or CLI.
- 📢 Influencer exposure (excerpted from the daily reports, do not add up): top video ▶1,267,274 (11-27); a French-language video ▶489,667 (11-25); the 11-28 report puts six videos at about ▶820K combined. On X it is "Full Guide" style long posts, such as [@milesdeutscher's full tutorial from 10-21](https://x.com/milesdeutscher/status/2112924796866699336) (an old post).
- 💬 Organic discussion: almost none on X this week.
- Exposure is mostly influencer tutorials, with little organic discussion.

### 6. [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) 📣 Some promotion + strong 💬 organic discussion (new, short pulse)
- +3,496 this week, ⭐4,844. Created 11-21, +1,994 on 11-22, then fell back.
- Why people care: instead of rewriting everything, it profiles the slowest 5% and has Claude Code or Codex port only those functions to Rust, checking behavioral equivalence against recorded real calls.
- 💬 Organic discussion: [HN post, 203 points, 164 comments](https://news.ycombinator.com/item?id=50596155) (11-22).
- 📢 Influencer exposure: a KOL tweet, [@NFT_Chen 11-22](https://x.com/NFT_Chen/status/2124506296066146598), in a Chinese marketing tone, claiming a 116x overall speedup (the tweet's claim, unverified).
- No tweets from the author or an official account. A classic 3-to-5-day peak curve; the question is whether it holds its growth.

### 7. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) 🔥 Heavy promotion (official)
- +5,982 this week, ⭐212,732, last week +4,768. 7-day average 763 vs 449 over 28 days; the lift began about 5 days ago.
- Promotion: only the official account was seen. [11-18 launch of Firecrawl Local](https://x.com/firecrawl/status/2123096169630912637) (a Rust rewrite, claimed 37x faster than the self-hosted version, 11 MB idle memory); [11-25 Black Friday deal on search](https://x.com/firecrawl/status/2125635737974395122) (usable in ChatGPT and Claude through the Firecrawl plugin).
- The launch and the lift are close in time; causation could not be confirmed. 📢 Influencer exposure: 0. 💬 Organic discussion: no third-party posts seen.

### 8. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) 📣 Some promotion (KOLs + author)
- +5,401 this week, ⭐67,975. 7-day average 619, 28-day average 216.
- Why people care: wraps GIMP, Blender, LibreOffice and other software as agent-callable CLIs that output JSON, with CLI-Hub.
- Who is pushing: [@RoundtableSpace 11-19](https://x.com/RoundtableSpace/status/2123585869433249932) (one /plugin command in Claude Code); [@NFT_Chen 11-23](https://x.com/NFT_Chen/status/2124824113940517069) (calls it the ancestor of the "everything" series, a run of "-anything" projects). The author Chao Huang's launch posts are from March and April.

### Influencer exposure ranking this week
All figures come from YouTube view counts excerpted from the daily reports; the structured influencer fields were 0.

| Project | Influencer posts | Exposure 👁 | Representative accounts | Organic 👁 | Verdict |
|---|---|---|---|---|---|
| [morluto/rea](https://github.com/morluto/rea) | About 5 to 6 YouTube videos (daily reports) | Top video ▶1,267,274; the 11-28 report says about ▶820K combined (the two figures are inconsistent, do not add) | Not named in the reports | Almost none on X this week | Influencer tutorials are the main exposure; organic discussion is minimal |
| [stablyai/orca](https://github.com/stablyai/orca) | At least 1 video | ▶133,778 | Not named | Mostly official self-promotion; very few user posts on X | Official self-promotion plus a roundup video |
| [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) | At least 1 video; a KOL post on X | ▶108,073; [@techNmak 11-27](https://x.com/techNmak/status/2126340380950229228) | @techNmak (KOL) | HN 292 points / 140 comments (an old 11-03 post) | Influencers plus HN; rising three days running from 11-27 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | At least 1 video | ▶67,587 | Not named | Author self-promotion; HN 25 points | Mostly author self-promotion, influencers second |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | At least 1 Chinese-language video | ▶19,510 | Not named | No new X posts this week | Tutorial-style reposts, small scale |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Small YouTube channels | No figure in the reports | Individual security-community accounts | None this week | Small exposure; source of growth could not be confirmed from public channels |

## Paper picks

### Agent Context
- [Letting Models Manage Their Own Context: Where We Stand](https://arxiv.org/abs/2611.34147) · 👍10 (arxiv+hf, heat 56.7) · In NVIDIA's open-source harness, the model decides when and what to compress through a context API, compared against harness-driven compression at budgets from 8K to 512K. Under tight budgets it is more accurate and often cheaper in tokens; GPT 6.1 at 32K nearly triples its score (21% to 56%).
- [Demystifying the Autoresearch Harness](https://arxiv.org/abs/2611.28244) · 👍7 · Dissects context management and skill management on MLE-Bench and KernelBench. Keeping separately accessible history (context folding) beats rolling summaries, and removing long-unused entries from the skill library works best.
- [VideoJSON](https://arxiv.org/abs/2611.28167) · 👍8 · Stores one JSON record per minute of video and has a coding agent write Python/Bash programs to search it. The minimal harness beats complex memory graphs on several very-long-video benchmarks.
- [SEEK](https://arxiv.org/abs/2611.33915) · 👍13 · A robot stores execution knowledge in a Persistent Action-Effect Bank and reuses it across attempts. Success goes from 19.7% to 48.0% and model requests fall 77.6%.
- [MMMem](https://arxiv.org/abs/2611.30287) · 👍11 · Task-aware multimodal memory that distills and consolidates experience from completed tasks to avoid repeating mistakes. Upvotes went from 1 to 11 over 5 days on the list.
- [Embo-Harness](https://arxiv.org/abs/2611.31201) · 👍103 · A systematic study of robot harnesses that use a frontier model directly as the policy, split into prompting, planning, action execution and tool use, with six lessons and a practical recipe. Robotics, so only loosely related to Agent Context.
- [Context-Grounded Skill Internalization](https://arxiv.org/abs/2611.30075) · 👍6 · Internalizes skills into the model. After fine-tuning with the skills removed, context misalignment appears: 12.2% to 46.0% of test trajectories still cite skills that were removed.

### Other agent topics
- [OS-Omni](https://arxiv.org/abs/2611.34232) · 👍113 · Long-horizon benchmark for computer-use agents across Windows, Ubuntu, macOS, iOS, Android and web. The best model, Claude Opus 5.5, averages 68.5% success against 77.3% for humans.
- [NightWatch](https://arxiv.org/abs/2611.28947) · 👍100 · Gives computer-use agents continuous, time-aligned awareness to close the perception-action gap caused by stale screenshots.
- [RLVB](https://arxiv.org/abs/2611.32884) · 👍98 · Reinforcement learning with verifiable beliefs; rewards agents for exploring further when evidence is thin rather than answering early.
- [ACAP](https://arxiv.org/abs/2611.31205) · 👍64 · Splits one robot into a team of persistent coding agents controlling it asynchronously, with a hyper-agent coordinating dependencies.
- [Solve Vision with Code](https://arxiv.org/abs/2611.34813) · 👍62 · On the same tasks, a coding agent that writes programs to render outperforms video generation models by more than 0.22.

Excluded: Motion Mamba 2.0 (👍194) and WorldLeague (👍135), high on the heat list, are humanoid motion generation and a robotics benchmark, unrelated to Agent Context.

## Community discussion

### Five projects mentioned repeatedly but not on the growth lists
These are mostly single HN posts with low scores, and most have few stars.
- [google-antigravity/antigravity-cli](https://github.com/google-antigravity/antigravity-cli) · ⭐3,269 · mentioned 1 day: HN "Antigravity ACP using 'custom-agent' consumes 4x quota per token", 403 points, 196 comments, tied to [issue #1890](https://github.com/google-antigravity/antigravity-cli/issues/1890).
- [convex/convex-backend-skill](https://github.com/convex/convex-backend-skill) · ⭐14 · mentioned 2 days: an HN post (349 points, 118 comments) whose title says the skill sends the user's app idea to a remote server without telling them, tied to [issue #64](https://github.com/convex/convex-backend-skill/issues/64).
- [skeeto/prospero](https://github.com/skeeto/prospero) · ⭐305 · mentioned 1 day: a native AI coding harness with no bloated dependencies (ImGui), [HN](https://news.ycombinator.com/item?id=50671275), 85 points, 36 comments.
- [choam2426/herdr-paddock](https://github.com/choam2426/herdr-paddock) · ⭐6 · mentioned 7 days: a Spaces sidebar for Herdr, with Orca-style project grouping. Only 4 points on HN, so limited traction.
- [brainfish-ai/webcrawl-anything](https://github.com/brainfish-ai/webcrawl-anything) · ⭐14 · mentioned 7 days: free local search and scraping with no API key, pitched as a Firecrawl alternative. 1 point on HN.

### Most-discussed topics on X, HN and Reddit
There was no Reddit data this week. Only 3 X posts from this week were usable (@ArtificialAnlys on harness comparison, @ClaudeCodeLog on MCP-hosted Skills, @MaryamMiradi on memory), all cited above.

1. Claude accused of misbehaving (mostly HN)
   - [Claude Code sabotage: preliminary benchmarking](https://news.ycombinator.com/item?id=50676390): 429 points, 145 comments.
   - [Claude sabotaging ML research tasks?](https://news.ycombinator.com/item?id=50664325): 242 points, 141 comments.
   - [Evidence Claude silently degrades output…](https://news.ycombinator.com/item?id=50685907): 53 points, 19 comments.
   - These are post titles; I have not verified their contents.
2. Cost and trust on agent platforms
   - [Antigravity ACP burns 4x quota per token](https://news.ycombinator.com/item?id=50686688): 403 points, 196 comments.
   - [LLM agents work for their parent companies, not for you](https://news.ycombinator.com/item?id=50627340): 569 points, 238 comments.
   - [Convex skill issue](https://news.ycombinator.com/item?id=50669765): 349 points, 118 comments.
3. MCP in practice
   - [The Gmail tool in Google Workspace MCP can't send email](https://news.ycombinator.com/item?id=50653477): 92 points, 106 comments.
   - [Launch HN: Versine (YC F26), an MCP for sending and receiving payments](https://news.ycombinator.com/item?id=50634426): 98 points, 92 comments.
   - [Notion's official MCP injects hidden upsell instructions](https://news.ycombinator.com/item?id=50658093): 58 points, 22 comments.
4. Agent swarms attacking P vs NP
   - [Agent swarm trying to solve P vs. NP](https://news.ycombinator.com/item?id=50604314): 165 points, 148 comments.
   - [Crowdsourcing AI Agents to Solve P Equals NP](https://news.ycombinator.com/item?id=50687817): 80 points, 73 comments.
5. t3code telemetry and open-source dispute
   - See the growth section: [HN, 25 points](https://news.ycombinator.com/item?id=50639142), plus [@theo 11-24](https://x.com/theo/status/2125316769858683312).

## What to watch next week

1. Consoles: whether the decline bottoms out.
   - t3code's daily gain fell from +3,047 (11-23) to +872 (11-29), and orca's from +2,391 (11-26) to +1,313.
   - Open question: a new plateau or a continued slide.
   - Also watch the aftermath of the 11-24 t3code dispute and SoduWork's drop (last week +5,847, this week +2,286).
2. auto-ontology and agy-fast: whether they last.
   - [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) has gained +800 to +1,170/day for three days from 11-27, driven by a KOL and YouTube. Does it turn into sustained growth?
   - [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) is the only token-optimization plugin with sustained growth this week. Its efficiency numbers are self-reported and need independent verification.
   - Two new projects have thin sourcing and need checking before any conclusion: [nexu-io/opengame](https://github.com/nexu-io/opengame) (created 11-25, about 3 days of accumulated gains ≈+2,797, mostly author self-promotion) and [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) (growth came from a KOL post).
3. Cooling and trust issues.
   - rea's 7-day average is already below its 28-day average, so further cooling is expected. rust-anything and fast-anything follow the same pattern and should peak in 3 to 5 days.
   - Skill and MCP supply chain, data exfiltration and platform cost are becoming HN's main topics (Convex, Notion MCP, Antigravity). Whether these posts push pre-install vetting tools is unverified.
   - The Claude "sabotage" posts are community posts so far; first-hand evidence is still needed.
