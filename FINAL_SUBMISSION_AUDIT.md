# Final submission audit

Build date: 16 December 2026. Repository: `PMI_FINAL_GITHUB_SUBMISSION`, prepared for sharing by fork and pull request to the IAAC repository `https://github.com/iaac-maai/_PMI_FINAL`.

## Verdict
Repository foundation is clean and passes hygiene checks. It is **documentation only**: the integrated application, engines, tests, Observatory, project film and public-release clearance are all still outstanding. Written public-release clearance from Chloe, Ahmed and Nandini is **not recorded in this repository**; publication is at the repository owner's direction. No reuse licence is granted (see `RIGHTS.md`).

## Release identity
No release identity exists in this repository. RC6, RC7 and RC8 statements in `release/` are team-reported (14 December 2026) and are not verified here. No application version, engine hash list or archive hash has been delivered.

## Test results
No tests are included and **none were run**. No clean installation or user walkthrough was possible because no application is present. Historical test counts quoted in `release/VALIDATION_SUMMARY.md` are labelled historical.

## Hygiene checks run
| Check | Result |
|---|---|
| Secret scan (key, token and credential patterns) | No matches |
| Personal absolute-path scan (Windows, macOS, Linux user directories, cloud-sync folders) | No matches after one removal (see below) |
| Files over 10 MB | None |
| Files over 25 MB | None |
| README links | 25 links, 23 relative, all targets exist: True |
| README images | 2 images, all exist: True |
| Markdown link check, all `.md` files | 0 broken (7 links to source-archive paths converted to plain text) |
| Restricted data, weights, archives, videos, presentations, IFC, CSV, JSON, DOCX | None present |
| Unverified-functionality claim check | No "operable", "passes" or "deployed ML" claim; README states no application is included |
| Allowlist comparison | Every staged file is in the file table below; no ignored file is hiding |

Edits made to copied documents: one personal local path replaced by a generic statement (`docs/05_FINAL_PRESENTATION/EVIDENCE_INDEX_10_SLIDES.md`); `AGENTS.md` received a reader note; release notes, validation summary and known limitations received short appended sections; broken archive links converted to plain text; `README.md` and `CONTRIBUTING.md` updated for the collaborative fork-and-pull-request workflow. Internal handover discovery notes are not part of this repository.

## Permissions status
| Item | Status |
|---|---|
| Public-release clearance (Chloe, Ahmed, Nandini) | **Pending, not on record** |
| Licence | None chosen; see `RIGHTS.md` |
| Third-party notices | Inventory pending final dependency locks |
| Model weights, Duration V1 package, SYN-03 | Not included; no clearance on record |
| Image conversion | Two supplied PNGs converted to WebP; third image (Observatory poster) not supplied |

