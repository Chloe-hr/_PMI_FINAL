---
name: pmi-frontend-visualization
description: PMI frontends: the 4D viewer, the local fallback viewer, dashboards, and browser-based verification. Use for any UI, viewer, Gantt, 3D view, selection linking, dashboard, screenshot or browser-test task.
---

# PMI frontend and visualisation

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

## Concepts

- A plain HTML/JS/CSS 4D viewer with Plotly, accepted in the archive as a research demo of authenticated first-release bundles only, with documented limitations.
- A local fallback viewer served on loopback that wraps those assets. It was the archive's reliable demo path.
- Streamlit dashboards for the midterm prototype and research.

## Rules

- **Extend, don't edit, accepted assets.** New UI goes in new files that wrap or sit beside them. Known inherited issues: a hard-coded Europe/Madrid "CET" label and static banner and approval text.
- **Keep provenance visible:** approval status, eligibility flags and digest checks. Never hide or soften these banners.
- **Never display a live Speckle link as verified** until a pinned-version selection proof exists. Label offline fixtures clearly.
- Loopback only (127.0.0.1). No public deployment without approval.

## Verification

- Test both selection directions (activity to elements, element to activities), mode switching and the final playback state in a real browser. Use a browser already installed; do not download browsers or packages without asking.
- Screenshots go to temporary or ignored output folders unless a report folder is assigned.
- Do not claim the application is operable until the clean-clone test passes.
