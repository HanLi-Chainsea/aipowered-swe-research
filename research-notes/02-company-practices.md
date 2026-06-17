# Research Slice 2 — Authoritative Company AI-Engineering Practices (verified 2026-06-18)

Evidence tags: **Empirical** (study/RCT/A-B) vs **Opinion/field-report**.

## Anthropic — Claude Code
- **Best Practices** "Explore → Plan → Implement → Commit" (orig 2025-04-18, living doc). https://www.anthropic.com/engineering/claude-code-best-practices · https://code.claude.com/docs/en/best-practices [opinion]
- **CLAUDE.md** memory: hierarchy (managed→~/.claude→./CLAUDE.md→CLAUDE.local.md), concatenated, `@path` imports (depth 4), target **<200 lines**, prune test "would removing this cause mistakes?". "Bloated CLAUDE.md causes Claude to ignore instructions." https://code.claude.com/docs/en/memory [opinion]
- **Agent Skills (SKILL.md)** 2025-10-16: progressive disclosure 3 levels (L1 metadata ~100tok always; L2 body <5k tok on trigger; L3 bundled files on demand). name+description required. https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills [opinion+ref]
- **Subagents** `.claude/agents/`: own context window, custom prompt, scoped tools; value = context isolation; route cheap tasks to Haiku. https://code.claude.com/docs/en/sub-agents [opinion]
- **TDD with agents** Writer/Reviewer split: one writes failing tests, another implements; "be explicit you're doing TDD"; confirm tests fail; commit tests; don't modify tests. [opinion]
- **How AI transforms work at Anthropic**: analyzed ~200,000 internal Claude Code transcripts (Feb&Aug 2025); "implementing features" 14.3%→36.9%; design/planning 1.0%→9.9%. https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic [**Empirical** transcript analysis]

## Google / DORA
- **DORA 2024**: a 25% rise in AI *adoption* assoc. with est. −7.2% delivery stability, −1.5% throughput, **+7.5% documentation quality**; >75% use AI daily; 39.2% little/no trust. Stability drop mediated by **larger batch sizes**, not code quality. https://dora.dev/research/2024/dora-report/ [**Empirical** observational ~39k; correlational]
- **DORA 2025 — AI Capabilities Model** (2025-09-24): 7 amplifiers (clear AI stance, healthy data ecosystems, AI-accessible internal data, strong VCS, small batches, user-centricity, quality internal platforms). 90% use AI; >80% report productivity gain (perception); distrust ~30%. AI now +throughput but **still −stability**. "AI as amplifier." https://dora.dev/ai/capabilities-model/report/ [**Empirical** survey ~5k]
- **Google Research, AI in SWE @ Google** (2024-06-06): code-completion **37% acceptance**, AI assists ~50% of code chars. https://research.google/blog/ai-in-software-engineering-at-google-progress-and-the-path-ahead/ [**Empirical** internal A/B]
- Enterprise **RCT** (non-Google): ~**21% faster** with AI completion. https://arxiv.org/html/2410.12944v2 [**Empirical** RCT]
- ⚠ "25%" is a *model input* (adoption rise), routinely misquoted as productivity gain.

## Microsoft / GitHub
- **Copilot 55.8% faster** RCT (2022/arXiv 2023): N≈35 completers, single greenfield HTTP-server task, vendor-run, 95% CI [21%,89%]. https://arxiv.org/pdf/2302.06590 [**Empirical RCT but fragile**]
- **Code-quality RCT** (2024, 202 devs Python): readability +3.6%, reliability +2.9%, maintainability +2.5%, >10% more likely to pass review. [**Empirical RCT** — strongest, modest effects]
- **Accenture study** (2024-05-13): +8.7% PRs/dev, +15% merge rate, +84% build success. [field RCT, undisclosed attrition; "+84%" criticized]
- **Copilot custom instructions**: `.github/copilot-instructions.md` repo-wide; `*.instructions.md` with `applyTo:` glob; Personal>Repo>Org. https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions [ref]
- **AGENTS.md** open standard: plain-MD "README for agents," nested closest-wins; 60k+ projects; donated to LF Agentic AI Foundation 2025-12-09; Copilot reads AGENTS.md+CLAUDE.md/GEMINI.md. https://agents.md/ [spec]
- **Copilot coding agent** (cloud, issue→draft PR, Actions VM, 59-min): Research→Plan→Iterate. GA 2025-09-25. [ref]
- **GitHub Spec Kit** (2025-09-02): `specify` CLI; constitution→specify→clarify→plan→tasks→implement, each emits MD artifact. https://github.com/github/spec-kit [tool]

