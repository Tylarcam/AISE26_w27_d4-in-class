# Agent Eval Summary — JTC Knowledge Assistant

**Eval Run Date**: 2026-02-20
**Eval Set**: `evals/eval_set.jsonl`
**Total Queries Evaluated**: 20
**Evaluator**: Automated rubric + manual spot-check

---

## Summary Metrics

| Metric | Value | Notes |
|--------|-------|-------|
| Citation present rate | **87.5%** (14/16 applicable) | 2 failures: trace_005 (token budget hit), trace_012 (low retrieval score) |
| Rubric pass rate | **80%** (16/20) | Rubric score ≥ 3 = pass |
| Average rubric score | **3.45 / 5** | |
| Agent stop reason: natural_stop | **75%** (15/20) | |
| Agent stop reason: max_tokens | **15%** (3/20) | Known failure mode — see risk_register.md |
| Agent stop reason: error | **10%** (2/20) | Retrieval timeout on 2 queries |
| Average total tokens per query | **1,142** | Token budget: 1,500 |
| Average retrieval top score | **0.78** | Threshold for reliable citation: ≥ 0.70 |
| Queries below retrieval threshold (< 0.70) | **25%** (5/20) | Citation quality degrades below this score |

---

## Rubric Score Distribution

| Score | Count | % | Interpretation |
|-------|-------|---|----------------|
| 5 | 3 | 15% | Excellent — accurate, well-cited, thorough |
| 4 | 8 | 40% | Good — accurate, cited, appropriate length |
| 3 | 5 | 25% | Acceptable — mostly correct, minor gaps |
| 2 | 3 | 15% | Poor — missing citation or factual error |
| 1 | 1 | 5% | Fail — incorrect or empty response |

---

## Failure Mode Analysis

### Failure Mode 1: Citation omission on token budget hit
- **Traces affected**: trace_005, trace_011, trace_017
- **Pattern**: Agent generates accurate content but hits max_tokens before appending citation
- **Frequency**: 15% of eval runs
- **Risk register reference**: Risk #1 (reliability)

### Failure Mode 2: Low-confidence retrieval producing weak citations
- **Traces affected**: trace_012, trace_016
- **Pattern**: Retrieval score below 0.70 — agent cites a document that is tangentially related but not the best source
- **Frequency**: 10% of eval runs
- **Risk register reference**: Risk #2 (reliability)

### Failure Mode 3: Retrieval timeout
- **Traces affected**: trace_009, trace_018
- **Pattern**: FAISS retrieval exceeds timeout threshold on long queries (>20 tokens)
- **Frequency**: 10% of eval runs
- **Risk register reference**: Risk #3 (reliability)

---

## Eval Coverage Notes

- Eval set covers 6 topic categories from the Week 26–27 knowledge base
- Synthetic queries added in W27D2 represent 30% of the eval set (6/20 queries)
- Synthetic queries validated against distribution — see `synthetic_data/validation_report.md`
- Adversarial or out-of-scope queries: **not yet covered** (planned for Week 28)

---

## Pass/Fail by Query Category

| Category | Queries | Pass | Fail | Pass Rate |
|----------|---------|------|------|-----------|
| RAG fundamentals | 4 | 4 | 0 | 100% |
| Chunking and retrieval | 3 | 3 | 0 | 100% |
| Eval metrics | 3 | 2 | 1 | 67% |
| Agent failure modes | 3 | 2 | 1 | 67% |
| Governance | 4 | 3 | 1 | 75% |
| Experiment design | 3 | 2 | 1 | 67% |
| **Total** | **20** | **16** | **4** | **80%** |

---

## Release Gate Status (from this eval run)

| Gate | Threshold | Result | Status |
|------|-----------|--------|--------|
| Citation present rate | ≥ 80% | 87.5% | PASS |
| Rubric pass rate | ≥ 75% | 80% | PASS |
| Max_tokens stop rate | ≤ 20% | 15% | PASS |
| Retrieval error rate | ≤ 15% | 10% | PASS |
| Average retrieval score | ≥ 0.70 | 0.78 | PASS |
