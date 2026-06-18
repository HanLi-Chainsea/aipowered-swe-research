# Research Slice 7 — File-Driven AI Requirements Pipeline (verified 2026-06-18)

User prompt direction: PRD/SRS/FRD/SAD/SAS/SDD/TRD/TDD/Test Plan generation via MCP servers, CLI scaffolding, document conversion, workflow visualization, repository documentation, and traceability tools. The important correction is that "PRD generator" alone is now too shallow. For a team that has already spent a year in this direction, the useful frontier is a **versioned requirements control plane**: machine-consumable specs, trace links, CI validation, agent context packaging, reverse documentation from code, and security-scoped MCP/tool access.

## Executive takeaway

The 2026 pattern is not "find another PRD MCP server." It is:

1. **Spec authoring layer**: GitHub Spec Kit, Kiro, BMAD, Claude/Codex skills.
2. **Document ingestion layer**: MarkItDown / Azure Content Understanding for legacy Office/PDF into Markdown.
3. **Traceability layer**: StrictDoc, Doorstop, OpenFastTrace, Gherkin/OpenAPI/ADR IDs.
4. **Agent execution layer**: Claude Code / Codex / Gemini CLI consuming the above as governed context.
5. **CI/eval layer**: lint requirements, trace missing links, run generated/handwritten tests, and record agent output quality.

In short: **PRD -> SRS -> SDD -> tasks is not enough; PRD/SRS IDs must survive into tests, issues, commits, traces, and agent context.**

## Naming map: search beyond PRD/SRS/SDD

Many relevant tools do not say "PRD" or "SRS". Search across product, business, functional, architecture, technical, and test naming:

| Abbrev. | Full name | Layer | Search terms to include |
|---|---|---|---|
| BRD | Business Requirements Document | Business why / business rules | business requirements, business spec, business rules |
| MRD | Market Requirements Document | Market/customer context | market requirements, personas, competitive requirements |
| PRD | Product Requirements Document | Product what | product requirements, user stories, acceptance criteria |
| FRD / FRS | Functional Requirements Document / Spec | Functional what exactly | functional requirements, feature spec, behavior spec |
| NFR | Non-Functional Requirements | Quality constraints | performance, security, reliability, compliance |
| SRS / SyRS | Software / System Requirements Specification | System what + constraints | IEEE 29148, shall statements, EARS |
| SAD / SAS / SA | Software Architecture Document / Specification | Architecture how / structure | architecture doc, architecture spec, C4, arc42, Structurizr |
| SDD | Software Design Document | Detailed design how | design doc, technical design, detailed design |
| TDD / TDS | Technical Design Document / Technical Design Spec | Implementation design | tech design, technical spec |
| TRD / TRS | Technical Requirements Document / Spec | Technical constraints | technical requirements, platform constraints |
| TP / TPD | Test Plan / Test Plan Document | Verification strategy | test plan, QA plan, verification plan |
| TDD | Test Design Document or Test-Driven Development | Test design or method | test design, test cases, red-green-refactor |
| RTM | Requirements Traceability Matrix | Governance | trace matrix, traceability, coverage |
| ADR | Architecture Decision Record | Decision memory | architecture decision, design rationale |

Implication: the report should frame the pipeline as **BRD/PRD -> FRD/SRS -> SAD/SAS/SDD/TDD/ADR -> TP/test cases -> RTM**, while noting that vendors and tools overload "TDD" and "SDD".

## Verification of pasted candidates

