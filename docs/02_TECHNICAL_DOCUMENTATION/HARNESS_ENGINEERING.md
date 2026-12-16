# Harness engineering

PMI separates human governance, specialist implementation and independent verification. Seven specialist roles cover BIM/Speckle, construction planning, AI/decision science, backend, frontend, research and verification.

The historical AGENTS.md requires explicit write paths, preservation of protected evidence, targeted tests and separate commit authorization. The local CLAUDE.md documents isolated environments, skills and safeguards. Its conditional commit policy differs from AGENTS.md; retain the stricter explicit authorization until reconciled.

## Plan / Build / Verify
Plan: identify scope, inputs, protected paths, acceptance tests and permissions.
Build: implement only authorized changes; preserve pinned engines and accepted releases.
Verify: independent reviewer checks identities, behaviour, regressions and evidence; report failures without rewriting the implementation.
Accept: human leads decide within their rights.

These are documented workflow principles, not proof of an implemented mode switch. Actual settings.json, hook scripts, activation and MCP evidence require inspection. Do not claim ECC integration merely because an archive exists.

Context hygiene: persistent specifications, handovers, manifests and bounded agent context. Do not publish private settings, credentials or internal authorization records.

---
Documentation consolidation draft · 2026-12-14 · Team review required.
