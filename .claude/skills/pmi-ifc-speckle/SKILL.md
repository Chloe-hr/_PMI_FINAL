---
name: pmi-ifc-speckle
description: Working rules for IFC ingestion, IFC GlobalId identity, IFC4D export and Speckle integration in PMI. Use for any .ifc file, ifcopenshell, GlobalIds, Speckle receive, viewer object IDs or a contributor's Rhino or BIM model, even when only 'the model' or 'Speckle' is mentioned.
---

# PMI IFC and Speckle

> **Repository status: documentation-only.** This skill is a methodology guide. Code, data and report paths named below belong to the original PMI archive and are **not** integrated in this repository unless `git ls-files` lists them. Check that a path exists before running or citing it, and never claim something works because this skill describes it.

## Concepts

- IFC import produces deterministic BIM records (IFC parsing is deterministic, not ML). IFC4D export is a separate step. Speckle work belongs in its own runtime.
- A first-release IFC4D exporter was frozen in the archive; a separate milestone exporter exists. Generalise behind new entry points.

## Identity rules

- Match elements on the **IFC GlobalId** (22-character base64). Keep the IFC GlobalId, the Speckle `application_id` and the viewer object ID **distinct**; never assume they are equal.
- Duplicate, missing or conflicting GUIDs are refusals, not warnings.
- A registered IFC is identified by its SHA-256 (`pmi-provenance-check`).

## Speckle status

- **Live receive has never been run.** No upload and no external Speckle access until a human authorises it, with credentials and project, model and version IDs supplied by them. Read any token only from an environment variable; never print, log, write or pass it on a command line. The live property shape is **unverified**: any assumption (property keys, application ID) must be checked on the first authorised receive.
- **Linked viewer:** only offline components (link-table contract, selection-adapter interface, browser tests) may be built. Never claim a live selection proof. `viewer_object_id` stays null until proven on a pinned version.
- **GUID audit:** a separate module. Spatial objects (project, site, building, storey) also carry GUIDs, so element filtering is injected; fixtures are labelled `FIXTURE_ONLY_shape_unverified`.
- A contributor's model conventions (for example an overlap convention or gross versus net volumes) are theirs to decide. **Never choose or invent one.**

## IFC cautions

- IFC4D validation was structural only; full EXPRESS validation has not run.
- Axis-aligned bounding-box overlap checks can give false positives for rotated or adjacent elements.
- Inherited viewer assets hard-code Europe/Madrid "CET"; wrap them, do not edit them.
