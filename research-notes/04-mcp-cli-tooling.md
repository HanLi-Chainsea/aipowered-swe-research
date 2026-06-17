# Research Slice 4 — CLI Coding Agents & MCP Ecosystem (observed 2026-06-18)

## CLI Coding Agents (ranked by usefulness)
| Rank | Tool | Repo | Stars | License | Value | Adopt |
|---|---|---|---|---|---|---|
| 1 | Claude Code | anthropics/claude-code | 132,994 | Proprietary | Most capable agent + deepest customization (CLAUDE.md, Skills, slash cmds, subagents, hooks, MCP). Opus 4.8 ~88.6% SWE-bench Verified | YES |
| 2 | opencode | sst/opencode (→anomalyco) | 175,606 | MIT | Open, provider-agnostic (75+ providers), client/server (survives SSH drop), LSP diagnostics | YES |
| 3 | Gemini CLI | google-gemini/gemini-cli | 105,352 | Apache-2.0 | 1M-token context, generous free tier; ~76% SWE-bench | YES |
| 4 | Codex CLI | openai/codex | 91,708 | Apache-2.0 | Best native GitHub integration, intent-driven; ~85% SWE-bench; AGENTS.md | YES |
| 5 | Cline | cline/cline | 63,439 | Apache-2.0 | Step-level human approval; MCP marketplace; .clinerules (IDE ext, not CLI) | YES |
| 6 | Goose | block/goose (→aaif-goose) | 49,671 | Apache-2.0 | Vendor-neutral, donated to Linux Foundation Agentic AI Foundation 2026; 70+ MCP extensions | YES/TRIAL |
| 7 | Aider | Aider-AI/aider | 46,377 | Apache-2.0 | Git-native multi-file edits, tree-sitter repomap; NO MCP; no tagged release since ~Aug 2025 (slowing) | TRIAL |
| 8 | Continue | continuedev/continue | 33,821 | Apache-2.0 | Customizable IDE assistant, control>autonomy | TRIAL |

## MCP (Model Context Protocol)
- Open standard, created by Anthropic Nov 2024; donated to Linux Foundation Agentic AI Foundation Dec 2025 (founding: Block, OpenAI, AWS, Google, Microsoft). "USB-C for AI tools."
- Adoption: OpenAI (Agents SDK + ChatGPT, Mar 2025), Google DeepMind (Gemini), Microsoft (Copilot Studio + Win11 preview, Build 2025). ~97M monthly SDK downloads, 10,000+ active servers (Anthropic, Dec 2025).
- Spec repo: modelcontextprotocol/modelcontextprotocol — 8,415★. Servers repo: modelcontextprotocol/servers — 87,376★.

### MCP servers (ranked)
| Rank | Server | Repo | Stars | License | Value |
|---|---|---|---|---|---|
| 1 | Context7 | upstash/context7 | 57,560 | MIT | Live, version-correct library docs in-prompt; `use context7`; `npx -y @upstash/context7-mcp` |
| 2 | GitHub MCP | github/github-mcp-server | 30,766 | MIT | Official full repo management, zero-setup remote |
| 3 | Playwright MCP | microsoft/playwright-mcp | 34,039 | Apache-2.0 | Real-browser automation, local, no creds |
| 4 | Chrome DevTools MCP | ChromeDevTools/chrome-devtools-mcp | 43,859 | Apache-2.0 | Web debug, Lighthouse/perf/network/console |
| 5 | Reference servers (fs/git/fetch/memory) | modelcontextprotocol/servers | 87,376 | — | Official building blocks |
| 6 | Supabase MCP | supabase/mcp | 2,740 | Apache-2.0 | DB/auth/schema/edge fns (if Supabase) |

- Directory: punkpeye/awesome-mcp-servers — 89,352★. Official MCP Registry: modelcontextprotocol/registry — 6,937★ (PREVIEW since Sep 8 2025, ~2,000 entries — WATCH).
- Lean starter stack: **Context7 + GitHub MCP + Playwright** (+ Chrome DevTools for web, + Supabase if used) ≈ 80% of agentic workflows.

## Spec/PRD tooling (cross-ref slice 1/3)
- GitHub Spec Kit — github/spec-kit — 113,092★ MIT (official SDD; Claude Code/Copilot/Cursor/Gemini; MCP-usable in Cursor). Dominant SDD tool.
- BMAD-METHOD — bmad-code-org/BMAD-METHOD — 49,270★ (full-SDLC multi-agent: PM/Architect/Dev/QA + "constitution").
- OpenSpec — cited as lighter 3rd framework — WATCH.

## Data caveats
- Org renames (redirects, stars preserved): sst/opencode→anomalyco/opencode, block/goose→aaif-goose/goose, supabase-community/supabase-mcp→supabase/mcp, paul-gauthier/aider→Aider-AI/aider.
- Avoid stale opencode-ai/opencode (~13k★, different/abandoned).

Sources: live GitHub REST API (stars/licenses); Wikipedia MCP; thenewstack.io; blog.modelcontextprotocol.io; dev.to; firecrawl.dev; builder.io; tembo.io; developer.microsoft.com; reenbit.com; augmentcode.com; marktechpost.com.
