# Alderline engineering log

[Back to Alderline](README.md) · Recorded through 31 December 2026

This log brings together work on the network, electronics, optics and application. The study numbers identify individual experiments, including experiments that failed. They are neither release numbers nor a measure of completion. All results below come from software or simulation.

## November 2026 · Making a connection traceable

**7 November · First recorded import.** We started with synthetic sites, equipment and customer services. Circuit drawings showed where a wavelength travelled. Rack elevations and panel positions let us ask which physical connector the drawing represented.

**8–10 November · Capacity.** We reconciled the channel list with the filters installed in the model and checked which channels could be reserved. A wavelength appearing in a plan was only the first step towards establishing that a service could use it.

## December 2026 · Following a service through the network

**11 December · A48 service walkthrough.** We followed one 10 Gb/s service from Alder Quay to Rivermere. We held resources, simulated approval and issue, amended the design and retained revision 6. All 38 focused checks on workflow state and status messages passed. That result covers the software scenario. Human acceptance remained open.

**22 December · Recorded cabling.** A patch could disappear from the rack view when its endpoints lacked drawing coordinates. We kept the recorded endpoints visible and read-only in that case. Where a record and its endpoint disagree about the panel, the trace stops for review.

## 23–24 December · From circuit board to service

| Study | What we tried | What we learned |
| --- | --- | --- |
| P201–P205 | Connected six current monitors to the controller and simulated lost clocks, bypassed sensors and overloaded contacts. | Two readings can agree and still miss a fault if current bypasses the element they share. |
| P206 | Requested shutdown during a change in load. | Current at a contact could still rise after the request. We need to check the peak during shutdown as well as the final value. |
| P240–P243 | Connected rack power, cooling and fibre paths to the two directions of a service. | We could follow a fault into the traffic model, record lost frames and reopen saved fault and energy states. |
| P249 and P278 | Added a 32-channel passive filter model and tracked energy through interruptions and recovery. | We could account for energy per delivered bit, including periods when equipment drew power while traffic was held. |
| P322 | Saved and reopened historical experiments offline. | All 24 round trips passed for the tested set. |

## 26–27 December · Routing and recovery

**26 December · P361.** We sent a 193.400 THz wavelength through a middle site in both directions. Diverting the west input to a local port stopped the outward path at the middle site. The return path continued. Blocking the east input stopped both directions. Restoring through routing released the local reservations. We still had to check received power after changing the routing loss.

**27 December · P1268–P1390.** We combined faults that had previously been studied separately. The scenarios included a surviving fan slowing down, equipment restarting while hot, routes sharing a damaged duct and a second interruption during recovery. We also checked cable travel and clearance. A route can look independent on a diagram while sharing the same physical duct.

## 28 December · Scaling up and finding limits

### Optical loading

| Study and conditions | Recorded result | Consequence |
| --- | --- | --- |
| P2157 · Three 20 km spans, one existing wavelength, 30 added together | Both settled states passed. The original receiver fell outside its power window for **3.50 ms**. | Check the entire switching interval before admitting traffic. |
| P2160 · 10 + 30 + 60 km, response sensitivity 0.12 dB/dB | All 28 candidates could be added in order if new traffic waited for settling. Requiring continuous reception from activation blocked the second addition. | Declare when a new service must start carrying traffic. This result is specific to the tested order and assumptions. |
| P2160 · 50 + 50 + 51 km | All 31 fit at steady state. Adding the second wavelength put the first outside limits for **1.95 ms on the return path only**. Reversing the route reversed the affected direction. | Check both directions independently. |

We replayed P2157 against 12 loading cases and 120 individual additions, and P2160 against 14 two-way studies. Both matched the recorded results, including the rejected configurations. Optical power outside a receiver window does not by itself establish the number of packets lost.

### Hub, power and service impact

- **P2118** modelled an incoming direction with nine onward choices and two local terminations. This modular hub is a separate design from the compact R2.
- **P2177** checked 32 electrical operating points. With one 48 V feed, 20% reserve and 167 service pairs, the circuit passed at 32 milliohms of loop resistance and failed at 33. At 50 milliohms, removing one more pair brought the model back within its power allowance. The experiment says nothing about how quickly the supply can respond.
- **P2178** connected the operating conditions to an offline service view. An engineer can select a direction, isolate affected paths and follow the same service when normal conditions return.

### P2182 · Restarting with old records

The receiver checked two local records and an independent third record before accepting a restart. Reverting either the two local records or the third record alone blocked the restart. When all three reverted together from 256 to 255, the receiver accepted 256 a second time. Agreement between the three records cannot establish that they are current. The next check needs an independent way to detect that all three have gone backwards.

### P2215 · How long can the receiver wait for a decision?

The receiver holds a group of data until an external check says which bytes it can release. On the west standby path, a decision arriving two clock cycles after the last write missed the deadline with two memory banks. All six groups were withheld. With three banks, the same trial released 431,648 eligible bytes and withheld 127,216.

At an assumed 500 MHz, the extra bank increased the initial wait from one to two microseconds. It gave the checker more time for each decision, but the checker still had to deliver a decision every 500 cycles. The next step is to test that rate with the checker connected. These counts include internal tags and cannot be used as client delivery totals.

### P2218 · Following traffic to 42 client outputs

We replayed each direction separately across 24 simulated 1 Gb/s ports, twelve 10 Gb/s ports and six 100 Gb/s ports. Each replay covered six groups of frames. The checks tracked the destination, sequence and contents of each frame.

At both 8 ns and 8.0008 ns per output tick, **548 of 576 frames reached the outputs in each direction**. The per-port records for the slower clock account for 536,500 bytes delivered and 21,500 withheld in each direction.

A 5.5 microsecond pause in the output clock filled the buffer. Four groups drained after the pause, but the remaining two never played out. That left another 186,000 bytes undelivered in each direction. The first observation window ended partway through a read. Extending it exposed both the overflow and the later empty read. Future tests need to follow the queue until it drains and account for unplayed traffic separately from deliberately withheld traffic.

### P2219 · Losing one power feed without warning

We opened one feed while the other stayed connected. The model used a 47 mF capacitor bank with 10 milliohms of internal resistance and a 56.25 A source limit. We required 120% of the surviving feed’s instantaneous input power to stay within 2,700 W throughout the transition.

| Feed loop resistance | Local services switched off | Minimum bus voltage | Peak source current | Service pairs still eligible |
| --- | --- | --- | --- | --- |
| 30 milliohms | 3 | 46.598 V | 46.74 A | 159 |
| 50 milliohms | 4 | 45.696 V | 46.07 A | 158 |

Both cases met the electrical reserve rule. The service counts assume optical gain stays within the modelled limits. Keep automatic restoration on hold until the optical response and return to normal load have been checked together.

### P2220 · What can reach a client after a restart?

We tested the output controls for 42 simulated ports in 22 cases. Withdrawing permission blocked a pending sample even while the receiver still marked it valid. A false stop also discarded pending traffic. Three cases showed why the output controls alone cannot establish that data is fresh.

- When the output clock stopped without a stop signal, the same sample stayed marked valid for the full 75 ns observation. The test did not establish repeated delivery.
- After reset, an old group passed because its identifiers matched the expected schedule.
- The output looked idle while the buffer already held data. An early restart acknowledgement exposed that data.

Keep writes blocked until the receiver confirms it is ready. The next test needs to interrupt startup with data waiting, then verify that only traffic from the new schedule reaches the client.

### P2224 · Inspecting one service in the application

The application now connects each recorded output to a client port and a path. For service 38, the receiver withheld all 12,500 bytes in interval 62. In interval 63 the primary path delivered ten frames totalling 12,500 bytes. Both directions showed the same sequence.

We checked 42 ports across six intervals in each direction. All 504 records matched. The viewer rejected four separate changes to the path, record identity, port and byte count. Changing a route in the application does not recalculate those recorded results.

### Open findings

| Finding | Next test | Evidence needed to close it |
| --- | --- | --- |
| P2176 · Two of eight deliberately incomplete reset combinations exposed a marker from an earlier simulated service. | Repeat the reset sequence with a safeguard that waits for all parts of the receiver. | Reject stale data even when an identifier is reused, then demonstrate a clean restart. |
| P2219 · The surviving feed met the reserve rule with selected services switched off. | Replay restoration with changing optical gain. | Track both voltage and received light levels throughout the change. |
| P2224 · The service view shows a recorded run. | Repeat a fault after changing the route and regenerate the port records. | A second person can repeat the exercise and identify the same affected connections. |

## 28 December · AX2 module interfaces

Can independently designed assemblies use the same slot positions and connector references? Study AX2-00 defines a common coordinate system for the chassis, transport cards, optical equipment and test assemblies.

The simulation used 32 module fixtures. Validator 1.0.1 checked eight single positions, six double positions and 14 mating pairs. It rejected 27 deliberately invalid cases. A separate check matched all 60 recorded file hashes for the interface release.

A card can still line up in the drawing and fail to connect. The board study and the chassis drawing disagree by 9 mm on the backplane position. The next test must reconcile the insertion stop with the electrical contact plane and verify withdrawal clearance. The two-site 800G demonstration remains open.

## 28 December · Power, temperature and recovery

### AX2-09 · Sharing current across six contacts

The proposed resistance adjustment brought the highest simulated contact current from 1.540 A to 1.490 A at 3.210409 V. At 3.135 V, the same design still reached 1.526 A against a 1.5 A limit. The replay covered four lanes and four grid sizes per lane. Keep the fourth pair inhibited while the low-voltage case and heat penalty remain open.

### AX2-12 and AX2-13 · Testing migration paths

The A18 test board replay matched 394 symbols and 347 nets. Removing one track from a temporary board produced one unconnected item, as expected. The separate receive selector replay covered 17 cases and 714 service checks. With both inputs stale it withheld all 93,000 bytes in the test window. The next test must check how an independent observer detects incorrect permission to transmit.

### AX2-18 · Detecting the first temperature crossing

A sensor can cool briefly before heating again. Searching the raw readings as if they always increased could miss the first crossing. The revised model tracks the highest reading so far and checks the first crossing against a direct scan. Of 96 grouped trials, 27 still failed. The next study needs to test the sensor and shutdown delay together before allowing traffic.

### AX2-30 and AX2-31 · Why the integrated demonstration is on hold

