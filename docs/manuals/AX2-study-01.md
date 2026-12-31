# AX2 · Initial trials

*Evidence through 31 December 2026 at 08:54 UTC. This study records the results available at that point. See the [library](README.md#simulation-supplements) for later reviews.*

31 December 2026 · Simulation scope, provisional figures

## Conclusion

First AX2 follow-up trials use 57 simulation manuals, 31 with Errata 01 (49 pages), and eight design studies. Figures are provisional, with no independent replay. No hardware is qualified and no traffic is delivered. All six integration configurations remain unadmitted (0 of 6), which no local test overrides. Two studies pass locally, six partial, and A–B is open with 2 failed and 34 open criteria.

## Starting limits

Four Q8 pairs need 238.212 W downstream against 228 W (+10.212 W) and 253.417 W input against 242.553 W input-equivalent at 94% (+10.864 W). At a common receive plane, the 10 km direct and CH16 express paths reach −8.300216 and −8.350216 dBm, above the −9.000 dBm cap by 0.699784 and 0.649784 dB. Registration error is 50.039984 mm against 0.100 mm. In the 1.5 ms supervisor gap the manual gives 36.45562 V (local 36.45579 V) against a 40 V floor. The 220 Ω carrier peaks at 20.1081 mA against a 16 mA screen in 12 of 36 cases. Q8 rails reach 1.65994 A on L2 against 1.5 A and 3.130559 V on L3 against 3.135 V.

## Follow-up experiments

| Study and change | Provisional result and gap |
|---|---|
| **A–B.** 0.20 mm DH8D land, three-pair Q8 cap, fan 0.937 | Open, 2 failed, 34 open. Shelf 399.282 W (+0.718 W under 400 W). Return loss 10.249 dB. Stop datum 9.0 vs 0.10 mm, 34.043 vs 32 W per pair remain. |
| **Thermal.** 2.80 mm return, 157.237 mm² throat, 0.015 mm seal gap, fan 0.7450 ± 0.0004 | 1 of 6 core, 0 of 6 full. Exhaust margin +0.0405 K nominal, +0.0245 K tolerance. Fails at 41 °C inlet by 0.0009 K, above 2.21 Pa and above 26.1 m, and on second fan seizure. |
| **Control.** 330 Ω, 300 ms telemetry expiry, 56.4 µF load shed | 330 Ω passes 36 of 36 at 15.8769 mA (+0.1231 mA), 220 Ω rejected. Split brain gives 0 dual enables. 1.5 ms gap reaches 40.44044 V (+0.44044 V). Optical extinction unmodelled. |
| **Mapper.** Local model pass only. 18/85/47/18 B record, 28.125 GBd family, 112.5 Gbps NRZ, 450 Gbps PAM4 | Old byte margin −8.812595 Gbps (T1 OTU4). New T1 OTU4 +0.562218 Gbps, T4/F4 +28.933855/+28.943834 Gbps. Framing, timing, signal integrity, power open. |
| **Q8 three-pair.** Three-pair ceiling, staged start, 3.32 V guard, 0.78 boost limit | Three pairs draw 191.862 W (+36.138 W against 228 W). Contact bound 1.489359 A at 3.32 V, 1.5772 A at 3.135 V loaded, refused. One pair meets the 65 °C reset and 70 °C target across 216 profiles (64.597 °C maximum), three reach 83.294 °C with 34 ≥75 °C. Full-boost shelf 591.224 W against 500 W. |
| **Receiver.** 2.70 ± 0.15 dB pad per terminal receiver, zero plane offset assumed | Direct −11.000216 dBm, minimum stress margin +0.349784 dB. Express −11.050216 dBm, +0.049784 dB, worst OSNR 28.947645 dB. D30 draft fails upper by 0.250000 dB. Offset unmeasured. |
| **Retention.** Relieved band, 0.04 mm carrier, 0.18 mm lands | Baseline wrap gap 0.120 mm becomes 0.400 mm, extra stack −0.020 mm becomes +0.120 mm. Body-to-copper 1.185 mm against 2.00 mm preferred. Material, vibration, thermal data missing. |
| **Selector.** Local model pass only. Common-gain screen, 12.75 dB weak-channel loss | Physical baseline 0 of 6 boundary assemblies, 12 of 90 high-loss cells. SA2-R2 design 6 of 6 and 51 of 90 locally. OSNR 30 dB remains 0 of 30. |

## Incompatible proposals

Studies are not merged. The admission candidate uses a 1.0 dB pad against the receiver 2.70 ± 0.15 dB, 3.140 V against the Q8 3.32 V floor, and a 425 Gbps eight-lane class against the mapper's 450 Gbps at 28.125 GBd. Its 399.282 W shelf under 400 W differs from the loaded 705.904 W ledger (706.355 W high-line) needing 720 W. Its 0.000 mm registration is a static shift, no lead drawing.

## Next decision

Keep all six configurations unadmitted and studies separate. Close the two A–B blockers first, one common stop datum within 0.10 mm and one 32 W per pair power boundary. Then measure receiver-plane offset, CH16 OSNR with the 1.0 dB pad, hot-inlet airflow at the capped fan speed, and the 0.20 mm land in 3-D. Measure the 2.80 mm throat and seal leakage, and bench-test the 330 Ω driver with the load-shed store.

## Affected manuals

| Manual | What changes or still holds (page numbers) |
|---|---|
| [AL-TD-INT](AL-TD-INT.pdf) | Holds common-plane −8.300216 dBm against −9.000 dBm cap. Candidate open (24, 33). |
| [AL-TD-P09](AL-TD-P09.pdf) | Holds 253.417 W failure. 201.589 W corner provisional (19, 27). |
| [AL-TD-Q8](AL-TD-Q8.pdf) | Holds 0.158 K/W. Adds 3.32 V guard, 64.597 °C one-pair maximum (10, 14). |
| [AL-TD-P30](AL-TD-P30.pdf) | Holds −8.350216 dBm. Receive power open (15, 33). |
| [AL-TD-CX2](AL-TD-CX2.pdf) | Holds four return-loss failures. 10.249 dB land provisional (12, 16). |
| [AL-TD-CX1](AL-TD-CX1.pdf) | Holds T1 ODU4 shortfall, 1.6736 Gb/s before record and 1.796926 byte-aligned. 28.125 GBd provisional (9, 11, 16). |
| [AL-TD-RA1](AL-TD-RA1.pdf) | Holds unqualified switches. 330 Ω and 2.80 mm return candidates (7, 8, 11). |
| [AL-TD-EC1](AL-TD-EC1.pdf) | Holds 53.01 pF ceiling. Control candidate simulated (6, 14). |
| [AL-TD-S04](AL-TD-S04.pdf) | Holds 0.055 K margin. Load-shed switch not built (5, 27). |
| [AL-TD-DB13F](AL-TD-DB13F.pdf) | Candidate changes wrap gap 0.120 to 0.400 mm and stack −0.020 to +0.120 mm (7, 14). |
| [AL-TD-A06](AL-TD-A06.pdf) | Holds 415.43 W early run. Loaded 705.904 W ledger needs 720 W (7, 25, 31, 40). |
| [AL-TD-MP1](AL-TD-MP1.pdf) | Holds 19.089 Mb/s ODU4 spare. Record, lanes provisional (18, 23). |
| [AL-TD-SA2](AL-TD-SA2.pdf) | Holds 30 GHz gap. SA2-R2 6 of 6 local only (6). |
| [AL-IC-CAB](AL-IC-CAB.pdf) | Holds 50.039984 mm against 0.100 mm. Pad cannot fix (17). |

**Status.** Provisional simulation only. No independent replay, 0 of 6 admitted, no hardware qualified.

[Technical library](README.md#simulation-supplements) · [Engineering log](../../ENGINEERING.md)
