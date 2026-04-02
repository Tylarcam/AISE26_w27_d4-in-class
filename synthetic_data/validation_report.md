# Synthetic Data Validation Report — JTC Knowledge Assistant

**Date**: 2026-02-18
**Validated by**: Demo Team
**Synthetic data spec**: `synthetic_data/synth_data_spec.md`
**Decision**: ACCEPTED ✅

---

## 1. Summary

6 synthetic eval queries were validated against the real eval set (14 real queries). All checks passed. Synthetic queries are accepted for inclusion in `evals/eval_set.jsonl`.

---

## 2. Distribution Comparison

### Query Length (tokens)

| | Real Queries | Synthetic Queries |
|--|-------------|------------------|
| Mean | 12.4 tokens | 13.1 tokens |
| Min | 9 tokens | 10 tokens |
| Max | 18 tokens | 16 tokens |
| Std dev | 2.3 | 1.9 |

**Assessment**: Distributions are comparable. Synthetic queries are slightly longer on average — within acceptable range.

### Rubric Score Distribution

| Score | Real (n=14) | Synthetic (n=6) | Difference |
|-------|-------------|-----------------|------------|
| 5 | 14% (2) | 33% (2) | +19% |
| 4 | 43% (6) | 33% (2) | -10% |
| 3 | 21% (3) | 17% (1) | -4% |
| 2 | 14% (2) | 17% (1) | +3% |
| 1 | 7% (1) | 0% (0) | -7% |

**Assessment**: Synthetic queries skew slightly higher in quality. This is expected — synthetic queries generated from clear source chunks tend to be well-formed. No action needed, but note this bias for Week 28 coverage expansion.

### Retrieval Score Distribution

| | Real Queries | Synthetic Queries |
|--|-------------|------------------|
| Mean top-1 score | 0.77 | 0.80 |
| % below 0.70 threshold | 28% (4/14) | 17% (1/6) |

**Assessment**: Synthetic queries retrieve slightly better on average. Consistent with well-formed questions seeded from KB chunks.

---

## 3. Topic Coverage Check

| Category | Before Synthetic | After Synthetic | Change |
|----------|-----------------|-----------------|--------|
| RAG fundamentals | 21% (3/14) | 20% (4/20) | ✅ Stable |
| Chunking and retrieval | 14% (2/14) | 15% (3/20) | ✅ Stable |
| Eval metrics | 14% (2/14) | 15% (3/20) | ✅ Stable |
| Agent failure modes | 14% (2/14) | 10% (2/20) | ⚠️ Slight drop — flagged for Week 28 |
| Governance | 21% (3/14) | 20% (4/20) | ✅ Stable |
| Experiment design | 14% (2/14) | 15% (3/20) | ✅ Stable |

---

## 4. PII Scan Results

| Check | Result |
|-------|--------|
| Email patterns (regex) | 0 matches |
| Phone number patterns (regex) | 0 matches |
| SSN patterns (regex) | 0 matches |
| Student names in queries | 0 found (manual review) |
| Identifying information in responses | 0 found (manual review) |

**PII scan verdict**: CLEAN ✅

---

## 5. Originality Check

All 6 synthetic queries were compared against real queries for near-duplicate detection (cosine similarity of embeddings):

| Synthetic Query | Most Similar Real Query | Similarity Score |
|----------------|------------------------|-----------------|
| eval_014 | eval_006 | 0.41 |
| eval_015 | eval_002 | 0.38 |
| eval_016 | eval_005 | 0.44 |
| eval_017 | eval_004 | 0.39 |
| eval_019 | eval_006 | 0.35 |
| eval_020 | eval_001 | 0.42 |

**Threshold for near-duplicate**: similarity > 0.85
**Assessment**: No near-duplicates detected. All synthetic queries are sufficiently distinct. ✅

---

## 6. Acceptance Decision

| Check | Status |
|-------|--------|
| Distribution within acceptable range | ✅ PASS |
| Rubric score distribution comparable | ✅ PASS (noted slight quality skew) |
| Topic coverage maintained | ✅ PASS (agent failure modes flagged for expansion) |
| No PII detected | ✅ PASS |
| No near-duplicates | ✅ PASS |

**Overall decision**: ACCEPTED ✅

Synthetic queries (eval_014, eval_015, eval_016, eval_017, eval_019, eval_020) are approved for inclusion in `evals/eval_set.jsonl` with `"synthetic": true` flag.

---

## 7. Limitations and Known Gaps

- Adversarial queries not yet included — planned for Week 28
- Agent failure modes category slightly underrepresented after synthetic addition
- Synthetic queries skew toward well-formed, answerable questions — may not reflect real user query distribution