The two-site example requested Q8 revision 1.0.0 while the supplied card description was at 1.1.0. The replay withheld service approval. The equipment explorer also rejected six dependency faults, including missing assets, mismatched revisions and circular dependencies. A consistent set of file descriptions still requires a review of the models themselves.

See the [module input checks](MODULE-CHECKS.md) for the separate file integrity exercise. The next review needs matching card revisions and the actual exported assemblies.

## 28 December · Follow-up checks on seven assemblies

AX2-00 rejected a connection whose two ends no longer agreed. AX2-01 caught a change that incorrectly marked an unresolved interface as simulated. AX2-12 rejected changes to the contact table, component list and differential trace length.

AX2-13 detected seven edits to the recorded selector results. Four gaps remain. Two changes to the evidence escaped detection. The model also cannot distinguish a held output from absent input or demonstrate recovery from simultaneous stale signals on both paths.

AX2-18 replayed a temperature trace with six dips. Treating the trace as sorted delayed the first detected crossing by 200 ms in the negative test. At the design threshold, a 300 ms shutdown delay left only 0.022 °C of simulated margin. A 700 ms delay exceeded the 75 °C limit by 0.532 °C.

AX2-30 still withheld approval when the card revision alone was corrected. AX2-31 propagated a stale input through two dependent assemblies. Neither exercise admitted a service.

## 28 December · Backplane contacts

**AX2-02** The simulated backplane table passed consistency checks for 350 contacts across 26 connectors. Moving one pin onto another pin's coordinates triggered the expected rejection. Assembly order and mechanical clearance still need separate geometry checks.

**AX2-15** The 8, 16 and 32 channel passive filter records each showed zero residual. The validator rejected a nonzero value injected into the 32 channel record. Rack fit remains untested.

**AX2-29** The E24 simulation rejected a false closure while dependencies 00 and 11 remained open. This checks the dependency record only. Trunk capacity and cooling remain unverified.

**AX2-04** The simulated supervisor interface lists ten J3 contacts, including a 3.3 V heartbeat output and input. Removing the input triggered rejection. This static check leaves failover and interlock timing open.

**AX2-06** The simulated D1 duct record lists 9.7 mm nominal lid clearance and 9.5 mm worst case. Replacing the worst case with the nominal value triggered rejection. The check preserves three recorded interference cases. Fan socket alignment and seal compression remain untested.

**AX2-03** The feed record correctly rejected a false direct fit and changes to both contact counts that left the total of 60 virtual matches unchanged. Direct fit still fails and installed compatibility remains open.

**AX2-05** The fan interface simulation now rejects conflicting release text and a nonfinite current limit. Both faults passed the earlier check. The connector table remains a draft and physical mating remains unverified.

**AX2-07** The interface table lists seven distinct control nets on each of the two simulated module connectors. Clearing the select net on J2 pin 8 triggered rejection. PCB connectivity remains unverified.

**AX2-09** Across 16 simulated grids with 4,096 resistance combinations each, revised trim reduced peak contact current at 3.135 V from 1.525617 A to 1.523758 A. This still exceeds the 1.5 A limit by 23.758 mA. At 3.210409 V the revised peak was 1.487966 A. The low voltage case remains open.

**AX2-08** The adapter record reports zero collisions and 392 export mismatches in 392 checks. Either defect now prevents an integration claim. The model excludes the panel, host board and external patching.

**AX2-10** The Q8 power distribution ledger balanced across six simulated cases with four voltage taps per rail. The check rejected missing data and incorrect power and voltage sums. Electrical limits remain unverified.

**AX2-14** All 57 simulated pin records passed the table checks. Assigning J2 pin 7 to a net with no internal endpoint triggered rejection. This checks the recorded connections only. Electrical behavior remains unverified.

**AX2-11** The simulated access layout has two rows of nine SFP+ ports at 14.5 mm spacing. The test rejected a missing row, a 16.25 mm pitch and a 10 Gb/s profile restricted to 1 Gb/s. Guide and latch clearances remain unverified.

**AX2-16** The 8, 16 and 32 channel filter graphs passed all 112 directional path checks. The test rejected a missing capacity, a swapped path and two internal routing faults that left both endpoints unchanged. Optical performance remains unverified.

**AX2-17** Both rear panel simulations recorded a minimum of 10 duplex links removed from 45 to accommodate the fan. Removing those links interrupts both directions. Eight fault tests passed. The two-dimensional check leaves depth, cooling and service continuity unresolved.

**AX2-19** The 30 interface records include four reciprocal internal pairs. The check caught a missing endpoint, two naming faults and a direction reversal. Sixteen plug references remain open.

**AX2-20** The simulated interface table maps nine express sockets to nine distinct destinations, plus two local sockets and one line socket. Tests rejected a missing ninth socket, a duplicate destination and loss of the select stage. This verifies the allocation only. Optical switching remains unproven.

**AX2-21** The hub board model passed geometry checks across four meshes and 18,231 triangles. Moving a copper vertex outside its declared bounds triggered rejection. Fan access through the seated panel and circuit connectivity remain unverified.

**AX2-22** The amplifier interface check rejected all ten inconsistent declarations, including false connector approval and electrical ratings on optical ports. Gain, isolation and physical fit remain unverified.

**AX2-23** The attenuator table contains ten electrical contacts and two fibre endpoints. Six fault tests caught overlapping contacts, incorrect references, mounting errors and a missing pin. Attenuation remains unverified.

**AX2-24** Both monitor sample paths passed the logical connection check. Missing, mismatched and swapped samples triggered rejection. Physical supply and control interfaces remain open.

**AX2-25** The synthetic supervisory channel supply settled at 11.82 V, dipped to 9.82 V and recovered to 11.82 V under a 0.45 A load. An independent circuit simulation matched all three readings. Transceiver tolerance remains unverified.

**AX2-28** The M8 source ledger kept the physical MPO lane mapping unresolved and rejected an invented source for it. This check covers the ledger only. The breakout still needs a selected drawing.

**AX2-26** The two controller tables matched the expected 22 contact assignments. Removing both J2 connectors or swapping signals identically on both controllers triggered rejection. This verifies the table only.

**AX2-27** Both directions of the simulated link followed the expected six segments, including one coil per direction. The test rejected a loopback, an incorrect endpoint, a missing reverse path and nonfinite input values. Physical routing remains unverified.

## 28 December · Inspecting the equipment

The explorer now separates the chassis overview from 44 individual views across 28 module studies. The 8-, 16- and 32-channel filter banks contain 261, 437 and 767 selectable model parts respectively. Selecting a channel groups its connector and fibre tails for inspection. The sealed optical core remains a single assembly.

The 17 board layouts each have a front and back copper drawing. Some layouts belong to test assemblies. Before using a drawing to assess fit, check that the board revision, orientation and mounting points agree with the mechanical model. The original R2 study showed a mirrored board and a rear clearance conflict.

### 2026-12-28 | AX2-12 A18 connector visibility

Could we add extraction handles without hiding the port openings or labels? The first simulation rejected all 20 handles on clearance and bend checks. All 20 spring groups also failed because the fingers were in the wrong length order.

We used the model dimensions to reposition the handles and find clear space for the springs. The revised simulation added 20 handles, 20 groups of spring fingers and one cooling fin guard to each of two views of the A18 sled. Both the assembled and exploded scenes retained all 270 original objects and their transforms. A straight-on inspection of the assembled model showed the handles above the openings with the port numbers still visible.

This checks visibility in a fixed pose. The next step is to check clearance as the handles rotate. The study does not establish physical fit or cooling performance.

### 2026-12-28 | AX2-30 single-pair simulation

The draft 10 km link forwarded its configured 800 Gb/s in each direction during three clean one-millisecond windows. Across the full 30 ms fault and recovery exercise, each direction delivered 1.5 GB of 3 GB offered. The contact mapping linked 64 signal nets to 128 pad centres in the mechanical model. This verifies planar registration only.

The first line port still exceeds the 1.5 A contact limit in a separate 3.135 V simulation. Two 10 km spans plus an 8 dB express stage would also need at least 13 dB of optical budget, exceeding the assumed 11 dB available before terminal and patch losses. Integrated throughput remains zero. The follow-up below tested how power faults stop traffic and when it can resume.

### 2026-12-28 | AX2-30 power and recovery simulation

A fault at either endpoint now inhibits both directions in the isolated service replay. A wrong patch interrupted recovery in one test. The model originally combined two healthy samples across that outage and resumed a millisecond early. It now requires two consecutive healthy samples after restoration and reset. The independent replay covered 120 fault placements and 56 recovery sequences.

In a separate power simulation, all five cases with a 3.27 V reference cleared the 3.135 V line floor, yet the estimated worst contact current exceeded 1.5 A. At 28 W, the highest estimated contact current was 1.514 A. All ten cases at 3.34 V and 3.39 V met both limits under the same fixed current-sharing assumption. We still need to check how current divides between contacts during startup. The next check is to combine receiver timing and power sequencing. Integrated throughput remains zero.

## 28 December 2026 | AX2-30 | Holding traffic through reset

In a simulated two-site startup, we selected a failing power condition, restored a healthy one and then reset the affected end. The first version counted 100 MB in each direction on the reset sample while reporting that traffic was blocked. The corrected version withholds those bytes until both ends have two consecutive healthy samples. We checked 195 scenarios against the original traffic record. Receiver clock timing remains a separate test.

In a mixed shelf with one transmission pair and an access card, both optics stayed below 65 degrees Celsius across 216 simulated cooling cases. Reserving full fan power brought total input to 540.27 W, exceeding the 500 W test limit by 40.27 W. The result depends on the assumed airflow at partial load. Shelf operation remains on hold.

## 28 December 2026 | AX2-30 | Fan power and access cooling

Could a lower fan rating bring a mixed shelf under 500 W? With one transmission pair and one access card, five hypothetical 59 W fans brought reserved input from 540.27 W to 496.66 W. Both transmission optics stayed below 66 degrees Celsius, but the hottest access case reached 86.47 degrees against a 70 degree limit. Only 94 of 216 simulated cases met all the screens.

These estimates assume a 540.8 square millimetre access opening and a scaled fan curve. The next check uses the smaller opening behind the access tray. No operating approval follows from this test.

## 28 December 2026 | AX2-30 | Receiver startup and clock pauses

Two earlier P2221 receiver trials each recorded a conversion delay of 30 clock edges and a peak queue of 3,010 bytes. The timing checks rejected 595 altered records, including swapped output identities and incorrect arrival times. Those clock edges still need to be matched to the 30 ms service replay.

