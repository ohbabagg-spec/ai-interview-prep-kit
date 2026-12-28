# 03 — AI Agents & Safety (Q&A)

### Q1. Workflow vs Autonomous Agent — when should you NOT use an agent?
If the steps are fixed and deterministic, use a **workflow** (cheaper, faster, debuggable). Use an **agent loop** only when the path depends dynamically on intermediate tool results and ambiguity warrants planning.

### Q2. ReAct vs Plan-and-Execute
- **ReAct** interleaves *Thought → Action → Observation* per step — adaptive for exploration, but can drift or rack up tokens.
- **Plan-and-Execute** drafts a milestone plan first, then executes sub-tasks — better predictability for multi-step jobs, with optional re-planning on failures.

### Q3. How do you defend against indirect prompt injection?
1. Treat retrieved documents, emails, and web pages strictly as **untrusted data**, never instructions.
2. Apply **least privilege** to tools — narrow schemas, read-only defaults, explicit allowlists.
3. Require **human confirmation** before destructive or irreversible side effects (payments, deletes, emails).
4. Validate tool arguments deterministically on the server before execution.

### Q4. What makes an agent production-ready?
- Max step & token budget caps (prevent infinite loops and runaway bills)
- Structured tracing of every prompt, tool call, latency, and outcome
- Idempotent tools + timeouts + bounded exponential backoff retries
- Automated regression evals on real task transcripts
