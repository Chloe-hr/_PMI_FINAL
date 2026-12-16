---
name: pmi-construction-planning
description: PMI construction knowledge, work-package generation, calendars, CPM and CP-SAT scheduling rules, benchmark discipline and caveats (FS-only, nondeterminism at 40+ tasks). Use for work packages, precedence rules, curing and striking holds, crews, makespans, schedule outputs or comparisons of CPM and CP-SAT results.
---

# PMI construction planning

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

## Concepts

| Area | Notes |
|---|---|
| Construction knowledge library | Work items, classification rules, dependency rules, double-counting controls and approval registers, read without rewriting the source tables |
| CPM | Calendar-aware, finish-to-start only, with resource diagnostics. Deterministic. |
| CP-SAT | OR-Tools model in a separate runtime from IFC code. Deterministic computation, not machine learning. |
| Frozen reference adapter | The archive's first release path was frozen; generalise behind new entry points only |

The original specifications describe design intent, not implemented fact. Check the code before relying on them.

## Rules

- **CP-SAT is FS-only and nondeterministic at 40 or more tasks.** Require status OPTIMAL plus an independently validated result. Equal makespans can coexist with different dates.
- **Build or use an independent reference** before comparing a CP-SAT result: CPM plus checks for dependency, duration, calendar-window and capacity violations.
- **Benchmarks are versioned.** Use only the authoritative version; superseded fixtures are negative tests that must be rejected. Never regenerate a benchmark to make a test pass. For resource demos compare makespan, status, cost and feasibility, not dates.
- **Sequencing and support logic are engineering decisions.** A new rule is declared hypothetical in its manifest, never as approved practice.
- Curing and strength gates are elapsed waits or releases. A projected release does not clear a field hold.
- Approval registries reject APPROVED rows and unregistered IDs. Never add or flip one.

## Verification

Add tests with hand-calculated CPM expectations (test-first). Report the exact commands and results (`pmi-regression-runner`).