A separate simulation tested when to start reading six blocks of buffered data. With an output every 7.6 ns, waiting for two complete blocks instead of one delayed the first output from 1.034 to 2.037 microseconds. That extra wait raised the number of valid output slots from 125 to 750. An independent calculation checked 308 timing cases.

In a separate test with an 8.0008 ns output period and a 5.5 microsecond clock pause, both startup rules filled only 500 of 750 slots. The buffer overflowed and later ran out of data. The next test needs to track individual frames across the pause. Counting valid slots alone cannot show whether every frame arrived intact.

## 28 December 2026 | AX2-30 | Passing a wavelength through a middle site

We simulated channel 16 crossing a middle site without local termination. The two fibre spans were 5 km and 10 km. Including the switch, patch leads and monitoring taps, received power fell 5.35 dB below the assumed minimum. Adding 10 dB of gain after the switch met the original model’s limits. The later two-site review found that the resulting signal would exceed the Q8 ceiling at a common receiver input.

The return path had less signal at the amplifier input. Its simulated optical signal-to-noise ratio cleared the target by only 0.55 dB, compared with 0.79 dB in the other direction. We checked 789 fault and recovery sequences. Losing amplification blocked the route. These were control and optical budget tests. No customer data passed through the model.

## 28 December 2026 | AX2-30 | Cooling behind the tray

The simulated tray covers 55.8 of the 790 square millimetres of intake openings. Assuming 40% of the remainder is free leaves 293.68 square millimetres for airflow. We checked 45 fan settings across 216 conditions with one transmission pair and a dual-uplink access card.

The best setting ran the hypothetical 59 W fans at full speed. Input reached 496.66 W. All 72 cases passed at 25 degrees Celsius, 40 passed at 35 degrees and none passed at 40 degrees. At the hottest inlet, the assumed 4.3 W optic and 7 K/W thermal resistance alone put the case at 70.1 degrees, already above the 70 degree ceiling. Improving the thermal path is necessary even with more airflow.

## AX2-30 | Mixed clients and express connectivity

A simulated 42-client mix totals 744 Gb/s per direction. Across six sample windows the reference ledger delivers 536,500 bytes and withholds 21,500 bytes each way. A separate eight-bank receiver model preserves 750 ordered timing tags through a 5.5 microsecond pause at the selected clock setting. Faster reads can still exhaust the buffer. Payload recovery remains open.

The simulated hub connects each of ten directions to nine peers. This establishes 45 duplex connections in the wiring model. Simultaneous optical loading and safe restoration remain separate checks. No live traffic or service admission.

## AX2-30 | Intake depth and cooling

A proposed thermal redesign passed all 216 simulated conditions with 70% of the projected intake area, including a raised tray and 5% less useful flow. Tracing straight lines through the model showed that internal parts block some of the opening. Using the unobstructed paths as a rough area estimate reduced the stressed pass count to 212. The result depends on how air moves around the obstructions. Pressure losses and mechanical fit remain unresolved.

## 28 December 2026 | AX2-30 | Receiver pauses and optical restoration

In a simulated 42-client replay a 5.5 microsecond pause left two of six data banks incomplete with four banks of storage. Eight banks preserved all 750 timing tags in the same finite test. The two incomplete banks accounted for 186,000 additional withheld bytes in the affected direction.

Each direction initially withheld 21,500 bytes. After the pause, the four-bank side retained 350,500 bytes and the eight-bank side retained 536,500. This checks byte counts and timing tags. It does not establish that the frames arrived intact.

A separate switching study found that three route profiles could restore four removed bindings only with restored power, synchronized addition and zero extra aggregate power reserve. Requiring 0.01 dB of reserve blocked restoration in all five profiles tested. Automatic restoration remains withheld.

## AX2-30 | Package seating and trial lands

The upper bound of a simulated board sits 35 micrometres above the surface at the proposed package centers. That difference shifts the heat spreader thickness window enough to remove any common solution under the tighter tolerance assumptions. Actual package seating remains unresolved.

Two isolated trial patterns reproduced all 1,517 proposed contact centers in copper plots. The trial pads carry no assigned signals. Routing, electrical operation and thermal contact remain open.

## AX2-30 | First access transmit pair

A signal diagram for 26 simulated lanes identified 16 connections that had been assigned to a second logic device by mistake. All 176 proposed connections now agree with the exported diagram.

The board trial covers just two conductors from the logic device to one retimer. The first attempt failed the track width rule. Wider tracks then ran too close to three pads. Reducing the assumed pad diameter from 0.45 to 0.40 mm met the spacing rule with no margin. Package fit and signal quality remain open.

## AX2-30 | When the last bytes reach the switch

The simulated 800G link sends traffic through an intermediate optical switch. The two ends are 5 and 10 km from that switch. With both observation windows ending together, the last 25 and 50 microseconds of traffic reach it after the optical record ends. That leaves 2.5 million bytes in one direction and 5 million in the other with unknown status. The simulation keeps them separate from both confirmed losses and traffic eligible for delivery.

## AX2-30 | Current during a load change

In a six-contact simulation, one contact settled at 1.480 A but briefly reached 1.623 A when the load rose over 100 nanoseconds. Extending the rise to 10 microseconds reduced the peak to 1.481 A, below the 1.5 A screening limit. Both cases used the same final load and assumed unequal branch inductances. The actual inductances and load waveform remain unknown.

## AX2-30 | Direct-link samples and current sensitivity

The simulated 10 km link generated 240 short test records. The audit detected a deliberately corrupted byte in each record when tested individually. These samples check timing and data consistency. They do not demonstrate sustained throughput.

In a separate current simulation, all seven assumed inductance arrangements stayed within the 1.5 A limit at a load rise time of 1 microsecond with a 3.34 V reference. At 3.27 V even the slowest tested rise of 10 microseconds exceeded the limit. These are simulation results only.

## AX2-30 | Finishing the optical observation

An extra simulated observation at the intermediate switch accounts for traffic that was still in flight when the original record ended. With the path clear, the final eligible bytes reach the far end 75 microseconds after transmission stops. A cut as the extra observation begins blocks 2.5 million bytes in one direction or 5 million in the other. The calculation preserves the earlier losses and counts a byte only once.

## 28 December 2026 | AX2-30 | Holding both directions through a reset

In a simulated 30 ms record, 15 of the 30 intervals carried diagnostic data in each direction. A modeled contact overload blocked one of those intervals. A healthy reset held the next interval closed too. At 100 MB per interval this reduced the eligible count from 1.5 GB to 1.3 GB each way. The test counts the original losses separately and forwards no traffic.

At a 3.39 V reference, a load rise over 100 ns triggered the overload at one end. An early test stopped enforcing the block too soon. After correction, 536 cases covered faults at either end, overlapping faults and delayed recovery, including 147 deliberately altered current decisions.

## 28 December 2026 | AX2-30 | Checking where the observation ends

We reconstructed 6,000 clock positions from the two P2221 receiver records. Each record spans 5.9994 microseconds. For the direct link we assumed a delay of 50,102 ns and required the last arrival to fall strictly before the end of the 30 ms observation. Moving the simulated start time back by one femtosecond changed the result from one direction fitting to both fitting. This checks the boundary calculation. Physical clock accuracy remains unknown.

In a finite simulation, all 3000 samples in each direction crossed the intermediate optical switch within the observed time. A separate direct-link test placed the last arrival in one direction exactly at the first unobserved instant. That direction was withheld while the other still fit. Crossing a switch alone cannot establish delivery at a receiver. Neither test forwards traffic.

## 28 December 2026 | AX2-30 | Identifying supply contacts on shared nets

The first continuity check read the original Q8 board. We repeated it on the board with the supply tracks added. All 64 selected signal routes still matched the original layout. Removing a track segment broke continuity as expected.

Six contacts on each of eight simulated cages share a supply net. Checking the net name alone misses swaps within a cage. We compared pin numbers and planar pad locations with a 3D assembly. All 48 centres agreed within 0.002 mm on each axis. All 120 possible two-pin swaps within the eight groups were detected. These digital coordinates give no evidence of manufacturing tolerance or equal current sharing.

## 28 December 2026 | AX2-30 | Including broadband amplifier noise

On a simulated 16-channel path with 5.8 and 10 km spans, received signal power alone reached 7.991 dBm. Including noise added by the inline amplifier brought the total to 8.013 dBm, above the simulated 8 dBm limit. Reducing gain from 14.5 to 14 dB brought the total to 7.513 dBm. This stress test assumes flat gain and noise figure across 1530 to 1565 nm. It excludes upstream broadband noise and receiver filtering.

## 28 December 2026 | AX2-30 | A fixed gain as channel count increases

The simulated express path used 5 km and 10 km legs in both orders. We tested 27 successive loads and three fibre loss values for each order. Five of 36 net amplifier settings passed all 162 cases. At 10 dB gain the smallest margin was 0.397 dB, limited by channel 32 signal-to-noise ratio at full load. That small reserve applies only to the tested loading sequence and idealised amplifier response.

## 28 December 2026 | AX2-30 | Amplifier placement at the express switch

Putting the amplifier after the intermediate switch passed all 162 simulated load and span cases. Moving it before the switch improved signal-to-noise ratio but raised amplifier output by 8 dB. Only 13 cases stayed within the modeled limits. The study used fixed 10 dB gain and an assumed 8 dB switch loss. Actual switch input limits remain open.

## 28 December 2026 | AX2-30 | Observing the express path

The simulated outgoing monitor reported healthy signals in 162 nominal cases. In 72 sample-branch fault tests, the monitor reported degraded or missing evidence while through power stayed unchanged. When only one channel was present, losing it looked the same as disconnecting the monitor. A dark scan alone cannot locate the failure.

## 28 December 2026 | AX2-30 | Intermediate loss budget

In a single-channel simulation with 5 km and 10 km legs, both directions passed at 10 dB of intermediate loss. At 10.5 dB none of the 36 gain settings passed in both directions. With the longer leg first and 10 dB gain, optical signal-to-noise ratio fell from 28.433 to 28.275 dB across that step, below the 28.4 dB requirement. A larger switching hub needs its own route budgets.

## 28 December 2026 | AX2-30 | Shortening the approaches to a switch

A single-channel simulation tested equal spans of 1 to 10 km on both sides of an intermediate switch. At 0.25 dB/km, 10.5 dB of intermediate loss allowed up to 8 km per side on the tested grid. At 12 dB, that fell to 2 km. At 14.5 dB no tested length passed. The study assumes amplification after the switch. Shorter spans alone cannot cover the full switching loss range.

