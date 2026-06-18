# V2 Frontier Slice — New CLI agents & emerging protocols (verified 2026-06-18)
Excludes known: Claude Code, Codex CLI, Gemini CLI, opencode, Aider.

## A. Rising CLI / terminal agents
### Tier 1 (highest momentum / most novel)
- **Pi** — earendil-works/pi (ex badlogic/pi-mono). Launched 2025-11-30 (Mario Zechner), boosted Jan 2026 by Ronacher. ~63.6k★ in ~3mo (explosive). Beta v0.79. Minimal harness, sub-1,000-token system prompt, "lazy skills" load only when invoked; self-extending (writes own tools). Verdict TRIAL (study architecture).
- **Goose** — aaif-goose/goose (ex block/goose). Block, Jan 2025; donated to LF Agentic AI Foundation Dec 2025. ~49.7k★ (near-doubling 6mo). Production v1.38, Rust, 70+ MCP extensions, 350+ contributors, 15+ providers, CLI+desktop. Verdict **ADOPT** — most mature open general-purpose terminal agent.
- **Crush** — charmbracelet/crush. Jul 2025 (Charm). ~25.4k★ (doubled <1yr). Beta v0.77, Go, LSP, multi-model mid-session, MCP. Best UX. Verdict TRIAL.

### Tier 2
- **Amp** — ampcode.com (Amp Inc., ex-Sourcegraph). Preview May 2025; spun out independent (profitable) Dec 2 2025. Closed-source. Token-unconstrained; "Oracle" 2nd-model critic; "Librarian" cross-repo search; zero-markup PAYG. Verdict **ADOPT** (closed-source caveat).
- **Forge** — antinomyhq/forgecode. Jan 2025. ~7.4k★ in ~5mo (fastest-growing cohort), 365 releases, v2.13 (2026-06-17). Rust, 300+ models, Apache-2.0. 3 modes (TUI/one-shot/ZSH colon-cmd). Verdict ADOPT.
- **cmux** — manaflow-ai/cmux (YC). Feb 2026, #2 HN. ~22.3k★ in ~4mo. AGPL-3.0, libghostty GPU terminal. Agent-native terminal: hooks for Claude Code/Codex/Goose/Amp, scriptable browser w/ a11y-tree, waiting-state notifications. Verdict TRIAL (best macOS agent terminal host).
- **Superset** — superset-sh/superset (YC P26). HN Dec 2025; PH #1 Feb 27 2026. ~11.9k★ in <3mo. First dedicated multi-agent orchestration IDE — 10+ CLI agents parallel across isolated worktrees w/ review/diff. Verdict TRIAL.

### Tier 3 (watch)
- **Kilo Code CLI** — Kilo-Org/kilocode. CLI 1.0 Feb 2026, ~19.9k★, $8M seed, 500+ models zero-markup, SSH-first. WATCH.
- **Auggie** (Augment) — augmentcode/auggie. Jul 2025, only 233★ (thin wrapper, proprietary Context Engine) but **#1 SWE-bench Pro 51.8%** at identical model conditions. TRIAL for large monorepos/CI.
- **Droid CLI** (Factory) — factory.ai. May 2025, $150M Series C. Cross-surface session persistence. WATCH/TRIAL (enterprise).
- **RA.Aid** — ai-christianson/RA.Aid. Nov 2024, ~2.2k★, research→plan→implement. TRIAL (Python).
- **Kiro CLI** (AWS) — GA 2026-05-07 as Amazon Q Developer replacement. Spec-driven, Firecracker microVMs, closed. WATCH (mandatory AWS-native).
- **gptme** — gptme/gptme. 2023 but strong 2025-26 momentum, ~4.3k★, persistent-autonomous architecture. WATCH.
- **octofriend** — synthetic-lab/octofriend. Aug 2025, ~983★, cheap LoRA "autofix" for diff/JSON errors. WATCH.
### Exclusions
- **Plandex** ~15.5k★ but cloud shut Oct 2025, founder left, no release since Jul 2025 — caution.
- **Kombai** real & strong for frontend but NOT a CLI (VS Code/Cursor ext).
- Macro signal: parallel multi-agent orchestration (Superset, cmux, Supacode) fastest-growing sub-category early 2026; expect consolidation.

## B. Emerging protocols (ALL REAL, none vaporware; complementary to MCP)
| Standard | Layer | Backing | Maturity |
|---|---|---|---|
| **A2A** Agent2Agent | agent↔agent | Linux Foundation, 8-vendor TSC | **v1.0 stable Jan 2026** (strongest bet; on Azure AI Foundry, Bedrock; IBM merged its protocol in) |
| **ACP** Agent Client Protocol | agent↔editor | Zed + JetBrains | schema v1.13, registry live Jan 2026 ("LSP for coding agents", 40+ agents) |
| **AG-UI** | agent↔frontend | CopilotKit ($27M A) | pre-v1.0, active |
| **MCP Apps** (SEP-1865) | tool→UI in chat | Anthropic+OpenAI+7 | v1.7, launched 2026-01-26 |
| **MCP-UI** (idosal) | ref SDK for MCP Apps | community | v7.x |
| **AGENTS.md** | repo context | LF/AAIF | 60k+ repos, 28+ tools (de-facto). ⚠ Claude Code reads CLAUDE.md NOT AGENTS.md natively → pattern: AGENTS.md as source, CLAUDE.md @import/symlink |
| **Agent Skills/SKILL.md** | portable capability | Anthropic→AAIF open std (2025-12-18) | ~40 tools (Codex/Copilot/Cursor/Gemini CLI/Goose/Kiro), `gh skill` CLI |
| **llms.txt** | site→LLM summary | community (J. Howard) | real but early (~10% of 300k domains), no proven SEO impact |
- Convergence: MCP, AGENTS.md, Goose, SKILL.md all under **Agentic AI Foundation (LF, formed 2025-12-09, ~190 members by Jun 2026)** = de-facto agentic standards body.

## C. Marketplaces & registries
- **Claude Code plugins**: 3 official marketplaces — claude-plugins-official (~30.3k★, ~101 plugins by Mar 2026, auto-on), claude-plugins-community (security-scanned, opt-in), knowledge-work-plugins. Enterprise private marketplaces Feb 2026. A plugin bundles skills+MCP+LSP+slash cmds+hooks.
- **Skill registries**: anthropics/skills (~152k★ ref repo) and **Vercel skills.sh** (2026-01-20, ~670k skills, npm-style, telemetry-ranked, Snyk partner). Tension: zero-curation volume vs curated quality.
- **MCP registry**: official registry.modelcontextprotocol.io (preview Sep 2025, ~9.6k canonical) now a metaregistry feeding Glama (~37k), PulseMCP (~18.5k human-reviewed), mcp.so (~20k), Smithery (~7.3k hosted).

## Bottom line
Rising CLI to trial (ranked): 1 Goose (adopt) · 2 Amp (adopt) · 3 Forge (adopt) · 4 Crush · 5 cmux · 6 Superset · 7 Pi · 8 Auggie. Protocols by solidity: A2A > AGENTS.md > SKILL.md ≈ ACP ≈ MCP Apps > AG-UI > llms.txt. No vaporware.
