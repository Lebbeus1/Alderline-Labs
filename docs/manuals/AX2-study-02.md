# AX2 · Independent component checks

*Evidence through 31 December 2026 at 09:51 UTC. This study records the results available at that point. See the [library](README.md#simulation-supplements) for later reviews.*

31 December 2026 · Simulation scope. Independent replay of component studies and admission checks.

## Conclusion

Fourteen workstreams were reviewed independently. All six integrated configurations remain unadmitted at 0 of 6, with no delivered traffic or hardware qualification. Selector retains its local pass. Mapper loses its local pass after six protocol counterexamples. Several results failed to reproduce and are corrected.

## Workstream reconciliation

| Workstream | Reconciled result and action |
|---|---|
| Admission | 395.478 W at fan cap 0.937, not 399.282 W. L3 margin +0.559 mV. Repair ledger and pins. Retain 0 of 6. |
| Coupled thermal | S5 tolerance pass withdrawn. S5-prime caps seal gap at 0.030 mm (+0.0051 K, 4 of 13 cases). Loaded heat 705.005–706.355 W. |
| Control | CTL-R2 rejects stuck-high telemetry. Veto bound 563.23 ns, not 553.75 ns. Hold-up minimum 40.43608 V. Retain 330 Ω candidate. |
| Fit | Socket-end 60 mm straight fails by 50.0 mm in the 132.5 mm door. D1-R2-RA-1.1 cut 264.970305 mm. Retain −0.699813 dB upper-cap failure. |
| Host | DH8E passes 243 of 243 corners. Worst return loss 10.208361 dB, not 10.248539 dB. Width ceiling 0.206631 mm. Retain candidate, 0.20 mm land below 0.36 mm via copper. |
| Blocked lands | RevC clears 28 of 28 lands at 0.35 mm, removing three collisions. Unconnected PGND return gives 19.3525 mΩ against 10 mΩ. Repair. |
| Mapper | Local pass withdrawn after six protocol counterexamples. CRC-64 record gives T1 OTU4 +0.534813 Gb/s, worst lane 27.991294 GBd. Repair protocol gaps. |
| Protection | P1 fails midpoint-to-rail at 63.336 V against 60 V. P2 reaches 58.990 V with 64.6 A pulses. LINK cutout 16.003 A against 11.5 A. Repair clamp and current. |
| Q8 power | Nine policy gaps repaired. One pair stays below the model’s 70 °C target at 64.597 °C. Three pairs reach 83.294 °C, 34 of 216 reach or exceed 75 °C. Four pairs fail at 238.212 W downstream and 253.417 W input against 228 W and 242.553 W. |
| Receiver planes | Pad 2.65 ± 0.15 dB. Direct −10.950216 dBm, express −11.000216 dBm. Express minimum stress margin +0.099784 dB. Common stress plane window −0.100216 to +0.099784 dB. Retain unknown plane offset. |
| Retention | R1 pad and windowed band withdrawn. R2 gives 0.38 mm wrap gap, 0.235 mm floor gap and +0.11 mm on the 0.25 mm buildup. Body-to-copper remains 1.185 mm against 2.00 mm. |
| Selector | Local pass retained. Common +1.0 dB shoulder gives 42 of 90 (was 51) and 13.75 dB weak-channel budget. Boundary cases pass 6 of 6 and 8 of 8. OSNR 30 dB stays 0 of 30. |
| Storage | 2.80 mm opening required since 2.40 mm reaches 85.146 °C. Worst 8 ms hold-up 36.9056 V. Rest timer at least 30.85 s. Retain 72.909 V and 19.870 A faults. |
| Supply | R2 adds 36.7 V dropout and 39.0 V precharge. With 120 mΩ cells, path 77.854 mΩ and 8 ms STORE minimum 37.622 V. 144 mΩ cells give 83.854 mΩ against 80 mΩ admission. 100 ms recharge 26.651 s. |

## Test conditions and limits

Checks replay simulation and arithmetic within study assumptions. Studies are not merged. Limits include the −9.000 dBm Q8 receive study cap, 10 dB return loss, 60 V winding screen, 11.5 A output screen, 10 mΩ hot-loop limit, 36.5 V store floor, 400 W thermal and 500 W rail screens, and 70 °C thermal target and 75 °C trip. Plane offsets and hardware evidence remain open.

## Failures and next decision

Failures include 9 mm stop datum, the 34.043 against 32 W per pair boundary, receiver-plane coincidence, Q8 four-pair power, three-pair thermal and shelf limits, LINK overcurrent, midpoint-to-rail overvoltage, mapper protocol gaps, the unclosed PGND return, retention material limits, socket-end straight rule and 0.20 mm land joint. Next, measure the receive-plane offset and Q8 upper limit, obtain bench evidence, repeat integration. No local check admits service.

## Affected manuals

| Manual | What changes or still holds (pages) |
|---|---|
| [AL-TD-INT](AL-TD-INT.pdf) | Optical failures and 0 of 6 gates hold. Shelf 395.478 W conditional (pp. 9, 24, 33, 45). |
| [AL-TD-P30](AL-TD-P30.pdf) | Stored failures hold. L3 +0.559 mV and socket-end straight failure (pp. 10, 31, 34). |
| [AL-TD-CX2](AL-TD-CX2.pdf) | Four return-loss failures hold. Worst return loss 10.208361 dB (pp. 10–11, 16). |
| [AL-TD-CX1](AL-TD-CX1.pdf) | RevC clears 28 lands at 0.35 mm. Closed-loop 19.3525 mΩ fails. CRC-64 margins (pp. 3–6, 8–11). |
| [AL-TD-RA1](AL-TD-RA1.pdf) | 72.909 V stays unconverged. Midpoint-to-rail 63.336 V fails. 2.80 mm opening required (pp. 3, 7–10, 14). |
| [AL-TD-EC1](AL-TD-EC1.pdf) | Winding detector passes and 19.870 A hot-short failure holds. Veto bound 563.23 ns (pp. 7–8, 10–13, 18–20). |
| [AL-TD-DB13F](AL-TD-DB13F.pdf) | R2 sleeve replaces R1 pad. 2.80 mm opening required. 120 mΩ cells reach 77.854 mΩ against 80 mΩ (pp. 5, 7, 10–11, 14, 16). |
| [AL-TD-Q8](AL-TD-Q8.pdf) | Four-pair excess is +10.212 W downstream and +10.864 W input-equivalent (pp. 7–14). |
| [AL-TD-SA2](AL-TD-SA2.pdf) | Route grid 42 of 90. Weak-channel budget 13.75 dB. OSNR 30 dB remains 0 of 30 (pp. 4–7, 13–16). |
| [AL-TD-MP1](AL-TD-MP1.pdf) | Local pass withdrawn. CRC-64 record 22/117/63/22 bytes, worst lane 27.991294 GBd (pp. 7–11, 18). |

**Status.** Simulation only. All six integrated configurations remain unadmitted at 0 of 6, no local check overrides that result, and no hardware is qualified.

[Technical library](README.md#simulation-supplements) · [Engineering log](../../ENGINEERING.md)
