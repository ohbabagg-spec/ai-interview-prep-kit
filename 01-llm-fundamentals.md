# 01 — LLM Fundamentals (Q&A)

### Q1. Why does KV caching speed up autoregressive generation?
During decoding, each new token attends to all prior tokens. Without caching, keys (`K`) and values (`V`) for earlier tokens are recomputed at every step. A **KV cache** stores them so generation only computes `Q, K, V` for the newest token, turning per-step work from quadratic recomputation into linear memory reads. **Trade-off:** high GPU VRAM usage for long contexts and large batch sizes.

### Q2. Prefill vs Decode — which is compute-bound vs memory-bound?
- **Prefill** (processing the input prompt in parallel) is typically **compute-bound** and drives **TTFT** (Time To First Token).
- **Decode** (generating one token at a time) is typically **memory-bandwidth-bound** because weights and KV cache are read for each token, driving **ITL / TPS** (tokens per second).

### Q3. Temperature vs `top_p` (nucleus sampling)
- **Temperature** rescales logits before softmax (`< 1` sharpens distribution / more deterministic; `> 1` flattens / more diverse).
- **`top_p`** restricts sampling to the smallest token set whose cumulative probability ≥ `p`.
- **Rule of thumb:** set `temperature = 0` (or low) for structured extraction/code, adjust one knob at a time.

### Q4. Why do LLMs still struggle with counting letters or exact arithmetic?
They operate over subword **tokens**, not raw characters or symbolic math engines. Use **tool calling / calculators / code execution** whenever exact math, dates, or counts matter.

### Q5. Common causes of hallucination & practical mitigations
- Causes: parametric knowledge gaps, outdated cutoffs, noisy retrieved context, ambiguous prompts.
- Mitigations: grounded RAG with verified citations, strict JSON schemas, explicit "say I don't know" instructions, automated evals on adversarial queries, and human escalation for high-stakes decisions.
