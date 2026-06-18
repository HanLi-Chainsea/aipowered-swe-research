# V2 Frontier Slice 7 — Agentic SE Techniques (late 2025–mid 2026, verified 2026-06-18)

**One-line state:** Code gen is cheap; deliverable = proof code works. Bottleneck moved writing→review→verification→accountability/taste. Winners build a verification layer (executable specs=evals + Guides/Sensors harness + taste skills), run fleets with single-writer discipline, treat context as paged memory, adopt self-evolving skill libraries. Harness/infra now a measured lever > many model upgrades.

## 1. Subagent fleets
- **Hierarchical fleets planner→sub-planner→worker→judge, specs vendored in repo** (Wilson Lin/Cursor via Willison 2026-01-19): 100s concurrent agents over ~1wk on ~1M LOC (FastRender browser). Novel: specs-in-repo as shared ground truth (git submodules) to stop drift; independent judge agent gates completion. [case study]
- **Bounded > max** (Developers Digest 2026-06-11): 3–5 agents × 5–6 tasks, cap ~16 concurrent. Machine gates: lock-file gates serialize shared resources; hooks exit code 2 block completion until tests pass. Cost ~$13/day solo → $50–130/day at 5–10 agents (CloudZero May 2026).
- **Worktrees = filesystem not runtime isolation** (Penligent; Claude Code native worktrees 2026-02-21): parallel agents still collide on ports/DBs/caches → pair each worktree w/ disposable runtime (dynamic ports, isolated DB). Orchestrators: Composio, Emdash, Conductor, Claude Squad, Crystal, Vibe Kanban.

## 2. Ralph / autonomous loops (Geoffrey Huntley)
- **Ralph loop** (2025-07-14): `while :; do cat PROMPT.md | claude-code; done`. Same fixed prompt; filesystem as memory (sidesteps context rot); "one thing per loop"; ~500 subagents for read/search but build/test single-threaded as backpressure. [anecdotal, greenfield-only; "$50k→$297"]
- **"A Brief History of Ralph"** (Dex/HumanLayer 2026-01-06): make Ralph safe for existing repos → nightly cron producing small reviewable diffs (not mega-PRs); declarative specs > imperative; spec quality dominates.

## 3. Long-horizon harness design
- **Anthropic three-agent harness planner/generator/evaluator** (2026-03-24): failure modes — "context anxiety" (premature wrap-up as context fills → full context resets + structured handoff artifacts beat summarization) and "self-eval bias" (separate doer/judge; evaluator uses Playwright MCP vs "sprint contracts"). Cost: 20-min solo $9; 6-hr harness $200 (~20×, much better).
- **Infrastructure noise is a measured lever** (Anthropic 2026-02-05) [STRONGEST, p<0.01]: harness resource allocation changes Terminal-Bench 2.0 scores by MORE than gap between top models (6pt gap; infra error 5.8%→0.5%). Action: specify guaranteed allocation AND hard kill threshold per task; distrust leaderboard gaps <3 pts without matched infra.
- **State outside the model** (Addy Osmani 2026-04-28): append-only event log; context resets w/ handoff files; "test ratchet" hook (forbid deleting failing tests); done-conditions to disk first.
- **Direct-SDK harnesses** (Armin Ronacher 2025-11/2026-02): build on raw SDKs not frameworks; deliberate cache breakpoints; volatile data via reinforcement messages not system prompt; shared virtual filesystem so no tool dead-ends; "echo tool" restating task list drives progress; migrating MCPs→skills/CLI.

## 4. Context engineering
- Term coined Walden Yan (Cognition); Anthropic formal 2025-09-29.
- **Compaction = parameterized API primitive** (`compact_20260112`): trigger threshold (min 50K), custom instructions (name must-keep artifacts), pause_after_compaction.
- **Microcompaction / demand-paging tool results to disk** [most operationalizable] — default in Claude Code, Codex CLI, OpenCode. Large outputs → ~2KB preview + path, re-fetch on demand. API: `clear_tool_uses_20250919` keep:3–4, exclude memory. Action: every large tool returns path+preview never blob.
- **Context rot** (Chroma 2025-07-14) [strong reproducible]: 18 models degrade non-uniformly as input grows even on trivial tasks; Sonnet 4 99%→50% word-replication; U-shaped lost-in-middle; single distractor hurts. Treat input length as quality dial.
- **"One writer, many readers"** (Cognition reversed anti-multi-agent stance 2026-04-22): multiple agents contribute intelligence (search/review/explore) but writes single-threaded. Separate review agent ~2 bugs/PR (58% severe), works BETTER with isolated context. Law: isolate context for divergent exploration; single writer for convergent state. (Anthropic multi-agent research +90.2% but ~15× tokens.)
- **KV-cache = #1 metric** (Manus 2025-07-18): cached vs uncached $0.30 vs $3.00/MTok. Byte-stable prefix; logit-mask tools don't remove (removal breaks cache); recite todo.md at tail; keep failures in context.

## 5. Skills as the new abstraction
- **SKILL.md + 3-stage progressive disclosure** (Anthropic 2025-10-16; open standard agentskills.io 2025-12-18): folder w/ SKILL.md (≤500 lines) + reference files + scripts. Discovery (name+desc) → Activation (body) → Execution (files). Reference files cost zero tokens until read → capability scales sublinearly. ~40 clients adopted (OpenAI, Gemini CLI, Copilot, Cursor).
- **Skills vs MCP** (Willison 2025-10-16 "maybe bigger than MCP"): MCP=connectivity (costs 10Ks tokens in defs); Skills=on-demand procedural knowledge. Skills reference MCP via ServerName:tool. Move conditional context out of always-on CLAUDE.md into triggerable skills.
- **Eval-driven skill authoring + Claude-A/Claude-B loop**: build evals before docs; one Claude writes skill, fresh Claude uses, feed failures back. Match degrees of freedom to task fragility.
- **Self-evolving skill libraries** [2026 research frontier, Voyager applied to SWE]: **Letta Skill Learning** (2025-12-02) Reflect→Create loop, skills as git markdown; Terminal-Bench 2.0 +36.8% relative (+15.7pts), −15.7% cost, −10.4% tool calls; strong model authors, cheap executes. **SAGE** (arXiv 2512.17102, RL skill-reuse, AppWorld −59% tokens); **SKILLFOUNDRY** (arXiv 2604.03964, auto-curating w/ provenance+tests+merge/prune — targets library rot/governance). [provisional preprints]

