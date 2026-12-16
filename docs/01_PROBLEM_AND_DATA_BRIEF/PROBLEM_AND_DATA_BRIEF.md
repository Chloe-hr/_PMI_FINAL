# Problem and data brief

PMI (Project Management Intelligence), IAAC Operable Futures. Chloe Hraibeh, Ahmed Belahcen, Nandini Sunil Rathod.

## 1. Research context
Architectural models are revised throughout a project. Our working premise is that the consequences for quantities, information, time, cost and resources are often traced by hand, in separate tools and late. This premise has not been measured with a user study.

## 2. Project stage: Stage 02, Procurement and Off-Site Manufacturing
This is the research entry point. It is where design information is turned into commitments for supply and fabrication, so we expect a late or poorly understood change to be costly here.

- **Upstream (design):** model revisions, specifications, information due at RIBA stages 3 to 5.
- **Downstream (execution):** construction sequence, crews, concrete placement, handover date.

The prototype does not track suppliers, factory production or logistics.

## 3. Problem segmentation
Zoom out: design, then procurement and off-site manufacture, then site execution.
Zoom in: one changed element, its quantity, the activities it affects, the information it requires and the decision it forces.

| Segment | Question it answers | PMI module |
|---|---|---|
| Change | What differs between two revisions? | Model Intelligence |
| Quantity and work | What construction work does that imply? | Construction Intelligence |
| Information | What information is now needed, at which stage, linked to which activity? | Information Intelligence |
| Time and cost | What happens to the programme and cost? | Scheduling and cost |
| Response | Which recovery option should a person choose? | Decision Intelligence |

Diagrams: problem segmentation (source-archive path, not included).

## 4. Research questions
Main question, as recorded in the project overview:

> How can artificial intelligence and integrated computational methods transform architectural model revisions into actionable project management intelligence, enabling stakeholders to anticipate consequences and evaluate informed recovery strategies?

Working sub-questions (proposed wording, for team confirmation):
1. Can element-level change be traced from IFC revisions to quantities and activities?
2. Can learned models estimate durations better than simple baselines on eligible data?
3. Does graph structure add predictive value for construction activities?
4. Which parts of the chain are better served by explicit rules and constraint solving?

## 5. Syllabus questions
From section 1.1 of the Operable Futures syllabus.

| Question | PMI answer |
|---|---|
| Where is the problem: which moments are slow, wasteful or risky, and who experiences them? | The assessment of a design revision. Planners, cost staff, BIM coordinators and procurement teams carry the delay and the risk of acting on incomplete information. |
| What data exists? | IFC models, activity and schedule records, quantities, RIBA and RACI structures, external research datasets (section 7). |
| What could AI generate, and why AI rather than a rule, script or skilled person? | Duration estimates and relational representations were investigated. The evidence did not support a deployable model, so quantities, dependencies, scheduling and costing use rules and solvers. See [AI and non-AI methods](../02_TECHNICAL_DOCUMENTATION/AI_AND_NON_AI_METHODS.md). |
| Where are the limits, and how is output verified against physical reality? | Reference checks and independent review verify computation only. No result has been validated against a built project. |
| Who is affected, who uses it, who carries risk, who is responsible? | See section 6 and [ethics and responsibility](../02_TECHNICAL_DOCUMENTATION/ETHICS_AND_RESPONSIBILITY.md). |

**Open item:** the syllabus asks the brief to answer "the 8 questions" but the copy available does not list them. The table above covers the questions it does list. The team needs to confirm which eight are meant (the Heilmeier Catechism appears among the references and may be the source; this is not established).

## 6. Stakeholders
| Stakeholder | Interest | Responsibility kept by a person |
|---|---|---|
| Architect and design team | Effect of a revision | Design intent |
| BIM coordinator | Identity and model quality | Model issue and acceptance |
| Project or construction manager | Programme and recovery | Choosing a strategy |
| Planner | Activities, logic, resources | Approving a programme |
| Cost consultant | Cost effect | Approving rates and costs |
| Procurement and off-site manufacturer | Lead times, re-issued information | Orders and fabrication |
| Site team | Sequence and crews | Safe execution |
| Client | Time and cost exposure | Accepting change |

## 7. Existing data
| Data | Use | Location | Status |
|---|---|---|---|
| Multistorey IFC V1, V2, V3 (synthetic) | Controlled revision comparison | `data/synthetic/multistorey/` | Permission to publish not recorded |
| Comparison, quantity, information, time and cost outputs | Demonstration evidence | `data/outputs/` | Team-reported, controlled |
| RIBA rules and RACI material | Information requirements | `data/reference/` | Project responsibility binding not established |
| Cambridge, DSLIB, Mendeley, Ghent | Exploratory research | `data/raw/datasets/` (documentation, no training rows) | Licences to be confirmed |

Full register: `data/DATA_REGISTER.csv`. Sources and licences: `data/provenance/`.

## 8. Missing data
- Aligned labels linking a model revision to real activity durations.
- Approved productivity, crew, calendar and rate declarations for a real project.
- Reinforcement and formwork quantities suitable for planning.
- Complete current engine inputs (awaiting integration).
- Verified environmental factors and A4 to A5 evidence.
- Site outcomes against which predictions could be validated.

Missing values are treated as unresolved, never as zero.

## 9. Provenance and quality
Copied files are recorded with source, version and SHA-256. A matching hash shows the copy is faithful; it says nothing about correctness or permission. Known quality limits: synthetic models, small or incomplete external datasets, unclear feature definitions in some historical data, and one superseded information result kept apart in `superseded_inconsistent/`.

## 10. AI opportunities
- Duration or risk estimation, once traceable project labels exist.
- Learning over activity and element graphs, against equal-information baselines.
- Assisting information classification with human review.

## 11. Non-AI methods
Element identity comparison, quantity rules, explicit dependencies, CPM, CP-SAT, documented RIBA rules and arithmetic costing.

Data architecture: diagram (source-archive path, not included).

## 12. Limitations
Controlled, concrete-only scenarios; hypothetical durations and costs; no engineering approval; no operational machine learning; no integrated carbon assessment.

## 13. Expected contribution
A traceable chain from architectural change to a human decision, with each step labelled by the kind of evidence behind it, and an honest account of where learned models did and did not help.

---
Draft prepared 14 December 2026 for team review. Not cleared for publication.
