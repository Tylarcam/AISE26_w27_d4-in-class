# System Card — [Your System Name]

**Week**: 27 | **Team**: [Team Name] | **Date**: [Date]

---

## 1. System Overview

> Describe what this system does in 1–2 paragraphs. What problem does it solve? What does it do at a high level?

[Your system overview here]

---

## 2. Intended Use

> What specific contexts and tasks is this system designed for? Be precise.

- **Primary use case**: [e.g., Answer questions about a specific knowledge base using retrieval-augmented generation]
- **Intended users**: [e.g., Students and instructors in a JTC course environment]
- **Intended environment**: [e.g., Local development, controlled educational setting]

---

## 3. Non-Use (Out of Scope)

> What must this system NOT be used for? List explicitly.

- This system must NOT be used for: [e.g., Medical, legal, or financial advice]
- This system must NOT be used for: [e.g., High-stakes autonomous decision making]
- This system must NOT be used for: [e.g., Processing real personal data outside the defined knowledge base]

---

## 4. Users and Stakeholders

| Role | Description |
|------|-------------|
| Primary users | [e.g., Students querying the system] |
| Operators | [e.g., Instructors and course staff] |
| Affected parties | [e.g., Anyone whose data is in the knowledge base] |

---

## 5. Inputs and Outputs

| | Description |
|-|-------------|
| **Input** | [e.g., Natural language query from the user] |
| **Output** | [e.g., Text response with cited source documents] |
| **Context window** | [e.g., Max N tokens per request] |
| **Retrieval source** | [e.g., FAISS index built from Week 26 knowledge base] |

---

## 6. Dependencies

| Component | Description | Version / Path |
|-----------|-------------|----------------|
| Vector store | [e.g., FAISS index] | [e.g., `data/index/`] |
| Embedding model | [e.g., sentence-transformers/all-MiniLM-L6-v2] | [version] |
| Language model | [e.g., local LLM via Ollama] | [model name] |
| Agent framework | [e.g., custom agent loop] | [path] |
| Eval set | [e.g., eval JSONL] | [e.g., `evals/eval_set.jsonl`] |

---

## 7. Evaluation Summary

> Include at least 2 quantitative metrics. Link to your eval files.

| Metric | Value | Source |
|--------|-------|--------|
| [e.g., Citation present rate] | [e.g., 87%] | [e.g., `agent/agent_eval.md`] |
| [e.g., Rubric pass rate] | [e.g., 82%] | [e.g., `evals/eval_set.jsonl`] |
| [Add metric] | | |

**Eval file references**:
- `agent/agent_eval.md`
- `evals/eval_set.jsonl`
- [Other eval files]

---

## 8. Known Failure Modes

> List at least 3 failure modes observed in your actual agent traces. Do not hypothesize — reference what you saw.

| # | Failure Mode | Source (trace reference) | Mitigation |
|---|-------------|--------------------------|------------|
| 1 | [e.g., Agent retrieves outdated document and cites stale information] | [e.g., trace log line 42] | [e.g., Timestamp freshness check on retrieval] |
| 2 | [e.g., Agent fails to cite source when confidence is low] | [trace reference] | [mitigation] |
| 3 | [e.g., Agent exceeds token budget on complex multi-hop queries] | [trace reference] | [mitigation] |
| 4 (optional) | | | |
