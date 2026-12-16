---
name: pmi-change-impact
description: PMI design-change impact analysis: IFC V1 versus V2 change detection by GlobalId, mapping changes to activities, rule-based schedule and cost impact, and revision propagation design. Use for model revisions, change detection, or what a design change does to the schedule.
---

# PMI change impact

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

Two generations exist in the research archive. Keep them separate.

## 1. Midterm prototype (rule-based, archive only)

A deterministic pipeline: match elements by GlobalId, compare five channels (attribute, property, material, type, geometry), map IFC types to activities, apply **assumed** impact rules, run CPM forward and backward passes, and screen for RIBA stage risk. None of this code is integrated here.

The impact rates were **calibrated to a midterm test model**. They are not productivity data. Say so whenever results are reported.

## 2. Revision propagation (designed, not implemented)

The design joins on namespace-qualified GlobalIds, sends duplicates, incompatible classes, split or merge and ambiguous matches to manual review, recomputes from the same assumptions, reports assumption deltas separately, and respects actuals at the status date.

Real-project revision release is blocked in the archive: no aligned revision pair exists and GlobalIds were not persistent across the exports studied. Do not implement it without explicit authorisation.

## Rules

- A rename (attribute only) adds no work. Added and deleted elements have their own rules.
- Never present rule-based impacts as predictions. No language-model layer is connected.
- Invalidated approvals must be shown as invalidated, never silently carried over.