## 28 December 2026 | AX2-30 | Planning nine peers per direction

A simulated ten-degree hub assigned 45 direct duplex pairs across nine wavelengths. Each degree reached nine distinct peers in the plan. Cutting either strand disabled its assigned pair without changing the others. A separate optical calculation tested 19 steady-state loading patterns on a degree. With 10 dB intermediate loss, only two of 36 inline gain settings passed every pattern in both directions. None passed at 10.5 dB. Simultaneous operation remains unverified.

## 28 December 2026 | AX2-30 | Checking both sides of a Q8 package

Moving the connectors and signal processors up by the same amount could not give both a gap of 0 to 20 micrometres above their board pads. In a separate model we raised just the four processor bodies by 47.5 micrometres. This left 10 micrometres above each of the 372 pads but reduced the gap to the heat spreaders from 350 to 302.5 micrometres. A rigid 350 micrometre filler would no longer fit. We still need the solder height and the compression range of the thermal material.

## 28 December 2026 | AX2-30 | When to trust a monitor reading

The simulated monitor accepted readings up to 500 ms old. At 501 ms it rejected an incoming reading and marked a stored one stale. Across 66 fault and input checks, a fault in one sampling branch left the opposite reading independent, while invalid timing for the shared scan invalidated both. A fresh scan allowed recovery. The age limit is an assumption. We still need to measure how long a reading takes to reach the controller.

## 28 December 2026 | AX2-30 | Timing the complete route

We checked the intermediate switch and both endpoints on the 5 km and 10 km route. The model allowed 75 microseconds for fibre propagation and 102 ns for endpoint processing. Of 880 cases chosen to test timing boundaries, 146 fit the recorded windows in both directions and 128 fit in only one. These counts describe the test set. They cannot predict service reliability.

We then checked 396 combinations of access faults and route availability for 42 clients at 1, 10 and 100 Gb/s. Each direction started with 558,000 bytes, including 21,500 already withheld. We deducted new access losses before checking the remaining bytes against the route timing. This avoids counting the same loss twice. A two-way connection requires both directions to pass. Switch delay and clock alignment remain open.

## 28 December 2026 | AX2-30 | Replaying a fibre interruption

In the simulated 800G pair, a one-way cut at the intermediate site blocked the affected capture while the reverse window remained eligible. Repatching alone did not restore duplex eligibility. After reset and a second healthy observation, all 42 client identities had at least one eligible bank in both directions. No client traffic terminated at the intermediate site. The finite replay does not establish continuous transmission.

The cut began at 19 ms. We reconnected the fibre at 20 ms, reset at 21 ms and saw two-way eligibility return at 22 ms. Each direction then had 536,500 eligible bytes and 21,500 withheld. The replay used a common start time for the line and client records and forwarded no payload.

The checks covered 96 timing scenarios and 94 hub scenarios. In a separate trial starting at 5.92 ms, the 10 km direct path fit the available time in both directions. The 15 km path through the switch reached a blocked interval at the receiving end. The next test needs to account for switch delay and clock drift.

## 28 December 2026 | AX2-30 | Checking the shelf mounting slots

We tested a 6 mm gauge against the four rounded slots in the AX2 shelf drawing. With the gauge centred, radial clearance was 0.175 mm. Moving it 1.7 mm horizontally or 0.15 mm vertically still allowed it to fit. Applying both offsets together produced 0.0125 mm of interference at the curved end.

Of 3,381 offset combinations, 2,059 fit or touched the boundary and 1,322 interfered. The model excludes manufacturing tolerances, rack post rotation, fastener heads and shelf loads. The optical hub is a separate assembly.

## 28 December 2026 | AX2-30 | Q8 power and cooling limits

For the [Q8 transport sled](docs/manuals/AL-TD-Q8.pdf) we checked the eight client-to-line lane assignments against the circuit export. The export ends at the modelled processor pins. It cannot verify the internal signal path.

The steady input estimate for three pairs is 191.862 W, leaving 36.138 W of the 228 W allocation. A fourth pair raises the estimate to 253.417 W. We independently counted 216 mixed-insert thermal cases per population. At one, two, three and four pairs, respectively, 0, 0, 34 and 93 cases reached the 75 °C threshold. Two pairs still reached 73.93 °C in profile 214, above the 70 °C target. These are simulated scenarios, not failure probabilities. Recheck the revised fins and duct geometry before changing the operating limits.

## 28 December 2026 | AX2-30 | R2 optical reservations and shelf limits

The [R2 optical switch](docs/manuals/AL-TD-R2.pdf) model reserves 30 express wavelengths in each direction and one local duplex connection. That gives 61 logical routes and 62 one-way optical paths. All 15 recorded service events delivered 0 Gb/s. Channel 1 failed the terminal and patch-band checks. Moving the local connection to channel 5 passed the proposed optical screen, but the shelf still could not admit service.

The simulated 76 W switched load needs 84.112 W at the feed under the nominal conversion and rail assumptions. Reducing conversion efficiency to 85% raises the estimate to 89.812 W before rail losses, above the 88 W allocation. At a 40 degree Celsius inlet, the nominal thermal model leaves just 0.416 degrees of margin. The revised rear interface still needs a powered simulation and a repeat of the fan restart check.

## 28 December 2026 | AX2 frame | Guide and stop tolerances

The [frame supplement](docs/manuals/AL-TD-AX2-M1.pdf) shows how the Q8 and A18 guides reach the same 261 mm stop position. The Q8 uses a 4 mm extension and a 1 mm landing. The A18 needs only the landing. Under the assumed maximum axial advance, clearance at the retaining ridge becomes negative by 0.030 mm for Q8 and 0.005 mm for A18. Nominal contact alone cannot establish fit.

The earlier test fixture aligned 128 contact pairs and left 0.100 mm between opposing ridges. The assumed offsets could add up to 0.130 mm of extra travel for Q8 and 0.105 mm for A18. In the opposite direction, the rigid contacts separated. The next model needs to include how far the contacts can move while maintaining pressure.

The assembly check stopped when it found a different revision record for the spine. The revision records for Q8, A18, R2 and R3 also changed. The other recorded geometry inputs still match. We need to reconcile all five revisions and repeat the assembly check before accepting the fit.

## 28 December 2026 | A18 aggregation | Mixed and full client loads

The [A18 aggregation study](docs/manuals/AL-TD-A18.pdf) maps twelve 1G and six 10G clients to one 72 Gb/s load. With a four-byte service tag on each minimum frame, the required wire rate rises to 75.429 Gb/s. Eighteen 10G clients require both trunks at the full 90 Gb/s planning allowance per trunk. Neither trunk can take the full load alone.

The isolated simulation carried 72 Gb/s at nominal airflow and a 35 °C inlet. At the same inlet it inhibited the dual-trunk 180 Gb/s load at nominal airflow and carried it at high airflow. The installed board models are passive continuity fixtures. The active design and integrated shelf remain unqualified.

In a separate A18 fan failure simulation, we assumed two trunks, a clear intake, a 35 °C inlet, 10% airflow bypass and a five-second detection delay. Starting at 55% rotor speed and increasing to 78% after detection gave a peak optical module temperature of 70.523 °C. Starting at 63% and increasing to 67% kept the peak at 68.897 °C. That cleared the 70 °C ceiling but missed the preferred 65 °C target. The model left only 0.036 °C of margin to the restart threshold before the fault. These speeds remain unverified.

## 28 December 2026 | Supervisory channel | Separating management from payload

The [optical supervisory channel study](docs/manuals/AL-TD-OSC.pdf) models a 40 km span followed by a 50 km span. Supervision continued when payload or line gain was absent. A fibre cut interrupted supervision unless an independent management route was available. The passive cassettes draw no shelf power. Four external endpoints add up to 24 W under the model assumptions.

We recalculated the receiver margins across 488 combinations of distance, wavelength, voltage and endpoint load. At 60 km the weakest received signal retained 3.55 dB above sensitivity, just 0.55 dB above the required reserve. In a separate 50 km trial, removing the assumed 30 dB cleanup filter reduced signal-to-interference ratio from 26.25 to -3.75 dB, below the 15 dB criterion. A common attenuator cannot restore that ratio.

## 28 December 2026 | Passive filters | Capacity and expansion loss

The [passive bank study](docs/manuals/AL-TD-PB15.pdf) assigns 32 channels to a standalone F32 pair or to two alternative cascades of banks covering successive bands. Each earlier bank and jumper adds 0.75 dB per terminal. At slot 32 the F32 pair loses 6.60 dB at channel centre. The F8 + F8 + F16 plan loses 9.60 dB and four F8 banks lose 11.10 dB.

We independently recalculated all 240 directed paths. With a launch of -4 dBm, 2 dB in local leads and 7 dB across the 30 km span, the signal reaches the -13 dBm receiver minimum before accounting for either filter. Every passive case falls short by 5.00 to 11.10 dB. The 32 channels at 800 Gb/s give a nominal allocation of 25.6 Tb/s per direction. Check gain placement, noise and receiver limits before admitting traffic.

## 2026-12-28 - F03 redundant supply cartridges

[Revision A](docs/manuals/AL-TD-F03.pdf) distinguishes the shared 500 W bus limit from useful load power. At a simulated 40.5 V input magnitude and 20 milliohm loop resistance, a single feed delivering 500 W to the bus draws 12.422 A and dissipates 3.086 W in the loop. The second feed provides redundancy.

The proposed distribution design needs 535.218 W at the bus in the worst recorded case to deliver 500 W after wiring and conversion. That exceeds the cap by 35.218 W. We checked all 60 proposed contact positions and repeated 57 calculation and record checks. The inserts remain uninstalled in the model. Resolve the replay discrepancy and test branch protection and thermal limits before raising the load.

## 2026-12-28 - Optical channel monitor

[Revision A](docs/manuals/AL-TD-OCM.pdf) documents the simulated two-input monitor. We checked the 31 readable grid centres, the weak and overload thresholds and the 500 ms freshness limit. The lowest grid position remains an edge case without a usable reading. At nominal calibration, a detector reading of -31.86 dBm flags a weak channel while -31.84 dBm rounds to an acceptable -10.0 dBm for a centred, expected tone.

Recounting 90 route examples gave 58 candidates, 31 holds and one rejection. The 0.4 dB through loss pushed four previously passing margin calculations below zero in the four-site, 40 km, 32-channel example. Keep that insertion blocked pending a revised optical budget. Candidate status alone does not admit traffic.

