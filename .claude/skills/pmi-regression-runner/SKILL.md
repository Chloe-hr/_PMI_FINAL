---
name: pmi-regression-runner
description: Method for running and interpreting PMI's tests and regression baselines. Use before requesting review, after any code change, when asked to run the tests or check for regressions, and whenever a test count or failure needs explaining. Documentation-only here: no baseline runner is integrated yet.
---

# PMI regression runner

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

**No test suite or baseline runner is integrated yet** (`tests/` holds a placeholder README). The original archive used a four-suite baseline of 83 tests with a purpose-built runner; that runner and its integrity manifest are not included. Do not report "83/83" or any baseline result for this repository.

## What to do instead

1. Identify the tests that exist for the change (`git ls-files tests`), and the exact command the contributor documents for them.
2. Run only those. Record the exact command, interpreter, environment and counts.
3. Report what could not be run and why.

## Interpreting results

- **A failure is information, not an obstacle.** Find the root cause. Never weaken, skip or delete a test to make it pass.
- **A count change needs an explanation** (for example "added 9 tests for the new module"). Report new tests as additions.
- **A changed working tree after a test run** means a test wrote into the repository. Treat it as a defect.
- **Partial runs** are never baseline verification.
- Equal CP-SAT makespans can come with different activity dates; do not assert on dates unless they are specified.
- Do not install packages or browsers without asking.
