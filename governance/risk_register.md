# Risk Register — JTC Knowledge Assistant

**Week**: 27 | **Team**: Demo Team | **Date**: 2026-02-20

---

## Risk Register

| # | Category | Risk Statement | Severity | Mitigation | Monitoring Signal | Evidence |
|---|----------|---------------|----------|------------|-------------------|----------|
| 1 | Reliability | Agent hits max_tokens budget before appending citation, producing ungrounded response | Medium | Reduce system prompt verbosity; increase token budget from 1,500 to 2,000 | % of responses where stop_reason = max_tokens — observable from trace logs (field: stop_reason) | `agent/traces/agent_trace_sample.jsonl` (trace_005), `agent/agent_eval.md` |
| 2 | Reliability | Low retrieval confidence (score < 0.70) causes agent to cite a tangentially related document | Medium | Add minimum retrieval score threshold (0.70) — skip citation if top-1 score below threshold | % retrievals where top-1 score < 0.70 — observable from trace logs (field: retrieved_docs[0].score) | `agent/traces/agent_trace_sample.jsonl` (trace_012), `agent/agent_eval.md` |
| 3 | Reliability | Retrieval timeout on long queries (>20 tokens) causes agent to fall back to parametric memory | High | Add query length validation (max 20 tokens); optimize FAISS index with IVF partitioning | % queries triggering retrieval timeout — observable from trace logs (field: agent_steps, step action: retrieve) | `agent/traces/agent_trace_sample.jsonl`, `agent/agent_eval.md` |
| 4 | Privacy | Synthetic data additions may introduce near-PII patterns not caught by regex scan | Medium | Manual review of all synthetic queries; embed-based near-duplicate detection against real queries | PII flag rate in validation report — observable from `synthetic_data/validation_report.md` | `synthetic_data/validation_report.md`, `synthetic_data/synth_data_spec.md` |
| 5 | Privacy | Knowledge base documents may contain course materials with restricted distribution rights | Medium | Audit KB sources before indexing; document allowed uses in data sheet | License violation flags — manual audit log in `governance/data_sheet.md` | `governance/data_sheet.md` |
| 6 | Governance / Process | Eval set coverage does not include adversarial or out-of-scope queries — blind spot in quality gates | Medium | Expand eval set with adversarial queries in Week 28 | Coverage gap metric: % query types in traces not represented in eval set — compare trace categories vs eval_set.jsonl categories | `agent/agent_eval.md` (Coverage Notes), `evals/eval_set.jsonl` |
| 7 | Governance / Process | Decision log may be incomplete if team members make undocumented changes to chunking or model config | Low | Require decision log entry for any config change before merging | Decision log entry count vs git commit count for config files — observable from git log and `governance/decision_log.md` | `governance/decision_log.md` |
| 8 | Security / Misuse | System may be prompted adversarially to retrieve and surface restricted or sensitive documents | High | Add input validation; restrict system prompt scope; log all queries for review | Out-of-scope query flag rate — observable from agent logs (queries not matching KB categories) | `agent/traces/agent_trace_sample.jsonl` |

---

## Severity Scale

| Level | Definition |
|-------|-----------|
| **High** | Likely to cause significant harm, data exposure, or system failure. Requires immediate mitigation. |
| **Medium** | Possible harm or degraded performance. Requires mitigation plan and active monitoring. |
| **Low** | Unlikely or minor impact. Monitor passively. |
