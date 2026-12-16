# System architecture

## Information flow
Rhino/Revit and IFC interoperability research → revision-specific IFC inputs → element comparison → concrete quantity extraction → activity construction and declared assumptions → CPM/CP-SAT scheduling → recovery alternatives → human selection → separate proposed programme and decision record.

Information Intelligence runs alongside this flow: changed elements → potential requirements → RIBA stages → activities where explicit mappings exist. Missing mappings remain unresolved; geometry contact alone does not establish precedence.

## Runtime boundary
RC6 visualizes externally computed programmes; do not describe the arrows from quantities to scheduling as live RC6 calls. RC7 is intended to connect actual IFC quantities to the released quantity-driven builder and scheduling orchestration. The 29 pinned R01.1.1 engine files must remain unchanged. Reference outputs are comparison oracles, not runtime substitutes.

## Research boundary
Historical MLP/Ridge experiments, graph representation and environmental assessment are separate research strands. No trained GNN or operational ML inference is established. Environmental research is not an integrated Multistorey carbon result.

## Interface contract
Retain revision identity, quantity units, assumptions, activity IDs, explicit dependencies, calendar, resource limits, provenance and evidence status. Preserve baseline/revised/proposed programme identities. Missing data must not silently become zero.




