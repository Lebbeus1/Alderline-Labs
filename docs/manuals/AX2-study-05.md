# AX2 · Integration decisions

31 December 2026 · Simulation only

The independent review accepted **0 of 6** integrated AX2 configurations. Five failed admission and the ten-direction hub was blocked. The full system remains blocked with 16 distinct failed criteria. The separate A–B traffic demonstration exercised simulated frames with protection disabled. The integrated shelf delivered 0 Gb/s.

## Reviewed candidates

| Configuration | Candidate assessment | Admission decision | Failed criteria | Open criteria | Accepted |
|---|---|---|---:|---:|---|
| A–B | Fail | Failed | 7 | 7 | No |
| Mixed migration | Open | Failed | 8 | 23 | No |
| Passive growth | Open | Failed | 7 | 38 | No |
| R2 express + local drop | Open | Failed | 6 | 40 | No |
| R3 | Open | Failed | 7 | 41 | No |
| Ten-direction hub | Blocked | Blocked | 9 | 39 | No |

The earlier [integration study](AL-TD-INT.pdf) recorded six failures. This table shows the later candidates. Four candidate assessments remained open while their known failures were already sufficient to refuse admission. The passive growth team supplied its count of 38 open criteria. The independent review did not establish that count separately. The counts refer to criteria within each candidate. Several configurations share the same failed criteria, so adding the rows would overstate the number of distinct failures.

## What would change the decision

The review found no single set of compatible revisions for the full system. The next integrated run needs the missing module 29 manifest and module 17 patch, and consistent module 18 and 19 dependencies. The same revisions must then be used for the power, cooling, mechanical fit, optical path and service tests. Hardware qualification remains outstanding.

[Combined equipment tests](AX2-study-04.md) · [Technical library](README.md#simulation-supplements) · [Engineering log](../../ENGINEERING.md)