## 2026-12-28 - 800G two-site pair review

[Revision A](docs/manuals/AL-TD-P30.pdf) separates the historical traffic demonstration from the current Q8 receiver check. Assuming a common receiver reference plane, the direct 10 km path reaches -7.700 dBm and the CH16 express path reaches -8.350216 dBm. Both exceed the simulated -9 dBm upper limit. Neither qualifies for duplex service under this assumption. The actual reference planes remain unverified.

We ran 30 input cases against an isolated copy of the optical model. At 30 dB OSNR and -2 dBm launch, the direct calculation permits 7 to 11 dB total loss. The stored 5.7 dB loss falls outside that range. Confirm reference planes and repeat the two-direction test with the current dependencies before crediting traffic. Mechanical fit, thermal limits and integrated service remain unresolved.

The difference matters even on a short route. With 6 dB of loss and a launch of -2 dBm, the simulated receiver sees -8 dBm. The earlier calculation allowed 800 Gb/s. Applying the Q8 ceiling blocked one direction, so the model could no longer count a two-way service.

In a separate check of eight lanes in each direction, we accounted for all 144 test tags across nine scenarios. **72 reached the far end.** The healthy and recovered cases each delivered all 16 tags. Five one-way faults each delivered eight. A frequency mismatch and a removed optic each delivered none. These counts check how the model handles specific faults. They cannot establish a sustained delivery rate.

## 2026-12-29 - Removable 800G optics

[Revision D](docs/manuals/AL-TD-O08.pdf) maps eight client lanes to the line interface. An isolated replay of nine simulated states reproduced the traffic record exactly. Of 144 lane tags, 72 arrived, 32 were blocked at the sink, 24 had no launch and 16 failed on frequency mismatch. These counts describe selected fault cases and do not estimate a network loss rate.

With a 28 W load and 3.35 V source, one 10 milliohm branch in parallel with five 12 milliohm branches drew 1.660 A. That exceeds the 1.5 A contact screen even though the module rail stayed within limits at 3.265 V. Check current sharing as well as rail voltage before accepting the interface. The recorded module grade remains FAIL. Physical qualification remains open.

## 2026-12-29 - Optional line gain and Q8 compatibility

[Revision A](docs/manuals/AL-TD-A22.pdf) records the historical amplifier choices and a separate Q8 receiver check. We reproduced all 180 planning decisions and 9,075 sweep settings. Of 82 selected active configurations, 46 exceed the Q8 study cap of -9 dBm if both models use the same receive plane. That assumption remains open.

For the simulated 60 km, four-channel path at 0.20 dB/km, 16.5 dB inline gain gives -7.5 dBm at the receiver. Reducing gain to 14 dB gives -10 dBm, leaving 1 dB below the cap and 3 dB above the floor. Check reference planes, loading transients and protection faults before considering a revised configuration.

Under the same assumption, the 46 cases above the ceiling included 27 of 48 inline amplifier choices and 19 of 30 receiver preamplifier choices. All four transmitter booster choices stayed at or below the ceiling. The groups cover different routes and loads, so these counts cannot establish which placement works best.

The 1 dB margin on the four-channel route assumes equal gain across the channels. At 14 dB gain, both tested slopes across the band (−2 and +2 dB of tilt) brought the strongest channel to −9 dBm. That leaves no room for a further power increase when another channel switches off.

## 2026-12-29 - D1 site fibre panel

[Revision A](docs/manuals/AL-TD-AX2-17-patch.pdf) traces eight directional paths through four local circuits. The 16 fibre segments total 3.451 m. An isolated replay reproduced 11 of 12 output files byte for byte. The remaining difference was the recorded R2 revision, with numerical results unchanged. The 6.25 mm panel pitch still fails rigid registration with the 8 mm interface.

At 10 km and 30 dB OSNR, both directions reach -8.300216 dBm under the assumed losses. This exceeds the Q8 study cap by 0.699784 dB if the receive planes coincide. The calculated no-pad span range is approximately 12.799 to 28.799 km. Verify plane identity and connector registration before considering an integrated route.

## 2026-12-29 - Mixed shelf cooling and fan reservation

[Revision A](docs/manuals/AL-TD-A06.pdf) covers the common plenum. We independently checked 1,728 main profiles and 216 limited-boost profiles from the simulated thermal records. At limited boost, 80 profiles failed the 75 °C test. Another 34 stayed below 75 °C but reached or exceeded the 70 °C A18 access limit. The remaining 102 met the original screening criteria.

Each inlet temperature accounted for 72 of the 216 limited-boost cases. The original checks passed 70 cases at 25 °C, 28 at 35 °C and four at 40 °C. These counts use the original heat and airflow assumptions.

None of the 36 candidates from the main study qualifies for release. Reserving 357.46 W for the fans leaves 142.54 W of the 500 W budget for everything else. Even with the original payload estimates, the smallest mixed shelf requires 713.42 W in total. Three frame inputs have changed. Reconcile those versions and repeat the study with revised Q8 heat and A18 intake geometry before drawing a cooling conclusion.

## 2026-12-29 - X8 passive expansion and express routing

[Revision A](docs/manuals/AL-TD-X16.pdf) follows a wavelength through successive eight-channel banks. We replayed 112 directional paths at 8, 16 and 32 channels. The tests rejected 129 adverse optical cases and 16 invalid strand schedules. The 24-channel row is calculated only. Its peak paired loss is 8.8312 dB at slot 24.

At 32 channels the peak paired loss reaches 11.1312 dB, leaving 0.8688 dB against the 12 dB filter allocation. That reserve cannot establish a working link. All passive paths in the 30 km study fall below the assumed receiver floor. Reconcile the proposed rack allocation and recheck gain, noise and transient loading before admitting service.

## 2026-12-29 - Optical hub interface and allocation audit

[Revision A](docs/manuals/AL-TD-H21S.pdf) distinguishes the proposed nine-channel example from the packed simulation. The ten directions each reach nine peers over 90 directional jumpers. The packed case uses all 320 direction and frequency combinations for 150 express and 20 local services. The simulated loss of feed A retains 167 services. The severe thermal case exceeds the 70 degree C switch limit by 2.51 degrees. Cooling and optical extinction remain open.

The 167 services are candidates for further checks. In the P2188 optical study, the direct 40 km route and the switched route with 22 km and 18 km spans each went from 170 candidates to 167 after three removals. Adding amplification to the switched route excluded ten local services outside the amplifier band. That plan started with 160 candidates and retained 157 after three removals. None of these counts establishes delivered traffic.

## 2026-12-29 - AX2 power and management spine

[Revision A](docs/manuals/AL-TD-AX2-02-spine.pdf) maps 350 contact positions across 26 headers. The one-Q8 simulation passed all 108 electrical cases. All 108 full-population cases exceeded the power limits. All 60 flexible power routes failed the 22 mm bend-radius check. A revised route and a new clearance check are required before accepting that option.

## 2026-12-29 - AX2 single 800G pair contact and protection study

[Revision A](docs/manuals/AL-TD-AX2-07-pair.pdf) records a simulated nominal line current of 1.430 A per supply contact. With a 110/95/95 percent bank split, pins 10 and 48 each exceeded the 1.5 A screen at 1.573 A despite total current below 9 A. With pin 10 open, pin 48 carried 2.875 A. The original 20 km optical case exceeded the revised receive limit by 2.2 dB. Pair admission remains open.

In a separate recovery test, we opened pin 10 at 1.250 ms. The simulation began reducing the line load from 28 W to 1 W at 1.300 ms, closed the contact at 1.450 ms and restored the full load by 1.650 ms. The highest contact current peaked at 2.875 A and settled back to 1.430 A. The test prescribed every switching time. We still need to check whether the controller can detect the fault independently and whether the contact can withstand the brief overload.

## 2026-12-29 - Variable attenuation stage

[Revision A](docs/manuals/AL-TD-AX2-23.pdf) checks 1,080 simulated receiver settings. Of the 503 that passed the earlier study, 342 exceed the Q8 upper limit of -9 dBm if both studies use the same receive plane. All 46 cases with a fitted attenuator exceed that limit under both control policies. The remaining 161 passes use no pad. The receive plane and mechanical support remain unverified.

## 2026-12-29 - R3 north extension

[Revision C](docs/manuals/AL-TD-R3.pdf) documents six directed transit paths. Four simplex jumpers connect the two switching cards. The north branch adds 2 dB of modelled loss. Of 60 optical cases, 44 had positive margin, four had zero and 12 had negative margin. Six of 16 thermal cases reached the trip threshold. The R2-X manifest differs from the recorded dependency. Integration remains open and the simulation demonstrated no payload delivery.

## 2026-12-29 - AX2 supervisor pair

[Revision 1.0](docs/manuals/AL-TD-S04.pdf) maps both 52-position docks. In the watchdog simulation, supervisor B released control at 114 ms and A took over at 117 ms. In a separate fault test with both ends falsely terminated, both controllers received permission to drive the bus at 16 through 19 ms. Exclusive control failed in that case. The restart test retained shelf slot identities and did not demonstrate controller replacement or configuration recovery.

Across 192 trials we varied at most one reading in each local pair. None produced simultaneous outputs. In three other tests with the heartbeat absent, both controllers drove the bus from 16 through 19 ms. Welded contacts could still look idle, both controllers could falsely appear absent to each other, or both sets of readings could freeze at plausible values.

In a separate test we forced B’s output to stay active without permission. From 12 through 19 ms only A had permission, yet both outputs were active. The next test must check that the outgoing controller has actually released the bus even when its status readings are wrong.

## 2026-12-29 - Single optical hub degree

[Revision A](docs/manuals/AL-TD-D20.pdf) maps 12 duplex sockets per direction, including nine rear peer links. In the ten-direction simulation, 150 express and 20 local connections occupied the grid. This was an allocation exercise. Only four of 96 passive optical cases met both loss and leakage criteria. Three source records still differ from the pinned versions, so the baseline replay remains unresolved.

Of the 96 cases, 76 met the loss limit but failed the leakage check. Another 16 failed both. All four passes used just two directions and one switching stage. The next study needs to check how much light from other channels reaches the receiver as more directions are connected.

## 2026-12-29 - Cabling and patch register

