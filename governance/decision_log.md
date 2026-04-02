# Decision Log — JTC Knowledge Assistant

**Week**: 27 | **Team**: Demo Team | **Date**: 2026-02-20

---

## Decision 1: Sentence-Level Chunking

**Decision**: Use sentence-level chunking for the retrieval index rather than paragraph-level chunking.

**Alternatives Considered**:
- Paragraph-level chunking (200–400 words per chunk)
- Fixed character-length chunking (512 characters per chunk)

**Why We Chose This**:
Sentence-level chunking produced higher citation accuracy in our eval run. The retrieval unit maps directly to the answer span, which allows the agent to pinpoint the exact sentence containing the answer. Paragraph-level chunking improved generation coherence slightly but increased citation error rate because the cited chunk was often larger than the relevant answer span.

**Evidence Used**:
- `agent/agent_eval.md` — citation present rate at sentence level was 87.5% vs estimated 74% in test run with paragraph chunking
- `evals/eval_set.jsonl` — eval_002 and eval_015 both tested chunking-sensitive queries

**What We Would Revisit**:
If the knowledge base grows beyond 500 documents, re-test chunk size — larger corpora may favor paragraph chunking for context coherence to reduce retrieval noise.

---

## Decision 2: FAISS Flat Index over IVF Partitioned Index

**Decision**: Use a flat (brute-force) FAISS index rather than an IVF partitioned index.

**Alternatives Considered**:
- FAISS IVF with 10 partitions (faster retrieval, approximate results)
- FAISS HNSW (hierarchical navigable small world — fast, high quality, higher memory)

**Why We Chose This**:
Our knowledge base is small (~150 documents, ~600 chunks after sentence-level chunking). At this scale, a flat index is fast enough (<50ms retrieval) and returns exact nearest neighbors with no approximation loss. IVF and HNSW are better suited for millions of vectors where exact search is too slow.

**Evidence Used**:
- Retrieval latency measured during eval run: average 12ms per query (trace logs, agent_steps[0].action: retrieve)
- No retrieval timeouts in first 18 eval runs; timeouts appeared only on queries >20 tokens (documented in failure mode #3)

**What We Would Revisit**:
Switch to IVF or HNSW if the knowledge base exceeds 5,000 chunks or retrieval latency increases above 200ms.

---

## Decision 3: Token Budget of 1,500 per Request

**Decision**: Set the max token budget to 1,500 tokens (prompt + completion combined).

**Alternatives Considered**:
- 1,000 tokens (tighter budget, lower latency, higher citation omission risk)
- 2,000 tokens (more room for generation, higher cost and latency per query)

**Why We Chose This**:
1,500 tokens accommodated the system prompt (~400 tokens), top-3 retrieved chunks (~600 tokens average), and typical response (~500 tokens) without overflow. Analysis of eval traces showed 85% of responses completed within budget. 15% hit the limit — these are documented as a failure mode and addressed in the risk register.

**Evidence Used**:
- `agent/agent_eval.md` — max_tokens stop rate: 15% (3/20 eval queries)
- `agent/traces/agent_trace_sample.jsonl` — trace_005 shows token budget hit behavior

**What We Would Revisit**:
Increase to 2,000 tokens if max_tokens stop rate exceeds 20%. First try reducing system prompt verbosity to free up space before increasing the budget.

---

## Decision 4: Minimum Retrieval Score Threshold of 0.70

**Decision**: Set a minimum retrieval confidence threshold of 0.70 — queries where the top-1 retrieval score falls below this threshold are flagged and citations are treated as lower-confidence.

**Alternatives Considered**:
- No threshold (always cite, regardless of retrieval score)
- Threshold of 0.80 (stricter, would flag ~35% of queries)
- Threshold of 0.60 (more permissive, only flagging very low-confidence retrievals)

**Why We Chose This**:
Analysis of eval traces showed that retrieval scores below 0.70 consistently correlated with weak or tangentially related citations. Scores above 0.70 consistently produced accurate citations. Setting the threshold at 0.70 flags 25% of queries in the current eval set — an acceptable rate for monitoring without blocking too many valid responses.

**Evidence Used**:
- `agent/agent_eval.md` — queries below 0.70 threshold: 25% (5/20), citation quality degraded in all 5
- `evals/eval_set.jsonl` — eval_005, eval_006, eval_008, eval_016, eval_018 all had scores below 0.70

**What We Would Revisit**:
Tune threshold up to 0.75 if citation error rate remains above 10% after token budget fix (Decision 3).

---

## Decision 5: Include Synthetic Queries in Eval Set (30% of Total)

**Decision**: Add 6 synthetic eval queries to the evaluation set, making synthetic data 30% of the total 20-query eval set.

**Alternatives Considered**:
- No synthetic data — keep eval set as 14 real queries only
- 50% synthetic — 14 synthetic queries added (too high a proportion for a first pass)
- 20% synthetic — 3–4 queries (insufficient to fill coverage gaps)

**Why We Chose This**:
The real eval set had coverage gaps in experiment design and governance categories. Synthetic queries seeded from KB chunks filled these gaps without requiring new real user interactions. The 30% proportion kept the eval set predominantly real-query-based while meaningfully expanding category coverage. Validation confirmed the synthetic queries are within acceptable distribution bounds.

**Evidence Used**:
- `synthetic_data/validation_report.md` — all validation checks passed; rubric score distribution comparable
- `synthetic_data/synth_data_spec.md` — generation method and human review process documented
- `agent/agent_eval.md` — Coverage Notes section documents pre/post coverage improvement

**What We Would Revisit**:
Cap synthetic queries at 30% for future eval sets. If real query volume grows, reduce synthetic proportion proportionally.
