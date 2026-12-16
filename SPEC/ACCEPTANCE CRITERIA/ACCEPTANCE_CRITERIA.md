# Acceptance criteria

**Origin:** `N` = newly written in this document from existing specifications (proposed, not yet agreed). `H` = historically accepted criteria, referenced where they live.
**Status:** *Verified (historical)* = independent evidence for an earlier stage and scope. *Developer-tested* = reported by the developer. *Reported* = team report, not re-checked. *Not verified*. *Awaiting integration* = needs Nandini's release.

No criterion is marked passed for the final application. No test was run to write this.

## Historically accepted criteria (H)
| Set | Outcome on record | Record (under `research/11_validation_and_limitations/independent_reviews/validation/`) |
|---|---|---|
| Stage 5.4B.2 scheduling | 84 of 84 mandatory accepted (86 total); conditional pass | `final_verification_report.md`, `final_acceptance_matrix.csv` |
| Stage 5.4B.3 integration | 110 of 110 mandatory accepted | `integration_acceptance_report.md`, `integration_acceptance_matrix.csv` |
| Stage 5.4C IFC4D export | Conditional pass | `stage5_4c_acceptance_report.md` |
| Stage 5.4D viewer | Pass, research demonstration of application-generated R0 bundles only | `stage5_4d_acceptance_report.md` |

These apply to the three-element R0 fixture and their code identities, not to the Multistorey application.

## Model Intelligence
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| MI-01 (N) | Identify elements across revisions | Two valid IFC files | Match by GlobalId; classify each element | Unmatched identity reported unresolved, never silently matched | Controlled models | TRC contract; demonstration comparisons | Reported |
| MI-02 (N) | Report what changed | Matched elements | Added, removed, modified, unchanged with channels | Unsupported geometry reported unresolved, not unchanged | Tolerances only proposed | TRC sections 6-7 | Awaiting integration |
| MI-03 (N) | Refuse invalid models | Malformed or unsupported file | Refusal with reason | No partial result presented as complete | Supported schema of final app unknown | TRC gates | Awaiting integration |

## Construction Intelligence
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| CI-01 (N) | Extract concrete quantities including foundations | Eligible model with supported elements | Value, unit, basis, method per element | Missing quantity stays missing | Concrete only | Demonstration totals | Reported |
| CI-02 (N) | Derive activities and dependencies from declared rules | Accepted quantities; declarations | Traceable activities; acyclic precedence | Undeclared relation creates no edge | Contact is not precedence | Construction specification; EIC | Awaiting integration |

## Information Intelligence
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| II-01 (N) | Map changes to potential requirements and RIBA stages | Comparison result; rules | Requirements with rule and source evidence | Unmapped items listed unresolved | Potential requirements, not approvals | Result files for V1 to V2 | Developer-tested |
| II-02 (N) | Bind results to the comparison used | Result and comparison identities | Binding verified before display | Mismatched or stale result withheld | One V1 to V3 result was superseded as inconsistent | Superseded record kept | Awaiting integration |

## Predictive Intelligence
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| PI-01 (N) | Show learned output as research only | Identified model and features | Value labelled experimental, or unavailable with reason | No value when unit, identity or domain is unknown | No qualified model | PRD, TIM | Awaiting integration |
| PI-02 (N) | Keep predictions out of scheduling and cost | Any prediction | Not used as duration, cost or approval input | Attempted use refused | Recovery of functionality in progress | PRD | Awaiting integration |
| PI-03 (N) | Compare models with simple baselines on equal information | Fixed split and protocol | All arms reported, including unfavourable | Unmet criterion recorded as unmet | Protocols differ between experiments | Cambridge 16 Nov met, 4 Dec unmet | Reported |

## Environmental Intelligence
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| EI-01 (N) | Calculate only from sourced or clearly synthetic factors | Quantities and factors with provenance | Ledger by material and module with coverage | Missing factor gives partial result, not zero | Synthetic factors; A1-A3 only | ENV contract; synthetic example | Developer-tested |
| EI-02 (N) | Do not rank non-comparable alternatives | Partial assessments | Stated as not comparable | No preference claimed | Not integrated with Multistorey | Presentation guidance | Reported |

## Time and Cost Intelligence
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| TC-01 (N) | CPM and constrained scheduling respect precedence, calendar and capacity | Validated activities and calendar | Feasible programme with solver status | Infeasible, unknown or invalid reported as such | Historical fixture differs from final | Stage 5.4B records (H) | Verified (historical) |
| TC-02 (N) | Final engines are unmodified | 29 pinned R01.1.1 files | All identities match before and after | Any mismatch blocks release | Files not in this repository | Release notes | Awaiting integration |
| TC-03 (N) | Cost is quantity times declared rate | Quantities and rates | Line-level trace; hypothetical label | Missing rate withholds total | Rates hypothetical | CST contract; demonstration totals | Reported |

## Decision Intelligence
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| DI-01 (N) | Offer recovery alternatives with constraint checks | Baseline and revised programmes | Three alternatives per demonstration case | Ineligible option excluded with reason | Recovery cost not established | Team report on six alternatives | Reported |
| DI-02 (N) | A person selects; history preserved | Eligible alternative | Separate proposed programme and decision record | Baseline and revised never overwritten | Multicriteria case C05 not verified | Walkthrough reports | Reported |

## Application integration
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| AI-01 (N) | Computed quantities feed scheduling | Released application | Live computation, or imported result labelled as imported | No reference output substituted for a live one | Scope of final release unknown | Release notes | Awaiting integration |
| AI-02 (N) | Installs from a clean copy | Delivery with dependency locks | Documented commands succeed | Failure recorded; not released | No dependencies held | None | Awaiting integration |
| AI-03 (N) | Complete user journey works | Multistorey V1, V2, V3 | Steps in the user guide succeed | Unavailable functions are labelled | Manual check is not independent verification | RC6 walkthrough reported | Awaiting integration |

## Data provenance
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| DP-01 (N) | Each copied artifact is traceable | Registers | Source, version, attribution and SHA-256 recorded | Unknown recorded as unknown | Hash proves copy, not rights | Registers and manifests | Verified by hash check (this consolidation) |
| DP-02 (N) | Restricted and uncleared material is kept out of distributions | Distribution register | Only listed eligible files packaged | Any unlisted file blocks the package | Three files await owner relocation | Ignore rules; containment record | Not verified |

## Reproducibility
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| RP-01 (N) | Results can be regenerated from recorded inputs | Inputs, code, environment identities | Same results within stated tolerance | Difference reported and explained | Engines and environment not held | None for final app | Awaiting integration |
| RP-02 (N) | Historical experiments stay identifiable | Research records | Protocol and result kept separately | Unrecoverable artefacts listed, not rebuilt | Some checkpoints and data not recovered | Research gap list | Reported |

## Independent verification
| ID | Requirement | Input conditions | Expected behaviour | Failure behaviour | Limitations | Existing evidence | Status |
|---|---|---|---|---|---|---|---|
| IV-01 (N) | Reviewer differs from implementer | Candidate identity fixed | Verdict with commands, results and skips | No self-acceptance | Verifier agent is not a human audit | Harness records | Awaiting integration |
| IV-02 (N) | Failed and withheld verdicts are kept | Any review | Outcome recorded unchanged | No relabelling as pass | - | C04 fail; C05 not verified; 47/48 withheld | Reported |
