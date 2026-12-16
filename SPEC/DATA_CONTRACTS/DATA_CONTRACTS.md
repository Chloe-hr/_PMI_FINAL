# Data contracts: established research contracts

**These are not the final RC9 runtime contracts.** They record what eligible research sources establish, and must be reconciled against Nandini's delivery. Nothing here was inferred: where a field, type or unit is not established it says so.

## Sources
| Key | Source (local research or data folder) | Kind |
|---|---|---|
| CDC | `research/10_harness_engineering/spec_driven_development/architecture/canonical_data_contracts.md` (draft, version 5.0.0) | Design specification |
| TRC | `research/03_model_intelligence/revision_comparison/implementation/thesis_revision_contract_v0.2.md` | Proposed prototype contract |
| EIC | `research/10_harness_engineering/spec_driven_development/contracts/engineering_input_contract.md` (version 1) | Fixture contract |
| SCH | `research/08_scheduling_and_cost/resource_constraints/architecture/scheduling_engine_specification.md` | Design specification |
| CST, TIM, ENV | Cost, Time and Environmental contracts under `decision_intelligence_specification/` | Design specification |
| PRD | `research/06_predictive_intelligence/experimental_evaluation/performance_ai_research/PREDICTION_INTEGRATION_CONTRACT.md` | Proposed contract |
| OBS | Column or key names of files in `data/` | Observed structure only |

Material attributed to Ahmed or teammate A, restricted and catalogue-derived files were not used.

## Common rules (CDC)
- Every record has an opaque `id`, unique in the project bundle; references are by ID. Records carry `evidence_ids`.
- Units: m, m2, m3, kg, calendar minutes, worker-hours, machine-hours, ISO dates and timezone-bearing timestamps. Source units and conversions are kept in provenance.
- Unknown optional values are omitted and raise an issue where used. Missing is never zero.
- Derived facts list their inputs, formula or rule version and assumptions.

## 1. IFC model inputs
**ModelVersion** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| project_id | string | Required |
| sha256 | string | Required |
| source_uri | string | Required |
| namespace | string | Required |
| ifc_schema | string | Required |
| imported_at | date-time | Required |
| parent_id | string | Optional or conditional |


Validation (TRC section 6, proposed): STEP envelope with one `FILE_SCHEMA`; IFC4 only; parses; no dangling references; supported representations; exactly one length unit; acyclic rigid placements; valid unique GlobalIds; every element in one storey. The first failing gate refuses the file.

## 2. Revision identities
**Project** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| name | string | Required |
| country | string | Required |
| region | string | Required |
| timezone | string | Required |
| start_date | date | Required |
| preferred_completion | date | Optional or conditional |


Observed comparison record (OBS): `baseline` and `revised` each carry `revision_id`, `role`, `file_sha256`, `original_filename`, `seq`; plus `engine.identity`, `engine.script_sha256`, `eligibility.real_project_eligible`, `limitations`.

Rules: each revision binds a distinct source SHA-256 (EIC). Upload order is not evidence that one file derives from another.

## 3. Element identities
**BIMElement** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| model_version_id | string | Required |
| global_id | string | Required |
| ifc_class | string | Required |
| source_step_id | integer | Required |
| container_id | string | Optional or conditional |
| geometry_digest | string | Optional or conditional |
| classification | string | Optional or conditional |


Rules: identity is model version plus namespace plus IFC GlobalId (22 characters); STEP IDs locate entities within one file only and are never used as identity (CDC, TRC).

## 4. Geometry extraction
Observed columns in `data/processed/quantities/p02_reference_run1/geometry.csv` (types and units not declared in the file): `element_id`, `status`, `reason`.

Observed columns in `data/processed/quantities/p02_reference_run1/elements.csv` (types and units not declared in the file): `id`, `evidence_ids`, `model_version_id`, `global_id`, `ifc_class`, `source_step_id`, `container_id`, `classification`, `name`, `object_type`, `predefined_type`.

Rules (TRC): bounding boxes are screening evidence only and never create a support relationship. Unresolved geometry is reported with a reason and never counted as unchanged. Supported representation types for the final application: not established.

## 5. Model comparison
**DesignChange** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| old_version_id | string | Required |
| new_version_id | string | Required |
| kind | added/removed/modified/unresolved | Required |
| old_element_ids | array of string | Required |
| new_element_ids | array of string | Required |
| changed_fields | array of string | Required |
| quantity_deltas | array of object | Required |
| match_approval_id | string | Optional or conditional |


