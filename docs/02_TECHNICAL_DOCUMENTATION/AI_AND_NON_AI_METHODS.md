# AI and non-AI methods

| Task | Learned approach investigated | Non-AI approach | Current position |
|---|---|---|---|
| Change detection | None | Identity, geometry and property comparison | Rules |
| Quantities | None | Geometric extraction with declared method | Rules |
| Duration | MLP, random forest, GraphSAGE | Median, ridge, quantity divided by productivity | Explicit calculation in the prototype; learning is research |
| Activity relations | Graph neural networks | Explicit dependency rules | Rules; graph results mixed |
| Scheduling | None | CPM, CP-SAT | Solvers |
| Information requirements | None deployed | Documented RIBA rules | Rules |
| Recovery choice | None | Constraint checks, comparison, human choice | Human decision |

Why rules for the prototype: the inputs needed for a defensible prediction (aligned labels, feature definitions, grouped external validation) are not available, while rules can be inspected and checked by a planner.

Traceability for each experiment is in `research/06_predictive_intelligence/`. The least traceable part is noted there.

---
Draft prepared 14 December 2026 for team review. Not cleared for publication.
