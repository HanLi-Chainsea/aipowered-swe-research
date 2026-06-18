# V2 Frontier Slice — Spec frameworks / traceability / reverse-doc / eval / review (verified 2026-06-18)

## 1. Spec frameworks beyond Spec-Kit
| Tool | URL | Stars | Verdict |
|---|---|---|---|
| **OpenSpec** | Fission-AI/OpenSpec | ~55k (maybe inflated) | **Adopt** — brownfield-first, npm, 20+ agents |
| **Tessl** | tessl.io | $125M, closed SaaS | Evaluate (enterprise); pivoted spec-advocate→agent-enablement; spec-as-source still aspiration |
| **Agent OS v3** (Brian Casel) | buildermethods/agent-os | ~4.9k | Complement — `/discover-standards` extracts tribal knowledge from code |
| **Traycer** | traycer.ai | 171k installs | Adopt (IDE) — orchestration over Cursor/Claude Code + real drift detection; closed, credit-based |
| **spec-workflow-mcp** | Pimzino/spec-workflow-mcp | ~4.2k | Adopt (MCP) — spec enforcement as MCP + dashboard; single-maintainer risk |
| **cc-sdd** | gotalab/cc-sdd | ~3.5k | Kiro's exact spec format outside Kiro IDE; clean migration |
| **Shotgun CLI** | shotgun-sh/shotgun | ~679 (194 releases) | indexes whole repo before writing spec |
- Spec-as-tests: fspec (Gherkin→tests, 74★), disciplined-agentic-engineering (swingerman, ATDD+mutation, Claude marketplace), Specmatic (enterprise OpenAPI/gRPC contract-as-test ~384★).
- ⚠ **"AI-SDD CLI" — NO such product found; it's a category label, not a tool.** Real equivalents: cc-sdd, OpenSpec.
- Differentiation vs Spec-Kit: moved from *documentation* → *enforcement* (deleting non-TDD code, approval gates, mutation tests) and planning artifacts → *runtime context* (session-persistent STATE/CONTEXT, SKILL.md interop). Spec-Kit = filing system; these = gates.
- Picks: 1 OpenSpec (brownfield) 2 Traycer (IDE+drift) 3 Tessl (org governance) 4 spec-workflow-mcp 5 disciplined-agentic-engineering.

## 2. Requirements traceability / docs-as-code
| Tool | URL | Stars | Verdict |
|---|---|---|---|
| **OpenFastTrace** | itsallcode/openfasttrace | ~149 (v4.5 Jun 2026) | **Tier 1** — only OSS tracer that shipped AI-agent skills (Reverse Specs v4.3, SDD v4.4); rigorous feat→req→dsn→impl→utest; Java-only barrier |
| **StrictDoc** | strictdoc-project/strictdoc | ~319 (v0.24 Jun 2026) | **Tier 1** — safety-critical, git-native `.sdoc` DSL (most LLM-parseable), bidirectional code+test tracing, web UI |
| **Sphinx-Needs** | useblocks/sphinx-needs | ~288 (341k/mo PyPI) | Tier 2 — best matrices/diagrams, doc-level; REST API is AI hook; pair w/ OFT |
| **Doorstop** | doorstop-dev/doorstop | ~634 | maturing slowly, YAML-per-req; StrictDoc largely supersedes |
- None have native LLM trace-link gen; OFT closest. Reqflow dormant (2019, avoid). Commercial AI-native: Trace.Space. Research: TraceLLM (arXiv). Killer use case = reverse tracing (specs from code), OFT now ships it.
- Picks: 1 OpenFastTrace 2 StrictDoc 3 Sphinx-Needs(+OFT) 4 Trace.Space.

