---
name: pmi-provenance-check
description: Method for checking PMI registered SHA-256 digests and line-ending provenance read-only. Use whenever a task touches a registered or canonical file, quotes a hash, compares a fixture, investigates a digest mismatch, or reviews line endings or .gitattributes. Documentation-only here: the original checker script is not integrated.
---

# PMI provenance check

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

**No script is provided in this repository.** The original archive's checker compared registered digests recorded in archive documents, which are not part of this repository. Do not write or run a replacement that claims to verify those digests.

## What can be checked here

- `release/SHA256SUMS.txt` lists the digest of every tracked file except itself. Verify with `sha256sum -c release/SHA256SUMS.txt` from the repository root (read-only).
- `.gitattributes` sets `* text=auto eol=lf`, so text digests refer to LF content. A digest recorded under another line-ending convention will differ without a real defect.

## Method (read-only)

1. Cite the authoritative source document for any registered value. Never compute a "registered" value from the current file.
2. Compare working-tree bytes and committed blob, and report both.
3. If a file mismatches, stop and report it. Check `git status` and `git diff` for that path, and do not proceed with dependent work until the cause is understood.

## Non-negotiable

- Never edit a registered hash to fit different bytes.
- Never re-save, renormalise, re-stage or reformat a canonical file.
- Never change `.gitattributes` without a named reviewer's approval.
