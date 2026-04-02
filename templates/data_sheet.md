# Data Sheet — [Your System Name]

**Week**: 27 | **Team**: [Team Name] | **Date**: [Date]

---

## 1. Data Sources and Provenance

> Where did your knowledge base data come from? Be specific about origin, collection method, and any licensing.

| Source | Description | Origin | License / Permission |
|--------|-------------|--------|----------------------|
| [e.g., Week 26 KB documents] | [e.g., Course-provided text documents] | [e.g., JTC course materials] | [e.g., Educational use only] |
| [Source 2] | | | |

**Provenance notes**:
- [Any additional notes about how data was sourced, curated, or cleaned]

---

## 2. Data Processing Steps

> How was raw data transformed before it entered the retrieval system?

| Step | Description | Tool / Method |
|------|-------------|---------------|
| 1. Chunking | [e.g., Split documents into sentence-level chunks] | [e.g., Custom chunker, chunk size N] |
| 2. Embedding | [e.g., Encoded chunks into dense vectors] | [e.g., sentence-transformers/all-MiniLM-L6-v2] |
| 3. Indexing | [e.g., Stored embeddings in FAISS index] | [e.g., FAISS, stored at `data/index/`] |
| 4. [Other step] | | |

---

## 3. Allowed Uses

> What is this data explicitly allowed to be used for?

- [e.g., Answering student queries within the JTC course context]
- [e.g., Evaluation and testing of the retrieval and agent pipeline]
- [e.g., Educational demonstration purposes]

---

## 4. Constraints (Not Allowed Uses)

> What is this data NOT allowed to be used for?

- This data must NOT be used for: [e.g., Commercial products or services]
- This data must NOT be used for: [e.g., Training a new base language model]
- This data must NOT be used for: [e.g., Any purpose outside the JTC course context]

---

## 5. Synthetic Data Policy

> Document all synthetic data added to the knowledge base or eval set. Reference your spec and validation report.

**Was synthetic data used?** Yes / No

| Item | Description | Reference File |
|------|-------------|----------------|
| Synthetic data spec | [Description of what was generated and why] | `synthetic_data/synth_data_spec.md` |
| Validation report | [Summary of validation results — within acceptable distribution?] | `synthetic_data/validation_report.md` |
| Volume added | [e.g., N synthetic examples added to eval set] | |
| Privacy check result | [e.g., No PII detected, no distribution violations] | `synthetic_data/validation_report.md` |

**Synthetic data generation method**: [e.g., LLM-generated Q&A pairs seeded from real documents]
**Validation approach**: [e.g., Distribution comparison against real data, privacy screening]

---

## 6. Data Lineage Summary

```
[Source documents]
    ↓ chunking (sentence-level, N chars)
[Chunks]
    ↓ embedding (model name)
[Dense vectors]
    ↓ indexing (FAISS)
[Retrieval index at data/index/]
    ↓ query-time retrieval
[Agent context window]
```
