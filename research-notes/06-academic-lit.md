# Research Slice 6 — Academic Literature LLM4SE/LLM4RE (verified 2026-06-18)

All entries verified vs live arXiv/DOI. 2025–2026 IDs near/past knowledge cutoff flagged provisional.

## Theme 1 — Major Surveys
- **Hou et al. (2024)** LLMs for SE: A Systematic Literature Review. ACM TOSEM 33(8) Art.220. arXiv:2308.10620. SLR of 395 papers (2017–2024); code-gen dominates, RE/design underexplored. [Strong — anchor SLR]
- **Fan et al. (2023)** LLMs for SE: Survey and Open Problems. ICSE-FoSE 2023. arXiv:2310.03533. Hybrid classical-SE+LLM essential; hallucination = central reliability problem. [agenda-setting]
- **Zhang Q. et al. (2024/2026)** A Survey on LLMs for SE. Science China Info Sci 69(4). arXiv:2312.15223. ~947 studies, 112 code tasks, 5 SDLC phases; living repo. [Strong breadth]
- **Liu J. et al. (2024)** LLM-Based Agents for SE: A Survey. ACM TOSEM. arXiv:2409.02977. 124 papers; collaborative + human-in-the-loop agents most promising. [Strong]
- **Wang J. et al. (2024)** Software Testing with LLMs: Survey, Landscape, Vision. IEEE TSE. arXiv:2307.07221. 102 studies; test-prep + APR most common. [Strong]
- **Zadenoori, Dąbrowski, Alhoshan, Zhao, Ferrari (2025)** LLMs for RE: SLR. arXiv:2509.11446. 74 primary studies; shift to elicitation/validation; industrial deployment scarce. [Strong, focused]
- **Cheng H. et al. (2024)** Generative AI for RE: SLR. arXiv:2409.06741. 238 articles; GPT=67.3%; barriers reproducibility 66.8%, hallucination 63.4%, interpretability 57.1%; only ~1.3% reach production. [Strong]

## Theme 2 — LLM4RE
- **Vogelsang (2024)** From Specifications to Prompts. IEEE Software 41(5). arXiv:2408.09127. RE shifts from writing specs → crafting precise prompts. [position]
- **Arora, Grundy, Abdelrazek (2023)** Advancing RE through Gen AI. arXiv:2310.13976. SWOT; LLM output competitive w/ human RE. 
- **Krishna, Gaur, Verma, Jalote (2024)** Using LLMs in SRS: Empirical Eval. IEEE RE 2024. arXiv:2404.17842. GPT-4 generates full SRS at entry-engineer quality across 8 criteria. [controlled exp]
- **Ronanki, Berger, Horkoff (2023)** ChatGPT for Requirements Elicitation. SEAA 2023. arXiv:2307.07381. Good atomicity/consistency/correctness; abstraction & hallucination concerns.
- **Ataei et al. (2024)** Elicitron: LLM agent simulation for requirements elicitation. arXiv:2404.16045. Synthetic personas surface more latent reqs. [3 controlled exps]
- **Zhang Z. et al. (2024)** LLM Agents for User Story Quality. arXiv:2403.09442. Deployed across 6 agile teams Austrian Post; measurable story quality gains. [industrial]
- **Binkhonain & Alfayaz (2025)** Are Prompts All You Need? Req Classification. Requirements Eng (Springer). arXiv:2509.13868. Few-shot matches/beats supervised; persona+CoT adds gains.
- **Alhoshan, Ferrari, Zhao (2025)** Gen LLMs for Req Classification. arXiv:2504.16768. 400+ experiments; prompt structure + architecture dominate. [Strong benchmark]
- **Fantechi et al. (2023)** Inconsistency Detection in NL Reqs via ChatGPT. IEEE RE 2023. DOI:10.1109/RE57278.2023.00044. GPT-3.5 catches inconsistencies rule-based NLP misses.
- **Arora, Herda, Homm (2024)** Test Scenarios from NL Reqs via RAG LLMs (RAGTAG): Industrial. IEEE RE 2024. arXiv:2404.12772. Expert-validated on real Austrian Post projects.
- Also: Lubos et al. 2024 (arXiv:2408.10886, ISO 29148 QA); Hassani et al. 2025 (arXiv:2501.14683, GPT-4o 89%/87% regulatory classification); Ferrari et al. 2024 (arXiv:2404.06371 reqs→UML).

## Theme 3 — Productivity (empirical)
- **Peng, Kalliamvakou, Cihon, Demirer (2023)** Impact of AI on Dev Productivity: GitHub Copilot. arXiv:2302.06590. Lab RCT: 55.8% faster JS HTTP server; bigger gains for juniors. [strong internal validity, narrow task]
- **Cui et al. (2025)** Effects of Gen AI on High-Skilled Work: Three Field Experiments. Management Science. DOI:10.1287/mnsc.2025.00535. 3 enterprise RCTs (MS/Accenture/Fortune-100), 4,867 devs; ~26% more tasks; juniors gain more. [Strong, ecologically valid]
- **Becker, Rush, Barnes, Rein / METR (2025)** Early-2025 AI on Experienced OSS Dev Productivity. arXiv:2507.09089. Pre-registered RCT, 16 devs/246 tasks: 19% SLOWER despite forecasting +24%. [strong; small N, expert/complex]
- **DORA 2024** +25% AI adoption → +2.1% individual productivity but −1.5% throughput, −7.2% stability; ~39% distrust. [observational]
- **DORA 2025** ~5,000 pros; 90% use AI; "amplifier"; org delivery flat. [observational]
- Also: Hoffmann et al. 2024 (HBS WP 25-021, RDD); Dillon et al. 2025 (arXiv:2504.11443, M365 Copilot RCT 6,000+).

