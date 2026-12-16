# PMI — Technology Stack

**Retrospective consolidation | 14 December 2026 | Draft for team acceptance**

## Architecture and technology disposition

| Layer | Technology / method | Scope |
|---|---|---|
| Authoring | Rhino, Revit | Investigated architectural inputs |
| Interoperability | Speckle / SpecklePy, IFC, IfcOpenShell | Historical interoperability work and controlled IFC input; live connector deployment not confirmed |
| Core | Python, structured schemas and deterministic rules | Computational implementation |
| Model intelligence | IFC identity, geometry, quantity extraction and revision comparison | Controlled prototype |
| Construction | Explicit quantity, activity and dependency rules | Concrete-only operational assessment scope |
| Information | Structured requirements, RIBA mapping, RACI research | Potential impacts; actual project responsibility binding not established here |
| Historical ML | pandas, NumPy, PyTorch, MLP and Ridge regression | Exploratory research; no qualified deployed duration model |
| Graph | JSON, GraphML, torch_geometric in historical environment | Typed graph research; no qualified deployed GNN |
| Scheduling | CPM and Google OR-Tools CP-SAT | Controlled scheduling and recovery |
| Cost | Quantity-driven arithmetic and explicit reference assumptions | Hypothetical direct concrete costs, not market quotations |
| Environment | Material quantities and environmental factors | Separate synthetic research; operational integration deferred |
| Interface | Web UI; Streamlit and Playwright documented historically | RC4 exact frontend/backend dependencies and launch command require final release inspection |
| Development | Claude Code, Codex, Git, specialist agent definitions | Spec-driven agent-assisted development |
| Verification | unittest, regression/reference checks, SHA-256, independent review | Documented harness and evidence controls |

## Historical execution environments

The uploaded CLAUDE.md documents three isolated environments. These are historical configuration records, not newly verified installed versions or RC4 installation requirements.

| Environment | Documented Python | Purpose |
|---|---|---|
| `.venv` | 3.14.7 | IFC/BIM, non-solver core, ML, Streamlit, IFC4D and Playwright |
| `.venv-planning` | 3.12.14 | CPM/CP-SAT, OR-Tools, pandas, NumPy, protobuf |
| `.venv-speckle` | 3.14.7 | SpecklePy SDK and PyArrow |

Preserve isolation and use qualified interpreter entry points. Do not install dependencies or consolidate environments without authorization. The final release dependency locks and startup instructions must be obtained from the accepted RC4 delivery; do not infer them from historical configurations.

## Data flow

Baseline IFC + revised IFC → identity and change detection → quantities and information requirements → construction dependencies and explicit assumptions → time/cost assessment → recovery evaluation → separate proposed programme → human review.

Historical AI and environmental research are separate evidence streams, not mandatory runtime engines. Missing information must remain unresolved rather than be fabricated.

## Harness engineering

AGENTS.md defines authorized paths, protected evidence, testing and separate approval for staging/commits. CLAUDE.md documents specialist roles, skills, isolated environments, permissions and safeguards. Written rules are distinct from enforcement. Preserve independent verification and persistent specifications, handovers, manifests and decision records. Actual Plan/Build mode operation and MCP external connections require evidence; do not claim them merely because agent tooling exists. ECC is an external reference, not an established PMI runtime dependency.

## Release verification checklist

Confirm exact RC4 source layout, dependency manifests, runtime versions, frontend/backend startup commands, data schemas, eligible fixtures, test commands, licence notices and clean-clone execution. Record independent acceptance separately from historical test evidence. No secrets, restricted datasets, local configuration or uncleared outputs should be published.

## Source basis

IAAC Operable Futures syllabus (SDD constitution requirement); uploaded PMI AGENTS.md and CLAUDE.md (historical rules and environments); team-reported research and RC4 status through 14 December 2026. Internal source documents are not automatically publication-eligible. This draft does not override them or authorize execution.
