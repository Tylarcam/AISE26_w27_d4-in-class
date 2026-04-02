# Risk Register — [Your System Name]

**Week**: 27 | **Team**: [Team Name] | **Date**: [Date]

**Minimum required**: 8 risks total
- At least 3 reliability risks
- At least 2 privacy risks
- At least 2 governance / process risks
- At least 1 security or misuse risk

**Quality bar**: Every entry must have an observable monitoring signal — if you can't measure it from your logs, traces, or eval, it does not qualify.

---

## Risk Register Table

| # | Category | Risk Statement | Severity | Mitigation | Monitoring Signal | Evidence |
|---|----------|---------------|----------|------------|-------------------|----------|
| 1 | Reliability | [e.g., Agent retrieves outdated documents and generates stale information] | Medium | [e.g., Add timestamp freshness check during retrieval] | [e.g., % retrievals where source doc exceeds freshness threshold — measurable from retrieval logs] | [e.g., `agent/agent_eval.md`, trace logs] |
| 2 | Reliability | | | | | |
| 3 | Reliability | | | | | |
| 4 | Privacy | [e.g., Synthetic data additions may introduce near-PII patterns not caught by automated checks] | High | [e.g., Manual review of synthetic examples before adding to eval set] | [e.g., PII detection flag rate in validation report] | [e.g., `synthetic_data/validation_report.md`] |
| 5 | Privacy | | | | | |
| 6 | Governance / Process | [e.g., Eval set may not cover distribution of real user queries, creating blind spots] | Medium | [e.g., Document eval set coverage assumptions in system card] | [e.g., Coverage gap metric — % query types in traces not represented in eval set] | [e.g., `evals/eval_set.jsonl`, trace logs] |
| 7 | Governance / Process | | | | | |
| 8 | Security / Misuse | [e.g., System may be prompted adversarially to retrieve and expose sensitive documents] | High | [e.g., Input validation, scope restrictions in system prompt] | [e.g., Flag rate for out-of-scope queries in agent logs] | [e.g., trace logs] |

---

## Severity Scale

| Level | Definition |
|-------|-----------|
| **High** | Likely to cause significant harm, data exposure, or system failure. Requires immediate mitigation. |
| **Medium** | Possible harm or degraded performance. Requires mitigation plan with monitoring. |
| **Low** | Unlikely or minor impact. Monitor but no immediate action required. |
