*Finkeissen Research Program — an epistemic pipeline for auditable AI: admissibility rules, STOP conditions, admissible knowledge, falsifiable hypotheses.*

**Two ways in**
- **Quick start with an AI assistant:** paste this into your assistant — *"Open https://github.com/finkeissen and explain how the repositories fit together. Start with finkeissen/finkeissen, then research-program/llms.txt."* ([`llms.txt`](https://github.com/finkeissen/research-program/blob/main/llms.txt) · [`ai.txt`](https://github.com/finkeissen/research-program/blob/main/ai.txt))
- **Read it yourself (audit, citation):** follow the pipeline below, Step 0 → Step 6, and the application repositories.

**Books & preview PDFs:** [finkeissen.github.io/research-program](https://finkeissen.github.io/research-program/) · [English](https://finkeissen.github.io/research-program/en/) · [Amazon](https://www.amazon.de/dp/B0F74J5ZD3) · [Research program repository](https://github.com/finkeissen/research-program)

**Books on GitHub:** [book index with all 20 titles, manifests and direct PDF links](https://github.com/finkeissen/research-program/tree/main/books) · [German preview PDFs](https://github.com/finkeissen/research-program/tree/main/books/german) · [English preview PDFs](https://github.com/finkeissen/research-program/tree/main/books/english) · [full-text Markdown editions (older editions, English)](https://github.com/finkeissen/research-program/tree/main/books/md). Current editions are print books (Amazon).

## Maximally Truth-Seeking Pipeline for<br>Reliable & Auditable AI

*This repository documents an evolving research-program dedicated to establishing structural logical rigor, rather than presenting a finished software product.*

**Core mission:** Uncover hidden assumptions before they support hallucinations

Central entry point to the **Ekkehard Finkeissen Research Architecture**
- Coherent and constraint-based **epistemic framework**
- Infrastructure for auditable **knowledge and decision systems**
- The repositories together form one **pipeline** and must be interpreted together
- **Core Principle**: Any statement not explicitly bound to a concrete problem context is treated as epistemically inadmissible → processing stops
- Actively exploring pathways to **stabilize AI systems** (e.g. LLMs) against hallucinations and unbound generalizations via epistemic constraints
Modern AI systems produce claims without explicit epistemic binding. This pipeline enforces context-bound admissibility as a hard constraint.

**This pipeline** enforces epistemic governance through:
- Explicit binding of every statement to a concrete problem context
- Hard STOP conditions on unbound generalizations
- Traceable knowledge provenance and audit trails

---
The following cyclical pipeline is a **constraint architecture for epistemic governance** in which admissibility precedes claims:
**The pipeline is cyclical:** artifacts can regress to Legacy when admissibility fails.
**Examples:** → see Matrix repository

**What it is NOT:**
- Not a prompt framework
- Not an absolute or unquestionable knowledge-base
- Not an LLM wrapper

**Pipeline Status (December 2026)**: The architecture is **actively maintained** and evolves sequentially. It is intentionally still in a research and refinement phase.

**Current Maturity**
- **research-program** — Mature epistemic core and admissibility rules (conceptually stable)
- **mms** — Normative requirements and prompt-based reference implementation are stable; full native Python implementation is under active development but not yet complete
- **matrix** — First curated knowledge instantiations (in active development)
- **hypotheses** — Early stage with initial falsifiable claims
- **predictions** — Early stage with verifiable projection artifacts
- **accountability** — The state of being answerable; quality management and audit as the action behind it; draft
- **legacy** — Stable non-operational archive
- **invest / life** — Application layers (varying maturity)

**Overall**: Actively maintained · Sequentially evolving · Deliberately minimal. Not yet a production-ready framework. Contributions welcome under the architectural constraints of the research-program.

## Where this goes — and what already stands

Each direction below is paired with something that exists today. Vision here; verification in the repositories.

| Direction | Already standing |
|---|---|
| Governance of knowledge at scale — a matrix beyond **ten million elements** | The governance layer (mms) and the matrix engine exist; scaling results are published as they come in (see releases) |
| A **machine-readable intake channel**: structured output of audited knowledge into existing systems | The output format (line-based JSONL, corruption-resistant, low-memory) is specified in mms |
| **Citable science**: every artifact referenceable | CITATION.cff and tagged releases in research-program, matrix, mms, hypotheses |
| **Readable by machines and humans alike** | `llms.txt` / `ai.txt` entry points across all repositories; a public hub at finkeissen.github.io |

What the program becomes beyond this — the applications it enables — will be announced here, in due time. No product claims are made before the evidence stands in a repository.

**The Epistemic Problem: Human Defensiveness & AI Hallucination**: Human researchers, driven by conscious or unvoiced defense mechanisms (such as rationalization or selective bias), routinely omit the exact boundaries of their claims to protect their hypotheses. Modern AI systems ingest these un-bound generalizations and scale them into hallucinations. This pipeline acts as an uncompromising logical counter-measure.

**Research areas:**
- epistemic governance  
- epistemic admissibility  
- constraint-based reasoning  
- knowledge provenance  
- AI safety  
- hallucination mitigation  
- scientific workflows for AI  
- verification of claims  
- formal reasoning for LLM systems  
- auditable decision systems
- uncover hidden assumptions

## 🗑️ Step 0 – Legacy
**Garbage collection**: Active sink for inadmissible or unresolved artifacts. https://github.com/finkeissen/legacy

## 🔬 Step 1 – Research-Program
**Foundation**: epistemic admissibility rules, STOP conditions, and core grammar. https://github.com/finkeissen/research-program

## ⚙️ Step 2 – Matrix-Management-System (MMS)
**Constraint execution and governance layer**: Enforces epistemic admissibility rules, STOP conditions, and knowledge transitions across the pipeline. The normative specification and prompt-based reference implementation are stable and usable. A complete native Python DBMS-style implementation is under active development but not yet finished. It holds the schema: the form every entry must have.
https://github.com/finkeissen/mms

## 🧩 Step 3 – Matrix
**Knowledge**: matrix registers admissible knowledge artifacts with their originating context. History is part of the matrix as far as it consists of facts about the past. A hypothesis can be recorded there too, not as a fact but as a hypothesis about facts: that it exists is a fact. Its testing belongs in Step 4. The matrix holds the content (data) stored under the schema of Step 2; it changes only through a verdict recorded in Step 4. https://github.com/finkeissen/matrix

## 🔍 Step 4 – Hypotheses
**New ideas**: versioned, falsifiable claims derived from the epistemic core. Same logic as the matrix, with its own schema (claim, test rule, run state, verdict). It is the append-only log of what was tested and with what outcome; it points to the run and to the stored result, and holds neither. https://github.com/finkeissen/hypotheses

## 📈 Step 5 – Predictions
**Planning**: operationally verifiable projections derived from hypotheses and matrix. https://github.com/finkeissen/predictions

## 🧭 Step 6 – Accountability
**State**: answerable. Sincerity calls for action; quality management and audit are that action. Accountability is the state it produces: an addressee, a named bearer, a trail, and an answer to every recommendation. It can be present or absent, and it can be checked at a given version. Credibility is what others attribute to a system in this state. It recommends, never orders; each stage answers (adopted, declined with reason, deferred, open since). https://github.com/finkeissen/accountability

```mermaid
flowchart TD
    L["🗑️ Step 0 – Legacy"] -->|"candidates"| R["🔬 Step 1 – Research-Program"]
    R -->|"interface_rp_mms"| M["⚙️ Step 2 – MMS"]
    M -->|"interface_mms_matrix"| X["🧩 Step 3 – Matrix"]
    X -->|"contract pending"| H["🔍 Step 4 – Hypotheses"]
    H -->|"interface_hyp_pred"| P["📈 Step 5 – Predictions"]
    P -->|"INTERFACES (internal)"| A["🧭 Step 6 – Accountability"]
    M -.->|"STOP ⤴️ Legacy"| L
    X -.->|"STOP ⤴️ Legacy"| L
    H -.->|"STOP ⤴️ Legacy"| L
    P -.->|"STOP ⤴️ Legacy · feedback ⤴️ Hypotheses, Matrix"| L
```

Steps 0–6 describe **states**: roles, rules, results of runs. The processes, the running itself (the test runs), belong to the application layers below.

---

# Application

## 🚀 Invest
**Action**: generalized investment grammar. Deliberate allocation of scarce resources (time, energy, attention, trust, health, coordination, money,…) toward learning and future gain under uncertainty – beyond finance. Explicit multi-level evaluation: person ↔ group, trade-offs, collateral damage, distributional effects. https://github.com/finkeissen/invest

## 🧬 LIFE Art Framework - observing the self-reflecting pipeline (intuition)
**Intuition**: Framework and art projects about life — grounded in the research-program, yet not formally bound. Contributions are welcome - if they operate under the architectural constraints of this repository. https://github.com/finkeissen/life

---
Status: actively maintained · sequentially evolving · deliberately minimal

→ External references: https://x.com/EFinkeissen  
→ Books: https://www.amazon.de/dp/B0F74J5ZD3


**Current Research Stage**: The architectural framework is conceptually defined across all steps (0–6); step 6 (accountability) is a first draft. Current active work focuses on the formal grammar of the `research-program` constraints and the execution logic of the `mms` pipeline interface. Validation is iterative: we test the pipeline by feeding it historically flawed scientific papers to verify if the hard STOP conditions reliably trigger where human peer-review historically failed.