| Candidate from prompt | Verification result | Recommendation |
|---|---|---|
| AI-SDD CLI / `ai-sdd` npm | Verified via official docs and libraries.io. Produces `requirements.md`, `design.md`, `tasks.md`; supports Claude Code, Cursor, Gemini CLI, Codex CLI, Copilot, Qwen Code, Windsurf; commands include `/sdd:spec-init`, requirements, design, tasks, implementation, steering, gap/design validation. | **ADOPT/TRIAL** for low-friction SDD workflow in agent editors; lighter than Spec Kit, less proven as governance layer. |
| SDD Framework MCP Server (`akercito/sdd-framework`) | Verified via LobeHub MCP page. Python, MIT, v1.7.0, local MCP. Strong features: spec linting, dependency graph, impact analysis, wave execution, coverage tracking, traceability, orphan detection, CI checks. | **TRIAL/ADOPT for governance**; potentially more interesting than simple generators because it checks traces and CI quality. |
| repodoc-ai.dev | Verified SaaS. Public GitHub repo URL -> BRD, TRD, Test Strategy, README; export PDF/Markdown; claims free/no setup/5-minute generation. | **WATCH/TRIAL** for public-repo reverse documentation; SaaS/security review required before private code. |
| FSoft-AI4Code/CodeWiki | Verified GitHub + ACL 2026. Generates architecture-aware repository docs, Mermaid architecture/data-flow/sequence diagrams; supports Python, Java, JS/TS, C/C++/C#, Kotlin. | **ADOPT/TRIAL** as strongest brownfield SAD/SDD bootstrapper. |
| OpenBMB/RepoAgent | Verified GitHub + arXiv 2024. Repo-level doc generation/maintenance, ~990 stars, Apache-2.0, tests. | **TRIAL** for continuous documentation; watch release recency/noisy diffs. |
| divar-ir/ai-doc-gen | Verified GitHub. Multi-agent analysis, GitLab integration, concurrent processing, OpenAI-compatible models, Langfuse/OpenTelemetry; ~729 stars. | **TRIAL** for GitLab-heavy teams and onboarding docs; less directly about formal SRS/SDD traceability. |
| MooncoonDev/AI-Powered-SRS-Workflow-Generation | Verified GitHub. SRS PDF -> workflow graph DOT; 0 stars, 34 commits, requires powerful Nvidia GPU; research/prototype style. | **WATCH/RESEARCH ONLY**; useful idea for SRS visualization, not production pipeline core. |
| Saml1211/PRD-MCP-Server | Verified GitHub. MIT, ~35 stars, `npx -y prd-creator-mcp`; tools include PRD generation, validation, templates, provider config, MCP integrations. | **TRIAL ONLY** for generic PRD MCP; small project, narrow scope. |
| AINative-Studio/ainative-prd-mcp | Verified via `git ls-remote` and shallow clone. MIT, npm package v1.1.0, Node >=18. Provides 23 MCP tools: generation, templates, validation, ZeroDB memory/search/history, platform discovery, skills. | **TRIAL if AINative/ZeroDB is acceptable**; strong memory/versioning story but platform-coupled. |
| MCP Market AI PRD Generator Skill | No stable source found. | Avoid in report, or mention as unverifiable marketplace item. |
| LLM -> Spring Boot PRD CLI | No matching public GitHub repo found. | Do not recommend; "PRD to framework scaffold" is too narrow and brittle anyway. |

This matters because a modern report should not reward tools for sounding aligned with the theme. Use a verification bar: public repo or official docs, recent release/commit, license, CI/test evidence, and clear artifacts. After direct URLs were provided, several candidates moved from "unverified" into "trial" or "watch"; only AI-SDD CLI and SDD Framework materially affect the recommended SDD workflow.

## Better evaluation criteria than stars

Stars are only a weak "awareness" signal. For AI requirements tooling, score each tool across:

| Signal | Why it matters |
|---|---|
| Recent releases / commits | Prevents adopting abandoned prompt packs. |
| Machine-readable artifacts | Markdown alone is readable; IDs, YAML, SDoc, OpenAPI, Gherkin, and trace markers are governable. |
| Traceability support | Must link requirement -> design -> task -> test -> code/commit. |
| Agent integration | Claude/Codex/Cursor/Gemini compatibility, skills/slash commands, MCP hooks. |
| CI fit | Can the tool fail a build when requirements or traces are stale? |
| Security posture | MCP/tool use needs allowlists, least privilege, audit logs, and prompt-injection awareness. |
| Brownfield fit | Ability to ingest existing docs/code and avoid greenfield-only hallucination. |
| Cost of ceremony | Heavy frameworks are useful only if the team can sustain the review load. |

## Tool radar

### 1. GitHub Spec Kit — adopt as the spec workflow backbone

Spec Kit is still the strongest general-purpose SDD backbone, but the fresher angle is its **extensions/presets** model and `taskstoissues` command, not the basic `/speckit.specify -> plan -> tasks` story. It now supports 30+ coding-agent integrations, slash commands or skills mode, project-local overrides, community extensions, and presets for compliance/security/domain terminology.

Best use:
- Greenfield or bounded brownfield feature.
- Team wants agent-agnostic SRS/SDD/tasks.
- Build custom presets for company PRD/SRS terminology and Definition of Ready.