[Revision D](docs/manuals/AL-IC-CAB.pdf) traces the outbound and return fibres separately. The 10 km reference case gives -8.300216 dBm in both directions, 0.699784 dB above the Q8 upper limit. The panel and socket pitches match at 6.25 mm, but the two axes are displaced by 50 mm horizontally and 2 mm vertically. Both alignment and optical level checks fail.

## 2026-12-29 - Q8 regulated power stage

[Revision A](docs/manuals/AL-TD-P09.pdf) compares the four-pair load of 238.21 W with the 228 W downstream allocation. All twelve simulated power cases exceeded that allocation. At the assumed 94% efficiency, the reference case requires 253.42 W at the input against an equivalent allowance of 242.55 W. Replaying 14 circuit simulations reproduced all 231 measurements with stored comparison values. The power and cooling limits remain unresolved.

The earlier Q8 card study applied 228 W at the input, giving a 25.42 W shortfall. The regulated power study applied 228 W after conversion, giving a 10.21 W shortfall at the load. Both reject four pairs. Agree where the allocation applies before using either figure to size a replacement supply.

## 2026-12-29 - Dispersion compensation cassette

[Revision D](docs/manuals/AL-TD-DCM.pdf) covers the simulated 80 km legacy link. With the cassette inserted, both directions passed the nominal and two tolerance cases at all 36 wavelengths. The model retained 2.3 dB of power margin. An extra 5 dB of loss reduced it to -2.7 dB. Bypass failed the legacy dispersion limit. The integration snapshot still references an older cassette manifest.

## 2026-12-29 - E24 external aggregation option

[Revision A](docs/manuals/AL-TD-E24.pdf) records the simulated migration of 24 one-gigabit, 12 ten-gigabit and six 100-gigabit services. Both configurations mapped 744 Gb/s per direction. Two external boxes freed four AX2 bays but added 2U and 150.43 W per endpoint. A18 remains the default for this service mix. The external enclosure, connectors and cooling remain unverified.

The original migration model estimated 511.22 W of site input for the internal layout. After conversion, the shelf rail had 19.46 W to spare. With external aggregation, the shelf input fell to 361.64 W, but the two external units added 300 W for a site total of 661.64 W. The separate full fan reservation study still needs to be reconciled with these estimates.

Each of four simulated one-way trunk cuts interrupted 18 services carrying 72 Gb/s. That left 672 Gb/s mapped to unaffected services. The study assumed no automatic transfer to a spare trunk. Check both directions after a repair before counting a service as restored.

## 2026-12-29 - M8 eight-client rate mapping

[Revision C](docs/manuals/AL-TD-M8.pdf) maps 42 services to 744 Gb/s per direction in the logical replay. Losing one access trunk left 24 services at 672 Gb/s. The access fibre register assigns branch 2 to Direct 07, while the two-trunk model needs that branch for the second A18 uplink. The patch conflict prevents integration of this configuration.

## 2026-12-29 - Low-rate access optics and port map

[Revision A](docs/manuals/AL-TD-A11.pdf) maps 18 access positions and two uplink cages. The single-bank simulation combines 12 one-gigabit and six ten-gigabit clients on one 72 Gb/s trunk with seven direct 100 Gb/s clients. The resulting 772 Gb/s profile uses branch 2 for Direct 07. The separate 744 Gb/s profile needs a second trunk there. The contact checks rejected 232 altered pad patterns. Installed clearance and thermal performance remain open.

## 2026-12-29 - Five-fan exhaust assembly

[Revision A](docs/manuals/AL-TD-F05.pdf) records 295 airflow simulations. Under the historical 2,700 W supply assumption, eight cases met both the 70 degree C target and supply limit. Forty-five met the 75 degree C ceiling and supply limit. The separate 500 W shelf study required 540.27 W for one Q8 pair, an A18, management and the full fan reservation. Reducing the reservation to 59 W per fan brought the total to 496.66 W without establishing adequate cooling.

## 2026-12-29 - Protected receive selector and buffers

[Revision A](docs/manuals/AL-TD-R13.pdf) separates the 25-client protected profile from the 42-service aggregation profile. In the timing replay, revocation at read offset 1140 left 2,304 bytes already released. All 28 exported cords fell below the 24 mm local bend-radius threshold. Full-width gate equivalence and automatic recovery after repeated faults remain unverified.

The P2171 and P2165 timing test used one read every 2 ns. The receiver released 32 samples of 72 bytes each from read 1,012 through read 1,136. Withdrawing permission at read 1,140 stopped the next sample. When permission expired at the first release instead, no bytes left the receiver.

In a separate fault test we hid five extra writes from the monitor. When the model required independent confirmation and had none, it withheld all output. When it incorrectly trusted the monitor, it released all 18,000 bytes. The output had the same checksum as the normal recovery case. Checking the returned data alone could not reveal the missed writes. The next test needs an independent record of writes before release.

## 2026-12-29 - Customer distribution shelf

[Revision D](docs/manuals/AL-TD-CUST.pdf) maps 94 optical positions and 200 simulated routes for 25 clients. Unique payload is 772 Gb/s per direction. Two protected copies reserve 1,550.176 Gb/s including framing across two 800 Gb/s lines. Each line has 24.912 Gb/s of headroom. The route checks rejected all 11 deliberately altered records. Physical integration and lossless switching remain unverified.

The 200 route records cover two plans, two directions and two copies per direction. Each of those eight groups contains the same 25 client positions totalling 772 Gb/s. Framing adds 3.088 Gb/s to each copy. The second copy protects the same traffic, so it adds no new client capacity. The next check is to interrupt one path and count missing or repeated frames at the receiver.

## 2026-12-29 - AX2 management and alarms

[Revision 1.0](docs/manuals/AL-TD-DCN.pdf) documents the simulated two-site management network. In 256 fault combinations, 12 writes committed and 244 were blocked. The simulated express path stayed unchanged throughout the sweep. In the startup probe, the controller gained ownership at 10 ms and first accepted a write at 11 ms. Physical interface ratings and field timing remain open.

## 2026-12-29 - AX2 integration and dimensioning

[Revision A](docs/manuals/AL-TD-INT.pdf) records why all six simulated loadouts failed integration. The draft pair exceeded the Q8 receive ceiling by 1.3 dB. Adding the patch panel reduced the excess to 0.700 dB. Substituting the modelled fan bank raised the single-pair shelf estimate to 456.373 W, within the 500 W rail limit but 56.373 W above the 400 W thermal screen. No service was admitted.

The original single-pair estimate allowed 100 W for fans and totalled 198.91 W per shelf. Replacing that allowance with 357.46 W for the full-speed fan bank left 43.63 W of electrical headroom. The heat calculation assumes all input power becomes heat inside the shelf.

Reserving the full 228 W for the Q8 instead of the estimated 66.91 W for one pair raised the total to 617.46 W, including 32 W for the supervisors. That exceeds the electrical budget by 117.46 W. Before repeating the test, check where each load is measured so that conversion losses are counted once.

## 2026-12-29 - Simulated commissioning

[Revision C](docs/manuals/AL-IC-AX2.pdf) records a 30-tick simulation of the direct pair. Both directions matched the expected response, including 1.5 GB lost per direction during the test sequence. Five additional thermal rollback ticks delivered zero bytes. With 10 dB inline gain and coincident receiver reference planes, the CH16 study permits 8.650 to 10.107 dB of intermediate loss. The actual reference planes and upper receive limit remain open. Neither route is admitted for service.

## 2026-12-29 - Simulated operation and fault isolation

[Revision E](docs/manuals/AL-OM-AX2.pdf) documents 102 two-terminal confirmation trials. At 10 ms all six clean cases opened the gate and all 96 fault cases kept it closed. The model rejected stale reports at 51 ms and required fresh proof from both ends. These checks cover one simulation fixture. Integrated service restoration and software image activation remain unverified.

## 2026-12-29 - AX2 platform baseline

[Revision A](docs/manuals/AL-TD-AX2-BASE.pdf) sets out the interface rules for 32 simulated module records. All 32 passed structural validation, and the validator rejected all 27 adverse cases. All six integrated configurations still failed their dependency checks. The 334.6 W example covers one Q8, one A18 and two supervisors. It excludes fans and cannot establish a complete shelf budget.

## 30 Dec 2026 · DB13F · DC transfer deck

The upper transfer deck carries four 2,200 µF capacitor positions and separates the input link, secondary bus and floating store. An independent refill and board-to-schematic check reported no findings on the enabled rules. Section 11 lists nine disabled checks.

The proposed 15 mm formed lead has 0.048 mm of remaining length at the limiting corner. The tighter pitch screen cleared 4,096 samples. The wider pitch case missed 1,640. The projected vent clearance is 4.35 mm after allowances. Body-to-copper distance is 1.185 mm against a 2 mm preference.

With 88–90% transfer efficiency imposed, 73 of 8,448 tray results reached the storage cutoff, all during 8 ms interruptions. With 94–96% imposed, 25,344 pairs settled across six controller settings. These are different input groups. The latter still includes a 4.752 mF low-capacity corner below the separate 4.985 mF admission floor. Retain the rejection and test the complete charge and transfer circuit. The earlier shelf integration result is unchanged.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#DB13F) · [Illustrated manual, issue A](docs/manuals/AL-TD-DB13F.pdf)

## 30 Dec 2026 · D13S · Cooling return and inlet seals

The revised inlet keeps the original blade and pin positions. A recess preserves the eight contacts while a thicker perimeter supports the groove. The model checked 3,759 pairs around the six changed solids and a further 1,548 against the tray assembly. It found no positive interference above the stated threshold.

With a 0.040 mm height loss the earlier D13R calculation counted eight zero-compression contacts. Correcting it gives 40 of 64. D13S meets all section criteria at the 256 specified, lift, set and combined corners. Both more severe probes still fail.

The separate D13R pressure model passes 8,748 selected points for the transfer deck under assumed joint leakage. The 0.03724 K minimum rise margin and 32 failures in 102 additional probes prevent admission. Verify leakage, sealing force, thermal loads and service motion with the production geometry.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#D13S) · [Illustrated manual, issue A](docs/manuals/AL-TD-D13S.pdf)

## 30 Dec 2026 · B13J · Storage transfer converter

The period model settled 345,168 distinct state and controller combinations. Adding both port filters and a 2 W loss allowance gave a minimum bridge energy ratio of 96.10% over 2,724 selected replays. Six switching windows exceeded the earlier local loss estimate. The undamped case reached 104.23 V and the shorted high side reached 24.75 A in 10 µs.

