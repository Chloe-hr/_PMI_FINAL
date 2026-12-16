# PMI --- Project Management Intelligence

## Comprehensive project overview

**IAAC \| Master in AI for Architecture and the Built Environment \| Research Studio: Operable Futures \| 2026--2027**

**Research team:** Chloe Hraibeh, Ahmed Belahcen and Nandini Sunil Rathod\
**Document status:** Retrospective research consolidation, 14 December 2026. 

## 1. Executive summary

PMI investigates how architectural model revisions can be transformed into actionable project management intelligence. It connects building information, construction quantities, information requirements, scheduling, hypothetical cost assessment and recovery decisions within a common decision-support environment.

The project originated in Stage 02 --- Procurement and Off-Site Manufacturing --- of the studio's construction lifecycle framework, with an initial interest in tracking changes and their consequences. The research expanded upstream into design information and downstream into construction planning because procurement decisions cannot be understood independently of those relationships. The prototype does not claim to implement live supplier or manufacturing tracking.

PMI evolved from an ambition to predict construction outcomes through machine learning into a hybrid methodology: use statistical learning where evidence supports it, deterministic computation where physical quantities and explicit constraints govern outcomes, and human judgement for final decisions.

## 2. Research problem

Architectural revisions are often communicated through disconnected models, drawings, spreadsheets, schedules and messages. A geometric change may alter material requirements, information obligations, activity durations, procurement needs and project completion, yet these consequences are rarely assessed together.

The problem is not simply detecting a changed element. It is establishing a traceable relationship between that change and the decisions required to manage its consequences.

### Research question

How can artificial intelligence and integrated computational methods transform architectural model revisions into actionable project management intelligence, enabling stakeholders to anticipate consequences and evaluate informed recovery strategies?

### Objectives

-   Identify and visualize differences between IFC model revisions.
-   Translate supported geometric changes into construction quantities.
-   Connect information requirements and responsibilities to affected activities.
-   Investigate the feasibility and limitations of learned duration prediction.
-   Calculate controlled time and hypothetical cost consequences.
-   Evaluate alternative recovery strategies while preserving original programmes.
-   Investigate environmental consequences as a separate research contribution.
-   Establish a reproducible, auditable and human-governed computational workflow.

## 3. Users and value proposition

PMI is intended for project managers, architects, BIM coordinators, construction planners, quantity surveyors and information managers. Its value lies in reducing the effort required to reconcile disconnected information and making the assumptions behind proposed decisions visible. It supports professional judgement; it does not replace contractual authority, structural engineering, approved construction methods or commercial estimates.

## 4. Research methodology

The research follows a zoom-out/zoom-in approach. Zooming out identifies the lifecycle consequences of fragmented change management. Zooming in decomposes the problem into testable operations: identify an element, compare revisions, establish a quantity, associate an activity, apply a duration rule, validate a dependency, compute a programme and evaluate a recovery option.

The methodology combines dataset investigation, exploratory supervised learning, graph representation, deterministic construction rules, constrained scheduling, interface development and independent verification. Each computational claim must be bounded by its input data, assumptions and validation evidence.

## 5. Evolution of the AI research

### Initial ambition

The original ambition was to learn construction durations and costs from historical project data and use those predictions to generate or update schedules from BIM models.

### Dataset investigation

Research investigated Cambridge construction data, DSLIB and the Mendeley Construction Schedule data set (Aaditya P. Sanyal, version 1, DOI: 10.17632/9g5ntn3n4f.1). Historical experiments were limited by feature semantics, units, project grouping, availability of reliable labels and compatibility between training data and IFC-derived inputs. 

### Regression and neural networks

Historical duration research investigated a multilayer perceptron with nine inputs, hidden layers of 16 and 8 units and one output (305 trainable parameters), alongside Ridge regression and a mean baseline. Reported grouped evaluation favoured Ridge on mean MAE and RMSE over the MLP; this does not establish universal superiority. Exact numerical tables should be linked from the accepted historical evidence, not reconstructed from memory.

### Graph research

Graph representations explored relationships between elements, activities and revisions using structured graph data and GraphML. This research investigated the suitability of graph-based learning but did not establish a trained, operational GNN. Geometric contact alone is not sufficient evidence of a construction dependency.

### Methodological transition

The project moved toward a hybrid system because a learned prediction is not a substitute for verified quantities, explicit productivity assumptions, construction sequencing and resource constraints. The historical learning experiments remain a scientific contribution, including their negative findings. Neither the MLP nor Ridge is represented as deployed inference in the accepted application scope.

## 6. Computational architecture

``` mermaid
flowchart TD
 A[Rhino / Revit design sources] --> B[IFC model revisions]
 B --> C[IFC ingestion and visualization]
 C --> D[Revision comparison]
 D --> E[Concrete quantity intelligence]
 D --> F[Information intelligence]
 E --> G[Declared construction assumptions]
 G --> H[Duration and hypothetical cost]
 H --> I[CPM and CP-SAT scheduling]
 F --> J[Integrated decision support]
 I --> J
 J --> K[Recovery alternatives]
 K --> L[Human strategy selection]
 L --> M[Separate proposed programme]
 N[Historical ML and graph research] -. research evidence .-> J
 O[Environmental research] -. separate contribution .-> J
```

