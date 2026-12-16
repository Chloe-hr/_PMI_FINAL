---
name: pmi-autonomous-workflow
description: The PMI working loop for a contributor using Claude Code: pick a scoped task, delegate within file ownership to PMI subagents, verify independently, and prepare a pull request. Use at the start and end of a PMI work session, when choosing what to do next, when a task is blocked, before delegating to pmi-* agents, or when told to continue.
---

# PMI autonomous workflow

PMI-specific *policy*. Generic engineering process comes from other skills (planning, test-driven development, verification before completion); use them rather than re-deriving it.

## Gate

Work only on tasks the contributor has scoped. If the scope is unclear, or authorisation (external access, dependency installs, data rights, public release) is missing, do only setup, documentation or analysis and say what is blocked.

## Loop

1. **Orient:** read `AGENTS.md`, `CONTRIBUTING.md`, `release/INTEGRATION_STATUS.md` and the files the task names (`pmi-project-context`).
2. **Select** the next ready task. If blocked, record why and take the next independent task rather than stopping.
3. **Plan:** write acceptance criteria and verification commands first.
4. **Isolate:** one owner per file. Name the exact files a subagent may create or modify; everything else is read-only to it. Do not let an agent edit another contributor's work. Use a worktree or separate branch for parallel implementers.
5. **Build** test-first, using the matching specialist:

   | Area | Agent |
   |---|---|
   | IFC, Speckle | `pmi-bim-speckle-specialist` |
   | Scheduling | `pmi-construction-planning-specialist` |
   | ML, decision science | `pmi-ai-decision-science-specialist` |
   | Data, backend | `pmi-data-backend-engineer` |
   | Viewer | `pmi-frontend-engineer` |
   | Literature, method | `pmi-research-specialist` |
6. **Verify:** run the relevant tests (`pmi-regression-runner`). For milestone-level work ask `pmi-independent-verifier` for a report. **Implementers never self-accept.**
7. **Prepare the pull request:** `pmi-commit-procedure`.

## Stop and ask a human when

A decision is theirs: engineering or research conventions, approvals, scope changes, external access, dependency installs, anything outward-facing, destructive Git operations, public releases, or conflicting instructions.
