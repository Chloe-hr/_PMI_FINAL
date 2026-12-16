# Contributing

Chloe Hraibeh, Nandini Sunil Rathod and Ahmed Belahcen are project coauthors and leads. Each authorizes only within applicable rights. Follow governing AGENTS.md and release-specific restrictions.

Before changes, identify authorized paths, baseline identity, dependencies and tests. Preserve unrelated work and accepted artifacts. Do not modify pinned engines, restricted data or verifier evidence. Use named-file staging only with explicit authorization. Independent reviewers must not self-accept their implementation. Escalate actual conflicts or blocking findings.

Publication requires contributor and third-party clearance. This proposed policy does not itself grant execution, transfer, commit or publication authority.


## Workflow
1. Fork the IAAC repository and work on a branch in your fork. Do not push directly to the upstream `main` branch.
2. Open a pull request describing what changed, what was verified and what was not. Keep developer-tested, independently verified, demonstrated and historical claims separate.
3. Never commit secrets, credentials, restricted or unlicensed datasets, model weights, internal records or personal paths. Do not override `.gitignore` with forced adds.
4. Integration packages (application, engines, Observatory, film) enter only with recorded identity, rights and clearance; see [docs/integration](docs/integration/NANDINI_INTEGRATION_REQUIREMENTS.md).
5. Contribution attribution is recorded by the contributors themselves in the project documentation.

## Pull request checklist
1. Create a contributor branch (for example `yourname/topic`) from an up-to-date `main`.
2. Make changes through a pull request; never push directly to `main`.
3. Name the files you changed in the pull request description.
4. Report the tests you ran, with exact commands and results, and say what you could not run.
5. Do not self-accept work that needs independent verification; request a separate reviewer.
6. If you use Claude Code, follow [CLAUDE.md](CLAUDE.md) and [AGENTS.md](AGENTS.md).