This is the intended computational architecture, not a claim that every connection executes live in RC6. RC6 displays imported computational programmes; RC7 is intended to connect the existing engines for live IFC-to-Gantt generation. Rhino, Revit and Speckle are interoperability research context; the exact qualified application entry point must be documented from the final release.

## 7. Six functional intelligence areas

The following headings group the reported capabilities conceptually; final UI labels should be reconciled with the accepted release.

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Area                        Role                                                          Output
  --------------------------- ------------------------------------------------------------- -----------------------------------------------------------------------------------
  Model Intelligence          IFC ingestion, visualization and revision comparison          Added, removed, modified, unchanged or unresolved elements where supported

  Construction Intelligence   Supported concrete quantities and construction associations   Quantity differences, activity inputs and declared assumptions

  Information Intelligence    Information requirements and responsibility relationships     RIBA Stage 3, 4 and 5 findings linked to activities in the reported walkthrough

  Predictive Intelligence     Rule-based assessment and historical predictive research      Duration and hypothetical cost consequences; no deployed ML inference established

  Decision Intelligence       Compare constrained recovery options                          Alternatives, justification and selected strategy

  Project Management          Integrate results and preserve decision history               Baseline, revised and proposed programme views and audit history
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Environmental Intelligence is a complementary research workstream, not a claim of a fully integrated seventh operational module.

## 8. Construction and scheduling intelligence

Supported IFC elements are associated with quantities and activities under declared construction assumptions. Concrete volumes include foundations in the controlled Multistorey comparisons. Duration calculations depend on quantities, productivity, crew assumptions and applicable calendars. Cost calculations use hypothetical direct-cost inputs; they do not constitute a complete bill of quantities or tender estimate.

Critical Path Method (CPM) establishes dependency-based scheduling relationships. OR-Tools CP-SAT supports constrained scheduling and recovery evaluation. Resource capacities, calendars and dependencies must be explicit; missing engineering information must not be silently invented. Reinforcement and formwork are excluded from the reported concrete-only assessment.

Aggregate activity working time is distinct from elapsed project makespan. An increase in work can be absorbed by available scheduling flexibility, while another change may extend the overall programme.

## 9. Information intelligence

The information research examines how design changes create information requirements across RIBA Stage 3 (Spatial Coordination), Stage 4 (Technical Design) and Stage 5 (Manufacturing and Construction). RACI concepts distinguish responsible, accountable, consulted and informed roles. These findings support coordination and prioritization, not automatic contractual assignment of responsibility.

The latest team walkthrough reports 330 linked findings for V1→V2 and 390 for V1→V3. These counts are reported interface results, not independently established counts of actual contractual failures. The exact RACI mapping and activity linkage should be traced to the accepted release evidence.

## 10. Environmental intelligence

The environmental workstream investigates the consequences of material quantity changes using explicit factor assumptions and coverage reporting. A separate controlled synthetic example reported concrete volume increasing from 5.42355 to 5.72705 m³, with illustrative A1--A3 emissions increasing from 542.355 to 572.705 kgCO2e (+30.35 kgCO2e). These values use fabricated demonstration factors, not verified product-specific environmental declarations. Reinforcement remained unresolved and the overall comparison was partial and not comparable as a complete assessment.

This example is separate from the Multistorey comparisons. Operational environmental integration and binding to the accepted application identities have not been established. No whole-building carbon or environmental optimization claim is made.

## 11. Controlled digital proof of concept

The Multistorey example examines two revisions against a common V1 baseline. Reported baseline concrete volume is approximately 202.902 m³, aggregate activity working time 3,165 minutes and hypothetical direct cost €37,646.45.

  -------------------------------------------------------------------------------------------------------------------------------------------------
  Metric                                              V1→V2 structural modifications                                         V1→V3 additional floor
  ----------------------------------- ---------------------------------------------- --------------------------------------------------------------
  Concrete increase                                                10.580 m³ (+5.2%)                                             61.154 m³ (+30.1%)

  Aggregate working time increase                                             90 min                                                        975 min

  Hypothetical direct cost increase                                        €1,849.96                                                     €11,515.58

  Baseline completion                                                  11 March 2027                                                  11 March 2027

  Revised completion                                                   11 March 2027                                                  16 March 2027

  Linked information findings                                                    330                                                            390

  Selected recovery                     Increased slab placement and finishing crews                      Beam placement crew increased from 4 to 6

  Proposed completion                                       10 March 2027, 14:00 UTC   Baseline completion date restored under declared constraints
  -------------------------------------------------------------------------------------------------------------------------------------------------

