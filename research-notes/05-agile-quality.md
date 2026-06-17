# Research Slice 5 — Agile in LLM era + Quality/Verification (verified 2026-06-18)

## 1. Agile + AI
- Scrum core survives; practices change. "Broken compass → running faster gets you lost faster" (AI amplifies dysfunction). Scrum Guide Expansion Pack "AI and Scrum" Jan 2026. https://scrumexpansion.org/ai-and-scrum/ [opinion]
- Forrester Jan 2025: 95% affirm Agile still relevant; ~half use genAI in Agile; only 7% full proficiency. [survey]
- Digital.ai 18th State of Agile (Oct 2025): AI adoption 68%→84%; >25% experimenting agentic; only 49% have AI guardrails. [survey]
- Story points ill-suited to 24/7 agents → "agentic capacity"/token-budget planning; Sprint Planning → "Intent Design". [opinion, InfoQ Feb 2026]
- "Prompt-ready PBIs": explicit schemas, negative constraints, zero-ambiguity acceptance criteria; DoR adds machine-readable constraints; PO → "cognitive orchestrator". Scrum.org. [opinion]
- **New bottleneck: human code-review capacity** — agents generate PRs faster than humans review; throttle agent output to review throughput. [opinion, corroborated by DORA 2025 + Sonar]
- **AI as teammate**: Atlassian Rovo Dev assignable Jira tickets; Linear "Linear for Agents" (May 2025) agents first-class @mentionable members.
- **Cybernetic Teammate** (strongest empirical pro): pre-registered field exp, 776 P&G pros — individuals +16.4% faster, teams +12.7%, quality +0.37–0.39 SD, silos collapsed. Dell'Acqua et al. HBS WP 25-043, Org Science Mar 2026. https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5207588 [**Empirical RCT-style**]

### SDD vs Agile Manifesto tension
- Pro: SDD "discipline not regression", shorter feedback cycles vs waterfall; but "no systematic way to evaluate specs like evals"; spec drift. Thoughtworks (Liu Shangqi) Dec 2025.
- Anti: "Waterfall Strikes Back" — massive docs before code; Spec-Kit example generated 1,300 lines/8 files for a date-display feature. Marmelab (Zaninotto) Nov 2025. https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html
- Middle (Kent Beck): "Augmented coding" (same standards: clean code, Red-Green-Refactor in system prompts, small commits) vs vibe coding ("don't care about the code"). Jun 2025. https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes

## 2. Vibe coding vs Spec-driven
- Karpathy coined "vibe coding" 2025-02-02 (primary). Collins WOTY 2025. One year later reframes default pro workflow as "agentic engineering" (Feb 2026).
- Willison: "Not all AI-assisted programming is vibe coding" (Mar 2025); responsible = "won't commit code I can't explain"; coins "vibe engineering" Oct 2025. https://simonwillison.net/2025/Mar/19/vibe-coding/
- Backlash (empirical): Escape.tech scan 1,400+ vibe-coded apps — 65% security issues, 58% ≥1 critical, 400+ exposed secrets; Tenzai 15 apps — all SSRF, 0/15 CSRF; Lovable Sweden audit 170/1,645 exploitable SQLi/XSS. OX Security / ISACA 2025.
- When each: vibe = throwaway/prototype/MVP/internal/solo/<3mo; spec-driven = production, auth/payments, regulated (HIPAA/SOX/GDPR), multi-dev, durable. ISACA/Augment Code/Google Cloud.
- Tooling: GitHub Spec Kit (Sep 2025, Spec→Plan→Tasks→Implement MD, 29+ agents, "version control for your thinking"); Amazon Kiro (Jul 2025, requirements.md EARS/design.md/tasks.md, Spec vs Vibe Mode; AWS case: drug-discovery agent 3 weeks ~95% logic AI-generated).

