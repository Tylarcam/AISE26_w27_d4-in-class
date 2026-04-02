# Data Sheet — JTC Knowledge Assistant

**Week**: 27 | **Team**: Demo Team | **Date**: 2026-02-20

---

## 1. Data Sources and Provenance

| Source | Description | Origin | License / Permission |
|--------|-------------|--------|----------------------|
| Week 26 Knowledge Base | Course-provided text documents covering RAG, agent design, eval metrics, experiment design, and governance | JTC course materials authored by instructors | Educational use only — internal to JTC course |
| Eval set (real queries) | 14 student-generated evaluation queries from course exercises | JTC student sessions Week 26–27 | Course use only — no external distribution |

**Provenance notes**:
- Knowledge base documents were authored by JTC instructors specifically for course use
- No third-party datasets, web scrapes, or proprietary data sources used
- All KB documents reviewed for accuracy and appropriateness before indexing

---

## 2. Data Processing Steps

| Step | Description | Tool / Method |
|------|-------------|---------------|
| 1. Chunking | Documents split into sentence-level chunks for retrieval precision | Custom Python chunker; average chunk size ~80 tokens |
| 2. Embedding | Chunks encoded into 384-dimensional dense vectors | sentence-transformers/all-MiniLM-L6-v2, v2.2.2 |
| 3. Indexing | Embeddings stored in a flat (brute-force) FAISS index | FAISS v1.7.4; index stored at `data/index/` |
| 4. Eval set construction | Real queries collected, formatted as JSONL, manually rubric-scored | Instructor review; stored at `evals/eval_set.jsonl` |
| 5. Synthetic data addition | 6 synthetic eval queries generated and validated | See `synthetic_data/synth_data_spec.md` and `synthetic_data/validation_report.md` |

---

## 3. Allowed Uses

- Answering student questions about JTC Week 26–27 course content during labs and assignments
- Evaluation and testing of the retrieval and agent pipeline in a controlled course environment
- Educational demonstration of agentic RAG system design, governance documentation, and release readiness practices
- Instructor demonstration of governance artifact quality bar during W27D4 class session

---

## 4. Constraints (Not Allowed Uses)

- Must NOT be used for commercial products, services, or applications outside the JTC course
- Must NOT be used to train or fine-tune a base language model
- Must NOT be deployed publicly or exposed to users outside the JTC course context
- Must NOT be used to answer questions outside the knowledge base scope (medical, legal, financial, or other high-stakes domains)
- Must NOT be used to process real personal data or queries containing PII

---

## 5. Synthetic Data Policy

**Was synthetic data used?** Yes — in the evaluation set only (not in the knowledge base)

| Item | Description | Reference File |
|------|-------------|----------------|
| Synthetic data spec | 6 synthetic eval queries generated using Claude-sonnet-4-6 seeded from KB chunks; all 6 reviewed by instructor before inclusion | `synthetic_data/synth_data_spec.md` |
| Validation report | All 5 validation checks passed: distribution comparison, topic coverage, PII scan (CLEAN), originality check (no near-duplicates), acceptance decision = ACCEPTED | `synthetic_data/validation_report.md` |
| Volume added | 6 synthetic queries added to eval set (30% of 20 total) | `evals/eval_set.jsonl` (synthetic=true flag) |
| Privacy check result | No PII detected in synthetic queries or generation seed chunks | `synthetic_data/validation_report.md` — PII scan section |

**Synthetic data generation method**: LLM-generated questions seeded from real KB document chunks using a structured prompt template. Human review by instructor prior to inclusion.

**Validation approach**: Distribution comparison (query length, rubric score, retrieval score), topic coverage audit, regex + manual PII scan, embedding-based near-duplicate detection (threshold: cosine similarity > 0.85).

---

## 6. Data Lineage Summary

```
[JTC KB source documents]
    ↓ sentence-level chunking (~80 tokens/chunk)
[~600 document chunks]
    ↓ embedding (sentence-transformers/all-MiniLM-L6-v2)
[384-dim dense vectors]
    ↓ FAISS flat index build
[data/index/ — retrieval index]
    ↓ query-time top-3 retrieval by cosine similarity
[Agent context window — prompt + chunks + query]
    ↓ local LLM generation (Ollama, llama3.2:3b)
[Response with citation]
```
