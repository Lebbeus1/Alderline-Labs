# Alderline technical library

**Working documents.** All figures and test results describe simulated equipment. They may contain inaccuracies. These manuals do not authorise procurement, installation or live operation.

**[Browse the illustrated equipment studies](https://lebbeus1.github.io/Alderline-Labs/equipment/)** · [Board reference](https://lebbeus1.github.io/Alderline-Labs/equipment/#components) · [Search all 57 manuals](https://lebbeus1.github.io/Alderline-Labs/equipment/#library)

## Simulation supplements

These dated notes follow Errata 01. They record changes under test, including failures. Each PDF remains a record of its own study. Read the most recent note for later findings.

- 31 Dec 2026 · [01 · Initial trials](AX2-study-01.md)

- 31 Dec 2026 · [02 · Independent component checks](AX2-study-02.md)

- 31 Dec 2026 · [03 · Component retests](AX2-study-03.md)

- 31 Dec 2026 · [04 · Combined equipment tests](AX2-study-04.md)

- 31 Dec 2026 · [05 · Integration decisions](AX2-study-05.md)

## Manual review · 31 December 2026

[Manual review and roadmap](https://lebbeus1.github.io/Alderline-Labs/review/) · [Corrections by page](https://lebbeus1.github.io/Alderline-Labs/review/#updated) · [Register](https://lebbeus1.github.io/Alderline-Labs/review/register.csv) · [SHA-256](https://lebbeus1.github.io/Alderline-Labs/review/sha256.txt)

Errata 01 updates 49 technical pages across 31 of the 57 manuals. Covers and corrected pages carry the issue date. The document revisions still identify the underlying engineering study. [Original editions](https://github.com/Lebbeus1/Alderline-Labs/tree/96b0c5b3b21b37a3cb120f9dc9094fd3301e8048/docs/manuals) remain available. All results are simulation studies. The complete shelf still has six unresolved configurations.

The spine, single-pair and patch guides print AL-TD-AX2-02, AL-TD-AX2-07 and AL-TD-AX2-17 respectively. Their filenames retain the descriptive suffixes so existing links keep working.

## Equipment revisions

A revision applies only to the named component. The earlier platform and integration reports remain available below.

| Document | Revision | Contents |
| --- | --- | --- |
| [Receiver and host limits](AL-TD-CX2.pdf) | A · 16 pages | SA2 shared output settings, component loss and optical noise. DH8D board cross-section and electrical tolerances. |
| [Board and frame interfaces](AL-TD-CX1.pdf) | A · 16 pages | B13K lower board, switch resistance and current rise. Service card error detection, alignment and capacity. |
| [Loaded equipment](AL-TD-RA1.pdf) | A · 15 pages | L100SE driver layout, SR1 auxiliary voltage, the DB13F return opening, interruption trials and cold winding replay. |
| [Equipment shutdown](AL-TD-EC1.pdf) | A · 20 pages | LS4D and LS4C host boards, PR1 selector control, PR1B terminal bias and B13P power protection. |
| [Storage protection](AL-TD-B13K.pdf) | A · 16 pages | B13K transfer guard, upper board, lower electrical interfaces, aged storage and two-tray airflow. |
| [Selective add and drop](AL-TD-SA2.pdf) | A · 19 pages | SA2 active receive option for one of six local users, shared direction loading and the DG1 interlock circuit. |
| [Client and line cards](AL-TD-MP1.pdf) | A · 23 pages | L100 and LS4 module hosts, T1 dedicated transport, T4 and F4 client mapping, R4 regeneration and power limits. |
| [Photonics development](AL-TD-BP1.pdf) | A · 25 pages | Modulator control and RF transitions for LN6, PHC, HT6, HT12, RF4, T8X and T8L. |
| [Transport carriers](AL-TD-BT1.pdf) | A · 29 pages | Client adaptation and regeneration for T8, T8D, T4, F4, T1, L100, R4 and M8. |
| [Shelf control boards](AL-TD-BS1.pdf) | A · 38 pages | Control, power sensing and cooling for CTRL, SP8, FENCE, PWR, FAN, AIR, DCN, CP8, R2, R3 and SG2. |
| [Optical control boards](AL-TD-BO1.pdf) | A · 33 pages | Line control and shared optical functions for L9, L20, M6, W24, MON, GAIN, ATT, OSC, SEL and DEG. |
| [M6D shared access](AL-TD-AD1.pdf) | A · 21 pages | Eight degree pairs and six tunable local pairs, switch selection, AC1 electronics, retention, power and unwanted light. |
| [T8 and T8D transport](AL-TD-TP8.pdf) | A · 21 pages | 800G coherent transport, two 400G client interfaces, host geometry, supply limits and optical interlocks. |
| [CH4 under-tray charger](AL-TD-CH4.pdf) | A · 21 pages | Revised four-layer storage charger, staged installation under the transfer stage, sensing accuracy, recovery and a three-layer floor option. |
| [F48 passive filter banks](AL-TD-F48.pdf) | A · 17 pages | Two fixed 48-channel banks. Complete channel register, removable case, duplex adapter sections, line limits, signal width and aggregate isolation. |
| [L9D line degree](AL-TD-LD3.pdf) | A · 21 pages | A two-position optical module with nine branches, two gain engines and a separate controller. Board orientation, receiver isolation, power sequencing and tool access. |
| [Storage charger](AL-TD-CH3.pdf) | A · 17 pages | One four-layer charger per tray. Control inputs, first charge, reset timing, shared power, metering errors and the failed installation search. |
| [Storage transfer converter](AL-TD-B13J.pdf) | A · 17 pages | Four-switch transfer path, two filtered ports, disconnects, component placement, heat and installed airflow. Includes six circuit and test drawings. |
| [Cooling return and inlet seals](AL-TD-D13S.pdf) | A · 14 pages | Fixed guide, stepped opening, two frame seals and eight-contact entry. Includes the section study, load cases and original full-size drawings. |
| [DC transfer deck](AL-TD-DB13F.pdf) | A · 19 pages | Six-layer storage board, formed capacitor leads, isolated transfer terminals, 4 and 8 ms interruptions and ageing limits. |

## Platform and subsystem studies

| Document | Revision | Contents |
| --- | --- | --- |
| [AX2 platform baseline](AL-TD-AX2-BASE.pdf) | A · 59 pages | Product register, shelf profiles, slot and connector drawings, power accounting and compatibility tests |
| [AX2 integration and dimensioning](AL-TD-INT.pdf) | A · 53 pages | Six loadouts, rack and service drawings, optical margins, shelf power, thermal limits and fault tests |
| [AX2 transport shelf](AL-TD-AX2.pdf) | A · 10 pages | Front elevation, mounting slots, rack gauge, cabinet clearances, population rules, contact datums and rear carrier |
| [AX2 frame mechanical supplement](AL-TD-AX2-M1.pdf) | B · 18 pages | Front and plan views, bay tolerances, guide stops, tray travel and interference checks |
| [Five-fan exhaust assembly](AL-TD-F05.pdf) | A · 58 pages | Rear cartridge drawings, control and tachometer interfaces, restart limits, pressure and cooling cases |
| [Ducts, baffles and heat paths](AL-TD-A06.pdf) | A · 40 pages | Common plenum geometry, Q8 and A18 loading, airflow, fan failures, thermal margins and power reservations |
| [AX2 power and management spine](AL-TD-AX2-02-spine.pdf) | A · 35 pages | Mating sequence, contact maps, harness geometry, voltage drop and fault cases |
| [AX2 supervisor pair](AL-TD-S04.pdf) | 1.0 · 46 pages | Carrier layout, active dock pin assignments, watchdog timing, authority transfer and replacement limits |
| [Redundant supply cartridges](AL-TD-F03.pdf) | A · 24 pages | A/B power paths, terminal and board views, proposed 30-contact inserts, fault response and distribution losses |
| [AX2 single 800G pair contact and protection study](AL-TD-AX2-07-pair.pdf) | A · 45 pages | Two 76-contact sockets, current sharing, startup and restart, stored energy, optical loss and service admission |
| [800G two-site pair](AL-TD-P30.pdf) | A · 40 pages | Direct and CH16 express paths, patch geometry, traffic recovery, power and Q8 receiver limits. Both stored paths fail the current optical screen under the common-plane assumption. |
| [Q8 regulated power stage](AL-TD-P09.pdf) | A · 32 pages | Regulator circuits, stored energy, startup current, fault isolation, thermal limits and four-pair power budget |
| [Q8 transport sled](AL-TD-Q8.pdf) | A · 14 pages | Eight-lane pin map, PCB layout, power tree, admission limits, cooling profiles and fault recovery |
| [Removable 800G optics](AL-TD-O08.pdf) | D · 37 pages | Client and line connectors, eight-lane mapping, contact currents, optical limits, thermal profiles and directional faults |
| [Customer distribution shelf](AL-TD-CUST.pdf) | D · 59 pages | Front and rear optical positions, protected client routes, migration, thermal limits and service isolation |
| [Protected receive selector and buffers](AL-TD-R13.pdf) | A · 66 pages | Dual receive paths, timing, buffer depth, repair behaviour, fault exposure and cable clearance |
| [M8 eight-client rate mapping](AL-TD-M8.pdf) | C · 46 pages | Two access trunks, six native clients, lane maps, frame overhead, fault isolation and patch conflicts |
| [E24 external aggregation option](AL-TD-E24.pdf) | A · 50 pages | Legacy service mapping, eight-lane allocation, power, cooling and fault limits for the external shelf study |
| [Low-rate access optics and port map](AL-TD-A11.pdf) | A · 43 pages | Dual-rate access ports, uplink polarity, host contact maps, cage clearance, diagnostic readings and service profiles |
| [A18 aggregation sled](AL-TD-A18.pdf) | A · 31 pages | 1G and 10G client migration, two 100G trunks, port assignments, board layouts, queue limits and cooling |
| [Simulated commissioning](AL-IC-AX2.pdf) | C · 52 pages | Direct 800G pair and CH16 express procedures, optical limits, fault injection, rollback and stop conditions |
| [Simulated operation and fault isolation](AL-OM-AX2.pdf) | E · 62 pages | A-B-Z fault drills, telemetry freshness, alarm correlation, restoration checks and configuration rollback |
| [Cabling and patch register](AL-IC-CAB.pdf) | D · 31 pages | Duplex polarity, panel coordinates, passive bank routing, expansion tails and simulated patch checks |
| [D1 site fibre panel](AL-TD-AX2-17-patch.pdf) | A · 28 pages | Front and rear port maps, sixteen fibre segments, bend and loss budgets, connector pitch and two-site optical limits |
| [Dispersion compensation cassette](AL-TD-DCM.pdf) | D · 34 pages | Legacy 10 Gb/s paths, coil selection, bypass behaviour, patch geometry, loss and dispersion budgets |
| [External passive banks](AL-TD-PB15.pdf) | A · 20 pages | F8, F16 and F32 channel maps, expansion paths, patch polarity, spectral limits and link budgets |
| [X8 expansion and express cassette](AL-TD-X16.pdf) | A · 26 pages | Eight-channel additions, express patch directions, strand schedules, staged loss, mounting and migration limits |
| [Optional line gain](AL-TD-A22.pdf) | A · 27 pages | Amplifier placement, noise and saturation, interlocks, thermal limits and Q8 receiver compatibility |
| [R2 optical switch](AL-TD-R2.pdf) | A · 27 pages | Two-direction express paths, local add/drop, channel plans, protection, thermal limits and shelf conflicts |
| [R3 north extension](AL-TD-R3.pdf) | C · 34 pages | Four passive jumpers, three-direction routing, optical margins, thermal trips and integration limits |
| [Optical switching hub](AL-TD-H21.pdf) | A · 14 pages | Nine peers per direction, wavelength assignment, patch lengths, line and local paths, power, thermal limits and restoration |
| [Variable attenuation stage](AL-TD-AX2-23.pdf) | A · 43 pages | Carrier layout, loss curve, monitor resolution, control faults and Q8 receive limits |
| [Optical channel monitor](AL-TD-OCM.pdf) | A · 30 pages | Dual tap paths, detector response, channel alarms, calibration, tray layout, stale readings and route admission |
| [Single optical hub degree](AL-TD-D20.pdf) | A · 41 pages | Route and select stages, nine peer links, channel allocation, transfer limits and fault cases |
| [Optical hub interface supplement](AL-TD-H21S.pdf) | A · 31 pages | Peer wiring, packed wavelength allocation, feed zones and failure cases |
| [AX2 management and alarms](AL-TD-DCN.pdf) | 1.0 · 54 pages | DCN access and console drawings, controller takeover, alarm replay, write permissions and isolation tests |
| [Optical supervisory channel](AL-TD-OSC.pdf) | A · 31 pages | Passive cassette, 1510 nm path, receiver filtering, power budget, fault response and recovery |

### Reading a result

Each manual separates design inputs, calculations, observed simulations and open qualifications. The contents page and PDF bookmarks link to individual sections. Each document has its own revision history.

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
