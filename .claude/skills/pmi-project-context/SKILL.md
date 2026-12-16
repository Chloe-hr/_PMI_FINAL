---
name: pmi-project-context
description: Orientation for the PMI (Project Management Intelligence) repository: what it is, its sources of truth, roles, integrity rules and which PMI skill to use next. Use at the start of any PMI task, when unsure where something lives, before delegating to a PMI subagent, or when a decision could touch research claims, benchmarks, approvals or another contributor's work.
---

# PMI project context

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

PMI is an IAAC research prototype that turns IFC building models into construction programmes. Pipeline: IFC ingest, construction work packages, catalogue-based estimates, CPM and CP-SAT schedules, IFC4D and a linked 4D viewer. It is research-grade: outputs are hypothetical fixtures, not real-project results.

## Read first

| Need | File |
|---|---|
| Rules for agents and contributors | `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` |
| Rights and reuse | `RIGHTS.md` |
| Status, claims and limits | `README.md`, `release/` (`INTEGRATION_STATUS.md`, `KNOWN_LIMITATIONS.md`, `VALIDATION_SUMMARY.md`) |
| Specification | `SPEC/` |
| Deliverables and overview | `docs/` |
| Integration requirements | `docs/integration/` |

## Roles and attribution

- Contributors own their work: the integrated application (Nandini), the Intelligence Observatory (Ahmed) and the research and repository structure (Chloe). Do not overwrite, duplicate or re-attribute another contributor's work.
- Implementers implement. An independent verifier reviews and never edits what it reviews. No one accepts their own work as independently verified.
- Humans make engineering and research decisions. Agents never approve them.

## Integrity rules

1. **Distinguish four kinds of content:** historical research, deterministic computation (IFC parsing, quantities, rules, CPM, declared cost, CP-SAT), learned intelligence, and human decisions.
2. **Approvals** recorded as PENDING in the research archive stay PENDING. Never mark anything approved or validated.
3. **Benchmarks** are versioned. A superseded fixture becomes a negative test; never edit historical results silently.
4. **Real IFC models** are used only for ingest robustness and rejection tests.
5. **No invention.** Never invent requirements, results, datasets, algorithms or conventions. State what is unknown.
6. **No operability claim** until a clean-clone test passes.

## Which skill next

| Situation | Skill |
|---|---|
| IFC, IFC4D, Speckle | `pmi-ifc-speckle` |
| Packages, CPM, CP-SAT | `pmi-construction-planning` |
| Cost, resources, supply | `pmi-cost-resources` |
| Design-change impact | `pmi-change-impact` |
| ML, decision support | `pmi-ai-decision-science` |
| Datasets, contracts, I/O | `pmi-data-engineering` |
| Reports, evidence claims | `pmi-research-methodology` |
| Viewer, dashboards | `pmi-frontend-visualization` |
| Tests | `pmi-regression-runner` |
| Hashes | `pmi-provenance-check` |
| Branches, commits, PRs | `pmi-commit-procedure` |
| Session loop | `pmi-autonomous-workflow` |
| Release or deploy questions | `pmi-production-readiness` |