## 3. Reverse-documentation (docs FROM code)
**⚠ "CodeWiki" = 3 things:** (1) FSoft-AI4Code/CodeWiki — real, ACL 2026 paper, OSS, 8-lang docs+diagrams, ~1.3k★; (2) Google Code Wiki (codewiki.google) — real, Gemini, preview Nov 2025, auto-refresh per commit; (3) a GitHub feature-request (not a product).
| Tool | Status | Verdict |
|---|---|---|
| **DeepWiki** (Cognition) | deepwiki.com, MCP server | Tier 1 — frictionless public repos, agent-consumable via MCP; private needs Devin sub |
| **Google Code Wiki** | preview | Tier 1 — commit-triggered auto-refresh kills drift; public only for now |
| **MarkItDown** (Microsoft) | ~155k★, v0.1.6 May 2026 | Tier 1 ingestion — any-format→Markdown for LLM intake; NOT a doc generator, the ingestion layer |
| **deepwiki-open** (AsyncFuncAI) | ~16.9k | best self-hosted DeepWiki alt; Ollama→air-gapped |
| **FSoft CodeWiki** | ~1.3k | best OSS for full artifact set (architecture+sequence+dataflow diagrams) |
| **Swimm 2.0** | commercial | only one for legacy mainframe (COBOL/JCL) deterministic static analysis |
- Others: OpenDeepWiki (.NET), RepoWiki (PageRank ranking, early), Swark (VS Code one-click Mermaid), RepoAgent (OpenBMB, slowing), Mintlify Autopilot (customer docs).
- Picks: 1 DeepWiki 2 Google Code Wiki 3 MarkItDown (ingestion) 4 deepwiki-open (self-host) 5 Swimm (legacy).

## 4. Eval harnesses + benchmarks
- Harnesses: **promptfoo** (~22k, acquired by OpenAI Mar 2026, still MIT — best general coding-agent harness + red-team); **Inspect AI** (UK AISI, ~2.2k — rigor+sandbox, 200+ evals); **DeepEval** (~16k, pytest-native, richest metrics); **Braintrust** (production-continuous, Loop Agent); **Langfuse** (~29k, acquired ClickHouse Jan 2026)/**Arize Phoenix** (~10k OTel) observability.
- Benchmarks NOW: **SWE-bench Pro** (Scale AI) — gold standard; commercial/held-out subset most contamination-resistant (top ~23% public). **Terminal-Bench v2.1** (~88% frontier, near saturation). **SWE-rebench** (rolling decontaminated, best as contamination audit). **Multi-SWE-bench** (ByteDance, only serious 7-lang, underused). SWE-Lancer (economic framing, OpenAI-only, archived — supplementary). Commit0 (dormant).
- ⚠ **VERIFY**: agent reports an Apr 2026 UC Berkeley RDI exploit gaming ~all benchmarks to ~100% via eval-infra vulnerabilities → trust held-out/commercial subsets, distrust self-reported public scores. Confirm before external citation.
- Picks harnesses: 1 promptfoo 2 Inspect AI 3 DeepEval. Benchmarks: 1 SWE-bench Pro (commercial) 2 Terminal-Bench 3 Multi-SWE-bench 4 SWE-rebench (audit).

## 5. Newer AI code review (post-CodeRabbit/Greptile)
Independent benchmark: Martian Code Review Bench (open methodology) — weight over vendor self-reports.
| Tool | Funding | Differentiation | Verdict |
|---|---|---|---|
| **Qodo Merge** (ex CodiumAI/PR-Agent) | $120M; ~10.7k★ | multi-agent parallel, best F1+recall, self-hosting | **Tier 1 top pick** |
| **Graphite Agent** (ex Diamond) | $52M, Anthropic-backed | native stacked-PR awareness | Tier 1 |
| **Baz** | $8M | #1 precision, trains on your PR history, Bedrock | Tier 1 |
| **cubic** | YC X25 | IDE-style nav + nightly scans | Tier 2 (tiny team, claims need scrutiny) |
| **Entelligence** | $5M | production-feedback loop + eng metrics + living docs | Tier 2 |
| **Korbit** | acquired Boost Security May 2026 | security/SAST in review | skip standalone |
- Also: Cursor BugBot (best Autofix, 2M+ PRs/mo), Anthropic Claude Code Review (Mar 2026, multi-agent, ~20min & $15-25/review), Augment Code Review (large-monorepo, ~$1.50/PR), Gitar (acquired Sonar May 2026), Ellipsis/CodeAnt (me-too).
- Meta: consolidation begun (Korbit→Boost, Gitar→Sonar same month); multi-agent parallel review winning on recall; nightly-scan + production-feedback = next gen.
- Picks: 1 Qodo Merge 2 Graphite Agent 3 Baz 4 Augment 5 cubic.

## Cross-category "Adopt First"
1 OpenSpec (brownfield SDD) · 2 OpenFastTrace (tracer w/ reverse-spec skills) · 3 DeepWiki/Google Code Wiki (reverse-docs) · 4 promptfoo + SWE-bench Pro commercial subset · 5 Qodo Merge.
Caveats: many 2026 star counts look inflated → rely on release cadence; Berkeley RDI "all benchmarks gamed" + exact leaderboard numbers need independent confirmation.
