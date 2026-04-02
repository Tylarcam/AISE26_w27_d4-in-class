# Decision Log — [Your System Name]

**Week**: 27 | **Team**: [Team Name] | **Date**: [Date]

**Minimum required**: 5 decisions from Weeks 26–27

**Quality bar**: Every decision must reference evidence — a file path, eval result, or observed outcome. "We thought it was better" is not evidence.

---

## Decision Entry Format

Each entry must include all five fields:
1. **Decision** — what you decided
2. **Alternatives Considered** — what else you evaluated or could have chosen
3. **Why We Chose This** — the tradeoff reasoning
4. **Evidence Used** — data or results that informed the decision (with file references)
5. **What We Would Revisit** — known limitations or open questions

---

## Decision 1

**Decision**: [e.g., Use sentence-level chunking for the retrieval index]

**Alternatives Considered**:
- [e.g., Paragraph-level chunking]
- [e.g., Fixed character-length chunking (N chars)]

**Why We Chose This**:
[e.g., Sentence-level chunking produced higher citation accuracy in our eval — the agent was able to pinpoint the exact sentence containing the answer, reducing hallucination in citations.]

**Evidence Used**:
- [e.g., Eval set rubric scores in `agent/agent_eval.md` — citation accuracy was X% at sentence level vs Y% at paragraph level]
- [e.g., `evals/eval_set.jsonl` — comparison run documented in line N]

**What We Would Revisit**:
[e.g., If the knowledge base grows significantly, re-test chunk size — larger docs may favor paragraph chunking for context coherence.]

---

## Decision 2

**Decision**: [Your decision here]

**Alternatives Considered**:
-
-

**Why We Chose This**:


**Evidence Used**:
-

**What We Would Revisit**:


---

## Decision 3

**Decision**:

**Alternatives Considered**:
-
-

**Why We Chose This**:


**Evidence Used**:
-

**What We Would Revisit**:


---

## Decision 4

**Decision**:

**Alternatives Considered**:
-
-

**Why We Chose This**:


**Evidence Used**:
-

**What We Would Revisit**:


---

## Decision 5

**Decision**:

**Alternatives Considered**:
-
-

**Why We Chose This**:


**Evidence Used**:
-

**What We Would Revisit**:

