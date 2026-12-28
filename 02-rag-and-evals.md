# 02 — RAG & Evaluation (Q&A)

### Q1. When do you choose Prompting vs RAG vs Fine-Tuning?
| Need | Best Approach |
| --- | --- |
| Fresh, private, or citable facts | **RAG** |
| Consistent tone, format, or narrow domain skill | **Prompting first → Fine-tuning** if volume/latency justifies it |
| Reducing prompt length for repeated tasks | **Fine-tuning / distillation** |

### Q2. Why does hybrid search beat dense vector search alone?
Dense embeddings capture semantics ("cancel plan" ↔ "end subscription") but often miss exact IDs, SKUs, error codes, or acronyms. Combining **BM25 (lexical)** + **dense vectors** via Reciprocal Rank Fusion (RRF) and a **cross-encoder reranker** reliably lifts retrieval recall and precision.

### Q3. How do you debug a failing RAG app?
Split diagnosis into two halves — never blame the prompt blindly:
1. **Retrieval failure:** Did the right chunk appear in top-K? Track **Recall@K** and **MRR**.
2. **Generation failure:** Given the right chunk, did the LLM answer faithfully? Track **citation grounding**, **faithfulness**, and **answer relevance**.

### Q4. Chunking tips interviewers love
- Respect document structure (headings, paragraphs, code blocks) over blind fixed-character slicing.
- Store rich metadata (`tenant_id`, `doc_id`, `updated_at`, `section`) for **RBAC pre-filtering**.
- Hash chunks for **idempotent re-indexing** and delete stale tombstones promptly.
