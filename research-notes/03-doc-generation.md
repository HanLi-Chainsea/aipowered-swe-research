# Research Slice 3 — LLM Generation of SE Docs (PRD/SRS/SDD/TDD) (verified 2026-06-18)

Legend: PRD=Product Req Doc · SRS=Software Req Spec (IEEE 830 / ISO/IEC/IEEE 29148) · SDD=Software Design Doc (IEEE 1016) · TechDD=Technical Design Doc · TDD=Test-Driven Development.

## Master Matrix — Tool → Document → How to use
| Tool / Method | Produces | How to invoke | Stars | Maturity |
|---|---|---|---|---|
| **GitHub Spec Kit** | SRS (spec.md), SDD (plan.md, data-model.md, contracts/), tasks.md | `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git` → `specify init . --integration claude` → `/speckit.constitution`→`/speckit.specify`→`/speckit.clarify`→`/speckit.plan`→`/speckit.tasks`→`/speckit.implement` | ~111–113k | Pre-1.0 (v0.11.1), churny |
| **BMAD-METHOD** | PRD.md, SDD (architecture.md), Brief, UX spec, sharded stories | `npx bmad-method install` → personas `/bmad-agent-bmm-pm`, `/bmad-agent-bmm-architect`, `/bmad-agent-bmm-sm`; shortcuts `/bmad-bmm-create-prd`, `/bmad-bmm-create-architecture` | ~49.3k | Production (v6.8.0 May 2026) |
| **MetaGPT** | PRD + design + API + code from one line | `pip install metagpt` → `metagpt "Create a 2048 game"` | ~68.9k | Stable (ICLR'24), scaffold-grade |
| **Claude Code Interview Mode** | SPEC.md | Prompt: "Interview me using AskUserQuestion… then write complete spec to SPEC.md" → /clear → execute fresh | built-in | Highest (Anthropic) |
| **Claude Code Agent Skills** | Any custom doc (build create-prd skill) | `~/.claude/skills/create-prd/SKILL.md` (YAML name+description) → `/create-prd` | built-in | Production |
| **Wirasm/PRPs-agentic-eng** (PRP=PRD+context+runbook) | PRP | `/prp-prd`, `/prp-plan`, `/prp-implement` | ~2.2k | Mature |
| **shinpr/claude-code-workflows** | PRD, UI Spec, Design Doc, plans | `/plugin install dev-workflows@claude-code-workflows` → `/recipe-implement` etc. | ~461 | Very active |
| **dredozubov/prd-generator** | PRD.md (15 sections) | clone to .claude/plugins/ → `/create-prd [path]` | ~48 | Small stable |
| **JuliusBrussee/cavekit** (Blueprint) | SPEC.md | `/ck:spec`, `/ck:build`, `/ck:check` | ~1k | Stable v4 |
| **snarktank/ai-dev-tasks** (Cursor) | PRD + task list | Cursor Agent: `@create-prd.md [feature]`→`@generate-tasks.md @PRD.md`→`@process-task-list.md` | ~7.8k | High (top Cursor PRD flow) |
| **Cursor Rules** (.cursor/rules/*.mdc) | PRD/design via rules | `.mdc` frontmatter; Manual `@rule`, Agent-Requested, or `alwaysApply:true` | built-in | Production |
| **PatrickJS/awesome-cursorrules** | PRD, roadmap, lean canvas, RICE, personas | place in .cursor/rules/; `product-context.mdc` alwaysApply | ~40k parent | Parent mature |
| **Windsurf Planning Mode** | plan.md | Plan mode (Cmd/Ctrl+.) in Cascade; `@plan-name` | built-in | Beta (Wave 10) |
| **AWS Kiro IDE** | requirements.md (EARS), design.md, tasks.md | Kiro spec workflow; "Quick Plan" runs all 3 | product GA | Production (Jul 2025) |
| **EARS notation** | Testable requirements (SRS/PRD) | 5 templates; methodology, no install | n/a | Stable since 2009 |
| **jam01/SRS-Template** | SRS (IEEE 830 + 29148) MD | copy; `@srs.md` + section-by-section prompts | ~387 | Stable |
| **jam01/SDD-Template** | SDD (IEEE 1016 + 42010) MD | copy; feed SRS, populate viewpoints | ~116 | Stable |
| **nurettincoban/ai-prd-workflow** | PRD→Features→Rules→RFCs→tests | `./copy-prompt.sh create-prd` (8-stage) | ~263 | Active |
| **ChatPRD** (SaaS) | PRD | Web UI brief→draft→export; MCP into Cursor/Windsurf | n/a | Commercial |
| **Kent Beck TDD System Prompt** | TDD enforcement | Paste Gist into system prompt/CLAUDE.md (Red→Green→Refactor, never delete tests) | Gist ~47 | Authoritative |
| **Claude Code official TDD** | TDD workflow | "Write FAILING test… confirm fails, commit, implement minimum, don't modify test, iterate to green" | built-in | Highest |
| **Cursor official TDD** | TDD workflow | 3-step prompt + YOLO + `.cursor/hooks.json` stop hook | built-in | High |

## Key methods in detail
### A. GitHub Spec Kit (greenfield, agent-agnostic)
- spec.md = SRS (WHAT/WHY, user stories, acceptance, FR+NFR, `[NEEDS CLARIFICATION]`, forbids impl detail).
- plan.md = SDD/TechDD (stack+rationale, architecture, data models, API contracts, gates).
- tasks.md = dependency-ordered, `[P]` parallel, includes TDD (tests before code).
- Strong greenfield/large teams; verbose/fragile on brownfield; pre-1.0 churn.

### B. BMAD-METHOD (deepest output)
Personas: Mary(Analyst→Brief)→John(PM→PRD 15–25pp)→Sally(UX)→Winston(Architect→architecture.md 10–20pp)→Bob(SM shards stories)→Amelia(Dev)→Quinn(QA). Two phases: web-UI planning then IDE dev; fresh chat per phase. Bug: Claude Code only discovers slash commands at `.claude/commands/` root (issue #773). Deepest planning; error propagation agent→agent; high token cost; needs human architect.

### C. EARS notation (Mavin, Rolls-Royce, RE'09)
5 templates (SHALL, WHEN, WHILE, WHERE, IF/THEN):
1. Ubiquitous: `The <system> SHALL <response>`
2. Event: `WHEN <trigger>, the <system> SHALL <response>`
3. State: `WHILE <state>, the <system> SHALL <response>`
4. Unwanted: `IF <trigger>, THEN the <system> SHALL <response>`
5. Optional: `WHERE <feature>, the <system> SHALL <response>`
6. Complex: `WHILE <state>, WHEN <trigger>, the <system> SHALL <response>`
Maps 1:1 to Arrange-Act-Assert. Kiro generates EARS requirements.md natively. Adopters: NASA, Airbus, Bosch, Intel, Rolls-Royce. alistairmavin.com/ears.

### D. Agentic TDD
- Anthropic loop: write & **commit failing test first** (tampering shows in diff); run tests, iterate to green; enforce via **Stop hook** in .claude/settings.json or verification subagent.
- Kent Beck "Augmented Coding" Jun 2025: TDD matters MORE with agents because "AI agents try to delete tests to make them pass!" Red→Green→Refactor non-negotiable; never mix structural+behavioral; never delete/disable tests.
- Cursor: 3-step + YOLO + stop hook autonomous loop.
- Willison shorthand: "Use red/green TDD"; confirm test fails first.
- TDAD: verbose TDD instructions WITHOUT test context increased regressions; giving agent specific at-risk tests cut failures 70%.

## Standards anchoring
| Standard | Status | Use for |
|---|---|---|
| ISO/IEC/IEEE 29148:2018 | Current | Full RE lifecycle (StRS/SyRS/SRS/BRS/OpsCon); syntax `[condition][subject][shall][action][object][constraint]`; 9 quality traits: necessary, appropriate, unambiguous, complete, singular, feasible, verifiable, correct, conforming |
| IEEE 830-1998 | Superseded by 29148 | Legacy SRS structure; still cited in regulated/contractual |
| IEEE 1016-2009 | Current | SDD by design viewpoints + rationale + req traceability |
- Mapping: Product Brief↔StRS · requirements.md/PRD↔SRS · ARCHITECTURE.md/design.md/plan.md↔SDD.
- Prompting best practice (arXiv 2404.17842 RE'24, ReqBrain 2505.17632, REprompt 2601.16507, EasyFR 2505.12262, Frontiers 2025): section-by-section > monolithic; few-shot+contextual+iterative > zero-shot; embed shall-syntax + 9 quality traits; mandatory human review. GPT-4-class ≈ entry-level engineer SRS; fine-tuned 7B Zephyr hit 89% F1 on 29148-compliant reqs.

## Recommendations by situation
- Greenfield, any agent, fast SRS+SDD+tasks → **GitHub Spec Kit**.
- Full team, deepest PRD+arch → **BMAD-METHOD** (budget tokens + human oversight).
- Standards-compliant SRS/SDD deliverable → jam01/SRS-Template + SDD-Template, section-by-section vs ISO 29148 / IEEE 1016.
- Testable requirements → EARS acceptance criteria, or Kiro native EARS.
- Low-friction PRD in Claude Code → Interview Mode → SPEC.md, or prd-generator / PRP `/prp-prd`.
- Cursor team → snarktank/ai-dev-tasks.
- Test-first → Anthropic loop (commit failing test first + Stop hook) + Kent Beck system prompt + TDAD at-risk-tests insight.
- Caution: AI doc output hallucinates plausible-but-wrong; agents tamper with tests → human review gate + commit failing tests first.
