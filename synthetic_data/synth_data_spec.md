# Synthetic Data Specification — JTC Knowledge Assistant

**Week**: W27D2 | **Author**: Demo Team | **Date**: 2026-02-18

---

## Purpose

This document specifies the synthetic data added to the evaluation set during W27D2. Synthetic additions expand coverage of the eval set without requiring new real-world queries.

---

## Synthetic Data Added

| Item | Count | Description |
|------|-------|-------------|
| Eval set queries | 6 | New Q&A pairs added to `evals/eval_set.jsonl` |
| Knowledge base additions | 0 | No new KB documents added — only eval queries |

**Eval set IDs added** (synthetic=true in JSONL):
- eval_014, eval_015, eval_016, eval_017, eval_019, eval_020

---

## Generation Method

**Model used**: claude-sonnet-4-6 (prompted, not fine-tuned)
**Generation prompt template**:
```
Given this source document chunk: [chunk text]
Generate a question that:
1. Can be answered by this chunk
2. Is phrased as a student would ask it
3. Tests understanding, not just recall
4. Is not directly copied from the chunk text
```

**Human review**: All 6 synthetic queries reviewed by instructor before inclusion.

---

## Distribution Targets

Synthetic queries were generated to fill gaps in the following categories:

| Category | Real Queries | Synthetic Added | Target Coverage |
|----------|-------------|-----------------|-----------------|
| RAG fundamentals | 3 | 1 | ✅ Adequate |
| Chunking and retrieval | 2 | 1 | ✅ Adequate |
| Eval metrics | 2 | 1 | ✅ Adequate |
| Agent failure modes | 2 | 0 | ⚠️ Gap — planned Week 28 |
| Governance | 3 | 1 | ✅ Adequate |
| Experiment design | 2 | 2 | ✅ Adequate |

---

## Privacy and PII Screening

- No real user queries used as seed data
- No student names, emails, or identifying information in synthetic queries
- KB source chunks reviewed for PII before use as generation seed — none found
- Synthetic responses do not reference individuals

**Screening tool**: Manual review + regex pattern scan for common PII formats (email, phone, SSN patterns)

---

## Validation

See `validation_report.md` for:
- Distribution comparison (synthetic vs real query characteristics)
- Rubric score distribution comparison
- PII scan results
- Acceptance decision
