# Codex Fact-Check Review

## 1. FACTUAL ERRORS

- Claim: "GitHub Spec-Kit ... v0.10.2" in `01-sdd-paradigm.md`; later `03-doc-generation.md` says "v0.11.1".  
  Why suspect: internal version conflict. GitHub's latest release is `v0.11.1` published 2026-06-17. Correction: use `v0.11.1` as the current version, while noting rapid pre-1.0 churn.

- Claim: "GitHub Spec Kit ... 40+ agent integrations" in `01-sdd-paradigm.md`; `05-agile-quality.md` says "29+ agents".  
  Why suspect: internal inconsistency. Correction: state "dozens of integrations" unless a counted source is cited for the exact number.

- Claim: "BMAD-METHOD ... MIT" in `01-sdd-paradigm.md`.  
  Why suspect: the repo's `LICENSE` is MIT text, but GitHub API reports license as `NOASSERTION`, likely because of additional trademark terms. Correction: "MIT-style license with trademark notice; GitHub does not classify SPDX cleanly."

- Claim: "BMAD-METHOD ... Production (v6.8.0 May 2026)" in `03-doc-generation.md`.  
  Why suspect: "production" is editorial, not a release/maturity status. The release is real (`v6.8.0`, 2026-05-25), but the notes also describe rapid breaking churn. Correction: "active, popular, but high-churn; production use requires pinning and governance."

- Claim: "Karpathy ... coined 'vibe coding' (Feb 2025)" appears as "Feb 2025-02-06" in `01-sdd-paradigm.md` and "2025-02-02" in `05-agile-quality.md`.  
  Why suspect: internal date conflict. Correction: the cited X post is from early February 2025; commonly referenced as February 2 or February 3 depending timezone. Do not use February 6 without a source.

- Claim: "Kiro ... successor to Amazon Q Developer IDE" in `01-sdd-paradigm.md`.  
  Why suspect: Kiro CLI docs say it uses technology from Q Developer CLI; that is not the same as Kiro being the successor to the Q Developer IDE/product. Correction: "Kiro is an AWS agentic IDE; Kiro CLI reuses Q Developer CLI technology."

- Claim: "AWS Kiro ... License: AWS IP License" in `01-sdd-paradigm.md`.  
  Why suspect: Kiro is a proprietary service/product; calling this a repo license is misleading without citing the exact terms. Correction: "proprietary AWS terms; not open source."

- Claim: "Default Claude Sonnet 4.6 via Bedrock" in `01-sdd-paradigm.md`.  
  Why suspect: Kiro pricing/model pages show Sonnet 4.6 is available, but the "default" claim should be tied to the current Kiro model docs. Correction: say "supports Claude Sonnet 4.6" unless the default is directly cited.

- Claim: "EARS ... Maps 1:1 to Arrange-Act-Assert" in `03-doc-generation.md`.  
  Why suspect: EARS is a requirements syntax, not a test-generation formalism. Some EARS requirements can map cleanly to tests, but this is not guaranteed 1:1. Correction: "EARS often helps derive AAA/Gherkin-style tests."

- Claim: "Claude Code Agent Skills ... Production" and "Highest (Anthropic)" in `03-doc-generation.md`.  
  Why suspect: "highest" is not a maturity category and no comparative evidence is supplied. Correction: distinguish official support from empirical superiority.

- Claim: "Claude Code Interview Mode ... built-in ... Highest (Anthropic)" in `03-doc-generation.md`.  
  Why suspect: Anthropic documents the interview workflow and `AskUserQuestion`, but "Interview Mode" is a workflow/prompt pattern, not a named product mode. Correction: "officially documented workflow using `AskUserQuestion`."

- Claim: "Aider ... no tagged release since ~Aug 2025 (slowing)" in `04-mcp-cli-tooling.md`.  
  Why suspect: true for GitHub releases as checked (`v0.86.0`, 2025-08-09), but the repo still had pushes in 2026. Correction: "release cadence appears paused since Aug 2025, though repository activity continued."

- Claim: "DORA 2025 paradox ... individual +98% PRs merged ... incidents/PR +242.7%, PR review time +91-441%" in `05-agile-quality.md`.  
  Why suspect: those numbers appear to come from Faros/engineering-analytics commentary, not the official DORA 2025 report. Correction: separate official DORA survey findings from Faros telemetry/analysis and label the latter vendor-observational.

- Claim: "Backlash (empirical): Escape.tech scan 1,400+ vibe-coded apps ... Lovable Sweden audit 170/1,645 exploitable SQLi/XSS. OX Security / ISACA 2025" in `05-agile-quality.md`.  
  Why suspect: this bundles several vendor/security reports under one "empirical" heading without enough provenance or methodology. Correction: label as vendor/security scans, useful signals but not peer-reviewed general evidence.

- Claim: "Copilot coding agent ... GA 2025-09-25" in `02-company-practices.md`.  
  Why suspect: plausible but uncited in the notes. Correction: cite GitHub changelog/docs or avoid exact GA date.

