# Spec-driven development and gap report

Review of `AGENTS.md`, `CONTRIBUTING.md`, `.CLAUDE/`, `SPEC/` and the repository layout on 14 December 2026. Nothing in agent configuration was changed. File presence was checked; hooks and permissions were not tested.

| Expected | Found | Gap |
|---|---|---|
| Constitution (`AGENTS.md`) | Present, dated 30 November | Describes an earlier branch and write paths; approvals PENDING; not updated for the master repository |
| Mission, roadmap, tech stack | `SPEC/CONSTITUTION/` | Retrospective drafts of 14 December; release naming differs from other documents |
| Hierarchical problem segmentation tree | Diagrams and the brief | No single tree document located |
| Agent responsibilities | Seven specialist files in `.CLAUDE/AGENTS/` | Present |
| Feature specifications | `SPEC/FEATURES/FEATURE_SPECIFICATIONS.md` | One capability table; no per-feature specs |
| Data contracts | `SPEC/DATA_CONTRACTS/DATA_CONTRACTS.md` | Research contracts summarised; not reconciled with the final release |
| Acceptance criteria | `SPEC/ACCEPTANCE CRITERIA/ACCEPTANCE_CRITERIA.md` | Proposed, not yet agreed; folder name has a space |
| Independent verification | Verifier agent and historical reports | No final integrated verdict |
| Negative constraints | `AGENTS.md`, feature specs | Present |
| Protected implementations | `AGENTS.md`, hooks, integrity manifest | Engines and tests absent from this repository |
| Context management | Handovers and manifests in research | No single policy document |
| `src/` and `tests/` with baseline comparison (syllabus) | `app/`, `pmi_core/`, `tests/` empty | Awaiting integration; naming differs from `src/` |
| Working MCP connections (syllabus grading) | No evidence located | Needs evidence or an honest statement that none is used |
| Physical or digital proof of concept | Prototype walkthrough reported | Awaiting integration |
| Root `.gitignore` | Added in Phase 04 (allowlist) | Application folders stay blocked until reviewed |
| Commit policy | `AGENTS.md` and the historical `CLAUDE.md` differ | Apply the stricter explicit authorisation until reconciled |

The syllabus writes `spec/`; the repository uses `SPEC/`. Links are case-sensitive on GitHub.

## Recommended order (for the team to decide)
1. Agree the proposed acceptance criteria.
2. Reconcile criteria and data contracts with the final release.
3. Record MCP evidence, if any exists.
4. Update `AGENTS.md` for the master repository through its usual approval route.

---
Draft prepared 14 December 2026 for team review. Not cleared for publication.
