# BIM interoperability

## Rhino and Grasshopper
Used to author and inspect controlled geometry, with persistent identity across revisions investigated through a Rhino connector. The Multistorey models come from a Python and IfcOpenShell research generator, kept in research (source-archive path, not included).

## Speckle
SpecklePy work retrieved pinned IFC uploads and read explicit IFC GUIDs, in a separate environment. This was bounded interoperability testing. A live connector deployment is not established. Access tokens are never stored in this repository.

## IFC comparison
Elements are matched between revisions by identity, then compared for geometry and properties and classed as added, modified or unchanged. Comparisons run against baseline V1; upload order is not evidence that one file derives from another.

A recorded provenance problem: a Speckle test IFC was committed with different line endings from the file whose hash was registered, so a fresh clone would fail the check. The fix was proposed; its application is not established. See `research/03_model_intelligence/speckle/handover/`.

## Visual evidence
`assets/screenshots/historical/`. All historical; none shows the final application.

## Awaiting integration
Supported IFC schema and element types, upload behaviour and viewer technology in the final application.

---
Draft prepared 14 December 2026 for team review. Not cleared for publication.