Risk:
- Pre-1.0 / fast-moving.
- Brownfield grounding still needs explicit repository probes and validation hooks.

### 2. Kiro Specs — watch/adopt for AWS-heavy teams

Kiro's spec workflow formalizes three files: `requirements.md`/`bugfix.md`, `design.md`, and `tasks.md`. It explicitly supports user stories, acceptance criteria, architecture/sequence diagrams, and trackable implementation tasks.

Best use:
- Teams that want a managed IDE workflow and EARS-like acceptance criteria.
- Product/engineering collaboration around discrete spec files.

Risk:
- Proprietary ecosystem and credit/pricing constraints.
- Less portable than plain repo-native Spec Kit.

### 3. BMAD-METHOD — use for deep planning, not lightweight PRDs

BMAD is valuable because it creates a full lifecycle with specialist roles, planning depth that adapts by project size, and structured agile workflows. Its value is not "PRD generator"; it is the multi-agent planning process and story sharding.

Best use:
- High-ambiguity products, new modules, or major rewrites.
- You can afford human architecture review and token/time overhead.

Risk:
- Heavy ceremony.
- Error propagation if agent-generated artifacts are accepted without review.

### 4. Microsoft MarkItDown — adopt for legacy document ingestion

MarkItDown is the most practical bridge from enterprise Word/Excel/PDF/PPT into LLM-consumable Markdown. It supports Office files, PDF, images/OCR, audio, HTML, CSV/JSON/XML, ZIP, YouTube URLs, and Azure Content Understanding for richer layout/field extraction. It also documents an important security caveat: it runs with the current process's I/O privileges.

Best use:
- Convert historical SRS/SDD/SOP/Excel requirements to Markdown.
- Preprocess documents before feeding into Spec Kit, BMAD, Claude/Codex skills, or a RAG index.

Risk:
- Not a high-fidelity human publishing converter.
- Must sandbox untrusted documents.

### 5. AI-SDD CLI — trial/adopt for low-friction agent-editor SDD

AI-SDD CLI is a Node/npx workflow that installs SDD slash commands into major AI coding agents. The official docs describe a structured path: `/sdd:spec-init`, `/sdd:spec-requirements`, `/sdd:spec-design`, `/sdd:spec-tasks`, `/sdd:spec-impl`; brownfield support includes `/sdd:steering`, `validate-gap`, and `validate-design`. Generated artifacts are `requirements.md` in EARS style, `design.md` with Mermaid architecture diagrams, and `tasks.md` with dependencies.

Best use:
- Teams already working in Claude Code, Cursor, Gemini CLI, Codex CLI, Copilot, Qwen Code, or Windsurf.
- Low-friction feature specs where Spec Kit feels too heavy.
- Pilots that need a visible Requirements -> Design -> Tasks -> Implementation flow.

Risk:
- Younger/smaller ecosystem than GitHub Spec Kit.
- Needs repository-level validation and trace checks if used in serious brownfield work.
- The official page is product documentation; require a repo/package audit before enterprise rollout.

### 6. SDD Framework MCP — trial/adopt for traceability governance

SDD Framework (`akercito/sdd-framework`) is the most governance-oriented new candidate. LobeHub lists it as a local Python MCP server, MIT, v1.7.0, with optional MCP support. Its feature set includes spec templates, spec linting, dependency graphs, impact analysis, wave execution, task decomposition, coverage tracking, requirement traceability, orphan detection, metrics/logging, and CI checks.

Best use:
- Teams that want SDD artifacts to be checked, not just generated.
- CI pipelines that should fail on weak specs, missing traces, or orphaned code.
- Internal platform teams building a "spec control plane."

Risk:
- LobeHub marks the MCP listing "Unvalidated"; validate source, package, and security before production.
- Python/GitLab/GitHub installation paths are mixed in public docs; pin a reviewed source.

### 7. StrictDoc — adopt for docs-as-code requirements management

StrictDoc has low stars but strong fit: open-source technical documentation and requirements management, `pip install strictdoc`, `.sdoc` requirements with UIDs, static HTML export, and a local server. It had a recent release on 2026-06-15, which is a better adoption signal than stars.

Best use:
- Regulated-ish or serious engineering teams that need requirement UIDs and reviewable docs.
- The source of truth should remain in Git.

Risk:
- Smaller ecosystem.
- Requires the team to accept a stricter document syntax.