Classes (TRC): `ADDED`, `REMOVED`, `UNCHANGED`, `MODIFIED`, `UNRESOLVED_IDENTITY`, `UNRESOLVED_GEOMETRY`. Change channels: `attribute`, `quantity`, `material`, `type`, `geometry`, `placement`, `storey_containment`.

Proposed tolerances (for review, not engineering approvals): length 1e-6 m; volume 1e-8 m3; rotation unset.

Observed columns in `data/changes.csv` (types and units not declared in the file): `global_id`, `ifc_type`, `element`, `status`, `change_types`, `geometry_changed`, `what_changed`.

## 6. Construction quantities
**QuantityRecord** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| element_id | string | Required |
| kind | length/area/volume/mass/count | Required |
| basis | string | Required |
| method | ifc_quantity/geometry/manual | Required |
| status | accepted/missing/disputed | Required |
| value | number | Optional or conditional |
| unit | m/m2/m3/kg/each | Optional or conditional |
| raw_value | number | Optional or conditional |
| raw_unit | string | Optional or conditional |
| reason | string | Optional or conditional |


**QuantityAllocation** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| quantity_id | string | Required |
| work_item_id | string | Required |
| amount | number | Required |
| unit | m/m2/m3/kg/each | Required |
| operation_scope | string | Required |


Observed columns in `data/processed/quantities/p02_reference_run1/quantities.csv` (types and units not declared in the file): `id`, `evidence_ids`, `element_id`, `kind`, `basis`, `method`, `status`, `value`, `unit`, `raw_value`, `raw_unit`, `reason`, `measurement_method`.

Rule: allocate no more than the accepted physical quantity in the same operation scope.

## 7. Material classification
**MaterialRecord** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| element_id | string | Required |
| name | string | Required |
| basis | string | Required |
| grade | string | Optional or conditional |
| fraction | number | Optional or conditional |
| quantity_ids | array of string | Optional or conditional |
| density_kg_m3 | number | Optional or conditional |


Observed columns in `data/processed/quantities/p02_reference_run1/materials.csv` (types and units not declared in the file): `id`, `evidence_ids`, `element_id`, `name`, `basis`, `grade`, `fraction`, `classification`.

Observed columns in `data/processed/quantities/p02_reference_run1/classifications.csv` (types and units not declared in the file): `element_id`, `category`, `family`, `storey_id`, `storey`, `rule_ids`, `material_ids`, `candidate_library_item`, `scope`, `element_evidence_ids`, `material_evidence_ids`, `approval_ids`, `review_input_ids`.

Rule (EIC): catalogue candidates are marked candidate only and are not assumed.

## 8. Construction activities
**WorkItem** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| model_version_id | string | Required |
| operation | string | Required |
| scope_key | string | Required |
| quantity_unit | m/m2/m3/kg/each/none | Required |
| approval | proposed/approved/blocked | Required |
| catalogue_code | string | Optional or conditional |
| bundle_group | string | Optional or conditional |


**WorkPackage** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| model_version_id | string | Required |
| zone_id | string | Required |
| work_item_ids | array of string | Required |
| method_id | string | Required |
| pour_id | string | Optional or conditional |


**ConstructionActivity** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| work_package_id | string | Required |
| work_item_ids | array of string | Required |
| kind | productive/elapsed_hold/milestone | Required |
| status | planned/ongoing/completed | Required |
| actual_start | date-time | Optional or conditional |
| actual_finish | date-time | Optional or conditional |
| release_rule_id | string | Optional or conditional |


Observed columns in `data/processed/quantities/p02_reference_run1/activities.csv` (types and units not declared in the file): `id`, `package_id`, `element_ids`, `work_item`, `name`, `kind`, `quantity_ids`, `dependency_rule_ids`, `classification_rule_ids`, `control_ids`, `required_input_ids`, `pending_approval_ids`, `schedulable`, `blockers`, `duration`, `cost_treatment`.

## 9. Activity dependencies
**ActivityDependency** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| predecessor_id | string | Required |
| successor_id | string | Required |
| relation | FS/SS/FF/SF | Required |
| lag_minutes | integer | Required |
| lag_basis | elapsed/working | Required |
| approval_id | string | Required |


Observed columns in `data/processed/quantities/p02_reference_run1/dependencies.csv` (types and units not declared in the file): `predecessor_id`, `successor_id`, `relation`, `rule_id`, `state`, `option`, `condition`, `lag`.