## 6. RL-trained SWE agents & benchmarks
- **SWE-RL (Meta/FAIR)** arXiv 2502.18449 NeurIPS 2025: RL w/ rule-based reward (diff-similarity, no per-repo harness); Llama3-SWE-RL-70B → 41.0% Verified; emergent OOD generalization.
- **SWE-Gym** (+19pts training env), **SWE-smith** (50k instances/128 repos).
- **Self-Play SWE-RL** arXiv 2512.18552 ICML 2026: self-generated bug curriculum, no human issues; +10.4 Verified, +7.8 Pro. [provisional]
- **Benchmark reality**: SWE-bench Verified saturated/contaminated (≤32.7% solution leakage; treat >~80% as pass/fail filter not ranking). **SWE-bench Pro** (Scale AI arXiv 2509.16941) new hard contamination-resistant; best ~59%, private subset <~50%. **Verified→Pro drop 15–35pts = headline practical finding**. SWE-Lancer (OpenAI arXiv 2502.12115): 1,400 Upwork tasks $1M, best ~$400k.
- **Practical**: harness/scaffold worth 10–20pts (often > model choice); priority: file nav/search → error-feedback quality (parsed>raw) → context mgmt → attempt budget+recovery → clean tools. RL models implicitly tuned for verifiable test-driven loops — give runnable test harness. Test-time compute needs external verifier (arXiv 2604.16529 +6–10%). Expect <50% on novel multi-file tasks in unseen codebases.

## 7. Next bottleneck (consensus stacks: review→verification→accountability→taste→spec governance)
- **Verification gap** (Sonar n=1,100+ 2026-01-08): 96% don't fully trust AI code, only 48% always review. Faros (10,000+ devs): high-AI teams +98% PRs merged but PR review time +91%. [best empirical]
- **Specs ARE evals** (Sean Grove/OpenAI "The New Code" Jun 2025): versioned spec w/ clause IDs + example prompts = generation source AND eval rubric.
- **Eval-Driven Development** (Anthropic "Demystifying evals" 2026-01-09): grade outcomes/final states not tool-call sequences; Swiss-cheese graders; **pass@k vs pass^k** (pass^k = all k succeed → captures reliability); seed from 20–50 real failures.
- **Deliverable is proof not diff** (Willison 2025-12-18): "code proven to work… a computer can never be held accountable. That's your job." Proof-of-execution as PR intake gate.
- **Accountability = irreducible bottleneck** (Ronacher "The Final Bottleneck" 2026-02-13).
- **Harnesses = Guides + Sensors** (Böckeler/Thoughtworks 2026-05-27): Guides (feedforward) + Sensors (feedback: type check, ESLint, mutation, Semgrep + LLM coupling reviews). Custom ESLint formatters inject self-correction text; "harnessability" as first-class architecture criterion.
- **Taste is new bottleneck, becoming infra** (Developers Digest 2026-05-30): encode standards as repo-local "taste skills" run before completion, report against checklist "receipt." Heuristic: "if human says same thing twice, workflow is leaking knowledge."
- **Contrarian** (TW Radar Vol 34 ~Apr 2026): SDD in Assess not Adopt; "bitter lesson" + cognitive debt warning; push deterministic gates into loop before heavy spec frameworks.

## Ranked frontier practices to adopt next quarter
1. **Guides+Sensors harness w/ self-correcting gates** (highest leverage): PostToolUse/Stop hooks exit code 2 to block completion until type-check/lint/tests/mutation pass; custom ESLint formatters emit self-correction; LLM coupling sensor post-integration; test-ratchet hook.
2. **Context as paged memory**: every large tool returns path+~2KB preview; clear_tool_uses (keep 3–4, exclude memory) + compact_20260112 w/ domain instructions; input length as quality dial; protect KV-cache.
3. **Proof-of-execution PR gate + outcome-graded evals**: require terminal output/screenshot/test-fails-on-revert; seed evals from 20–50 real failures; pass^k for reliability-critical; specs w/ clause IDs.
4. **One writer many readers fleets**: cap 3–5×5–6; isolate context for explore/review subagents (isolation helps); single writer for state; worktree+disposable runtime; independent judge to end cycles.
5. **Self-evolving governed skill library**: post-task Reflect→Create (Letta), commit skill to git, strong authors/cheap executes; periodic merge/prune w/ provenance+tests (SKILLFOUNDRY); skills as code supply chain (scan scripts).
6. **Repo-local "taste skills" w/ receipts**: "if you say it twice, encode it"; checklist run pre-completion.
7. **Pilot Ralph-style nightly loop** on bounded surface: cron small reviewable diffs, declarative specs, single-threaded build/test backpressure; greenfield/low-blast first.

Caveats: strongest = Anthropic infra-noise (p<0.001), Chroma context-rot, Sonar 96/48, Faros review-time, Letta/SAGE lifts, SWE-bench Pro Verified→Pro drop. Directional/opinion: Huntley revenue claims, vendor install counts, self-reported leaderboards, several 2026 preprints (read before citing).
