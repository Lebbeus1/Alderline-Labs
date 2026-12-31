# AX2 · Combined equipment tests

*Evidence through 31 December 2026 at 11:16 UTC. This study records the results available at that point. See the [library](README.md#simulation-supplements) for later reviews.*

31 December 2026 · Simulation and arithmetic only. No hardware is qualified and no traffic is delivered.

## Conclusion

Four AX2 paths were joined in simulation and retested locally. No path is accepted, line fails overall release, and the six integration cases remain unadmitted at 0 of 6. Retests found defects in every path. Optical margins assume zero plane offset.

## Combined paths and local retests

| Path | Combined model result | Retest, limit or open evidence |
|---|---|---|
| Power chain | Cells up to 120 mΩ with 41.0 mΩ external and 6.940603 mΩ copper give 77.940603 mΩ, +2.059397 mΩ inside 80 mΩ. At 59.45 V and 564 µF the store holds 37.0888 V at 8 ms, +0.3888 V above 36.7 V. Standing current 32.3875 mA, +0.3875 mA above 32 mA. | Auxiliary guard clipped at 11.500 A, zero margin. At 38.6 V reference and 719.58 W clamp, the retest rejects the 43.5 ± 0.1 V precharge remedy since unclipped demand reaches 12.000 A at 43.5 V and 12.7842 A (509.32 W) at 43.6 V. Reduced-order 14.9870 K rise (+0.0130 K under 15 K) misses the 15.0350 K barrier-13 failure. |
| Optical and electrical line | A 2.65 dB total pad (2.35 ± 0.15 dB element, 0.30 ± 0.05 dB mate) gives worst margins +0.250187 dB direct, +0.049813 dB express power and +0.047878 dB express E OSNR at 28.447878 dB against 28.4 dB. | Common plane window −0.050187 to +0.049813 dB, 0.100 dB wide, offset unmeasured. Retest rejects selector SA2-R4, pads outside 10.8 to 13.2 dB, stress upper −1.499179 dB at 2.65 ± 0.15 dB. Host DH8D keeps four return-loss failures. A realisable 0.36 mm DH8E-CE land passes only 57 of 243 corners, worst 6.596852 dB. Wide-path passband and 61.75 dB isolation are unmeasured. Source OSNR 30 dB is assumed. |
| Client and controller | CTL-R3 passes 54 of 54 driver corners at 15.1486 mA, +0.8514 mA under 16 mA, and holds 40.43608 V, +0.43608 V above 40 V, at 56.4 µF or more. Mapper revision D gives 24/119/65/24 B records, a 27.994720 GBd worst lane under 28.125 GBd and +0.521111 Gbps T1 OTU4 margin. | Host sweep stops at 26.5625 GHz and fails. The model incorrectly accepts relabelled frames from an earlier connection as current traffic. Revision D Q8 accepts six invalid telemetry cases, and the local patch fails on a missing shelf mode. The matched 392-corner line is 3.199983 V against the 3.32 V floor, leaving no guaranteed loaded pair. |
| Shelf, air and mating | S5-R1 models a 2.80 ± 0.04 mm return, 157.237 mm² throat and 0.015 mm seal gap. At the unbuilt fan coefficient 0.22 it passes 13 single-fault cases. Loaded power of 705.904 to 706.355 W passes the 712.42 W clamp by +6.065 to +6.516 W. | The implemented fan at 0.15 passes 4 of 13 cases. At 0.22, 1000 m with a second fan seized fails by −0.7078 K and −1.677 °C. The five-fan reservation of 713.417 W exceeds the clamp by 0.997 W. Non-boolean reset commands re-enable pair 1 after supply shed. |

## Incompatible revisions

The power chain fixes the charger request at 4.78 ± 0.02 W, reports 32.3875 mA worst and rejects 4.86 W. Shelf adopts 4.86 W, giving 32.2467 mA in the supply chain and 33.068 mA in the B13K formula, outside the tested band. At 4.78 W the shelf chain gives 31.7159 mA, −0.2841 mA. These revisions are not merged.

Line selects a 2.65 dB total pad, superseding the 2.70 dB pad retained by shelf. Taking 2.70 dB as element plus 0.30 dB mate gives 3.00 dB and fails express lower stress by −0.300187 dB. Service and shelf carry separate Q8 revision D patches with different fail-open defects. Loaded air power, the 699.071 W source and the Q8 228 W boundary stay separate.

## Next decision and evidence gaps

Measure plane offset and OSNR, pad and mate over wavelength and temperature, wide-path passband and isolation, a realisable host launch at the mapper rate, the fan module with one seized rotor, branch currents at 8 ms, the shed boundary and retention data. Validate the precharge limit with fail-closed clipping check and implemented switch. Place controller and mapper logic with authenticated epochs, run the full 45,312-row replay, then retest the six configurations.

## Affected manuals

| Manual | What changes or still holds (page numbers) |
|---|---|
| [AL-TD-INT](AL-TD-INT.pdf) | 0 of 6, −8.300216 dBm hold. Adds 2.65 dB pad. (24, 33) |
| [AL-TD-P30](AL-TD-P30.pdf) | −8.350216 dBm holds. Adds 2.65 dB pad, 0.100 dB window. (15–16, 37–40) |
| [AL-TD-CX2](AL-TD-CX2.pdf) | Four return-loss failures hold. 0.36 mm land passes 57 of 243. (10–12, 16) |
| [AL-TD-CX1](AL-TD-CX1.pdf) | T1 ODU4 shortfall holds. Adds revision D record and lane. (3–6, 11–14) |
| [AL-TD-MP1](AL-TD-MP1.pdf) | 19.089 Mb/s headroom holds. The model incorrectly delivers frames from an earlier connection. (18, 23) |
| [AL-TD-EC1](AL-TD-EC1.pdf) | 53.01 pF ceiling holds. Selects 360 Ω at 15.1486 mA. (6–8, 14) |
| [AL-TD-RA1](AL-TD-RA1.pdf) | 72.909 V result holds. Adds 4.86 W conflict, fan gap. (3, 7–11, 14) |
| [AL-TD-S04](AL-TD-S04.pdf) | 0.055 K margin holds. Adds 40.43608 V, unbuilt switch. (22–24, 27, 45–46) |
| [AL-TD-DB13F](AL-TD-DB13F.pdf) | Adds 0.28 mm wrap, +0.06 mm stack, 12 open gates, 77.940603 mΩ path. (5, 7, 9–12, 14) |
| [AL-TD-A06](AL-TD-A06.pdf) | 415.43 W run holds. Adds 713.417 W against 712.42 W, −0.997 W. (3, 25, 31–32, 40) |
| [AL-TD-B13K](AL-TD-B13K.pdf) | Withdraws 43.5 ± 0.1 V precharge remedy. Keeps 16.003 A LINK short. (7, 9–12, 16) |
| [AL-TD-Q8](AL-TD-Q8.pdf) | Four-pair refusal at 253.417 W input and one universal thermal pair hold. Adds patch defects, 3.199983 V floor. (7–14) |
| [AL-TD-SA2](AL-TD-SA2.pdf) | Rejects SA2-R4. Corrects stress upper margin to −1.499179 dB. (6, 13–16) |

**Status.** Simulation and arithmetic only. All six integration cases remain unadmitted at 0 of 6, no candidate is accepted and no hardware is qualified.

[Technical library](README.md#simulation-supplements) · [Engineering log](../../ENGINEERING.md)
