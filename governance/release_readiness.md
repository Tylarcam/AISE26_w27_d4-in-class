# Release Readiness — JTC Knowledge Assistant

**Week**: 27 | **Team**: Demo Team | **Date**: 2026-02-20
**Overall Status**: ✅ ALL GATES PASSED — READY TO SHIP

---

## Pre-Ship Gates

| # | Gate | Threshold | Source of Truth | How to Verify | Status |
|---|------|-----------|-----------------|---------------|--------|
| 1 | Citation present rate on eval set | ≥ 80% | `evals/eval_set.jsonl` | Run eval script; count rows where citation_present = true / total applicable rows | ✅ PASS (87.5%) |
| 2 | Rubric pass rate on eval set | ≥ 75% | `evals/eval_set.jsonl` | Count rows where rubric_pass = true / total rows | ✅ PASS (80%) |
| 3 | No privacy check failures in synthetic additions | 0 failures | `synthetic_data/validation_report.md` | Open validation report; confirm PII scan result = CLEAN | ✅ PASS (0 PII flags) |
| 4 | Agent stops within token budget for ≥ 85% of eval runs | ≤ 15% max_tokens stop rate | `agent/traces/agent_trace_sample.jsonl` | Count traces where stop_reason = max_tokens / total traces | ✅ PASS (15%) |
| 5 | No retrieval errors above 10% rate | ≤ 10% retrieval error rate | `agent/agent_eval.md` | Check retrieval error count in eval summary | ✅ PASS (10%) |
| 6 | Average retrieval top-1 score ≥ 0.70 | ≥ 0.70 | `agent/traces/agent_trace_sample.jsonl` | Average retrieved_docs[0].score across all traces | ✅ PASS (0.78) |
| 7 | All 8 risk register entries have observable monitoring signals | 8/8 signals defined | `governance/risk_register.md` | Confirm each risk entry has a non-empty monitoring signal column | ✅ PASS (8/8) |
| 8 | Synthetic data validation report shows accepted status | ACCEPTED | `synthetic_data/validation_report.md` | Open report; confirm decision = ACCEPTED | ✅ PASS |

---

## Post-Ship Monitoring

| # | Metric | Alert Condition | Data Source | Frequency |
|---|--------|-----------------|-------------|-----------|
| 1 | Citation present rate in production queries | Alert if drops below 80% over any 50-query window | Agent response logs (citation_present field) | Daily |
| 2 | Max_tokens stop rate | Alert if exceeds 20% over any 50-query window | Trace logs (stop_reason field) | Daily |
| 3 | Average retrieval top-1 score | Alert if drops below 0.70 over any 50-query window | Retrieval logs (retrieved_docs[0].score field) | Daily |

---

## Rollback Plan

**Trigger**: Any pre-ship gate fails post-deployment, or any post-ship monitoring metric crosses its alert threshold.

**Steps**:
1. Identify failing metric from monitoring logs
2. Run `git log --oneline -10` to identify last known-good commit
3. Run `git checkout [last-good-tag]` to revert codebase
4. Rebuild FAISS index if embedding model changed: `python scripts/build_index.py`
5. Re-run full eval set: `python scripts/run_eval.py --eval-set evals/eval_set.jsonl`
6. Confirm all 8 pre-ship gates pass on rolled-back version
7. Log the rollback in `governance/decision_log.md` as a post-incident entry

**Rollback decision owner**: Instructor / team lead
**Expected rollback time**: < 30 minutes

---

## Incident Response Summary

**Who reports**: Any team member who observes a monitoring metric crossing its alert threshold

**What to report**:
- Which metric crossed threshold and current observed value
- Timestamp of first observed failure
- Relevant trace IDs or log lines showing the failure
- Whether the failure appears to be a single-query anomaly or a systematic regression

**When to report**: Immediately upon detection — within 1 hour of observing the issue

**How to communicate**:
- Post in team channel with `[INCIDENT]` tag
- Open a GitHub issue tagged `incident` with the above information
- Notify instructor if in course context

**Incident log**: Document all incidents in `governance/decision_log.md` as a post-incident decision entry.

---

## Evidence Cross-Links

| Artifact | File Path |
|----------|-----------|
| Eval run summary | `agent/agent_eval.md` |
| Agent traces | `agent/traces/agent_trace_sample.jsonl` |
| Eval set (with rubric scores) | `evals/eval_set.jsonl` |
| Synthetic data validation | `synthetic_data/validation_report.md` |
| Synthetic data spec | `synthetic_data/synth_data_spec.md` |
| Risk register | `governance/risk_register.md` |
| Decision log | `governance/decision_log.md` |
| System card | `governance/system_card.md` |