### 8. Doorstop — adopt/trial for Git-native requirement trees

Doorstop stores linkable items such as requirements and test cases as YAML files in version control. It validates traceability and publishes documents. This is very compatible with PR review as requirements review.

Best use:
- Teams that want requirement/test items as small YAML files.
- Strong Git diff/review culture.

Risk:
- LGPLv3 may matter for some organizations.
- Less "AI-native"; needs wrapper prompts/scripts for agent usage.

### 9. OpenFastTrace — adopt/trial for CI trace validation

OpenFastTrace is a requirement tracing suite. Its core value is build-process trace checking: verify that planned requirements are implemented and detect obsolete product parts. It can run via CLI/JAR and Maven/Gradle plugins.

Best use:
- JVM/Spring teams and CI-heavy teams.
- Convert requirement traceability from a spreadsheet into a build gate.

Risk:
- Java-centric runtime and conventions.
- Needs disciplined markers in docs/code/tests.

### 10. CodeWiki — adopt/trial for reverse SAD/SDD on large codebases

CodeWiki is verified and genuinely interesting. The arXiv paper was accepted at ACL 2026; the GitHub repo is `FSoft-AI4Code/CodeWiki`, MIT, about 1.3k stars. It is not a PRD/SRS authoring tool; it is a **repository-level documentation generator** that can produce architecture-aware docs, Mermaid architecture/data-flow/sequence diagrams, and module-level explanations across Python, Java, JavaScript, TypeScript, C, C++, C#, and Kotlin. The paper reports 68.79% quality score vs a DeepWiki baseline at 64.06%.

Best use:
- Existing large codebases where SAD/SDD is missing or stale.
- Architecture discovery before writing new SRS/SDD.
- Generate an initial architecture map, then have humans turn it into reviewed SAD/ADR/SDD.

Risk:
- It is code-to-docs, not requirements-to-code.
- Stronger on high-level languages than systems languages in its own results.
- Generated diagrams still require human architecture review.

### 11. RepoAgent — trial for continuous repository documentation

RepoAgent is verified: `OpenBMB/RepoAgent`, Apache-2.0, about 990 stars, arXiv 2024. It focuses on generating, maintaining, and updating repository documentation. Its README emphasizes git change detection, AST analysis, bidirectional invocation relationships, Markdown replacement based on changes, and pre-commit integration.

Best use:
- Continuous maintenance of developer documentation.
- Smaller Python-heavy repos where incremental doc updates are useful.
- Pair with traceability tools so generated docs are reviewed before becoming authoritative.

Risk:
- Latest release shown as Dec 23, 2024, so trend is weaker than CodeWiki.
- Historically Python-oriented; future work mentions more languages.
- Auto-updating docs in pre-commit can create noisy diffs unless scoped carefully.

### 12. divar-ir/ai-doc-gen — trial for GitLab multi-agent documentation

`divar-ir/ai-doc-gen` is verified: MIT, about 729 stars, multi-agent code analysis, GitLab merge request integration, concurrent processing, OpenAI-compatible providers, and observability via OpenTelemetry/Langfuse.

Best use:
- GitLab teams that want generated onboarding docs and MR-based documentation updates.
- Teams experimenting with multi-agent analysis roles: code structure, data flow, dependency, request flow, API analysis.

Risk:
- Produces broad developer documentation, not formal requirements traceability.
- Requires Python 3.13 and LLM provider access; operational complexity is higher than a simple CLI.

### 13. RepoDoc AI — watch/trial for SaaS reverse BRD/TRD/Test Plan

RepoDoc AI is a SaaS workflow: paste a public GitHub repository URL and generate BRD, TRD, Test Strategy, and README, with PDF/Markdown export. Its value is speed and executive-friendly document types.

Best use:
- Public/open-source repo documentation demos.
- Quick brownfield discovery where no private code or secrets are involved.

Risk:
- SaaS and public-repo flow: legal/security review required before private repositories.
- Public page makes strong claims ("always up-to-date", "5 minutes") but does not expose the evaluation methodology.

### 14. PRD MCP servers — useful but not enough

Two PRD MCP tools are now verified:

