# Agent-Based AI Decision Support for Process Intelligence

**Master's thesis · M.Sc. Data Analytics and Decision Science · RWTH Aachen University · 2026**
Rahul Gupta · First examiner: Prof. Dr. Thomas Lontzek (Chair of Computational Economics) · Second examiner: Prof. Dr. Sven Müller (Chair of Data and Business Analytics)

> This repository is an overview of the research only. It contains no source code, no data and no prompts.

## The problem

Process intelligence tools show **what happened** in a business process: bottlenecks, process variants, deviations from the standard. They cannot say **why** it happened, **whether it is a problem**, or **what to do**.

Example: a dashboard reports a median waiting time of 4.2 hours at "Approve Order". Without a target, an owner and a known cause, that number cannot be turned into a decision. I call this the **Interpretive Gap**.

Adding a large language model does not close the gap by itself. It fails in two opposite ways:

| Too little context | Too much context |
|---|---|
| **Information starvation:** the model fills the gap from its training data and guesses | **Overfeeding:** pre-written answers are pasted in, and the model only repeats them |

The research target is the middle: **knowledge that enables reasoning without replacing it**.

## Research question

> Which information must an AI agent receive beyond the outputs of a process intelligence tool, how should that information be represented, and why?

## Contributions

1. **A knowledge grounding taxonomy.** Six kinds of knowledge that no event log contains, derived from four typical process analysis use cases (bottlenecks, variant comparison, conformance root cause, resource allocation):

   | Category | Answers the question |
   |---|---|
   | Interpretive | Is this value acceptable? |
   | Normative | Is this a deviation from the rules? |
   | Organizational | Who can act? |
   | Temporal and situational | Why now? |
   | Causal | Why at all? |
   | Constraint | Is the action feasible? |

2. **A knowledge representation principle.** The form follows the reasoning: exact targets and rules need exact lookup, policies are found by meaning, causes are followed as paths in a graph, and the analyst's current situation is taken from the user at runtime.

3. **A knowledge-grounded agent workflow** with a **sufficiency check** (is the evidence enough to answer?) and a **reflection layer** (does the answer cite its sources and respect the constraints?). Nine of the ten designed steps are implemented in the prototype.

4. **An evaluation design** with a layer-by-layer ablation (plain LLM → documents → process data → both → full agent) and an independent validation against expert-authored reference answers.

## Key findings

- **8 of 8** objective test cases on an independent dataset (fictional manufacturing company, about 100,000 events, reference answers fixed in advance by a domain expert) matched the reference exactly or within tolerance. The validation also revealed two architecture gaps that the synthetic tests had missed; both were fixed at the root.
- **0 of 15** repeated runs of a key trap question gave the plausible but wrong answer. The observed failure mode was caution (declining or asking for clarification), not hallucination.
- In **113 of 140** full-agent runs, the sufficiency check detected missing context and asked the analyst instead of answering blind.
- **More knowledge was not automatically better.** Answer quality did not rise step by step with each added layer; after five repetitions, the documents-plus-process-data configuration and the full agent were within 0.07 points (exploratory, LLM-as-a-judge scoring).

## Limitations

The main experiments cover one process domain (order-to-cash) and use a free open-weight model. The ablation was scored by one language model under three evaluator personas rather than by a human expert panel, so those scores are exploratory.

## Technology used

Python · LangGraph (agent orchestration) · ChromaDB (document retrieval) · PM4Py (process mining) · NetworkX (knowledge graph) · Object-Centric Event Logs (OCEL 1.0 / 2.0) · Model Context Protocol · open-weight LLM backend

## Keywords

AI agents · process intelligence · process mining · knowledge grounding · retrieval-augmented generation · knowledge graphs · decision support

---

The thesis, source code and data are not public. The data used in the evaluation is confidential or synthetic and is not shared.
