# 04 — Inference Optimization & System Design

## Core Metrics to Quote Clearly
- **TTFT** (Time To First Token): UX responsiveness metric for streaming chat.
- **TPS** (Tokens Per Second): generation throughput per request.
- **Goodput**: requests per second meeting BOTH TTFT and TPS SLOs.

## High-Impact Optimization Levers
1. **Prompt Caching:** reuse KV states for shared system prompts / docs (cuts cost & TTFT).
2. **Continuous Batching & PagedAttention:** maximize GPU utilization across concurrent requests.
3. **Model Routing:** send easy classification/formatting to small fast models; escalate hard reasoning to frontier models.
4. **Quantization (INT8 / FP8 / INT4):** shrink VRAM and boost memory-bandwidth-bound decode speed.
5. **Streaming & Timeouts:** stream tokens immediately and cancel abandoned client connections.

## Classic Mock Design Prompts
1. **Enterprise Doc Q&A (RAG) for 50k employees:** Address tenant ACL filtering, incremental ingestion, citations, evals, and fallback when confidence is low.
2. **AI Coding Review Bot for GitHub PRs:** Combine fast deterministic linters with LLM review, bound diff size, avoid duplicate comments, and guard against prompt injection in PR text.
3. **Cost-Capped Multi-Tenant AI Gateway:** Rate limiting, token budgeting per tenant, fallback routing across providers, caching, and structured audit logs.
