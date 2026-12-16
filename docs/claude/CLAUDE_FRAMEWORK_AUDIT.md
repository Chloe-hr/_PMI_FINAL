# Claude framework audit

Inventory of the `.CLAUDE` folder of the **original PMI archive** (read-only source; not part of this repository) and what was done with each file. No file was copied verbatim except through the revisions noted.

Classes: PORT, PORT AFTER REVISION, INTERNAL ONLY, OBSOLETE, UNRELATED TOOLING, REQUIRES LATER REVIEW.

| Source path | Purpose | Classification | Destination | Changes required |
|---|---|---|---|---|
| `.CLAUDE/AGENTS/pmi-ai-decision-science-specialist.md` | Specialist subagent definition | PORT AFTER REVISION | `.claude/agents/pmi-ai-decision-science-specialist.md` | Old branch, frozen-path, approval-count, interpreter, path, hook-allowlist and commit rules removed; collaborative branch and PR workflow, evidence discipline, test-first and verifier independence kept |
| `.CLAUDE/AGENTS/pmi-bim-speckle-specialist.md` | Specialist subagent definition | PORT AFTER REVISION | `.claude/agents/pmi-bim-speckle-specialist.md` | Old branch, frozen-path, approval-count, interpreter, path, hook-allowlist and commit rules removed; collaborative branch and PR workflow, evidence discipline, test-first and verifier independence kept |
| `.CLAUDE/AGENTS/pmi-construction-planning-specialist.md` | Specialist subagent definition | PORT AFTER REVISION | `.claude/agents/pmi-construction-planning-specialist.md` | Old branch, frozen-path, approval-count, interpreter, path, hook-allowlist and commit rules removed; collaborative branch and PR workflow, evidence discipline, test-first and verifier independence kept |
| `.CLAUDE/AGENTS/pmi-data-backend-engineer.md` | Specialist subagent definition | PORT AFTER REVISION | `.claude/agents/pmi-data-backend-engineer.md` | Old branch, frozen-path, approval-count, interpreter, path, hook-allowlist and commit rules removed; collaborative branch and PR workflow, evidence discipline, test-first and verifier independence kept |
| `.CLAUDE/AGENTS/pmi-frontend-engineer.md` | Specialist subagent definition | PORT AFTER REVISION | `.claude/agents/pmi-frontend-engineer.md` | Old branch, frozen-path, approval-count, interpreter, path, hook-allowlist and commit rules removed; collaborative branch and PR workflow, evidence discipline, test-first and verifier independence kept |
| `.CLAUDE/AGENTS/pmi-independent-verifier.md` | Specialist subagent definition | PORT AFTER REVISION | `.claude/agents/pmi-independent-verifier.md` | Old branch, frozen-path, approval-count, interpreter, path, hook-allowlist and commit rules removed; collaborative branch and PR workflow, evidence discipline, test-first and verifier independence kept |
| `.CLAUDE/AGENTS/pmi-research-specialist.md` | Specialist subagent definition | PORT AFTER REVISION | `.claude/agents/pmi-research-specialist.md` | Old branch, frozen-path, approval-count, interpreter, path, hook-allowlist and commit rules removed; collaborative branch and PR workflow, evidence discipline, test-first and verifier independence kept |
| `.CLAUDE/HOOKS/pmi_guard.py` | Local PreToolUse guard / git-hook tests | REQUIRES LATER REVIEW | Not copied | Tied to old path policy and manifests; may be redesigned later; untested hooks are not activated |
| `.CLAUDE/HOOKS/test_git_hooks.py` | Local PreToolUse guard / git-hook tests | REQUIRES LATER REVIEW | Not copied | Tied to old path policy and manifests; may be redesigned later; untested hooks are not activated |
| `.CLAUDE/HOOKS/test_pmi_guard.py` | Local PreToolUse guard / git-hook tests | REQUIRES LATER REVIEW | Not copied | Tied to old path policy and manifests; may be redesigned later; untested hooks are not activated |
| `.CLAUDE/HOOKS/verifier_exec_allowlist.json` | Verifier command allowlist | INTERNAL ONLY | Not copied | Exact-hash allowlist for the old archive |
| `.CLAUDE/PROPOSED/PERMISSIONS_PROPOSAL.md` | Reviewed copies of permissions, hooks and settings | INTERNAL ONLY | Not copied | Local permission proposals and hook copies |
| `.CLAUDE/PROPOSED/git-hooks/pre-commit` | Reviewed copies of permissions, hooks and settings | INTERNAL ONLY | Not copied | Local permission proposals and hook copies |
| `.CLAUDE/PROPOSED/git-hooks/pre-push` | Reviewed copies of permissions, hooks and settings | INTERNAL ONLY | Not copied | Local permission proposals and hook copies |
| `.CLAUDE/PROPOSED/hooks/pmi_guard.py` | Reviewed copies of permissions, hooks and settings | INTERNAL ONLY | Not copied | Local permission proposals and hook copies |
| `.CLAUDE/PROPOSED/hooks/test_git_hooks.py` | Reviewed copies of permissions, hooks and settings | INTERNAL ONLY | Not copied | Local permission proposals and hook copies |
| `.CLAUDE/PROPOSED/hooks/test_pmi_guard.py` | Reviewed copies of permissions, hooks and settings | INTERNAL ONLY | Not copied | Local permission proposals and hook copies |
| `.CLAUDE/PROPOSED/settings.local.proposed.json` | Reviewed copies of permissions, hooks and settings | INTERNAL ONLY | Not copied | Local permission proposals and hook copies |
| `.CLAUDE/SKILLS/playwright-cli/SKILL.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-cli/references/element-attributes.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-cli/references/playwright-tests.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-cli/references/pr-attachments.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-cli/references/request-mocking.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-cli/references/running-code.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-cli/references/session-management.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-cli/references/storage-state.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-cli/references/test-generation.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-cli/references/tracing.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-cli/references/video-recording.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-component-testing/SKILL.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-component-testing/references/gallery-spec.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-component-testing/references/migration.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-component-testing/references/react.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-component-testing/references/typing.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-component-testing/references/vue.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/playwright-trace/SKILL.md` | Playwright browser-automation skill or reference | UNRELATED TOOLING | Not copied | Not PMI-specific; excluded by instruction |
| `.CLAUDE/SKILLS/pmi-ai-decision-science/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-ai-decision-science/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-autonomous-workflow/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-autonomous-workflow/SKILL.md` | Rewritten for contributor workflow; task-queue and handover files do not exist here |
| `.CLAUDE/SKILLS/pmi-change-impact/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-change-impact/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-commit-procedure/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-commit-procedure/SKILL.md` | Rewritten for the fork and pull-request workflow; old branch and no-push rules removed |
| `.CLAUDE/SKILLS/pmi-construction-planning/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-construction-planning/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-cost-resources/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-cost-resources/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-data-engineering/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-data-engineering/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-frontend-visualization/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-frontend-visualization/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-ifc-speckle/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-ifc-speckle/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-production-readiness/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-production-readiness/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-project-context/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-project-context/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-provenance-check/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-provenance-check/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-provenance-check/scripts/check_registered_hashes.py` | Read-only digest check against archive-registered values | REQUIRES LATER REVIEW | Not copied | Depends on registered digests and archive documents that are not integrated; untested here |
| `.CLAUDE/SKILLS/pmi-regression-runner/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-regression-runner/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/SKILLS/pmi-regression-runner/scripts/check_integrity.py` | Integrity fingerprint / 83-test baseline runner | OBSOLETE | Not copied | Bound to the old guard, manifest, interpreters and 83-test baseline; none exist here |
| `.CLAUDE/SKILLS/pmi-regression-runner/scripts/integrity_manifest.json` | Registered digests of the old 364 MB archive | INTERNAL ONLY | Not copied | Digests refer to files that are not in this repository |
| `.CLAUDE/SKILLS/pmi-regression-runner/scripts/run_baseline.py` | Integrity fingerprint / 83-test baseline runner | OBSOLETE | Not copied | Bound to the old guard, manifest, interpreters and 83-test baseline; none exist here |
| `.CLAUDE/SKILLS/pmi-regression-runner/scripts/test_run_baseline.py` | Integrity fingerprint / 83-test baseline runner | OBSOLETE | Not copied | Bound to the old guard, manifest, interpreters and 83-test baseline; none exist here |
| `.CLAUDE/SKILLS/pmi-research-methodology/SKILL.md` | PMI methodology skill | PORT AFTER REVISION | `.claude/skills/pmi-research-methodology/SKILL.md` | Methodology kept; old paths, baseline counts, branch rules and demo dates removed; marked documentation-only |
| `.CLAUDE/settings.local.json` | Machine-specific Claude settings and permissions | INTERNAL ONLY | Not copied | Local approvals and private configuration |

## Totals

56 source files. INTERNAL ONLY: 10; OBSOLETE: 3; PORT AFTER REVISION: 21; REQUIRES LATER REVIEW: 4; UNRELATED TOOLING: 18.

## Scripts

No script was copied. None was tested here. The original scripts depend on the old archive (registered digests, an integrity manifest, a command guard, separate interpreters and an 83-test baseline), none of which exist in this repository. The skills that referred to them are marked documentation-only.

## Skills left out by instruction

`playwright-cli`, `playwright-component-testing` and `playwright-trace` were not ported.

## Later work

Hooks may be redesigned for this collaborative repository and tested before activation. Until then no hook is active or tracked.

## Verification of the port

See the commit that added this file. Checks run before commit: secret scan, personal-path scan, obsolete-branch references, missing-manifest references, Markdown links, skill destinations and exclusion checks.
