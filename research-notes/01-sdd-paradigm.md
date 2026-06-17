# Research Slice 1 — Spec-Driven & Document-Driven Development paradigm (verified 2026-06-18)

## 1. GitHub Spec-Kit (github/spec-kit) — 113,088★ MIT
- CLI forcing Specify→Plan→Tasks→Implement; spec (not code) = source of truth.
- Commands: `/speckit.constitution`→constitution.md (governance: stack/testing/security) · `/speckit.specify`→spec.md (what&why, no tech) · `/speckit.plan`→research.md,data-model.md,contracts/,quickstart.md,plan.md (how) · `/speckit.tasks`→tasks.md (10–20 atomic ordered) · `/speckit.implement`→code. Gates: `/speckit.clarify`, `/speckit.analyze` (cross-artifact consistency), `/speckit.checklist` ("unit tests for English").
- 40+ agent integrations (Copilot, Claude Code, Gemini CLI, Cursor, Windsurf, Codex CLI, Cline, Amazon Q, Devin + generic).
- Maturity: Experimental — GitHub Sept 2025 launch says "not a production scenario"; 55+ releases v0.10.2, no SLA.
- ⚠ Overhead real: Eberhardt/Scott Logic — 33.5min agent + 3.5hr reviewing 2,577 lines markdown vs 8min vibe coding (~4:1 markdown:code). Spec↔code sync unsolved.
- Adoptable? Yes greenfield/team w/ real constraints; slower/overkill for small features.

