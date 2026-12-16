---
name: pmi-research-methodology
description: How PMI produces and reports research evidence: the three-level evidence ladder, reports, independent verification, verdict vocabulary (PASS, CONDITIONAL PASS, NO-GO), finding IDs and rules against overclaiming. Use whenever writing or reviewing a report, results section, acceptance matrix, README claim or any sentence that says something is validated, verified, accurate or works.
---

# PMI research methodology

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

## Evidence ladder

1. **Synthetic fixtures** verify deterministic behaviour and round trips.
2. **Independent IFCs** verify extraction, quantities and exporter diversity.
3. **Engineer-reviewed cases** substantiate mappings, sequencing, holds and crews.

Always state which level a result reaches. Most PMI evidence is level 1. Computational verification is **not** engineering acceptance.

## Claim categories (keep separate)

Developer-tested, independently verified, demonstrated, and historical. Never describe historical machine-learning research as an operational deployment.

## Report conventions

- **Header:** timestamp, commit or HEAD, mode (for example "read-only"), and scope.
- **Evidence:** file paths, SHA-256 digests, commands and counts. Use preservation checks when accepted artifacts must stay unchanged.
- **Findings:** stable IDs, each blocking or non-blocking, with an owner and an action. Closed findings stay in the record with their evidence.
- **Verdicts:** PASS, CONDITIONAL PASS (numbered conditions) or NO-GO. A conditional pass is not a pass until its conditions are closed and re-confirmed.
- **Corrections** are versioned: the new version supersedes the old, and the old becomes a negative test. Never silently edit historical results.

## Integrity rules

- **Never overclaim.** Wrong: "Speckle integration validated". Right: "local fallback linking verified in a browser test; live Speckle receive not run".
- **Approvals.** Never approve, accept or "validate" engineering decisions. Only qualified human reviewers can.
- **Separation of roles.** The verifier reproduces work independently and does not reuse the implementer's checker. Lesson: a checker that never read the coverage field reported OPTIMAL on infeasible input.
- **Known conflicts and unresolved provenance** are reported, not resolved by assumption.
- **Hypotheses** are labelled hypothetical in manifests and text.
- **Unknowns:** write "unknown" or "not verified". Do not guess.
