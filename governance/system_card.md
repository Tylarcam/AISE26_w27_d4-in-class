# System Card — JTC Knowledge Assistant

**Week**: 27 | **Team**: Demo Team | **Date**: 2026-02-20

---

## 1. System Overview

The JTC Knowledge Assistant is an agentic RAG system that answers student questions using a curated course knowledge base. Given a natural language query, the system retrieves relevant document chunks using a FAISS vector index and generates a grounded, cited response using a local language model. The system is designed for educational use within the JTC course environment.

---

## 2. Intended Use

- **Primary use case**: Answer factual questions about course content covered in Weeks 26–27 (RAG systems, agent design, evaluation, experiment design, governance)
- **Intended users**: JTC students and instructors in a supervised educational setting
- **Intended environment**: Local development machines; not intended for public deployment

---

## 3. Non-Use

- Must NOT be used for medical, legal, or financial advice
- Must NOT be used for high-stakes autonomous decision making without human review
- Must NOT be used to process real personal data or data outside the defined knowledge base
- Must NOT be deployed publicly without additional safety review
- Must NOT be used as a replacement for instructor judgment or course materials

---

## 4. Users and Stakeholders

| Role | Description |
|------|-------------|
| Primary users | JTC students querying the system during labs and assignments |
| Operators | JTC instructors who configure and monitor the system |
| Affected parties | Anyone whose information may appear in the knowledge base documents |

---

## 5. Inputs and Outputs

| | Description |
|-|-------------|
| Input | Natural language query (text string, up to ~20 tokens typical) |
| Output | Text response with inline citation to source document(s) |
| Max context | 1,500 tokens per request (prompt + completion) |
| Retrieval | Top-3 documents by cosine similarity from FAISS index |
| Knowledge base | `data/kb/` — Week 26–27 course documents |

---

## 6. Dependencies

| Component | Description | Path / Version |
|-----------|-------------|----------------|
| Vector store | FAISS index built from KB chunks | `data/index/` |
| Embedding model | sentence-transformers/all-MiniLM-L6-v2 | v2.2.2 |
| Language model | Ollama (local LLM) | llama3.2:3b |
| Agent loop | Custom Python agent | `agent/agent.py` |
| Eval set | Rubric-scored evaluation queries | `evals/eval_set.jsonl` |
| Synthetic data spec | Synthetic eval query specification | `synthetic_data/synth_data_spec.md` |

---

## 7. Evaluation Summary

| Metric | Value | Source |
|--------|-------|--------|
| Citation present rate | **87.5%** | `agent/agent_eval.md` |
| Rubric pass rate (score ≥ 3) | **80%** | `agent/agent_eval.md`, `evals/eval_set.jsonl` |
| Average rubric score | **3.45 / 5** | `agent/agent_eval.md` |
| Average retrieval top-1 score | **0.78** | `agent/agent_eval.md` |
| Max_tokens stop rate | **15%** | `agent/agent_eval.md` |

Eval set: 20 queries (14 real, 6 synthetic — validated in `synthetic_data/validation_report.md`)

---

## 8. Known Failure Modes

| # | Failure Mode | Observed In | Frequency | Mitigation |
|---|-------------|-------------|-----------|------------|
| 1 | Citation omission when agent hits max_tokens budget before completing response | trace_005, trace_011, trace_017 | 15% | Reduce response verbosity; increase token budget |
| 2 | Weak citation when retrieval score < 0.70 — agent cites tangentially related document | trace_012, trace_016 | 10% | Add minimum retrieval score threshold before citation |
| 3 | Retrieval timeout on long queries (>20 tokens) causing fallback to parametric memory | trace_009, trace_018 | 10% | Add query length limit; optimize FAISS index |