- `Saml1211/PRD-MCP-Server`: generic PRD Creator MCP server, MIT, small project (~35 stars), `npx -y prd-creator-mcp`, supports PRD generation, validation, templates, providers, Docker, and MCP integrations.
- `AINative-Studio/ainative-prd-mcp`: platform-aware PRD MCP, MIT, npm v1.1.0, 23 MCP tools across generation, templates, validation, ZeroDB memory/search/history, platform discovery, and skill lookup.

Best use:
- Low-friction PRD generation inside MCP clients.
- AINative PRD MCP if the team is already comfortable with AINative/ZeroDB and wants persistent PRD history.

Risk:
- PRD-only tools are upstream of the real engineering risk. They do not replace SRS/SDD/test/trace governance.
- AINative is platform-coupled; Saml1211 is small and generic.

### 15. MooncoonDev SRS Workflow Generation — research/watch

This repo is verified and does what the name says: generate workflow graphs from SRS documents, producing DOT graphs from SRS PDFs and evaluating with precision/recall/F1/semantic similarity. It has 0 stars and describes GPU needs.

Best use:
- Research experiment or prototype for SRS visualization.
- Potential internal add-on after SRS exists.

Risk:
- Not a production document pipeline.
- Does not solve PRD/SRS/SDD/TDD traceability.

## Emerging research/trend signals

Recent 2026/late-2025 research points to the same direction:

- **Spec Kit Agents**: adding repository grounding hooks and validation hooks to Spec Kit improves quality while preserving test compatibility. Trend: spec tools need evidence-gathering phases, not just prompt templates.
- **Constitutional Spec-Driven Development**: security constraints embedded into specs reduced defects in a case study. Trend: requirements should include enforceable security policy, not only feature behavior.
- **MCP tool-layer studies**: public MCP use is shifting from read-only/perception tools to action tools; prompt-injection and tool-poisoning risk are now central. Trend: MCP adoption must be governed like infrastructure.
- **Productivity-reliability paradox**: productivity gains are uneven; review bottlenecks and poor specs can erase speed gains. Trend: measure review load, defect escape, and trace freshness, not only "coding speed."
- **CodeWiki / repository-level documentation**: reverse documentation is becoming architecture-aware and benchmarked, not just README generation. Trend: use code-to-docs tools to bootstrap SAD/SDD for brownfield systems, then promote only reviewed parts into the authoritative spec layer.

## Recommended pipeline for the report

```text
Legacy docs
  -> MarkItDown / Content Understanding
  -> normalized Markdown + extracted tables
  -> Spec Kit / AI-SDD CLI / BMAD for PRD/SRS/SDD/tasks
  -> CodeWiki or RepoAgent for brownfield architecture/code documentation
  -> SDD Framework / StrictDoc / Doorstop for stable IDs and traceability
  -> OpenFastTrace / SDD Framework CI trace checks
  -> agent implementation with Context7 + GitHub + Playwright MCP
  -> test evidence + trace matrix + PR review
```

## Practical 30-day pilot

1. Pick one real internal feature, not a toy.
2. Convert any old Word/PDF/Excel inputs with MarkItDown.
3. Run Spec Kit, but override templates to require:
   - requirement IDs,
   - EARS-style acceptance criteria,
   - security/non-goal sections,
   - trace links to tests and tasks.
4. Store requirements in StrictDoc or Doorstop.
5. Add a CI job that fails on missing requirement/test trace.
6. Let Claude Code/Codex implement only after the spec and trace skeleton exist.
7. Measure:
   - review time,
   - number of clarification questions,
   - requirement churn,
   - escaped defects,
   - percentage of requirements with linked tests,
   - agent rework cycles.

## Bottom-line recommendation

For the revised report, demote shallow PRD MCP servers to a "not enough" category. The differentiated recommendation should be:

> Build a file-driven requirements control plane: Spec Kit or AI-SDD CLI generates SDD artifacts, MarkItDown ingests old documents, CodeWiki/RepoAgent/ai-doc-gen bootstrap brownfield docs, SDD Framework/StrictDoc/Doorstop/OpenFastTrace preserve traceability, and MCP/agents consume only reviewed, least-privilege context.

Addendum after checking SAD/SAS/SA-style candidates:

> For brownfield projects, CodeWiki remains the strongest candidate for reverse SAD/SDD generation; ai-doc-gen is promising for GitLab/multi-agent documentation; RepoDoc AI is a SaaS shortcut for BRD/TRD/Test Plan on public repos. AI-SDD CLI and SDD Framework should be promoted from "unverified" to "trial/adopt depending on governance needs."