## 3. Verification & Quality gates
### AI code-review tools (adoption)
| Tool | Funding | Adoption |
|---|---|---|
| CodeRabbit | Series B $60M Sep 2025 | 2M+ repos, 13M PRs, 8000+ paying; Groupon 86h→39min |
| Greptile | Series A $25M Sep 2025 | 2000+ customers, 500M LOC/mo (vendor); highest recall 36.1% |
| GitHub Copilot review | GA Apr 2025; agentic Mar 2026 | 60M reviews, >1 in 5 GitHub reviews, 12000+ orgs |
| Cursor Bugbot | Jul 2025 | 2M+ PRs/mo; highest precision 51.3% (Tenki) |
| Claude Code review | preview 2025 | 4 parallel agents, ≥80 confidence threshold |
- Independent-ish benchmark Tenki.cloud 2026: 50 PRs, 122 bugs; no tool achieves both high precision+recall (COI: Tenki's own tool tops it).
- AI-involved PRs 1.1% (Feb 2024) → 14.9% (Nov 2025) ≈ 1 in 7, across 40.3M PRs. PullFlow. [empirical, disclosed]

### Agentic TDD (empirical)
- **TDFlow**: 94.3% SWE-bench Verified with human-written tests vs 68.0% with LLM tests — "test generation is the primary bottleneck." arXiv:2510.23761 (EACL 2026).
- **TDD Prompting Paradox**: "do TDD" without test-mapping made regressions worse (9.94%); mapping which tests cut regressions 70%. TDAD arXiv:2603.17973.
- Atlassian: dev-in-the-loop raised mutation coverage 56%→80% w/ ~70% less effort; full autonomy "hallucinated more than helped."

### Verification gap
- Sonar (1,100+ devs, Jan 2026, telemetry 750B LOC/day): 96% lack full confidence in AI code, only **48% consistently verify before committing**; 38% say reviewing AI code takes MORE effort. Werner Vogels "verification debt" (re:Invent 2025).
- Qodo (609 devs): AI review in loop 81% see quality gains vs 55% without; 65% say AI misses context in critical tasks.
- Microsoft: explicit author acceptance + attribution; "AI raises the floor without removing human agency." Graphite: "AI will never replace human code review."

## 4. Risks (peer-reviewed anchors)
- **METR RCT** (gold standard): 16 experienced OSS devs, 246 tasks, randomized. Forecast 24% / perceived 20% faster, but measured **19% SLOWER** (95% CI +2%–+39%). Caveats: small N, mature codebases, early-2025 tools. Jul 10 2025, arXiv:2507.09089. https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/
- **GitClear** (211M LOC 2020–2024): churn 3.3%→7.1%; copy/paste +48%; refactored code −60%; copy-paste first exceeded refactoring. Feb 2025. [longitudinal observational, vendor]
- **Stanford/CCS 2023** (Perry et al.): users with AI wrote significantly less secure code AND were more overconfident. arXiv:2211.03622.
- **Veracode 2025**: AI introduced OWASP Top 10 in 45% of 80 tasks across 100+ LLMs (Java 72%, XSS 86%); flat regardless of model size.
- **Slopsquatting** (Spracklen et al., USENIX Security 2025): 576k samples/16 LLMs — 19.7% recommended packages don't exist (205,474 unique fakes); OSS 21.7% vs commercial 5.2%; 43% recur. arXiv:2406.10279. Term coined Seth Larson (PSF)+Andrew Nesbitt Apr 2025; PoC huggingface-cli ~30k downloads.
- **DORA 2025 paradox**: ~90% adoption; individual +98% PRs merged but org delivery flat, **incidents/PR +242.7%**, PR review time +91–441%. "AI does not fix systems; it intensifies what already exists."

## 5. Documentation-as-context (control surface)
- CLAUDE.md: read every session, 4 scopes concatenated by specificity, <200 lines (context rot), influence not enforcement (use PreToolUse hooks for hard rules).
- AGENTS.md: vendor-neutral, OpenAI Aug 2025, donated to LF Agentic AI Foundation Dec 9 2025; 60,000+ repos, 20+ tools.
  - **Empirical split**: human-written cut Codex time −28.6%/tokens −16.6% (arXiv:2601.20404); auto-generated files HURT (−3% accuracy, +20% cost; arXiv:2602.11988). → minimal, human-authored docs help; verbose/auto hurt.
- ADRs as "architectural case law" — stop agents re-proposing settled-against designs; agent proposes/human approves.
- "Context engineering" (Karpathy/Lutke Jun 2025; Anthropic formal def Sep 29 2025): curate optimal token set, manage attention budget / context rot.
- Specs as living executable artifacts w/ Always/Ask-First/Never boundaries (Osmani, O'Reilly Feb 2026).

## Cross-cutting takeaway
AI = amplifier, not fix. Accelerates individual output, shifts binding constraint to verification/review, intensifies existing discipline-or-dysfunction. Robust caution: METR RCT + DORA paradox. Robust enabler: Cybernetic Teammate. Reconciling practice (both literatures): humans on validation/decision surface, tests human-authored, living docs minimal & human-curated, gate generation against verification capacity. Agile-ceremony adaptations are mostly opinion/normative; hard evidence is in productivity/quality/security/adoption studies. COI caveat: many stats from vendors (Atlassian/Veracode/Snyk/Sonar/GitClear/Qodo/Tenki); peer-reviewed anchors (METR, CCS, USENIX, EACL, HBS/Org Science) + LF/official docs are most defensible.
