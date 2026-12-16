# PMI working rules

Rules for every contributor and every AI agent working in this repository. [CLAUDE.md](CLAUDE.md) gives Claude Code its short form; [CONTRIBUTING.md](CONTRIBUTING.md) gives the workflow.

> This is a **collaborative repository**. Earlier versions of these rules governed a private single-developer branch with local hooks and integrity manifests. Those are not included here and are not enforced by anything in this repository. The research-integrity protections below are kept.

## Workflow

- Work on a **named branch** and open a **pull request**. Never push directly to `main`. Preserve unrelated work already in the tree.
- Name the files each task may change, and change only those. Check `git status` before and after.
- Stage named files only and inspect the staged diff. Ask before destructive Git operations (reset, force, rebase, branch deletion, history rewrites) and before any public release.
- Contributor work (application, Intelligence Observatory, research) stays attributable to its contributors. Do not overwrite or duplicate it.

## Research integrity

- **Distinguish** historical research, deterministic computation, learned intelligence and human decisions. IFC parsing, quantities, rules, CPM, declared cost and CP-SAT are deterministic, not machine learning.
- **Claims:** keep developer-tested, independently verified, demonstrated and historical claims separate. Never invent results, tests, permissions, model status or acceptance evidence. State unknowns as unknown.
- **Independence:** implementers never self-accept. Independent verification is done by someone or something other than the implementer, reproduces the evidence itself, and does not approve engineering decisions.
- **Approvals and scope:** engineering approvals recorded as pending stay pending until a qualified human decides. Outputs keep `scope: hypothetical_fixture_only` and `real_project_eligible: false`.
- **Held-out data:** never evaluate, tune on or reuse locked test partitions. Never retrain or regenerate a frozen experiment without explicit human authorisation.
- **Provenance:** record data, model and split provenance. Benchmarks are versioned; superseded fixtures become negative tests.
- **Operability:** do not describe the application as operable until the clean-clone test passes. Tests are run before review, with exact commands and results reported.

## Data, secrets and rights

- Never commit secrets, credentials, restricted or raw data, unapproved model weights, internal handovers or incident records, or personal absolute paths. Do not override `.gitignore` with forced adds.
- No external service access (including Speckle) or dependency installs without explicit authorisation.
- Reuse and publication are governed by [RIGHTS.md](RIGHTS.md) and need contributor and third-party clearance.

## AI-assisted development

The reviewed Claude Code framework is in `.claude/agents/` and `.claude/skills/pmi-*/`. Agents work inside file ownership named by the contributor. Their output is developer-tested at most; independent verification needs a separate role.
