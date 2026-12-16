---
name: pmi-data-engineering
description: PMI data layout, dataset provenance and licences, restricted data handling, canonical data contracts (SI units, ISO time, provenance graphs), JSON and CSV handover formats and pipeline conventions. Use for datasets, schemas, handover files, outputs, checksums, licences or adding any new data source.
---

# PMI data engineering

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

## Provenance

- Every dataset needs a provenance row (licence, attribution, source, acquisition status) before use. Never add a dataset without one and without human approval.
- Datasets named in the archive include BCCA (December 2023, with attribution to the Junta de Andalucia portal), OEKOBAUDAT 2024-III, a CC BY 4.0 dataset, DSLIB, Cambridge JPF and Schependomlaan. See `release/THIRD_PARTY_NOTICES.md` for what this repository states.

## Restricted data (never commit)

Raw datasets, data with unclear provenance or rights, Cambridge raw and locked test records, model checkpoints (`*.pt`, `*.joblib` and similar), restricted or internal handovers, and generated outputs. `.gitignore` enforces this; do not use `git add -f`.

## Contracts

- Opaque IDs and SI units (m, m2, m3, kg); calendar minutes and productive hours; ISO dates and timezone-bearing timestamps.
- Original units are kept in provenance. Unknown optional values are omitted, with an issue raised where they are consumed.
- Provenance forms an acyclic graph back to immutable snapshots.
- Contract documents are in `SPEC/` (`DATA_CONTRACTS`). Check the implemented schema before assuming a field exists.

## Pipeline conventions

- The archive ran IFC work and OR-Tools in **two separate runtimes** joined by subprocesses and SHA-256 provenance. Do not import OR-Tools into the IFC environment.
- Write generated data to an ignored output folder or a temporary directory, never over committed artifacts.
- Use only declared dependencies. Installing new packages needs approval.
