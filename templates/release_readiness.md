# Release Readiness — [Your System Name]

**Week**: 27 | **Team**: [Team Name] | **Date**: [Date]

---

## Pre-Ship Gates

**Minimum required**: 5–8 gates
**Rule**: Every gate must have a threshold, a source of truth, and be verifiable locally by running your repo.

| # | Gate | Threshold | Source of Truth | How to Verify | Status |
|---|------|-----------|-----------------|---------------|--------|
| 1 | Citation present rate on eval set | ≥ [X]% | `evals/eval_set.jsonl` | Run eval script, check citation field | ☐ PASS / ☐ FAIL |
| 2 | No privacy check failures in synthetic additions | 0 failures | `synthetic_data/validation_report.md` | Open validation report, check failure count | ☐ PASS / ☐ FAIL |
| 3 | Agent stops within token budget for all eval runs | 0 budget overruns | Trace logs | Check stop_reason field in all trace logs | ☐ PASS / ☐ FAIL |
| 4 | No critical errors in trace logs during last eval run | 0 critical errors | Trace logs | Grep for ERROR in trace output | ☐ PASS / ☐ FAIL |
| 5 | All risk register monitoring signals are defined and logged | All 8 signals present | `governance/risk_register.md` | Confirm each signal is observable from logs | ☐ PASS / ☐ FAIL |
| 6 | [Your gate] | [Threshold] | [Source] | [Verification method] | ☐ PASS / ☐ FAIL |
| 7 | [Your gate] | [Threshold] | [Source] | [Verification method] | ☐ PASS / ☐ FAIL |
| 8 | [Your gate] | [Threshold] | [Source] | [Verification method] | ☐ PASS / ☐ FAIL |

**Overall gate status**: ☐ All gates passed — READY TO SHIP | ☐ Gates failed — NOT READY

---

## Post-Ship Monitoring

**Minimum required**: 3 metrics

| # | Metric | Threshold / Alert Condition | Data Source | Frequency |
|---|--------|-----------------------------|-------------|-----------|
| 1 | [e.g., Citation present rate in production queries] | [e.g., Alert if drops below X%] | [e.g., Agent response logs] | [e.g., Daily] |
| 2 | [e.g., Agent stop reason distribution] | [e.g., Alert if budget stops exceed Y%] | [e.g., Trace logs] | [e.g., Per run] |
| 3 | [e.g., Retrieval freshness — source document age] | [e.g., Alert if >Z% retrievals exceed freshness threshold] | [e.g., Retrieval logs] | [e.g., Weekly] |

---

## Rollback Plan

**Trigger**: Any pre-ship gate fails post-deployment, or any post-ship metric crosses its alert threshold.

**Steps**:
1. [e.g., Revert to the previous tagged commit: `git checkout [tag]`]
2. [e.g., Re-run the full eval set to confirm metrics are restored]
3. [e.g., Confirm no new privacy failures in `validation_report.md`]
4. [e.g., Confirm all pre-ship gates pass on the rolled-back version]
5. [e.g., Notify team and log the rollback decision in the decision log]

**Rollback decision owner**: [Name / Role]
**Expected rollback time**: [e.g., < 30 minutes]

---

## Incident Response Summary

**Who reports**: [e.g., Any team member who observes a metric crossing threshold]

**What to report**:
- Which metric crossed threshold
- Current observed value vs expected threshold
- Timestamp of first observed failure
- Any relevant trace log or eval output

**When to report**: [e.g., Immediately upon detection — within 1 hour of observing the issue]

**How to communicate**:
- [e.g., Post in team Slack channel #incidents]
- [e.g., Open a GitHub issue tagged `incident`]
- [e.g., Notify instructor if in course context]

**Incident log**: Document all incidents in `governance/decision_log.md` as a post-incident decision entry.

---

## Evidence Cross-Links

| Artifact | File Path |
|----------|-----------|
| Eval results | `agent/agent_eval.md` |
| Eval set JSONL | `evals/eval_set.jsonl` |
| Agent traces | [path to trace logs] |
| Synthetic data validation report | `synthetic_data/validation_report.md` |
| Risk register | `governance/risk_register.md` |
| Decision log | `governance/decision_log.md` |
| System card | `governance/system_card.md` |
