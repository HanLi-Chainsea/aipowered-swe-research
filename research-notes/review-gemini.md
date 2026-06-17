# Review of AI-Powered Software Engineering Research Notes (2026-06-18)

## 1. COVERAGE GAPS
The research notes provide a strong foundation but miss several high-impact, immediately-adoptable elements of the 2024-2026 landscape:

- **Cursor & Windsurf Native Features:** Missing mention of Cursor's "Composer" (multi-file agentic editing) and Windsurf's "Flow" (context-aware agentic loops), which are the primary ways teams "immediately adopt" agentic SWE today.
- **Enterprise-Grade Eval/Observability:** Missing **Promptfoo**, **LangSmith**, and **Braintrust**; essential for testing if agentic "Spec-Driven" outputs are actually improving over time.
- **Prompt/Spec Frameworks:** Missing **OpenPrompt** and **DSPy**; while technical, they are the "requirements engineering" tools for the AI's internal logic that bridge specs to code.
- **Agent Orchestration:** Missing **LangGraph** and **CrewAI**; these are the industry standards for building the multi-persona workflows that the BMAD-METHOD describes conceptually.
- **Agentic Testing Frameworks:** Missing **Giskard** and **DeepEval**; these automate the "verification" phase mentioned in Slice 5, moving beyond simple TDD to agentic vulnerability and logic scanning.
- **MCP Servers (Emerging):** Missing **Brave Search MCP** (for live documentation retrieval) and **Memory MCP** (for long-term agent state across sessions).

## 2. FACTUAL DOUBTS
- **GitHub Spec-Kit Stars:** Slice 1 and 3 cite ~113k stars. Given it launched in Sept 2025 (less than a year ago in this context), 113k stars is exceptionally high (surpassing VS Code or React's initial growth). Verify if this is a typo or include a "viral growth" note.
- **Claude Code SWE-bench:** Slice 4 cites Opus 4.8 at 88.6%. Ensure the model version and score are from the latest June 2026 benchmarks, as 4.8 sounds like a very specific future version relative to typical release cycles.
- **Tessl Maturity:** Slice 1 mentions Tessl Framework in closed beta for 18 months. Given their $125M raise and the "Skills CLI" pivot, check if "closed beta" is still the accurate status or if a "Developer Preview" was released in Q1 2026.
- **Aider Activity:** Slice 4 notes "no tagged release since Aug 2025." Aider is historically one of the most active projects; a 10-month hiatus would be a major industry shift (possibly due to the "opencode" or "Claude Code" dominance).

## 3. BALANCE/FRAMING
- **Vibe Coding vs. SDD:** The notes frame them as opposites, but in practice, they are two ends of a spectrum. I would add a recommendation for "Hybrid-SDD": use Spec-Kit for architecture/contracts but allow "vibe coding" for UI/UX exploration within those bounds.
- **Over-emphasis on BMAD:** BMAD is powerful but extremely high-overhead (7+ personas). For immediate adoption, the "Interview Mode" or "GitHub Spec-Kit" paths are 10x more practical for a standard team.
- **Under-emphasis on MCP:** MCP is mentioned as "USB-C for AI," but the practical "how-to" for a team to build a *private* MCP server (e.g., for internal APIs) is missing. That is the #1 way enterprise teams adopt agents safely.
- **Top Recommendation Addition:** Explicitly recommend **"Context Budgeting"** as a mandatory practice—enforcing a maximum file size for all code and docs to keep agent performance from degrading (the "Context Rot" mentioned in Slice 5).

## 4. OVERALL BLIND SPOT
The biggest blind spot is the **"Context Management Lifecycle."** While the notes mention CLAUDE.md and AGENTS.md should be short, they don't address how to *automate* the pruning of these files as a project evolves. Without a strategy for "Context Garbage Collection," even the best Spec-Driven projects will eventually succumb to "Comprehension Debt," where the agent's context is so cluttered with stale specs that its implementation quality collapses.

GEMINI REVIEW WRITTEN
