---
name: pmi-ai-decision-science
description: Evidence rules for machine learning and decision support in PMI: duration models, retrospective evaluations, held-out test protection, scenario-optimisation objectives and how far any model claim may go. Use for duration prediction, GNN or ridge results, MAE or R2 claims, AI features, multi-objective scenarios or explaining recommendations to project managers.
---

# PMI AI and decision science

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

PMI is a **hybrid, rule-based system**. Current numbers come from transparent algorithms. Learning is optional and gated on future evidence.

## What the research archive reports (historical, retrospective)

- A duration GNN (GraphSAGE over precedence graphs, planning-time features only) and a ridge baseline, evaluated on synthetic, public-benchmark and Cambridge-derived data. These are **retrospective research**; no checkpoint is fit for use and none is published here.
- A Cambridge protocol with a train partition and a **locked test partition**. Locked records must not be evaluated, parsed or reused to confirm anything.
- Repeated-validation results with negative mean R2 for the models tried. Each metric stays inside its own partition and target transformation; there is no cross-experiment ranking.
- Synthetic results are pipeline tests, never accuracy evidence. One synthetic source (SYN-03) is excluded.
- ML on IFC-linked actual durations is **NO-GO** in the archive: no suitable actual-duration data exists.
- A Duration V1 MLP may be described only if an authorised package is supplied, and then only with synthetic inputs.

## Rules for any model or decision-support work

1. **Claims are scoped:** dataset, partition, target and transformation. "Improved over its no-graph ablation" is not "validated transfer to PMI schedules".
2. **No leakage.** Planning-time features, group-aware splits, frozen protocols. Never tune on test data.
3. **Never retrain or regenerate a frozen experiment** unless a human authorises it. Audits are read-only.
4. **Explainability.** Recommendations show drivers, constraints and coverage gaps (for example missing carbon coefficients) beside the numbers.
5. **Provenance.** Record data, model and split provenance. Restricted data stays local. Model weights are not committed without explicit approval.
6. Use `pmi-research-methodology` for reporting. Propose a new experiment before building it.