- Claim: "AGENTS.md ... Copilot reads AGENTS.md+CLAUDE.md/GEMINI.md" in `02-company-practices.md`.  
  Why suspect: AGENTS.md adoption is well sourced, but reading `CLAUDE.md`/`GEMINI.md` by Copilot needs a GitHub docs citation. Correction: treat AGENTS.md support as confirmed and the extra filename support as unverified unless sourced.

- Claim: "OpenSpec -- cited as lighter 3rd framework -- WATCH" in `04-mcp-cli-tooling.md`.  
  Why suspect: too vague to be actionable; "OpenSpec" is ambiguous across multiple projects. Correction: give the exact repo/product and why it matters.

## 2. MISSING IMPORTANT ITEMS

- Amp / Sourcegraph Amp: major 2025-2026 agentic coding tool and explicit AGENTS.md adopter; directly adoptable by teams evaluating Claude Code/Codex/Cursor alternatives.
- Amazon Q Developer CLI: especially important because Kiro CLI reuses Q Developer CLI technology; it should not be collapsed into Kiro.
- JetBrains AI Assistant / Junie: relevant for teams standardized on IntelliJ/PyCharm/WebStorm.
- Roo Code and Continue's ecosystem depth: Continue is listed, but Roo Code is a major Cline-family open-source agent for VS Code teams.
- OpenHands and SWE-agent / mini-SWE-agent: important open-source research-to-practice coding agents, especially for CI/issue-resolution workflows and SWE-bench-style evaluation.
- Devin, Factory, and Cursor Bugbot/Cursor background agents as operational products, not just "agent integrations."
- ACP and A2A: AGENTS.md/MCP are covered, but agent interoperability also needs Agent Client Protocol and Google's Agent2Agent protocol for a 2026 ecosystem report.
- Security and sandboxing practices for agents: ephemeral dev containers, least-privilege MCP credentials, permission gates, network egress control, secret scanning, and audit logs should be first-class adoptable practices.
- Concrete documentation standards and templates beyond PRD/SRS/SDD: ADRs, C4 model, arc42, Structurizr DSL, OpenAPI/AsyncAPI, Gherkin/Cucumber, and traceability matrices.
- Evals for software agents: SWE-bench Verified/Multimodal/Pro, Terminal-Bench, SWE-smith, and repository-local eval harnesses should be included as practical quality gates.

## 3. RECOMMENDATION CRITIQUE

- Spec Kit as "directly adoptable" is mostly sound for greenfield work, but the notes understate brownfield friction: spec/code drift, artifact volume, and migration of existing domain knowledge. Recommend adoption as a pilot with a narrow feature class, not as the default SDLC.

- Kiro is over-rated as "production" without enough lock-in analysis. It may be adoptable for AWS-friendly teams, but the notes should elevate proprietary terms, billing opacity, model/provider dependency, and export/exit strategy.

- BMAD is over-hyped for ordinary teams. The notes correctly mention onboarding cost and error propagation, but "Yes for 5+ person teams" is too broad; it is better framed as suitable for teams willing to operate a heavyweight planning methodology with human architecture review.

- Claude Code "YES" is reasonable, but the ranking should separate product capability from governance risk: auto-mode permissions, tool access, secret exposure, and repo-wide file edits require explicit controls.

- opencode ranked #2 primarily by stars/value is too aggressive without comparable benchmark or enterprise evidence. Its openness is a strong reason to trial, not enough to rank above Codex/Gemini/Cursor-style products for all teams.

- Aider is under-rated. Lack of MCP and slower releases matter, but its git-native workflow and small blast radius remain valuable for teams that prefer explicit patch review over autonomous IDE agents.

- MCP starter stack "Context7 + GitHub MCP + Playwright" is sensible, but risk is understated. MCP servers expand the attack surface and can leak repo/customer data; the recommendation needs allowlists, credential scoping, review of server code, and disable-by-default for sensitive repos.

- AI code-review tools are over-presented as an adoption answer. The notes include weak precision/recall caveats, but the practical verdict should be "second-pass triage only"; human ownership and targeted tests remain the gate.

- Agentic TDD recommendations are directionally strong, but "commit failing tests first" can be impractical in trunk-based teams or noisy CI. Better: preserve failing-test evidence in a branch/commit or recorded test run, then require a passing regression test in the final PR.

## 4. OVERALL

The notes are broad and useful, and many headline GitHub star counts and major ecosystem dates checked out. The main weakness is epistemic mixing: official docs, vendor claims, blog commentary, arXiv preprints, and peer-reviewed/field experiments are often placed side by side with similar confidence. The single biggest gap is operational governance: how a real team safely rolls out these agents with permission boundaries, evals, sandboxing, secrets controls, MCP review, and review-capacity throttles. A comprehensive report should keep the tool catalog, but make adoption guidance risk-adjusted rather than enthusiasm-adjusted.
