# Alderline technical library

**Working documents.** All figures and test results describe simulated equipment. They may contain inaccuracies. These manuals do not authorise procurement, installation or live operation.

| Document | Revision | Contents |
| --- | --- | --- |
| [AX2 transport shelf](AL-TD-AX2.pdf) | A · 10 pages | Front elevation, mounting slots, rack gauge, cabinet clearances, population rules, contact datums and rear carrier |
| [Q8 transport sled](AL-TD-Q8.pdf) | A · 14 pages | Eight-lane pin map, PCB layout, power tree, admission limits, cooling profiles and fault recovery |
| [R2 optical switch](AL-TD-R2.pdf) | A · 27 pages | Two-direction express paths, local add/drop, channel plans, protection, thermal limits and shelf conflicts |
| [Optical switching hub](AL-TD-H21.pdf) | A · 14 pages | Nine peers per direction, wavelength assignment, patch lengths, line and local paths, power, thermal limits and restoration |

### Reading a result

Each manual separates design inputs, calculations, observed simulations and open qualifications. The contents page and PDF bookmarks link to individual sections. Revision A was issued on 28 December 2026.

### Signal path

```mermaid
flowchart LR
    A[Line A] --> R[Route at D1]
    R -->|D1.E2 to D3.E1| S[Select at D3]
    S --> C[Line C]
    R -. Local alternative .-> D[Local drop]
    L[Local add] -. Local alternative .-> S
```

The express path has no local termination. The dashed lines show alternative local paths, not copies of a transmitted signal. See section 2 of the hub manual for directions and section 4 for the patch register.