Rules: only declared dependencies create cross-element edges; contact alone does not (EIC). Precedence must be acyclic. FS, SS, FF, SF semantics are defined in SCH.

## 10. Resource constraints
**Crew** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| project_id | string | Required |
| workers_by_trade | map of integer | Required |
| calendar_id | string | Required |


**EquipmentResource** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| project_id | string | Required |
| equipment_class | string | Required |
| units | integer | Required |
| calendar_id | string | Required |
| asset_ids | array of string | Optional or conditional |


**ProductivityReference** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| provider | string | Required |
| release | string | Required |
| code | string | Required |
| region | string | Required |
| declared_unit | string | Required |
| declared_amount | number | Required |
| allowance_basis | string | Required |
| worker_hours_by_trade | map of number | Required |
| machine_hours_by_class | map of number | Required |
| demand_coverage | complete/partial | Required |
| concept_date | date | Optional or conditional |


**DurationEstimate** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| activity_id | string | Required |
| productive_hours | number | Required |
| elapsed_hold_minutes | integer | Required |
| worker_hours_by_trade | map of number | Required |
| machine_hours_by_class | map of number | Required |
| method | engineering/approved_correction | Required |
| assumption_ids | array of string | Required |
| quantity_allocation_ids | array of string | Required |
| productivity_reference_ids | array of string | Required |
| crew_id | string | Optional or conditional |
| baseline_estimate_id | string | Optional or conditional |
| release_rule_id | string | Optional or conditional |


Rules (SCH): cumulative capacity by trade, equipment and reusable formwork pool; no-overlap for exclusive assets. Capacity may be missing, finite, or explicitly unconstrained with provenance (EIC).

## 11. Working calendars
**ProjectCalendar** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| project_id | string | Required |
| timezone | string | Required |
| working_windows | array of object | Required |
| window_start | date-time | Required |
| window_end | date-time | Required |


Rules (SCH): integer UTC minute axis with a proposed 15-minute tick; IANA timezone; windows disjoint and half-open; holidays and daylight saving expanded to absolute intervals.

## 12. Cost assumptions
**CostReference** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| provider | string | Required |
| release | string | Required |
| code | string | Required |
| region | string | Required |
| currency | string | Required |
| price_date | date | Required |
| declared_unit | string | Required |
| declared_amount | number | Required |
| amount | number | Required |
| category | material/labor/equipment/overhead/scenario/bundle | Required |


Rules (CST): a rate needs source ID, issuer, version or period, currency, region, unit, inclusions and exclusions. Direct linear cost is billable quantity times compatible rate, in decimal arithmetic. Unresolved lines are reported and withhold a full total. No rate values are reproduced here.

## 13. Information requirements
Observed (OBS, information result): `requirement_id`, `global_id`, `requirement_type`, `requirement_status`, `requirement_origin`, `discipline`, `description`, `assumptions`, `derived_by_rules`, `source_evidence`, `provenance`, `approval_status`, `manual_confirmation`. Types are not declared.

Impact records add `impact_id`, `activity_id`, `riba_stage`, `priority_stage`, `affected_deliverable`, `rule_ids`, `rationale`, `unresolved_conditions`, `outstanding_approval`.

Observed columns in `data/activity_mapping.csv` (types and units not declared in the file): `ifc_type`, `activity_id`, `possible_impact`.

## 14. RIBA phases
Observed (OBS, `data/riba_rules.json`): `stages` maps `Stage 0` to `Stage 7` to names; also `construction_start`, `change_issued`, `design_feeds`, `procured_types`, `risk_levels`, `contract_handover_buffer_days`, `issue_scenarios`. These are rules of the earlier prototype; their day values are illustrative.

Observed columns in `data/riba_programme.csv` (types and units not declared in the file): `id`, `activity`, `duration_days`, `predecessors`, `phase`.

Observed columns in `data/riba_impacts.csv` (types and units not declared in the file): `global_id`, `element`, `stage`, `activity`, `extra_days`, `channels`, `issue`.

## 15. RACI responsibilities
Observed (OBS): `requirement_id`, `responsible_stakeholders`, `approval_authorities`, `role_visibility_only`, `access_control_enforced`.

A full RACI schema (Accountable, Consulted, Informed fields) is **not established** in eligible sources. Project responsibility binding is not established.

