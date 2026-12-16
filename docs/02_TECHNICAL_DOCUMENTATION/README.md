# Technical documentation

Independent of the final application. Anything about runtime architecture, exact versions or integration status is **awaiting integration**.

| Topic | Document |
|---|---|
| Methodology | [METHODOLOGY.md](METHODOLOGY.md) |
| Conceptual architecture | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Historical pipeline evolution | [PIPELINE_EVOLUTION.md](PIPELINE_EVOLUTION.md) |
| BIM interoperability, Rhino, Grasshopper, Speckle, IFC comparison | [BIM_INTEROPERABILITY.md](BIM_INTEROPERABILITY.md) |
| Construction, Information and Decision Intelligence | [INTELLIGENCE_MODULES.md](INTELLIGENCE_MODULES.md) |
| Predictive and environmental research | [PREDICTIVE_AND_ENVIRONMENTAL_RESEARCH.md](PREDICTIVE_AND_ENVIRONMENTAL_RESEARCH.md) |
| Quantity-driven scheduling and cost | [SCHEDULING_AND_COST.md](SCHEDULING_AND_COST.md) |
| AI and non-AI methods | [AI_AND_NON_AI_METHODS.md](AI_AND_NON_AI_METHODS.md) |
| Data provenance | [DATA_PROVENANCE.md](DATA_PROVENANCE.md) |
| Harness engineering | [HARNESS_ENGINEERING.md](HARNESS_ENGINEERING.md) |
| Spec-driven development and gaps | [SDD_AND_GAP_REPORT.md](SDD_AND_GAP_REPORT.md) |
| Independent verification | [INDEPENDENT_VERIFICATION.md](INDEPENDENT_VERIFICATION.md) |
| Scientific limitations | [SCIENTIFIC_LIMITATIONS.md](SCIENTIFIC_LIMITATIONS.md) |
| Ethics and responsibility | [ETHICS_AND_RESPONSIBILITY.md](ETHICS_AND_RESPONSIBILITY.md) |

## Specifications and diagrams
- [Acceptance criteria](../../SPEC/ACCEPTANCE%20CRITERIA/ACCEPTANCE_CRITERIA.md) and [data contracts](../../SPEC/DATA_CONTRACTS/DATA_CONTRACTS.md)
- Data architecture (source-archive path, not included) and harness engineering (source-archive path, not included)

## Known conflicts between existing documents
The four drafts that existed before this set (ARCHITECTURE, METHODOLOGY, DATA_PROVENANCE, HARNESS_ENGINEERING) are unchanged.
- `ARCHITECTURE.md` says no trained GNN is established. Research records show GraphSAGE models were trained experimentally; none is qualified or deployed. Use the second wording.
- Release names differ (RC4 in `SPEC/CONSTITUTION/tech_stack.md`, RC6 to RC9 elsewhere). The final release identity is awaiting integration.

---
Draft prepared 14 December 2026 for team review. Not cleared for publication.
