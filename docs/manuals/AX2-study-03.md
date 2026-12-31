# AX2 · Component retests

*Evidence through 31 December 2026 at 10:46 UTC. This study records the results available at that point. See the [library](README.md#simulation-supplements) for later reviews.*

31 December 2026 · Simulation and arithmetic only. No hardware is qualified and no traffic is delivered.

## Conclusion

Fourteen workstreams revised candidates. Thirteen are partial and host fails. All six remain unadmitted at 0 of 6. A–B direct is OPEN with 6 residual failures and 36 open blockers. Gains rely on unbuilt parts or single-workstream models.

## Workstream results

| Workstream|Change and verified result|Limit or evidence gap|
|---|---|---|
| Admission|REV-B keeps 0/6. Shelf 395.478 W at fan cap 0.937 (+4.5219 W under 400 W).|Full speed −58.8688 W. Loaded 706.355 W, −206.355 W against 500 W.|
| Coupled thermal|S5-R1 has 2.80 ±0.04 mm return, 157.237 mm² throat, 0.015 mm gap, fan coefficient 0.22. Passes 13/13, 16/16 at 0.22, 4/13 at 0.15.|Fan unbuilt. At 1000 m altitude plus second fan seizure, exhaust −0.7078 K, stream −1.677 K.|
| Control|CTL-R3 selects 360 Ω ±1% over 330 Ω, 54/54, worst 15.1486 mA (+0.8514 mA under 16 mA). Hold-up 40.43608 V at ≥56.4 µF.|2.3 ms with 34% keep fails 39.91201 V. Thermal 87.7808 °C over 85 °C. Extinction unmodelled.|
| Fit|RA-1.1 front cut 264.970305 mm. Allocated registration 0.077782 mm socket, 0.091924 mm adapter, under 0.100 mm.|Socket straight 10 mm, 50 mm short of 60 mm, infeasible in 132.5 mm door. Packed panel exceeds 88 mm body.|
| Host|0.20 mm land passes 243/243 at scale 1.0, worst continuous-Er return loss 10.208361 dB.|Not realisable over 0.36 mm via copper. 0.36 mm fails 57/243 at 6.596852 dB.|
| Lands|revD clears 28/28 at 0.58 mm, min 0.600 mm (revC 18/28). Hot loop 9.704795 mΩ, +0.295205 mΩ under 10 mΩ.|12-via worst 9.904288 mΩ (+0.095712 mΩ). 30 µm strips fail 10.040981 mΩ. PADB 48.75%.|
| Mapper|revD adds CRC-64/XZ, CRC-16, CRC-32, 32-bit sequence. Record 24/119/65/24 B, from 22/117/63/22. Worst lane 27.994720 GBd under 28.125 GBd. T1 OTU4 +0.521111 Gb/s.|Software and control-plane HDL only. Signal integrity, timing, FEC, power open.|
| Protect|R2 clamps hard fault 98.810 to 51.936 V, midpoint-to-rail 63.336 to 56.152 V.|LINK at 11.5 A peaks 16.003 A nominal, 16.242 A corner. 4.0 A changes endpoint. 400 ns detector 21.541 A over 21 A.|
| Q8|revD caps three pairs, defaults one. Contact 1.489348 A at 3.32 V guard. One pair 64.597 °C maximum.|Four pairs +10.212 W downstream over 228 W, +10.864 W input over 242.553 W. Three pairs 83.294 °C, 34/216 ≥75 °C. 392-corner line 3.199983 V below guard, telemetry fails open.|
| Receiver|R3 uses 2.35 ±0.15 dB element + 0.30 dB mate, 2.65 dB total. Direct −10.950186 dBm, worst margin +0.250186 dB. Express −11.000186 dBm, +0.049814 dB. E OSNR +0.047878 dB.|Window −0.050186 to +0.049814 dB at zero offset. D30 draft fails bright stress by 0.350000 dB, A–B draft by 0.250 dB.|
| Retention|R3 has 0.10 ±0.01 mm sleeve, 0.25 mm shims. Wrap gap 0.12 to 0.28 mm, +0.03 mm over 0.25 mm. Stack −0.020 to +0.06 mm.|Tolerance 0.30 and +0.07 mm. Body-to-copper 1.185 against 2.00 mm. Shim must be space-filling, with ≤0.06 mm set or creep.|
| Selector|R4 uses 14.4/14.8 dB at 8/9 dBm. Local grid 42/90, boundary 8/8.|Pad outside 10.8–13.2 dB. ±1.65 dB stress fails upper by 1.131–1.449 dB. ±0.10 dB drops 12/42. OSNR 30 dB 0/90.|
| Storage|R2 uses 2.80 mm opening. Worst charger 32.685710 mA, +0.435710 mA over 32.25 mA. 8 ms STORE 36.979041 V, +0.479041 V over 36.5 V.|Linear-fit thermal 84.756207 °C passes, 0.08 W extrapolated. Branch admission reversed (≥125 mA). 36 mΩ path unimplemented. Cold boost 72.909 V, hot short 19.870 A fail.|
| Supply|R3 has 36.7 V shed, 120 mΩ cells, 43.5 ±0.1 V precharge. STORE path 77.941 mΩ (+2.059 mΩ under 80 mΩ). Charger 32.3875 mA at 4.76 W.|Auxiliary current 11.500 A, no margin. 0.90 W bias 31.7231 mA fails 32 mA. Rearm 26.608 s.|

## Failures and joining criteria

Failures include A–B gate, socket straight, Q8 four-pair power and three-pair thermal, 392-corner rail line, combined altitude/fan seizure, LINK current, selector stress, storage branch, supply zero margin. Models join under one fixed limit set, endpoint, reference plane, traceable revisions, reconciled interfaces and revision-matched measurements. Mismatches remain between 2.65 dB receiver and 2.70 dB fit pads, 4.86 W and 4.78 W charger requests, 0.90 W and 0.82 W bias, and 4.0 A protect against 11.5 A output.

## Next decision

Keep all six unadmitted, studies separate. Measure receiver plane offset, OSNR, pad loss, fan air power, 2.80 mm geometry, seal leakage, host land joint, branch and LINK currents, then reconcile and repeat integration.

## Affected manuals

| Manual|What changes or still holds (pages)|
|---|---|
| [AL-TD-INT](AL-TD-INT.pdf)|0/6 and −8.300216 dBm hold. Adds conditional 395.478 W (pp. 9, 24, 33).|
| [AL-TD-P30](AL-TD-P30.pdf)|Direct upper failure holds. 264.970305 mm cut, socket straight fails (pp. 8–10, 15–16).|
| [AL-TD-CX2](AL-TD-CX2.pdf)|Four return-loss failures hold. 0.20 mm trial non-realisable, 0.36 mm fails (pp. 10–11, 16).|
| [AL-TD-CX1](AL-TD-CX1.pdf)|28/28 lands at 0.58 mm, 9.704795 mΩ loop added. T1 ODU4 holds (pp. 3–6, 11, 14).|
| [AL-TD-Q8](AL-TD-Q8.pdf)|0.158 K/W holds. Adds 64.597 °C one-pair maximum, 3.32 V guard (pp. 7–14).|
| [AL-TD-P09](AL-TD-P09.pdf)|253.417 W failure holds. Adds 191.862 W three-pair, 214.751 W staged (pp. 3, 19, 24–27).|
| [AL-TD-DB13F](AL-TD-DB13F.pdf)|Adds 0.28 mm wrap gap, +0.06 mm stack, 2.80 mm opening open (pp. 7, 10–11, 14, 16).|
| [AL-TD-MP1](AL-TD-MP1.pdf)|Adds 24/119/65/24 B record, 27.994720 GBd lane, +0.521111 Gb/s T1 OTU4 (pp. 7–11, 18).|

**Status.** Simulation only. All six remain unadmitted at 0/6. No hardware is qualified.

[Technical library](README.md#simulation-supplements) · [Engineering log](../../ENGINEERING.md)