All figures are team-reported controlled results. Recovery cost is not established. The scenarios are hypothetical and are not approved construction programmes.

Three recovery alternatives were assessed for each comparison. Strategy selection creates a separate proposed programme rather than overwriting baseline or revised schedules. A recovered completion date is a conditional computational outcome, not a guarantee of real construction performance.

## 12. Harness engineering and spec-driven development

PMI's development process separates specialist responsibilities across AI and decision science, BIM and Speckle, construction planning, backend data engineering, frontend engineering, research and independent verification.

The repository constitution consists of AGENTS.md and the mission, roadmap and technology-stack documents. Specialist instructions, reusable skills, permission settings, execution hooks and Git safeguards support controlled development. Written rules and executable enforcement are distinct: a documented restriction is not proof that a safeguard operated correctly.

The methodology emphasizes explicit write boundaries, negative constraints, protected evidence, versioned handovers, isolated environments, context hygiene, deterministic tests and independent acceptance. Human contributors retain responsibility for authorization and publication. The newly consolidated constitution is retrospective documentation, not evidence that these exact documents existed at project inception.

## 13. Verification and research integrity

PMI distinguishes developer testing, independent computational verification, manual application walkthroughs and integrated release acceptance. These do not establish physical validation or real-project engineering approval.

The team reports independent computational verification of six recovery alternatives and independent RC6 acceptance within eligible scope. The 29 engine files pinned in R01.1.1 form the proposed unmodified engine basis for RC7 integration. Exact identity checks, contributor permissions, integration tests and independent acceptance must be established before claiming RC7 completion.

Historical AI experiments should retain their original evidence and limitations. Missing checkpoints, unresolved dataset provenance and incomplete feature definitions cannot be repaired by inventing results. Restricted datasets, protected materials and Málaga processing remain outside the eligible publication or execution scope unless separately cleared.

## 14. Current product status

  --------------------------------------------------------------------------------------------------------
  Capability                                       Status as reported on 14 December 2026
  ------------------------------------------------ -------------------------------------------------------
  IFC visualization and revision comparison        Demonstrated in both walkthroughs

  Concrete quantities including foundations        Demonstrated

  Information findings and activity associations   Demonstrated in walkthrough

  Duration, cost and Gantt results                 Externally computed and imported in RC6

  Recovery selection and proposed programme        Demonstrated

  Decision audit history                           Demonstrated

  RC6 independent acceptance                       Reported within eligible scope

  Live IFC-to-Gantt generation                     RC7 integration in progress; acceptance not confirmed

  Operational machine learning                     Not established

  Integrated environmental assessment              Not established
  --------------------------------------------------------------------------------------------------------

RC6 remains the accepted fallback. RC7 must not be described as accepted until its evidence is available.

## 15. Limitations and future development

The current prototype is restricted to controlled scenarios and supported concrete quantities. It does not provide complete reinforcement, formwork, procurement, logistics or whole-building carbon assessment. It cannot certify structural adequacy, real productivity, resource availability or engineering feasibility. Historical ML data limitations prevent a defensible claim of generalizable live prediction.

Future research should establish reliable IFC-to-activity training datasets, verified feature definitions, grouped external validation, complete construction quantities, supplier and manufacturing tracking, approved resource assumptions, environmental factor provenance, live integration and real-world validation with authorized industry partners.

## 16. Repository and academic deliverables

  Deliverable            Proposed repository location
  ---------------------- -----------------------------------------------
  Problem & Data Brief   docs/01_PROBLEM_AND_DATA_BRIEF/
  Project repository     AGENTS.md, spec/, research/, source and tests
  Operable prototype     Accepted application source and examples/
  Lean Canvas            docs/04_LEAN_CANVAS/
  Final presentation     docs/05_FINAL_PRESENTATION/
  IAAC blog post         docs/BLOG_POST/

Supporting documents include ARCHITECTURE.md, METHODOLOGY.md, DATA_PROVENANCE.md, HARNESS_ENGINEERING.md, AI_VS_NON_AI.md, VALIDATION_SUMMARY.md and KNOWN_LIMITATIONS.md. Preserve actual qualified source paths rather than refactoring the application to match a proposed directory tree.

## 17. Conclusion

PMI's principal contribution is a traceable approach to transforming architectural change into coordinated project management decisions. Its research demonstrates why machine learning must be evaluated against simpler baselines and why construction intelligence requires explicit physical quantities, information requirements and constraints. The prototype brings these research contributions into a shared decision-support interface while preserving the distinction between historical research, controlled computation and human authorization.

The next milestone is independently verified live computational integration, not an unsupported claim of autonomous construction management.

------------------------------------------------------------------------

**Evidence note:** This overview consolidates project discussions and team-reported results. It is not an independent audit of the repository, exact release files, historical experiment reports or publication rights. Reconcile numerical evidence, contributor-specific attribution, final UI names, dependencies and RC7 acceptance against the final source-authority records before public release. Earlier attachments may need to be supplied again for that review.
