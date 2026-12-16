---
name: pmi-commit-procedure
description: PMI's branch, commit and pull-request procedure for this collaborative repository: named branches, explicit staging, staged-diff inspection, secret and restricted-data checks, tests before review, no direct push to main. Use whenever about to run git add or git commit, when work is done, or when asked to commit, save progress or open a pull request.
---

# PMI commit procedure

This repository is collaborative. Work goes through **named branches and pull requests**; nobody pushes directly to `main`.

## Procedure

1. **Branch.** `git branch --show-current` must show a named contributor branch (for example `chloe/claude-framework`), not `main`. Create one if needed. Preserve unrelated work already in the tree.
2. **Verify first.** Run the tests relevant to the change and read the output before claiming a result (`pmi-regression-runner`). If a registered or canonical file is touched, follow `pmi-provenance-check`.
3. **Stage explicit paths:** `git add -- <path> <path>`. Avoid `git add .`, `-A` and `-u`.
4. **Inspect:** `git diff --cached --name-status` and `git diff --cached`. Every path must be intended and named in the pull-request description. None of these may appear: credentials or `.env` files, local Claude settings or state, restricted or raw data, model weights, large binaries, personal absolute paths, or internal handover and incident records.
5. **Scan the staged diff** for tokens, keys and personal paths.
6. **Commit.** Subject of at most 72 characters in the imperative; body says what changed, why and how it was verified. Use the contributor's own configured Git identity; do not change `git config user.*`. Do not add a co-author or contributor entry for an AI tool unless the contributor asks.
7. **Open a pull request** (do not merge it yourself). List the files changed and the tests run with their results. Work that needs independent verification is not self-accepted.

## Ask first (explicit approval from the contributor)

`git push` to any remote, `merge`, `rebase`, `reset --hard`, `stash`, `commit --amend` of shared commits, `branch -D`, `tag`, `--force`, `--no-verify`, deleting files or branches, anything that rewrites history, and any public release.