## 2. AWS Kiro (kiro.dev) — proprietary, GA 2025-11-17
- Agentic spec-driven IDE on Code OSS; successor to Amazon Q Developer IDE. Default Claude Sonnet 4.6 via Bedrock.
- Artifacts in `.kiro/specs/<feature>/`: requirements.md (EARS ≈ SRS), design.md (architecture, Mermaid, data models, API ≈ IEEE 1016 SDD), tasks.md (dependency-graph, parallel "Waves" ≈ backlog/WBS). Plus Steering files + Hooks (e.g. update tests on save).
- Pricing credit-based: Free (50 credits)→Power ($200/mo). License: AWS IP License (downgrade from Q CLI's Apache 2.0).
- ⚠ OpenVSX (missing extensions); opaque credit pricing; AWS killed dev tools before (CodeCommit, CodeCatalyst) → longevity risk.
- Adoptable? Conditionally — method rigorous; weigh cost/OpenVSX/license.

## 3. BMAD-METHOD (bmad-code-org/BMAD-METHOD) — 49,270★ MIT
- Multi-agent "Breakthrough Method of Agile AI-Driven Development"; front-loads human-guided planning via personas, then shards docs into context-rich story files.
- Phase 1 Agentic Planning (web UIs, cheap context): Analyst, PM, Architect, UX, PO → product-brief.md, prd.md, architecture.md (+ADRs). Phase 2 Context-Engineered Dev (IDE): SM shards PRD+arch into self-contained story-[slug].md (embeds PRD sections, ADRs, constraints, acceptance); Dev+QA implement story-by-story.
- Roster: Analyst, PM(John), UX(Sally), Architect(Winston), PO, SM(Bob), Dev(Amelia), QA(Quinn), Tech Writer(Paige), BMad Master/Orchestrator ("Party Mode").
- V6 (v6.8.0 May 2026), rapid breaking churn (V6.3 dropped 2 personas, V6.8 split a doc); V4 tutorials obsolete.
- ⚠ Failure amplification (flawed Architect output sharded into every story); ~6 days vs 1–2 lighter tools; ~2mo to mastery.
- Adoptable? Yes for 5+ person teams, complex multi-story; net-negative solo/simple/exploratory.

## 4. Tessl & "Specs are the new code"
- **Tessl** (tessl.io, Guy Podjarny/Snyk founder, $125M raised): Spec Registry (open beta, 10k+ specs, anti-hallucination, live); Skills CLI/Registry (Jan 2026 pivot, 3,000+ skills, MIT, live); **Tessl Framework** (the "specs as source" piece — still closed beta 18mo after Series A). Flagship tesslio/cli ~67★ (low → not dev-adopted). Narrative outruns product.
- **Sean Grove (OpenAI) "The New Code"** (AI Engineer World's Fair 2025): "Code is a lossy projection from the specification"; structured communication = 80–90% of value; devs wrongly "throw away source [spec] and keep binary [code]." Proof: OpenAI Model Spec (each clause has ID + example prompts as unit tests). Philosophy not tool.
- **Karpathy**: "English is the hottest new programming language" (Jan 2023); Software 2.0 (2017)/3.0 (Jun 2025, "program LLMs in English, prompts are programs"); coined "vibe coding" (Feb 2025) as throwaway tweet ("forget the code exists"). ⚠ Vibe coding is philosophical OPPOSITE of SDD; SDD community adopts his "English is programming" while distancing from "vibe coding."
- **Birgitta Böckeler (Thoughtworks)**: rigorous skeptic; maturity ladder spec-first→spec-anchored→spec-as-source; agents frequently IGNORE specs even in context; "Verschlimmbesserung." Radar Vol 32 lists SDD at "Assess" not "Adopt."
- Thoughtworks SPDD / REASONS Canvas (Wei Zhang, Jessie Xia) — grounded "prompts as versioned artifacts." Den Delimarsky (GitHub): "a specification is version control for your thinking."

## 5. SDD vs traditional PRD/SRS/SDD/TDD
| Acronym | Standard | Answers |
|---|---|---|
| PRD | Product Mgmt (no formal std) | what & why for product |
| SRS | IEEE 830 / ISO/IEC/IEEE 29148 | formal "system shall" FR+NFR |
| SDD | IEEE 1016 | technical how: architecture/components/interfaces/data |
| TDD | **Ambiguous**: usually Test-Driven Development (Kent Beck Red-Green-Refactor); sometimes "Technical Design Document" (≈SDD) |
- Arc: Waterfall heavyweight docs (stale, non-executable, slow feedback) → Agile 2001 "working software over comprehensive documentation" (lost onboarding rationale; agents inherit context-free codebases) → LLM era: specs become primary EXECUTABLE artifact a machine consumes; must be MORE precise/machine-parseable/version-controlled (LLMs have no judgment).
- Mapping old→new: PRD→spec.md preamble/BMAD PRD; SRS(830)→requirements.md(EARS)/spec.md body; SDD(1016)→design.md/plan.md/BMAD Architecture; backlog/WBS→tasks.md ([P] markers); TDD tests→EARS acceptance→AI test suite; NEW: constitution.md/steering/AGENTS.md.
- EARS ≠ replacement for IEEE 830 — it's constrained syntax for "shall" statements inside SRS, parseable as condition→response triples. Lineage TDD→BDD/Gherkin(Given-When-Then)→EARS-in-AI-SDD.
- **Is it BDUF/waterfall rebranded?** Yes-view: same phase order, same risks (drift, overspec, dual-artifact sync), precision paradox ("specs precise enough to generate correct code approach complexity of code" — 1980s formal-methods failure). No-view: feedback minutes not months; specs live in git co-evolved w/ code; source-of-truth inversion (spec authoritative, code regenerable); genealogy from Agile (TDD→BDD) not waterfall. **Synthesis: LLMs don't make RE new — they make it practical at dev velocity for the first time; novelty is the enforcement mechanism (AI-as-spec-consumer), not the spec practice.**

## Bottom line
Substance is in shipped tooling: Spec-Kit (free, huge traction, experimental, doc-heavy), Kiro (GA, rigorous, proprietary cost/lock-in), BMAD (powerful complex teams, heavy onboarding). Maximalist "specs replace code" (Tessl Framework, Grove strong thesis) compelling but not shipped/proven; precision paradox = same one that sank formal methods.
