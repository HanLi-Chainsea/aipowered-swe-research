# V2 Frontier Slice — Multi-agent coding orchestration (verified 2026-06-18)
For team fluent in Claude Code/Cursor/Aider/Copilot/Spec-Kit. Ranked by velocity/recency.

## Big picture
- Category went Cambrian (30+ tools in 6mo). 
- **Worktree-per-agent is now table stakes** (Claude Code shipped native `isolation: worktree`); differentiation moved up-stack.
- **Real differentiator = the closed loop**: output→CI→feed failures back→resolve merge conflicts→clean PR. Most tools just spawn agents and dump conflicts. Loop-closers (Gastown Refinery, Composio, Broccoli) worth real investment.
- **Casualties already**: ⚠ Vibe Kanban (company shut Apr 2026), Terragon + Codegen (both dead Jan 2026). Consolidating faster than growing.

## Tier A — local/worktree session managers
| Tool | Repo | Stars | Status | Verdict |
|---|---|---|---|---|
| Vibe Kanban | BloopAI/vibe-kanban | ~27k | ⚠ company shut Apr 2026, now community Apache-2.0 | historic leader; DON'T build deps unless self-maintain |
| Superset (YC P26) | superset-sh/superset | ~11.9k in ~6mo (highest OSS velocity) | active | most ambitious "100+ agents" but **ELv2 not OSS**, macOS-only, ~5–7 reliable |
| **Claude Squad** | smtg-ai/claude-squad | 7.8k | active v1.0.19 | **safest OSS bet** — Go TUI, AGPL, broadest support, longest track record |
| Conductor (YC S24) | conductor.build (closed) | $22M raised | active | most polished UX, best-funded; closed, macOS-only |
| Gastown | gastownhall/gastown | ~16k | active unstable | Yegge-linked; "Mayor/Pole Cat/Refinery" = most thoughtful OSS design (merge-queue+persistent state); "$100/hr burns real" |
| coder/mux | coder/mux | 1.8k | active v0.27 | bridges local worktrees + remote SSH — rare |
| Nimbalyst (was Crystal) | nimbalyst/nimbalyst | 857 (Crystal had 3.1k) | active | MIT, cross-platform incl iOS |
| dmux | standardagents/dmux | 1.7k | active | most tmux-native, widest roster (11 agents) |
| **Backlog.md** | MrLesk/Backlog.md | 5.8k | active v1.47 | **orthogonal companion** (not runner): Markdown task layer agents read before working; MIT; pair w/ any runner |
- Lower: Parallel Code (733★), Agent of Empires (2.6k), Antfarm (2.5k YAML teams+Ralph), CCManager (1.2k), Canopy (90★ SwiftUI/Apple Container), Zot (259★ 12MB Go `/swarm`).
- Abandoned: uzi (no activity since Jun 2025), Plural (archived Mar 2026).

## Tier B — cloud/background/async platforms
| Tool | Funding | Verdict |
|---|---|---|
| **Factory.ai Droids+Missions** | $220M/$1.5B (Series C Apr 2026) | highest momentum; SDLC-wide, multi-Droid coordination graphs; enterprise lock-in risk |
| **Devin 2.x "Devin manages Devins"** (Cognition) | $1.7B/$26B (Series D May 2026) | coordinator spawns child Devins in separate VMs — most sophisticated parallel arch shipping; price cut 25x ($20/mo+ACUs) |
| OpenAI Codex Cloud | OpenAI | distribution moat (in ChatGPT); Apr 2026 token-billing made cost opaque |
| **Google Jules** | Google | cleanest fire-and-forget PR queue; **CI Fixer closes own loops** (Feb 2026); undersold |
| **GitHub Copilot Coding Agent** | Microsoft | `/fleet` (Apr 2026), Copilot App (Jun 2026 preview); **best ROI if on GitHub** — runs in your Actions/secrets, zero new vendor |
| Tembo | ~$14M | "Zapier for coding agents", agent-agnostic; outgunned by Factory |
| Amp (Sourcegraph) | $225M | code-graph context moat; free tier can't be used in automated pipelines |
| Runtime/runtm (YC P26) | YC | very early (275★); first to frame enterprise governance (RBAC, spend caps) |
- Dead: Terragon (shut Jan 2026), Codegen (acqui-hired ClickUp, deprecated Jan 2026).

## Tier C — isolation/sandbox infra
- Production: **E2B** (12.6k Firecracker), **Modal Sandboxes** (50k+ concurrent, SWE-bench 7min — most battle-tested), **Daytona** (72.4k sub-90ms, backs open-swe), **Vercel Sandbox** (GA Jan 2026, powers Conductor Cloud), **Fly.io Sprites** (Jan 2026, persistent idle-billing — best long-running).
- Novel primitives: **Container-Use (Dagger)** 3.9k MCP-native per-agent containers (⚠ no release since Aug 2025); **Morph Infinibranch** fork live VM mid-exec <250ms (most novel idea, near-zero traction); **Anthropic sandbox-runtime `srt`** 4.4k OS-level (process restriction not VM-grade); **microsandbox** 6.6k libkrun microVMs (OSS E2B-equiv); **Rivet sandbox-agent** 1.4k single HTTP API across 6 agents.
- OSS frameworks: ByteDance DeerFlow 2.0 (71k #1 trending Feb 2026 but general SuperAgent, marketing-inflated), LangChain open-swe (10k in 3mo), mini-swe-agent (5.3k, 100-line, best DIY parallel substrate), Sandcastle by Matt Pocock (6.1k TS).
- ⚠ Skepticism: **Ruflo/claude-flow** (ruvnet) ~60k★ claims 84.8% SWE-bench but audit found ~10 of 300+ MCP tools real, rest JSON stubs — hype theater.

## Ranked: what an expert team should try next
1. **GitHub Copilot Coding Agent + /fleet/App** — if on GitHub, highest ROI-to-effort, zero new vendor, parallel by default. Start this week.
2. **Claude Squad** — safe auditable OSS local runner (AGPL, longest track record).
3. **Devin "manages Devins" or Factory Missions** — genuine frontier of autonomous coordinated parallelism; pilot bounded non-critical first, watch burn.
4. **Backlog.md (+ any runner)** — adopt task-coordination layer regardless; "one task→one agent→one PR" cheapest reliability win, MIT, orthogonal.
5. **Gastown** — study/run most sophisticated OSS architecture if you have maturity; R&D not production.
6. Watch don't deploy: Superset (ELv2+Mac), Morph Infinibranch, Runtime, coder/mux.
7. Avoid/verify: Ruflo (benchmark theater), uzi (stalled), dead deps (Vibe Kanban/Terragon/Codegen).
- Where puck's going: closed-loop CI-fixing > raw spawn count; spec/state-machine constraints (AWS Kiro, Statewright) as counter-bet to pure autonomy; enterprise governance next surface. **Rate-limit management at 5–10 parallel agents — not hardware — is the real ceiling today.**