## Thoughtworks (Radar Vol 34 = Apr 2026)
- **Claude Code → Adopt; Cursor → Adopt** (Vol 34, 2026-04-15). [field opinion]
- **Spec-driven development → Assess** (Vol 33, 2025-11-05): SDD = "well-crafted SRS as prompts to generate executable code"; Given/When/Then via AGENTS.md/MCP. Caution: "relearning a bitter lesson — handcrafting detailed rules for AI doesn't scale." https://www.thoughtworks.com/radar/techniques/spec-driven-development [opinion]
- **Complacency with AI-generated code → Hold** (anti-pattern): cites GitClear (rising duplicate code/churn, falling refactoring) + MS (eroded critical thinking). Mitigate: TDD, in-workflow static analysis, curated shared instructions, keep pairing. [opinion citing empirical]
- **AI-friendly code design → Assess**: well-factored code shrinks needed context. [opinion]
- Vol 34 cautions: **agent instruction bloat, codebase cognitive debt, coding throughput as productivity measure, MCP by default**.
- **Böckeler "Exploring Generative AI"**: verification framework (feedback-loop speed/reliability, margin of error, info recency; timebox suggestions); review generated tests. https://martinfowler.com/articles/exploring-gen-ai.html [field report]
- **Fowler "LLM prompting for programming"**: knowledge prompt→plan→refine→generate section by section. [opinion]
- **Subramaniam & Fowler "Emerging Patterns in Building GenAI Products"** (2025-02-25): Direct Prompting, **Evals (build early)**, RAG, Reranker, Guardrails, Fine-Tuning (last resort). https://martinfowler.com/articles/gen-ai-patterns/ [pattern catalog]

## AWS Kiro + Practitioners
- **AWS Kiro** spec-driven IDE (2025-07-14, GA ~Nov 2025): each feature spec = **requirements.md** (EARS user stories), **design.md** (architecture/sequence), **tasks.md** (sequenced steps). https://kiro.dev/docs/specs/feature-specs/ [product+opinion]
- **EARS notation**: `WHEN [event] THE SYSTEM SHALL [behavior]` (+IF-THEN/WHILE/WHERE/Ubiquitous). Origin Rolls-Royce / Mavin et al. IEEE RE'09. https://alistairmavin.com/ears/ [syntax]
- **Kiro hooks** (`.kiro.hook`) event-triggered prompts; **steering files** (`.kiro/steering/` product.md/tech.md/structure.md) with always/fileMatch/manual inclusion. [ref]
- **AWS Prescriptive Guidance** "Accelerating SDLC with gen AI" (5-I framework, 11 best practices); "Operationalizing agentic AI" remaps SDLC. [strategic opinion, no outcome data]
- **Simon Willison** "How I use LLMs to write code": pick boring well-represented libraries; context mgmt is #1 skill; "if you haven't seen it run, it's not a working system"; won't commit code he can't explain. **"Vibe engineering"** = 9 disciplined practices. https://simonwillison.net/2025/Mar/11/using-llms-for-code/ [field report]
- **Addy Osmani** "70% problem": AI→70%, last 30% (edge cases, security, arch) needs engineers; "comprehension debt"; book "Beyond Vibe Coding" → SPEC.md before code. https://addyo.substack.com/p/the-70-problem-hard-truths-about [field report]
- **Armin Ronacher** "Agentic Coding Recommendations": run agents in Docker; prefer Go (explicit context, cached tests); file-based logs agent reads via `make tail-log`; Makefile-exposed tools; explicit code, functions>classes. https://lucumr.pocoo.org/2025/6/12/agentic-coding/ [field report]
- **Steve Yegge** coined **CHOP** (Chat-Oriented Programming); book *Vibe Coding* w/ Gene Kim; claims (5–30x) vendor field reports, undisclosed methodology. [evangelism]
- Coinage: "vibe coding"=Karpathy 2025-02-06; CHOP=Yegge 2024; "70% problem"/"comprehension debt"=Osmani; "vibe engineering"=Willison.

## Top-10 adoptable practices (condensed)
1. Keep CLAUDE.md/AGENTS.md (<200 lines, only non-inferable, prune ruthlessly).
2. Separate Explore/Plan from Implement; approve plan before code.
3. Give agent a way to verify its own work (tests/build/lint/screenshot in-loop).
4. TDD explicitly, Writer/Reviewer split; ship a test that fails on revert.
5. Specs first in EARS; then design.md → tasks.md.
6. Treat AI as amplifier — invest in small batches, VCS, platforms, data (DORA 2025).
7. Subagents/context isolation for noisy side-tasks; cheap model routing.
8. Design AI-friendly code (expressive names, modular, DRY, small files).
9. Guard complacency: review every line, manage comprehension debt, watch batch size.
10. Package expertise as Skills + automate with hooks/steering.

## Skeptical caveats
- Perception ≠ measurement (80% "feel" productive vs objective ~10–15%).
- Correlation ≠ causation (DORA stability drop mediated by batch size).
- Vendor COI (GitHub 55%, Accenture +84%, Yegge 10x — suggestive not definitive).
- Strongest anchors: Google internal A/B, 202-dev Copilot quality RCT, ~21% enterprise RCT, Anthropic 200k-transcript analysis.