## Unresolved blockers
1. Nandini's authoritative integrated application, 29 pinned engine hashes, tests and clean-clone evidence.
2. Ahmed's Observatory package, predictive status table, rights statement, cleaned video and poster.
3. Written publication clearance.
4. Confirmation of contribution attribution and of the third author's name order in `CITATION.cff`.
5. Official submission deadline (listed as awaiting Chloe's confirmation in the source readiness notes).

## Copied
Curated documentation from the source repository: specifications, problem and data brief, technical documentation, prototype documentation, Lean Canvas (PDF kept as found), final-presentation evidence documents, blog draft, project overview, Multistorey example README, release documents, AGENTS.md and CONTRIBUTING.md, plus the two README images.

## Excluded
Private hooks and settings, proposed-agent folders, internal provenance and exposure records, contributor messages and handovers, earlier presentation drafts, presentation and study-pack documents, old decks and videos including the raw 154 MB screen recording, screenshot archives, duplicate diagram exports and branding sources, all datasets and raw data, model weights, output dumps, the full research archive, the operational status report, the course syllabus PDF, archives, backups, caches and logs.

## Included files
| File | Bytes |
|---|---|
| `.env.example` | 367 |
| `.gitattributes` | 86 |
| `.gitignore` | 1370 |
| `AGENTS.md` | 2066 |
| `CITATION.cff` | 927 |
| `CONTRIBUTING.md` | 1522 |
| `FINAL_SUBMISSION_AUDIT.md` | 7266 |
| `README.md` | 12478 |
| `RIGHTS.md` | 1184 |
| `SPEC/ACCEPTANCE CRITERIA/ACCEPTANCE_CRITERIA.md` | 9610 |
| `SPEC/CONSTITUTION/mission.md` | 3413 |
| `SPEC/CONSTITUTION/roadmap.md` | 4206 |
| `SPEC/CONSTITUTION/tech_stack.md` | 4499 |
| `SPEC/DATA_CONTRACTS/DATA_CONTRACTS.md` | 21266 |
| `SPEC/FEATURES/FEATURE_SPECIFICATIONS.md` | 1257 |
| `app/README.md` | 378 |
| `docs/01_PROBLEM_AND_DATA_BRIEF/PROBLEM_AND_DATA_BRIEF.md` | 7256 |
| `docs/02_TECHNICAL_DOCUMENTATION/AI_AND_NON_AI_METHODS.md` | 1171 |
| `docs/02_TECHNICAL_DOCUMENTATION/ARCHITECTURE.md` | 1536 |
| `docs/02_TECHNICAL_DOCUMENTATION/BIM_INTEROPERABILITY.md` | 1430 |
| `docs/02_TECHNICAL_DOCUMENTATION/DATA_PROVENANCE.md` | 1268 |
| `docs/02_TECHNICAL_DOCUMENTATION/ETHICS_AND_RESPONSIBILITY.md` | 917 |
| `docs/02_TECHNICAL_DOCUMENTATION/HARNESS_ENGINEERING.md` | 1442 |
| `docs/02_TECHNICAL_DOCUMENTATION/INDEPENDENT_VERIFICATION.md` | 1168 |
| `docs/02_TECHNICAL_DOCUMENTATION/INTELLIGENCE_MODULES.md` | 1549 |
| `docs/02_TECHNICAL_DOCUMENTATION/METHODOLOGY.md` | 1348 |
| `docs/02_TECHNICAL_DOCUMENTATION/PIPELINE_EVOLUTION.md` | 1229 |
| `docs/02_TECHNICAL_DOCUMENTATION/PREDICTIVE_AND_ENVIRONMENTAL_RESEARCH.md` | 1447 |
| `docs/02_TECHNICAL_DOCUMENTATION/README.md` | 2294 |
| `docs/02_TECHNICAL_DOCUMENTATION/SCHEDULING_AND_COST.md` | 1021 |
| `docs/02_TECHNICAL_DOCUMENTATION/SCIENTIFIC_LIMITATIONS.md` | 825 |
| `docs/02_TECHNICAL_DOCUMENTATION/SDD_AND_GAP_REPORT.md` | 2600 |
| `docs/03_OPERABLE_PROTOTYPE/DEMO_GUIDE.md` | 1152 |
| `docs/03_OPERABLE_PROTOTYPE/INSTALLATION.md` | 1068 |
| `docs/03_OPERABLE_PROTOTYPE/KNOWN_LIMITATIONS.md` | 547 |
| `docs/03_OPERABLE_PROTOTYPE/README.md` | 659 |
| `docs/03_OPERABLE_PROTOTYPE/RUNTIME_REQUIREMENTS.md` | 719 |
| `docs/03_OPERABLE_PROTOTYPE/USER_GUIDE.md` | 931 |
| `docs/04_LEAN_CANVAS/MA AI Canvas-PMI.pdf` | 367971 |
| `docs/04_LEAN_CANVAS/README.md` | 402 |
| `docs/05_FINAL_PRESENTATION/EVIDENCE_INDEX_10_SLIDES.md` | 2991 |
| `docs/05_FINAL_PRESENTATION/EVIDENCE_REGISTER.md` | 2333 |
| `docs/05_FINAL_PRESENTATION/README.md` | 1539 |
| `docs/BLOG_POST/BLOG_POST_DRAFT.md` | 2675 |
| `docs/PROJECT_OVERVIEW.md` | 20303 |
| `docs/README.md` | 1582 |
| `docs/images/pmi-computational-workflow.webp` | 214156 |
| `docs/images/pmi-research-positioning.webp` | 183060 |
| `docs/integration/AHMED_INTEGRATION_REQUIREMENTS.md` | 2587 |
| `docs/integration/NANDINI_INTEGRATION_REQUIREMENTS.md` | 3429 |
| `docs/media/README.md` | 1053 |
| `examples/multistorey/README.md` | 1591 |
| `pmi_core/README.md` | 324 |
| `release/INTEGRATION_STATUS.md` | 1551 |
| `release/KNOWN_LIMITATIONS.md` | 1130 |
| `release/RELEASE_NOTES.md` | 970 |
| `release/THIRD_PARTY_NOTICES.md` | 693 |
| `release/VALIDATION_SUMMARY.md` | 1447 |
| `scripts/README.md` | 312 |
| `tests/README.md` | 297 |
| `release/SHA256SUMS.txt` | (generated last; not hashed in itself) |

Hashes of every file except `release/SHA256SUMS.txt` itself are in `release/SHA256SUMS.txt`.
