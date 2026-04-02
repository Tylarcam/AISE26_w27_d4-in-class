# Demo Repo — W27D4 Governance Example

**Purpose**: This is an example of a well-structured student submission for the Week 27 integrated assignment. Use it as a reference for what quality governance artifacts look like.

**System**: JTC Knowledge Assistant — an agentic RAG system that answers questions using a course knowledge base with citation grounding.

---

## Repo Structure

```
demo_repo/
├── README.md
├── release_readiness.md          ← Pre-ship gates, post-ship monitoring, rollback plan
├── agent/
│   ├── agent_eval.md             ← Eval run summary with quantitative metrics
│   └── traces/
│       └── agent_trace_sample.jsonl  ← Sample agent interaction traces
├── evals/
│   └── eval_set.jsonl            ← Evaluation set with rubric scores
├── synthetic_data/
│   ├── synth_data_spec.md        ← Synthetic data specification
│   └── validation_report.md     ← Validation results for synthetic additions
├── data/
│   └── index/                   ← FAISS vector index (binary, not shown)
└── governance/
    ├── system_card.md            ← What the system does and doesn't do
    ├── data_sheet.md             ← Data provenance and allowed uses
    ├── risk_register.md          ← 8 risks with mitigations and monitoring signals
    └── decision_log.md           ← 5 technical decisions with evidence
```

---

## Governance Quality Bar

Every claim in every governance file references a real file path in this repo. Monitoring signals are observable from actual logs and traces — not hypothetical.