The placement model has 100 body and mounting positions. Its physical pads, routing and power pin assignments remain open. Checking 107 groups against the revised 887-solid assembly found ten intended contacts and no unexpected interference. The wider tolerance case misses by 0.04 mm.

The fitted airflow calculation accounts for the smaller lower passage and the feed-seal perimeter. All 2,916 reference cases retained the 4.6 W charging grant. A third jam failed eight cases. A 5 W request fell short in 324. Include the charging assembly in the physical model, coordinate the disconnect with its clamp and repeat the coupled fault and thermal tests.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#B13J) · [Illustrated manual, issue A](docs/manuals/AL-TD-B13J.pdf)

## 30 Dec 2026 · CH3 · Storage charger

Each of two chargers receives a 2.30 W average allowance. The four-layer board has 217 lands, 47 nets, 476 traces and 125 vias. Refilled copper and board-to-schematic checks returned no findings on the enabled rules. The charging controller and physical interfaces remain unqualified.

Keeping R17 open reduces the upper reset delay to 28 ms. The 420 ms option left 2,728 matched pairs below the storage floor after 8 ms. The simulated first permission takes up to 41.09 seconds. After both trays settle the sequential model takes up to 16.92 or 21.62 seconds for the 4 or 8 ms sets. Seven of 79 missing-inhibit comparisons timed out.

No 80 × 52 × 7.8 mm box cleared the 152,628 sampled positions on side A. Eight detailed placements yielded 531 intersections. A smaller assembly must clear both trays and the separate transfer converter. Repeat the pressure, startup reserve and thermal checks with both channels fitted.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#CH3) · [Illustrated manual, issue A](docs/manuals/AL-TD-CH3.pdf)

## 30 Dec 2026 · LD3 · L9D line degree

The D03 assembly checks 465 installed bodies and 31,287 selected comparisons. LC1 agrees at 539 electrical pads and two isolated anchors. The key rejects reversal, but the 16 mm tool strikes the right side and 16 of 72 bore trials touch or bind. Enabled layout and electrical checks returned no findings.

The 2,376 selected optical cases meet the scalar windows. The broad set holds 5,712 of 10,206. A second supervisory filter improves the pilot-to-leakage ratio by 29.4 dB in one test. The weaker pilot still misses its reserve. Confirm the physical switch map, broadband response, receiver and cooling before integration.

Replayed 184 rejected starts. A separate 82 W staged-load proposal clears 2,304 normal calculations, then misses 1,161 with a 1 V dip. The 33 mΩ subset with ideal reverse blocking leaves 2.18 μs beyond a proposed 10 μs turn-off. Verify the switch, supply transient and receiver protection in hardware.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#LD3) · [Illustrated manual, issue A](docs/manuals/AL-TD-LD3.pdf)

## 30 Dec 2026 · F48 · F48 passive filter banks

Both external 1U banks keep all 48 fixed channel pairs and a common pair. The revised 532-solid tray uses the original openings. The first adapter, filter-stop and lid trials held 10,682, four and 54 cases. Revised geometry clears the 15,876 adapter, 192 filter-case and 54 lid calculations. Confirm structural retention, load transfer and axial tolerances.

The active interval admits 87 of 96 full 50 GHz allocations. At 193.300 THz a 200 GHz carrier on the same fibre removes five more positions. The 82 remaining are frequency candidates only. A 37.5 GHz signal exceeds the trial 1 dB width with the wider offsets. The 5,760 width cases, 588 rejection cases and 108 loss comparisons leave joint response, power under load and receiver testing open.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#F48) · [Illustrated manual, issue A](docs/manuals/AL-TD-F48.pdf)

## 30 Dec 2026 · CH4 · CH4 under-tray charger

A 52 × 61 mm board now clears both models under the transfer stage. A staged approach avoids eight direct clashes. The 274 selected fit cases pass and 18 doubled-error cases fail. Revised shunt pickups remove shared track error in the pad model. Enabled circuit and layout checks report no findings.

A 16-interval launch leaves 0.619 W in the limiting supply check. The normal stop and protective trip can overlap. A late pause proposal with a 56.026 V stop replays 53,412 saved endpoints and increases the first permission estimate to 44.05 s. The proposal needs 4.60 W. Replay a new interruption from the lower starting voltage and verify the actual host before accepting it.

The three-layer CL4 floor preserves the 1 mm envelope. At sustained loss with 0.50 W of extra heat it gives 101.87 °C with two walls. The combined adverse case reaches 108.21 °C and poor interlayer contact reaches 105.90 °C. Establish bond, isolation, protection and installed airflow in hardware.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#CH4) · [Illustrated manual, issue A](docs/manuals/AL-TD-CH4.pdf)

## 30 Dec 2026 · TP8 · T8 and T8D transport

The 675 and 687 solid transport assemblies clear their local rigid envelopes. The two carriers, three host generations, supply and interlock returned no findings on the enabled electrical and layout checks. The selected host gives a calculated 102.75 fF per signal land. The nominal 70 Ω transition with 170 pH series compensation passes, but only 79 of 243 variations clear the same limits.

A 70 fF target with 58 Ω and 125 pH passes 243 calculated combinations. Shortening the land sufficiently has no joint qualification. Retain the existing land until the actual socket, joint and field solution are available.

All 2,304 selected static line-feed cases pass. A fast step exceeds 1.50 A. The interlock eliminates static overlap in 2,097,152 vectors but misses six short inhibits. Only 12 of 24 thermal cases pass. Verify power, loss of feedback, heat removal and both electrical groups before service testing.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#TP8) · [Illustrated manual, issue A](docs/manuals/AL-TD-TP8.pdf)

## 30 Dec 2026 · AD1 · M6D shared access

Both shared and unicast packages clear the nominal local study. The two optical functions are distinct. The 192 stage cases retain the corrected line assembly. The shared configuration fails both directions. The single-user alternative clears 19 drop and 24 add cases but cannot share a degree. A weak monitored 800G drop needs 13.45 dB more power and 1.94 dB more noise margin.

The AC1 board has 526 electrical contacts and two attachment tabs. Enabled rule checks returned no findings. The power converter, protection and controller behaviour remain open. A 727-point blocking study evaluates all 1,024 detector thresholds per point. At eight degrees the required absolute rejection increases from 42.4 dB with one wavelength to 51.9 dB with nine. Verify loaded blocking, detector faults and assembly restraint before admitting an engine.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#AD1) · [Illustrated manual, issue A](docs/manuals/AL-TD-AD1.pdf)

## 30 Dec 2026 · BO1 · Optical control boards

Compared the layouts, schematic pairs and mechanical records for L9, L20, M6, W24, MON, GAIN, ATT, OSC, SEL and DEG. The 10 boards have 904 placed references, 3,212 lands and 932 positions in the selected interface registers. Enabled rule checks found no issues. The manual lists exclusions and separates original board concepts from any later equipment revisions.

From single-degree switching to channel monitoring, amplification, attenuation and supervision. Each page separates a control board from the optical function it would command.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#BO1) · [Illustrated manual, issue A](docs/manuals/AL-TD-BO1.pdf)

## 30 Dec 2026 · BS1 · Shelf control boards

Compared the layouts, schematic pairs and mechanical records for CTRL, SP8, FENCE, PWR, FAN, AIR, DCN, CP8, R2, R3 and SG2. The 11 boards have 708 placed references, 2,592 lands and 810 positions in the selected interface registers. Enabled rule checks found no issues. The manual lists exclusions and separates original board concepts from any later equipment revisions.

The eight-position service plane, paired supervisors, slot isolation, branch sensing and two rotor commands. The last three boards cover coordinated direction control and the selector interlock.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#BS1) · [Illustrated manual, issue A](docs/manuals/AL-TD-BS1.pdf)

## 30 Dec 2026 · BT1 · Transport carriers

Compared the layouts, schematic pairs and mechanical records for T8, T8D, T4, F4, T1, L100, R4 and M8. The 8 boards have 810 placed references, 5,024 lands and 904 positions in the selected interface registers. Enabled rule checks found no issues. The manual lists exclusions and separates original board concepts from any later equipment revisions.

Compare the original carrier interfaces for eight transport functions. The layouts identify electrical endpoints. They require separate optical engines, processing and local power.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#BT1) · [Illustrated manual, issue A](docs/manuals/AL-TD-BT1.pdf)

## 30 Dec 2026 · BP1 · Photonics development

Compared the layouts, schematic pairs and mechanical records for LN6, PHC, HT6, HT12, RF4, T8X and T8L. The 7 boards have 1,011 placed references, 3,813 lands and 556 positions in the selected interface registers. Enabled rule checks found no issues. The manual lists exclusions and separates original board concepts from any later equipment revisions.

The bias, control, heating and radio-frequency studies identify the electrical interfaces for a future modulator. Two alternative 800G carrier designs explore integration and grant capture.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#BP1) · [Illustrated manual, issue A](docs/manuals/AL-TD-BP1.pdf)

## 30 Dec 2026 · MP1 · Client and line cards

The low-rate carrier holds two LS4 banks in a 489-solid local model. Re-import and 28 nominal deck positions clear. The supports intrude on an earlier reservation. LS4 misses the 10 ns/V edge limit. LS4B clears 12 of 24 tests with a higher driver load.

Paired digital tests compared 17,885,150 bytes. All 92 selected fault injections inhibit and recover. Five counterexamples still pass incorrect payloads. Four independent-clock storage tests compared 14,531,840 bytes. Without tracking, the first queue underflow occurs at 4.732 ms.

The original four-pair line interface carries 103.125 Gb/s against 111.809974 Gb/s for the framed 100G study. Review the host mode, clock margin, framing and physical power limits. The digital study establishes no optical service.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#MP1) · [Illustrated manual, issue A](docs/manuals/AL-TD-MP1.pdf)

## 30 Dec 2026 · SA2 · Selective add and drop

A 280-solid study adds DG1 and an optional receive stage after selection at T01. A new line command law clears 192 of 192 assisted T4 and 136 of 192 assisted T8 drops before interference. The revised input boundary is unqualified. A shared direction with one T8 and up to five T4 users passes 114 of 270 scalar cases. Requiring another 0.50 dB in both receiver level and quality leaves 87.

The adaptive six-slot detector screen requires 57.0 dB of absolute blocking. The separate single-slot interference bound reaches 61.75 dB for a 0.50 dB depression. Reproduce both on the ordered optical parts.