## 16. Predictive feature inputs
Cambridge feature contract (OBS, `data/raw/datasets/cambridge/feature_contract.json`). Identifiers: `project_key`, `activity_key`. Candidate inputs: `project_type`, `uk_region`, `activity_description`, `wbs_description`, `original_duration_source_units` (unit unverified), `planned_elapsed_calendar_days` (days), `planned_start_month`, `predecessor_count_as_exported`. Actuals, status, progress, weather and float fields are excluded. Baseline availability is conceptual; issue timestamps are not verified.

Proposed service contract (PRD, `pmi.predict/1`): model ID and SHA-256, preprocessing SHA-256, ordered features with unit and origin, target, as-of cutoff; result has available or unavailable status, reason, optional value and unit, evidence class. It never marks output eligible for cost, CPM, CP-SAT or approval.

## 17. Graph nodes and edges
Established (TIM): node features available at planning time, a frozen graph and recorded label meaning. DSLIB target is log(actual/planned); Cambridge target is reported elapsed days.

Node and edge field lists for the trained graphs are **not documented here**: the graph files were not opened. Activity precedence edges follow section 9.

## 18. Environmental calculation inputs
**EnvironmentalReference** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| provider | string | Required |
| release | string | Required |
| dataset_uuid | uuid | Required |
| dataset_version | string | Required |
| stock_id | string | Required |
| region | string | Required |
| declared_unit | string | Required |
| declared_amount | number | Required |
| standard | string | Required |
| indicator | string | Required |
| indicator_unit | string | Required |
| characterization_basis | string | Required |
| modules | array of string | Required |
| value | number | Required |


Rules (ENV): ledger in kg CO2e by material, lifecycle module and alternative; factor validity, geography, declared unit and density conversion recorded; missing, expired or incomplete evidence is flagged. No factor values are reproduced.

## 19. Baseline programmes
**Schedule** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| scenario_id | string | Required |
| calendar_id | string | Required |
| method | CPM/CP-SAT | Required |
| status | optimal/feasible/infeasible/unknown/invalid/blocked | Required |
| tick_minutes | integer | Required |
| horizon_end | date-time | Required |
| entries | array of object | Required |
| diagnostics | array of string | Required |
| parent_id | string | Optional or conditional |


Observed columns in `data/baseline_schedule.csv` (types and units not declared in the file): `id`, `activity`, `duration_days`, `predecessors`, `phase`, `quantity`, `quantity_types`, `days_per_unit`, `min_days`, `rule`.

## 20. Revised programmes
**ImpactAssessment** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| change_ids | array of string | Required |
| work_package_ids | array of string | Required |
| activity_ids | array of string | Required |
| coverage | complete/partial/blocked | Required |
| deltas | array of object | Required |
| issues | array of string | Required |
| baseline_schedule_id | string | Optional or conditional |
| revised_schedule_id | string | Optional or conditional |


Observed columns in `data/revised_schedule.csv` (types and units not declared in the file): `id`, `activity`, `phase`, `base_duration`, `added_days`, `duration`, `ES`, `EF`, `LS`, `LF`, `float`, `critical`, `start_date`, `finish_date`.

Rule (TIM): compare only activities matched by identity on a common calendar and origin; additions and removals are preserved.

## 21. Recovery alternatives
**PlanningScenario** (canonical record)

| Field | Type | Presence |
|---|---|---|
| id | string | Required |
| evidence_ids | array of string | Required |
| project_id | string | Required |
| model_version_id | string | Required |
| input_digest | string | Required |
| objective | baseline/economic/environmental/feasibility | Required |
| state | draft/solved/selected/blocked | Required |
| objective_scope | string | Required |
| parent_id | string | Optional or conditional |
| approval_id | string | Optional or conditional |


Observed columns in `data/scenario_comparison.csv` (types and units not declared in the file): `key`, `scenario`, `description`, `duration_days`, `delay_days`, `finish_date`, `extra_cost_eur`, `extra_tco2e`, `risk`, `meets_target`, `engine_tested`. These belong to the earlier prototype.

The field schema of the current quantity-driven recovery alternatives was not recovered: **awaiting integration**.

## 22. Proposed programmes
No separate record is defined. CDC expresses it as a `Schedule` (with `parent_id`) for a selected `PlanningScenario` (with `approval_id`). Rule: selecting creates a new programme and never overwrites baseline or revised. Final schema: **awaiting integration**.
