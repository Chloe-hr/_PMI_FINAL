---
name: pmi-production-readiness
description: Checklist for whether PMI code or a release candidate is independently executable, maintainable and deployable without Claude Code or any AI service, and respects PMI's research-release gates. Use before declaring a feature complete, before an integration or release proposal, or when asked about deployment, packaging, CI or whether something is production ready.
---

# PMI production readiness

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

PMI must run, be maintained and be deployed **without any AI tooling or service**. The tracked `.claude/` framework supports contributors; nothing that runs the application may depend on it.

## Checklist (report each item as pass, fail or not applicable, with evidence)

**Independence**
- [ ] No application or test code imports, calls or requires `.claude/`, skills, agents or an Anthropic API. Check with `git grep -nIiE "anthropic|claude"` and review every hit outside documentation and `.claude/`.
- [ ] Every dependency is declared in a requirements or lock file with its environment named.
- [ ] Documentation lets a new developer set up and run tests from a clean clone.

**Correctness and stability**
- [ ] New code has its own tests and they pass; exact commands and counts are reported.
- [ ] `pmi-provenance-check` items pass; line-ending rules are respected.

**Security**
- [ ] Secrets come only from environment variables; error paths never echo credentials.
- [ ] Servers bind to loopback.

**Research-release gates (not engineering sign-off)**
- [ ] Outputs keep their hypothetical-fixture and not-real-project labels; approval records stay PENDING.
- [ ] Revision release and ML on real durations remain unauthorised.
- [ ] Known limitations are stated (see `release/KNOWN_LIMITATIONS.md`).
- [ ] **Clean-clone test passed** before anything is called operable.

## Not authorised without human approval

Public deployment, publishing packages, pushing, merging and enabling real-project use. "Production ready" in PMI means *ready for review*, never *released*.