The DG1 circuit has 128 contacts. Enabled board and schematic checks have no findings. The original logic still restarts in six steps without a fresh acknowledgement. Ten of 144 rail combinations fail and the proposed U8 hole has insufficient margin.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#SA2) · [Illustrated manual, issue A](docs/manuals/AL-TD-SA2.pdf)

## 30 Dec 2026 · B13K · Storage protection

The revised upper circuit has 77 parts and 28 lower contacts. Both 1,188-solid assemblies reopen with 0.510 mm nearest clearance, but a rigid rotation shifts all 11 interfaces by up to 33.90 mm. The lower circuit needs a new power and return layout.

The selected aged storage and 4.86 W charger clear 15,104 averaged interruptions and 3,648 selected switched witnesses. Peak LINK current reaches 11.5 A. At 0.7455 fan command the 2,268 airflow cases leave 0.042 K of exhaust margin. The faster command, 41 °C inlet and loss of a third barrier expose failures.

One of 87 intended switching cases fails in the revised set. The 72.909 V cold winding result changes with time step. The forced output fault and delayed winding trip also remain open.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#B13K) · [Illustrated manual, issue A](docs/manuals/AL-TD-B13K.pdf)

## 30 Dec 2026 · EC1 · Equipment shutdown

Both host board pairs reopen in the carrier. Changed LS4D bodies have a nearest nominal separation of 1.940 mm. The buffered LS4C alternative has 1.160 mm. The proposed 220 Ω source passes 36 of 36 driven cases but leaves LS4C below its input threshold. LS4D remains the candidate. The carrier still lacks that resistor.

PR1 blocks the six earlier unintended starts across the recorded recovery traces. The logic comparison covers 66,432 transitions. PR1B tolerates a single lost pull-up. A final pad break, simultaneous bias loss or a short to return defeats this circuit.

B13P reduces the severe live-short peak from 33.830 to 19.870 A. It still misses the 11.5 A operating limit for 8.882 µs. At 0.82 W bias the low ceiling leaves only 0.247 mA per tray. The earlier cold peak changes with simulation settings and remains unresolved.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#EC1) · [Illustrated manual, issue A](docs/manuals/AL-TD-EC1.pdf)

## 30 Dec 2026 · RA1 · Loaded equipment

The L100SE revision has 140 parts and 645 contacts. The 497-solid assembly clears the nominal checks. With the routed branches, 220 Ω passes 24 of 36 cases. A 330 Ω trial clears all 36 but has only 0.123 mA margin. SR1 at 3.400 V clears the static grid with 6.084 mV above the falling threshold. A 12 µs response fails.

The original interruption generator could change the selected board during an airflow sweep. Mixed runs were discarded. With DB13F bound throughout, 45,312 averaged interruption replays settle. The new 2.80 mm profile clears both tray models. The 20,412 selected air cases leave only 0.026 K exhaust reserve. The 41 °C inlet and loss of a third barrier expose failures.

The original 72.909 V result is highly sensitive to numerical integration. At 100 ps and 20 ppm the solver gives 43.201 V against 43.067 V from a midpoint reconstruction. A separate hard fault still reaches 98.810 V. The loaded circuit, thermal and hardware decisions remain open.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#RA1) · [Illustrated manual, issue A](docs/manuals/AL-TD-RA1.pdf)

## 31 Dec 2026 · CX1 · Board and frame interfaces

The mirrored lower B13K layout aligns 28 lands across eleven groups. Fourteen bodies still cover 26 direct projections. Only X12.5 and X12.6 are clear. The short Q4 route is an estimate. It leaves 0.085 mΩ against 10 mΩ, and a 0.80 mΩ assembly allowance would take it over the limit. Three current step replays agree with the series model to 0.00051 ns. Live output protection remains open.

The revised mapper detects four payload changes and one stale count that previously passed silently. All 37 expected outcomes were reproduced, including adverse cases. Six of eight rate budgets are short using either packed bits or whole bytes. No full-rate hardware, fabrication or shelf acceptance follows from these results.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#CX1) · [Illustrated manual, issue A](docs/manuals/AL-TD-CX1.pdf)

## 31 Dec 2026 · CX2 · Receiver and host limits

One assisted 800G and one, three or five direct 400G receivers share the line stage. The midpoint command reproduces 114 of 270 passing optical conditions at a 0.10 dB reserve. It adds no passes. The narrowest high-loss six-user window is 0.174 dB. At 0.15 dB reserve the search passes 111 and the midpoint passes 108. Repeated centre frequencies on the same direction still conflict.

The first geometry test compared identical dimensions stored in different formats. After normalising the comparison, the 0.22 mm host retains the 1.30 mm land length, 64 plane openings and routing depths. The board check reports no active errors with five categories omitted. The primary model improves from 79 to 239 of 243 with the geometry and electrical assumptions changed together. Four return loss cases miss 10 dB. The 0.20 mm calculation alone meets all 243. Joint integrity, the physical transition, optical shutdown and full-load operation remain open.

[Component study](https://lebbeus1.github.io/Alderline-Labs/equipment/#CX2) · [Illustrated manual, issue A](docs/manuals/AL-TD-CX2.pdf)

## 31 Dec 2026 · AX2 manual review and Errata 01

The [review and roadmap](https://lebbeus1.github.io/Alderline-Labs/review/) covers 57 manuals and 1,809 pages. The [register](https://lebbeus1.github.io/Alderline-Labs/review/register.csv) records a page-specific check and a limitation for each manual. We verified internal PDF destinations, checked the source records against their saved versions and compared selected rack, power, optical grid, connector and transport values with their published interface specifications. This review establishes neither physical qualification nor full standards compliance.

[Errata 01](https://lebbeus1.github.io/Alderline-Labs/review/#updated) amends 49 technical pages in 31 manuals. The changes include the supervisor plate labels, customer divider corner, initial fault energies, receiver pad condition and channel-loading calculation. The Q8 studies use 228 W at two different points. At 94% efficiency the four-pair case exceeds the downstream target by 10.21 W and exceeds the separate input screen by 25.42 W. These are alternative tests.

The 87 usable F48 intervals are conditional on the stated active band. The short interruption tests leave the longer supply disturbances open. Six of eight host-rate cases show a deficit. The last complete integration study still rejects six configurations. Freeze the next assembly, resolve board access and registration, check actual power and heat together, then repeat the route and restoration tests in both directions.

## 31 Dec 2026 · AX2 · Initial trials

31 December 2026. First AX2 follow-up trials cap the Q8 at three pairs, revise the cooling return and DB13F retention band, and advance a 330 Ω carrier candidate. Local model checks pass for the 330 Ω carrier at 36 of 36 cases and 15.8769 mA, and for the mapper and selector studies. The A–B direct candidate stays open with two failed criteria, and all six integration configurations remain at zero admitted. Figures are provisional, with no independent replay or hardware qualification yet.

[Read study 01 and the affected manual references](docs/manuals/AX2-study-01.md)

## 31 Dec 2026 · AX2 · Independent component checks

31 December · Independent component checks. Fourteen workstreams were replayed against their first revisions and corrected where results did not reproduce. The selector retained its local pass with the +1.0 dB shoulder, which reduces the route grid from 51 to 42 of 90 cells. The mapper local pass was withdrawn after six protocol counterexamples. All six integrated configurations remain unadmitted at 0 of 6, and measured hardware evidence is still required.

[Read study 02 and the affected manual references](docs/manuals/AX2-study-02.md)

## 31 Dec 2026 · AX2 · Component retests

31 December 2026. Fourteen component retest workstreams revised their candidates. The admission candidate bounds shelf demand at 395.478 W at fan cap 0.937 against the 400 W screen, and the receiver trial gives a conditional +0.049814 dB worst express power margin at zero plane offset. The 0.22 fan coefficient is unbuilt, the plane offset is unmeasured and the loaded 706.355 W ledger fails the 500 W rail cap. All six integrated configurations remain unadmitted at 0 of 6, with no hardware qualified and no traffic delivered.

[Read study 03 and the affected manual references](docs/manuals/AX2-study-03.md)

## 31 Dec 2026 · AX2 · Combined equipment tests

On 31 December 2026, four AX2 paths were joined in simulation and retested locally. The power chain holds 77.940603 mΩ against 80 mΩ and 37.0888 V at 8 ms against 36.7 V. Line optics with a 2.65 dB pad hold +0.049813 dB express margin only at zero plane offset. Retests found defects in every path, including the rejected precharge remedy, relabelled frames from an earlier connection accepted as current traffic and two controller patches. All six integration cases remain unadmitted at 0 of 6, with plane offset, passband, fan and bench evidence required.

[Read study 04 and the affected manual references](docs/manuals/AX2-study-04.md)

## 31 Dec 2026 · Isolated A–B fault and recovery

The A–B simulation pinned the receiver to Path 0. Path 1 received duplicate frames with automatic protection disabled. The first fibre cut paused the simulation clock. After correction, the sender continued transmitting while the receiver count held at 16. Restoring the fibre brought the count to 24 with fresh frames. A separate ten-interval test delivered 24 frames before the cut, lost 32 frames (386,000 bytes) during the outage and delivered 24 after restoration. The observed counts matched the expected values. An offline replay from a clean extraction passed all 35 built-in checks.

This test uses a simulated service stream. It leaves all six shelf decisions unchanged.

## 31 Dec 2026 · AX2 integration decisions

The independent review accepted **0 of 6** integrated AX2 configurations. Five failed admission and the ten-direction hub was blocked. The full system remains blocked with 16 distinct failed criteria. The separate A–B traffic demonstration exercised simulated frames with protection disabled. The integrated shelf delivered 0 Gb/s.

[Read the six decisions and next checks](docs/manuals/AX2-study-05.md)

## Keeping the record current

When a study changes a decision, add a dated entry here. Use the same study ID across related work so a later test can refer back to the original finding. Preserve failed cases and record what changed when a later result supersedes one. Promote a milestone to the README when it changes what someone can build, test or explain.

| Field | What to record |
| --- | --- |
| Date and study ID | Identify the experiment and any earlier result it revisits. |
| Question and setup | Specify the equipment, route, assumptions and fault introduced. |
| Evidence | Give the observed result, units and test coverage. Distinguish a proposal, a simulation and a reproduced result. |
| Decision and next check | Explain what changed, what remains open and how to verify it. |

Use standalone Alderline descriptions and synthetic examples. Keep raw conversations, private comparisons and unrelated project material outside this repository.
