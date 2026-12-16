# CLAUDE.md

Instructions for Claude Code in this repository. Read [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md) first; they govern.

1. **Read** `AGENTS.md` and `CONTRIBUTING.md` before changing anything.
2. **Work through named branches and pull requests.** Name the files you will change in the pull request.
3. **Never push directly to `main`.**
4. **Preserve unrelated contributor work.** Do not overwrite, reformat or delete files you were not asked to change.
5. **Never add** secrets, credentials, restricted or raw data, or unapproved model weights. Do not use `git add -f`.
6. **Keep four kinds of content apart:** historical research, deterministic computation (IFC parsing, quantities, rules, CPM, declared cost, CP-SAT), learned intelligence, and human decisions.
7. **Never invent results.** Do not claim independent acceptance without evidence from a separate verifier. Do not call the application operable until the clean-clone test passes.
8. **Run the relevant tests before requesting review**, and report the exact commands and results, including what you could not run.
9. **Keep contributions attributable:** the application, the Intelligence Observatory and the research stay credited to their contributors.
10. **Ask before** destructive Git operations (reset, force, rebase, branch deletion, history rewrites) and before any public release.

The reviewed framework lives in `.claude/agents/` (specialist subagents) and `.claude/skills/pmi-*/` (methodology skills; most are documentation-only until the code they describe is integrated). Local settings, hooks and permission files are not tracked.