## Theme 4 — Agentic SE & benchmarks
- **Jimenez et al. (2023/2024)** SWE-bench. ICLR 2024. arXiv:2310.06770. 2,294 real GitHub issue→PR tasks, test-graded; best model (Claude 2) 1.96% at publication. [Strong]
- **OpenAI (2024)** SWE-bench Verified. 500-task human-validated subset (93 devs vetted). swebench.com/verified.html. No arXiv — blog+leaderboard canonical.
- **Yang et al. (2024)** SWE-agent: Agent-Computer Interfaces. NeurIPS 2024. arXiv:2405.15793. ACI lifts GPT-4 to 12.5% pass@1 (SOTA at release).
- **Zhang Y. et al. (2024)** AutoCodeRover. ISSTA 2024. arXiv:2404.05427. 19% SWE-bench Lite at ~$0.43/issue.
- **Xia et al. (2024)** Agentless. arXiv:2407.01489. Simple localize→repair→validate beat complex agents: 38.8% SWE-bench Verified (GPT-4o). [key counterpoint to agent hype]
- **Wang X. et al. (2024/2025)** OpenHands. ICLR 2025. arXiv:2407.16741. +CodeAct v2.1 (Claude 3.5 Sonnet) 53% SWE-bench Verified (Nov 2024).
- **Tufano et al. (2024)** AutoDev (Microsoft). arXiv:2403.08299. Multi-agent in Docker; 91.5% Pass@1 code-gen HumanEval.
- **Leaderboard trajectory**: GPT-4o ~33% (Aug 2024) → OpenHands 53% (Nov 2024) → o3 71.7% (Apr 2025) → Claude Opus 4/Sonnet 4 ~72.5–72.7% (May 2025), max 75.2% Jul 2025 (Martinez & Franch arXiv:2506.17208, provisional). ⚠ OpenAI audit: ~59% hardest unsolved had flawed tests; SWE-bench Verified retired for frontier eval (saturation/contamination) → SWE-bench Pro.
- ⚠ Devin (Cognition) — no peer-reviewed paper; 13.86% on 25% subset, cite with caution.

## Theme 5 — Quality & Risk
### Security
- **Pearce et al. (2022)** Asleep at the Keyboard? Copilot security. IEEE S&P 2022. arXiv:2108.09293. 89 CWE scenarios/1,689 programs: ~40% vulnerable. [Strong, foundational]
- **Perry, Srivastava, Kumar, Boneh (2023)** Do Users Write More Insecure Code with AI Assistants? ACM CCS 2023. arXiv:2211.03622. Less secure code yet believed more secure. [strong causal]
- **Fu et al. (2023/2025)** Security Weaknesses of Copilot-Generated Code. ACM TOSEM. arXiv:2310.02059. 29.5% Python / 24.2% JS vulnerable (43 CWEs). [Strong real-world]
- **Majdinasab et al. (2023)** Targeted Replication. arXiv:2311.11177. Vulnerable rate fell 36.5%→27.3% w/ newer Copilot.
### Hallucination
- **Spracklen et al. (2025)** We Have a Package for You! USENIX Security 2025. arXiv:2406.10279. 16 models/576k samples: 5.2% (commercial)–21.7% (OSS) package hallucination; >205k fake names (slopsquatting). [Strong]
- **Tian et al. (2024/2025)** CodeHalu. AAAI 2025. arXiv:2405.00253. CodeHaluEval 8,883 samples; execution-based.
- **Liu F. et al. (2024)** Beyond Functional Correctness: Hallucinations in LLM Code. IEEE TSE. arXiv:2404.00971. Taxonomy 3 primary/12 specific + mitigation.
### Test generation
- **Schäfer et al. (2023/2024)** Empirical Eval of LLMs for Unit Test Gen (TestPilot). IEEE TSE 50(1). arXiv:2302.06527. 70.2% median statement coverage vs 51.3% baseline. [Strong]
- **Altmayer Pizzorno & Berger (2024/2025)** CoverUp. FSE 2025. arXiv:2403.16218. 80% median line+branch vs 47% (CodaMosa); synergy not LLM alone.
- **Moradi Dakhel et al. (2023/2024)** MuTAP (mutation testing). IST 171. arXiv:2308.16557. 93.57% mutation score; coverage weak proxy for bug-finding.

## State-of-evidence synthesis
Field matured narrative surveys → SLRs → controlled experiments. **Capability**: agentic coding 1.96% (2023) → ~70–75% SWE-bench Verified (2025), but heavily qualified (flawed tests, contamination, benchmark retired; "agentless" rivals agents; scaffold swings 15+ pts → scores reflect SYSTEMS not models). **Productivity**: divided & methodologically legible — lab RCT (+55.8%) & enterprise field RCT (+26%, juniors gain) vs pre-registered expert RCT (METR −19%) & observational (DORA: individual gains + degraded throughput/stability). Most defensible: AI helps most on greenfield/well-specified/lower-expertise, least on complex/high-context/expert. **RE**: young but accelerating; useful for elicitation, classification (few-shot≈supervised), SRS drafting (entry-engineer), inconsistency detection; limiters = reproducibility, hallucination, interpretability, near-absent industrial deployment. **Quality/risk**: consistent & concerning — ~25–40% of LLM code carries vulns, users write less-secure-but-feel-more-confident, package hallucination = live supply-chain vector, test-gen lifts coverage but high compile-failure & coverage weak proxy. Strongest evidence: security user studies + multi-site productivity RCTs; weakest (improving): RE.
