# V2 Frontier Slice — Context engineering, code retrieval, agent memory (verified 2026-06-18)
Excludes baseline: Claude Code, Cursor, MCP, Context7.

## 1. Repo-to-prompt packers
| Tool | Repo | Date | Stars | One-liner |
|---|---|---|---|---|
| **Repomix** | yamadashy/repomix | v1.14.1 May 2026 | ~26.4k, 255k npm dl/mo | De facto packer; tree-sitter `--compress`, Secretlint, MCP mode |
| **Headroom** | chopratejas/headroom | v0.26 Jun 2026 | ~31.6k in ~5mo (#2 trending) | Compression *middleware* (60–95% reduction, reversible retrieval) — category anomaly, highest velocity |
| **Gitingest** | coderamp-labs/gitingest | Jul 2025 | ~14.9k | swap hub→ingest in GitHub URL; zero-install digest |
| **code2prompt** | mufeedvh/code2prompt | v4.2 Dec 2025 | ~7.4k | Rust, Handlebars templates + git diff + MCP |
| **files-to-prompt** | simonw/files-to-prompt | v0.6 Feb 2026 | ~2.8k | UNIX-minimal, Claude XML, pipes into `llm` |
| **Yek** | mohsen1/yek | Jun 2026 | ~2.5k | Rust ~230x faster than Repomix; git-recency ranking |
| **jCodeMunch MCP** | jgravelle/jcodemunch-mcp | Jun 2026 | ~1.9k | indexed symbol retrieval, ~95% token cut |
- Why > naive: tree-sitter body-stripping (keep signatures/types) 50–70% cut now table stakes; token-budget aware; secret scanning; recency ordering.
- Verdict: Repomix safe default (`npx repomix --compress`); Gitingest best no-install; Yek for CI/monorepo speed; **Headroom** = semantic compression layer in inference loop (strongest velocity in whole report).

## 2. Semantic/LSP/AST retrieval (MCP)
| Tool | Repo | Date | Stars | Philosophy |
|---|---|---|---|---|
| **Serena** | oraios/serena | v1.0 Apr 2026 | ~25.5k | LSP/symbol-level; MS/GitHub-sponsored — top single pick |
| **claude-context** (Zilliz) | zilliztech/claude-context | 2026 | ~11.9k | hybrid BM25+vector, Milvus, Merkle re-index |
| **codebase-memory-mcp** | DeusData/codebase-memory-mcp | Feb 2026 | ~5.3k (900 in 4wk) | single C binary, 158-lang knowledge graph, arXiv paper — most impressive newcomer |
| **Semble** | MinishLab/semble | Jun 2026 | ~5.2k | CPU-only, no API key, ~250ms index, ~98% token cut |
| **CodeGraphContext** | CodeGraphContext/... | May 2026 | ~3.8k | property graph (Neo4j/Kuzu), call-chain & taint |
| **Probe** | probelabs/probe | Jun 2026 | ~636 | ripgrep+tree-sitter, no index, returns whole functions |
| **ast-grep MCP** | ast-grep/ast-grep-mcp | active Jun 2026 | ~422 | structural YAML pattern matching for refactors |
- Naming collision: bgauryy/octocode (~864★, slowing) ≠ Muvon/octocode.
- Why > naive: symbol/LSP retrieval = compiler-accurate, zero-hallucination, token cost ∝ symbol not file; graph tools answer blast-radius/dead-code/taint.
- Verdict: Serena top pick for large polyglot; pair w/ Semble (zero-config semantic) + ast-grep MCP (structural refactor); codebase-memory-mcp pilot now.

## 3. Agent long-term memory
| Tool | Repo | Stars | Angle |
|---|---|---|---|
| **Mem0** | mem0ai/mem0 | ~58.8k | universal layer, cloud MCP, LoCoMo 91.6 — best-validated, start here |
| **Graphiti/Zep** | getzep/graphiti | ~27.6k | bi-temporal KG (facts w/ validity windows) — when facts change over time |
| **Letta** (ex-MemGPT) | letta-ai/letta | ~23.4k | stateful agent platform; Letta Code #1 OSS Terminal-Bench |
| **Cognee** | topoteretes/cognee | ~17.9k | self-hosted KG; remember/recall/forget/improve |
| **Memori** | GibsonAI/Memori | ~15.3k | captures execution traces not just dialogue — watch |
| **MemOS** | MemTensor/MemOS | ~9.9k | OS-metaphor L1/L2/L3 memory hierarchy |
| **ByteRover/Cipher** | campfirein/byterover-cli | ~4.9k | team-shared coding memory, dashboard (ELv2) |
| **Basic Memory** | basicmachines-co/basic-memory | ~3.3k | plain Markdown as KG, Obsidian-compatible |
| **claude-mem** | thedotmack/claude-mem | ~83k *(VERIFY anomalous)* | Claude Code plugin auto session capture+compress |
- ⚠ Self-reported/unreplicated: agentmemory 95.2%, Cipher 96.1%. claude-mem 83k★ anomalous.
- Why > naive: persistent dedup recall, temporal fact invalidation (Graphiti), execution-trace replay (Memori) vs re-pasting (~19.5M tokens/yr/agent naive).
- Verdict: start Mem0; add Graphiti/Zep for temporal; watch Memori.

## 4. 2026 context-management techniques (patterns)
1. Server-side compaction (`compact_20260112`, custom instructions — name must-keep artifacts).
2. Tool-result/thinking clearing (`clear_tool_uses_20250919`/`clear_thinking_20251015`, `clear_at_least` preserves cache).
3. Subagent context isolation (~90% lift breadth tasks at ~15× tokens; writes single-threaded, parallelize readers only).
4. Skills progressive disclosure (~100 tokens metadata; description = intent classifier).
5. Just-in-time retrieval + Tool RAG (Red Hat tool selection 13%→43%; Cursor 46.9% token cut lazy MCP schemas).
6. KV-cache-aware prompting ("Don't Break the Cache" arXiv:2601.06007; stable prefix first, dynamic last; 41–80% cost cut; no timestamps/IDs in system prompt).
7. Filesystem/external-memory offload (append-only event log, retain errors, drop tool outputs after acting).
8. Context-rot awareness (Chroma Jul 2025; all 18 models degrade w/ length; recency dominates >50% fullness; dense docs can underperform terse bullets).
9. Multi-context harness w/ resets (handoff artifacts + git boundaries; generator-evaluator ~2 bugs/PR).
10. Codified context / three-tier living docs (arXiv:2602.20478: hot constitution + trigger-table specialists + cold store; trigger-table glob→doc map immediately adoptable).

## Ranked context-engineering stack upgrade
1. **Serena MCP** (symbol-level nav) — highest-leverage install.
2. **Cache-aware prompting + server-side compaction** (config-only, biggest cost/quality win for discipline).
3. **Semble** (semantic search, 2-min, no API key, ~98% token cut).
4. **Mem0** (persistent memory, cloud free tier; → Graphiti/Zep for temporal).
5. **Skills + trigger-table CLAUDE.md** (progressive disclosure, glob→doc routing).
6. **Subagent isolation for breadth/review** (single-threaded writes).
7. **Repomix `--compress`** for one-shot handoffs; **Headroom** if loop emits large tool outputs.

## 3 most underrated
1. **Headroom** — semantic compression middleware w/ reversible retrieval; highest ROI for agentic loops w/ big tool outputs.
2. **codebase-memory-mcp** — single dep-free binary, 158 langs, arXiv-backed, fastest 4-week ramp.
3. **ast-grep MCP** — irreplaceable for structural refactors & lint-rule authoring; pair with semantic retriever.
Honorable: mcpls (lean Rust LSP→MCP, call hierarchy).
