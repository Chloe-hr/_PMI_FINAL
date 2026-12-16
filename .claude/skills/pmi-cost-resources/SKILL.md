---
name: pmi-cost-resources
description: PMI engineering estimation, catalogue costing, crew and resource demand, resource contracts, concrete supply reporting and cost and carbon evaluation rules. Use for estimate, BCCA code, worker-hour, crew mode, supply check, EUR figure or carbon questions, even if phrased as how much will it cost or how many workers.
---

# PMI cost and resources

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

## Concepts

- An estimation engine with a generic operation estimator and a frozen first-release frame estimator. Costs come from a **BCCA catalogue** (Andalucia, December 2023) mapped to work families.
- A resource contract defines crew modes and capacities; supply reporting covers concrete draws.

## Rules

- **Label every estimate "BCCA catalogue estimate for Andalucia, Dec-2023".** Keep per-concept dates, breakdowns and coefficient units. Never present it as a real-project price or apply localisation unless approved.
- **Crew lower bound for a fixed mode** is max(H[t]/n[t], E[e]/m[e], approved process minimum). Positive demand with zero capacity invalidates the mode. Apply each productivity adjustment once.
- **Split-pour supply:** the draw includes the restart allowance (60 placed + 3 allowance = 63 m3 in the archive scenario). Planned volume is null unless declared.
- **Concrete grade mapping is an engineering decision.** A contradiction between a model's grade and a manifest's fixed grade is surfaced, never resolved silently; a demo choice is declared hypothetical.
- **Inputs:** formwork area, rebar mass and holds are hypothetical declarations in the archive milestone. Reinforcement mass is unavailable in the real models studied. Do not derive these from geometry without an approved rule.
- **Carbon:** OEKOBAUDAT 2024-III by UUID and module. Reusable formwork and diesel have no acquired coefficients; these are explicit gaps. A shorter project gives no carbon credit by itself.
- **Inspection basis** (elapsed hours versus inspector working time) is ambiguous; declare it.

## Verification

Hand-calculated expectations, reconciling cost and hours separately. Never change benchmark figures to match new output.
