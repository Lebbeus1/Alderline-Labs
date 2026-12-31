# Alderline

**Optical network engineering in simulation**

**[Equipment studies](https://lebbeus1.github.io/Alderline-Labs/equipment/)** | [Board reference](https://lebbeus1.github.io/Alderline-Labs/equipment/#components) | [Technical library](docs/manuals/README.md) | [AX2 shelf (PDF)](docs/manuals/AL-TD-AX2.pdf) | [Q8 transport sled (PDF)](docs/manuals/AL-TD-Q8.pdf) | [R2 optical switch (PDF)](docs/manuals/AL-TD-R2.pdf) | [Optical hub (PDF)](docs/manuals/AL-TD-H21.pdf)

[![Alderline AX2 optical junction with the lid, fan bank, chassis and plug-in modules separated](images/ax2-exploded.png)](https://lebbeus1.github.io/Alderline-Labs/)

**[Explore the AX2 chassis in 3D →](https://lebbeus1.github.io/Alderline-Labs/)**

Drag to rotate the chassis. Move the slider between **Assembled** and **Exploded**, then select a card or its label to see what it does. Choose a component to inspect it in isolation.

[Q8 transport](https://lebbeus1.github.io/Alderline-Labs/modules/#10) · [A18 access](https://lebbeus1.github.io/Alderline-Labs/modules/#12) · [R2 transit](https://lebbeus1.github.io/Alderline-Labs/modules/#18) · [R3 extension](https://lebbeus1.github.io/Alderline-Labs/modules/#19)

**[Browse 44 equipment views](https://lebbeus1.github.io/Alderline-Labs/modules/#15c)** · [F8 filters](https://lebbeus1.github.io/Alderline-Labs/modules/#15) · [F16 filters](https://lebbeus1.github.io/Alderline-Labs/modules/#15b) · [F32 filters](https://lebbeus1.github.io/Alderline-Labs/modules/#15c) · [Expansion cassette](https://lebbeus1.github.io/Alderline-Labs/modules/#16)

The chassis gives an overview. The detailed explorer opens individual module studies, including alternative layouts and test assemblies. Select a filter port to isolate its connector and fibre tails. On electrical designs with a board drawing, open the front or back copper layer and select it to zoom.

The models vary in detail. Some show individual contacts and traces, while others show only the space a component takes up. The views do not certify that the assemblies fit together.

*The interactive model needs WebGL 2. The illustrations below show the equipment without the viewer.*

Alderline is a simulated optical network with its own family of equipment. We're designing the electronics inside each card, the chassis that powers and cools it, and the fibre routes that carry customer traffic between sites. We've worked with AI from day one, starting with a blank sheet.

**Project status** · Simulation only · 44 equipment views · None of the six equipment configurations passed the integrated checks

[Timeline](#engineering-timeline) · [Engineering log](ENGINEERING.md) · [Product range](#product-range) · [Inside the hardware](#inside-the-hardware) · [Network](#the-optical-network) · [Testing](#testing-a-network-change) · [Roadmap](#roadmap)

The sites, routes, equipment designs and customer services are synthetic. That gives us the freedom to change a board, reroute a wavelength or take a whole site out of service and repeat the experiment under the same conditions.

Alderline is a living engineering project. Some parts run today as interactive exercises. Others exist as circuit designs, simulations or proposals that still need to be brought together.

**31 December · [Manual review](https://lebbeus1.github.io/Alderline-Labs/review/)** · 57 manuals and 1,809 pages. [Errata 01](https://lebbeus1.github.io/Alderline-Labs/review/#updated) updates 49 technical pages in 31 manuals. All six integrated shelf configurations remain blocked. [Download the register](https://lebbeus1.github.io/Alderline-Labs/review/register.csv).

**[AX2 simulation supplements](docs/manuals/README.md#simulation-supplements)** · Follow the retests, remaining limits and decisions after Errata 01.

## Component development

[Search the 57 technical manuals](https://lebbeus1.github.io/Alderline-Labs/equipment/#library) · 1,809 pages of equipment drawings, calculations and simulated results. Each study records its own limits. A component result leaves the last integrated shelf verdict in force until that configuration is tested again.

| New equipment study | What the drawings and tests cover |
| --- | --- |
| **[CX2 · Receiver and host limits](https://lebbeus1.github.io/Alderline-Labs/equipment/#CX2)** | SA2 shared output settings, component loss and optical noise. DH8D board cross-section and electrical tolerances. [Open PDF](docs/manuals/AL-TD-CX2.pdf) |
| **[CX1 · Board and frame interfaces](https://lebbeus1.github.io/Alderline-Labs/equipment/#CX1)** | B13K lower board, switch resistance and current rise. Service card error detection, alignment and capacity. [Open PDF](docs/manuals/AL-TD-CX1.pdf) |
| **[RA1 · Loaded equipment](https://lebbeus1.github.io/Alderline-Labs/equipment/#RA1)** | L100SE driver layout, SR1 auxiliary voltage, the DB13F return opening, interruption trials and cold winding replay. [Open PDF](docs/manuals/AL-TD-RA1.pdf) |
| **[EC1 · Equipment shutdown](https://lebbeus1.github.io/Alderline-Labs/equipment/#EC1)** | LS4D and LS4C host boards, PR1 selector control, PR1B terminal bias and B13P power protection. [Open PDF](docs/manuals/AL-TD-EC1.pdf) |
| **[B13K · Storage protection](https://lebbeus1.github.io/Alderline-Labs/equipment/#B13K)** | B13K transfer guard, upper board, lower electrical interfaces, aged storage and two-tray airflow. [Open PDF](docs/manuals/AL-TD-B13K.pdf) |
| **[SA2 · Selective add and drop](https://lebbeus1.github.io/Alderline-Labs/equipment/#SA2)** | SA2 active receive option for one of six local users, shared direction loading and the DG1 interlock circuit. [Open PDF](docs/manuals/AL-TD-SA2.pdf) |

## Engineering timeline

The first recorded version of Alderline helped an engineer plan a connection. Following that connection into the rack raised a harder question. Could the equipment carry it, keep it running during a change and recover when something failed?

| 2026 | What changed |
| --- | --- |
| **7–10 Nov** | **The first recorded network.** We drew circuits, traced connections through racks and linked wavelength availability to the physical filters in the model. |
| **11 Dec** | **A service from request to revision.** We took a 10 Gb/s connection through reservation, simulated approval, issue and amendment. The application retained revision 6 for review. |
| **22 Dec** | **Reconstructing the cabling.** We separated recorded connections from the leads we could draw. Conflicting panel references now stop a trace instead of silently sending it to the wrong port. |
| **23–24 Dec** | **Inside the equipment.** The first hardware checkpoint captured the P800 board work and AX2, Q8 and A18 designs. We tested power monitoring, cooling failures, optical loss and whether saved experiments reopened correctly. |
| **26 Dec** | **Through an intermediate site.** The R2 model let one direction of a service end locally while the return wavelength continued through the site. |
| **27 Dec** | **Keeping traffic moving.** We simulated fan failures, hot restarts, shared duct outages and service transfers. We also checked whether engineers could reach and remove the cables. |
| **28 Dec** | **From a link to a hub.** We modelled ten directions, traced faults to individual services and found a brief loss of optical margin that steady-state checks missed. |
| **28 Dec** | **Checking what reached the customer.** We followed traffic to 42 simulated outputs and counted which frames arrived, which were withheld and which never played out when a clock stopped. A separate power study tracked the first milliseconds after a supply failed. |
| **28 Dec** | **Tracing a single service.** The application now shows which path served each client in each recorded interval. We checked 504 records and confirmed that the viewer rejected four deliberately altered examples. |
| **28 Dec** | **Inspecting the equipment.** We added 44 views across 28 module studies. Select a filter channel to follow its fibre tails, or inspect the outer copper layers on an electrical board. |
| **28 Dec** | **Restarting a two-site service.** In a separate 10 km simulation, each direction delivered 1.5 GB of the 3 GB offered over 30 ms. A patch fault exposed an early restart. The model now waits for two consecutive healthy samples. |
| **28 Dec** | **When to start reading traffic.** Waiting for two blocks of data let the simulated receiver fill all 750 output slots in a short test. A clock pause still caused data loss. In a separate shelf study, lower fan power brought input below 500 W but left the access card too hot in some cases. |
| **28 Dec** | **Passing through a middle site.** A wavelength crossed two fibre spans without terminating at the middle site. Adding 10 dB of gain met the original model’s power limits. In a separate hub test, requiring just 0.01 dB of extra power reserve blocked restoration in all five configurations. |
| **28 Dec** | **Keeping traffic in order.** After a 5.5 microsecond clock pause, a receiver with eight storage banks retained all 750 timing tags. Four banks retained 500. We still need to check the contents of the frames. |
| **28 Dec** | **Following the last bytes.** On a 15 km route through an optical switch, the last eligible bytes arrived 75 microseconds after transmission stopped. Extending the observation let us distinguish traffic still in flight from traffic lost to a cut. |
| **28 Dec** | **Testing a sudden load change.** One simulated contact briefly carried 1.623 A before settling below the 1.5 A limit. In a separate two-site test, an overload and reset blocked 200 MB of otherwise eligible traffic in each direction. |
| **28 Dec** | **Connecting ten directions.** Nine wavelengths let us assign a direct two-way connection to each of the 45 pairs of directions. In a separate optical test, increasing the loss at the middle site from 10 to 10.5 dB left no amplifier setting that worked across all 19 loading patterns. |
| **28 Dec** | **Cutting and restoring a fibre.** We replayed a break on a route through a middle site. The reverse direction stayed available in the model. Reconnecting the fibre alone left two-way service blocked. After reset and a second healthy reading, all 42 clients had at least one usable interval in both directions. |
| **28 Dec** | **Checking the rack and sleds.** Two small mounting offsets combined to prevent a 6 mm gauge from fitting. Inside the shelf, the [frame study](docs/manuals/AL-TD-AX2-M1.pdf) found that both Q8 and A18 guides could push the connector ridges into each other at the assumed limits. |
| **28 Dec** | **Finding the limits of the Q8 and R2.** Adding a fourth pair to the Q8 pushed estimated input power 25.4 W over its 228 W allocation. In a separate test, the R2 switch reserved up to 61 routes but delivered no traffic across 15 simulated events. |
| **28 Dec** | **Expanding a filter bank.** We tested five layouts over 30 km without amplification. On channel 32, four linked F8 banks at each end lost 4.5 dB more than a single F32 at each end. Even the strongest signal arrived 5 dB below the receiver minimum. |
| **28 Dec** | **Checking for too much light.** The [two-site review](docs/manuals/AL-TD-P30.pdf) found that the 10 km direct route exceeded the Q8 receiver ceiling by 1.30 dB and the 15 km express route by 0.65 dB if the models measure power at the same point. The earlier replay still shows when traffic could arrive. It cannot establish that the receiver could accept it. |
| **29 Dec** | **Adjusting gain over 60 km.** Assuming the same measurement point as in the Q8 review, reducing gain from 16.5 to 14 dB moved all four simulated channels from 1.5 dB above the receiver limit to 1 dB below it. With a 2 dB difference in gain across the band, the strongest signal reached the limit again. |
| **29 Dec** | **Checking cooling against available power.** When we limited how much the fans could speed up, 70 of 72 cases passed the initial checks at a 25 °C inlet. Only four passed at 40 °C. Reserving the fans’ full rated power put even the smallest mixed shelf over budget. |
| **29 Dec** | **Checking individual contacts.** In the [single-pair study](docs/manuals/AL-TD-AX2-07-pair.pdf), two contacts exceeded 1.5 A even though the total stayed below 9 A. Disconnecting one contact in a separate test pushed its partner to 2.875 A. |
| **29 Dec** | **Testing who controls the shelf.** When the heartbeat between the [two supervisors](docs/manuals/AL-TD-S04.pdf) disappeared, three simulated faults made the readings at both ends look valid. Both controllers received permission to use the shared bus at the same time. |
| **29 Dec** | **Planning a 42-service migration.** Both layouts mapped 744 Gb/s in each direction. Moving aggregation outside the shelf freed four bays but added 2U and about 150 W at each site. The A18 layout already had space for all 42 services. |
| **29 Dec** | **Checking the fibre map.** The 42-service plan needs a second A18 trunk on branch 2. The existing map uses that branch for a direct 100 Gb/s client. We need a separate patch plan before we can test all 42 services together. |
| **29 Dec** | **Stopping receiver output.** In a separate [receiver simulation](docs/manuals/AL-TD-R13.pdf), withdrawing permission stopped further output. By then the receiver had already released 2,304 bytes. |
| **29 Dec** | **Testing the assembled shelf.** In the [integration study](docs/manuals/AL-TD-INT.pdf), a single transport pair, its controllers and the fans at full speed needed 456 W. That fit the 500 W electrical budget but exceeded the 400 W cooling limit if all input power became heat inside the shelf. |
| **30 Dec** | The [six-layer transfer deck](docs/manuals/AL-TD-DB13F.pdf) cleared the tighter lead-pitch screen. A whole-bank reading missed 36 disconnect profiles. Individual branch checks caught them in simulation. |
| **30 Dec** | The [cooling return study](docs/manuals/AL-TD-D13S.pdf) corrects the original seal count. The deeper section held contact through all 64 combined design cases. The calculated airflow reserve remains small. |
| **30 Dec** | The [storage transfer converter](docs/manuals/AL-TD-B13J.pdf) settled through the selected 4 and 8 ms gaps. The fitted cooling study retained a 0.0453 K rise margin at the 4.60 W charging request. The disconnect fault remains open. |
| **30 Dec** | The [storage charger](docs/manuals/AL-TD-CH3.pdf) passed the selected electrical recovery tests with a shorter reset. The board still clashes with the tray. The manual records all eight rejected placements. |
| **30 Dec** | The [L9D line degree](docs/manuals/AL-TD-LD3.pdf) now has a corrected control-board orientation, a numbered port map and separate tests for gain, pilot isolation and power interruption. |
| **30 Dec** | [F48 passive filter banks](docs/manuals/AL-TD-F48.pdf) now include a 96-position frequency register. The shared line interval covers 87 complete allocations. Five overlap the 200 GHz example. |
| **30 Dec** | The [revised CH4 charger](docs/manuals/AL-TD-CH4.pdf) fits both nominal trays after a staged join. The new manual retains the failed straight approach and compares steel and layered floors. |
| **30 Dec** | The [T8 and T8D transport guide](docs/manuals/AL-TD-TP8.pdf) covers the single-engine 800G sleds, client groups and controller. Contact, transient and hot-inlet tests remain open. |
| **30 Dec** | The [M6D shared-access guide](docs/manuals/AL-TD-AD1.pdf) compares two fitted engine concepts, controller boards, optical margins and detector limits across eight directions. |
| **30 Dec** | The [optical control boards reference](docs/manuals/AL-TD-BO1.pdf) adds 10 board profiles, 932 contact positions and 10 dimension sheets. |
| **30 Dec** | The [shelf control boards reference](docs/manuals/AL-TD-BS1.pdf) adds 11 board profiles, 810 contact positions and 11 dimension sheets. |
| **30 Dec** | The [transport carriers reference](docs/manuals/AL-TD-BT1.pdf) adds 8 board profiles, 904 contact positions and 8 dimension sheets. |
| **30 Dec** | The [photonics development reference](docs/manuals/AL-TD-BP1.pdf) adds 7 board profiles, 556 contact positions and 7 dimension sheets. |
| **30 Dec** | The [service-card manual](docs/manuals/AL-TD-MP1.pdf) adds five service functions, eight circuit variants, two seated client hosts and the clock and payload tests. |
| **30 Dec** | The [SA2 selector guide](docs/manuals/AL-TD-SA2.pdf) examines a receive stage on one local port. It preserves failed mixed loads, active-stage restart and regulator limits. |
| **30 Dec** | The [B13K transfer guard](docs/manuals/AL-TD-B13K.pdf) adds a second cutoff. Both power trays clear the rotated upper circuit. The lower contacts, fast boost edge and output fault remain open. |
| **30 Dec** | [Equipment shutdown](docs/manuals/AL-TD-EC1.pdf) compares two host revisions, a local selector reset and separate output protection. The physical and electrical fault tests remain open. |
| **30 Dec** | The [loaded equipment study](docs/manuals/AL-TD-RA1.pdf) tests the routed carrier, regulator proposal and enlarged internal return. A separate replay revisits the high winding voltage. |
| **31 Dec** | The [board and frame interface study](docs/manuals/AL-TD-CX1.pdf) locates 26 blocked power lands and repeats five client data faults with a revised mapper. |
| **31 Dec** | The [receiver and host study](docs/manuals/AL-TD-CX2.pdf) maps six-user selector limits and the four remaining return loss failures on the revised electrical host. |

[Read the engineering log](ENGINEERING.md) for the test conditions, results and unresolved issues. Dates identify recorded milestones. Several studies ran in parallel.

## Start with one connection

Imagine a customer connecting two buildings over **100 km of fibre**. The route in our simulation has three sections of 10, 30 and 60 km. At the first building, a patch lead connects the customer's equipment to an Alderline card. The card prepares the data for transmission on a particular colour of light, known as a wavelength. Several wavelengths can share a fibre, each carrying its own traffic.

At the far end, the equipment separates the wavelength and delivers the data. The return journey has its own transmitter, fibre path and receiver. Seeing light at one end tells you only half the story.

What happens when more customers join? In our 100 km study, the model allowed all **28 candidate wavelengths** when each new service waited for optical levels to settle. When we required the new receiver to stay within limits from the instant of activation, the model rejected the second wavelength. The route was identical. The rule for starting traffic changed the result.

Now imagine an intermediate site along the route. Some customers need a connection there. Others simply need their wavelength to pass through. That distinction shapes the equipment we design, the ports we reserve and the power we expect the site to use.

## Product range

![Alderline AX2 chassis with transport cards fitted across the front panel](images/ax2.png)

*AX2 chassis design study · 3D render*

These are designs for a simulated family of optical transport equipment. Each has a distinct job in delivering a service.

| Design | What it does |
| --- | --- |
| **AX2 chassis** | The rack-mounted home for the cards. The design targets two rack units and eight card positions. It supplies power, cooling and supervision. The choice of cards determines what the site can do. |
| **P800 transport pair** | The basic 800 Gb/s building block. It links a customer-facing optical module to a network-facing module through high-speed electronics. We can study one pair before putting several on a card. |
| **Q8 transport card** | Has space for four client and line pairs. Each pair targets one 800 Gb/s connection or a compatible group of 100 Gb/s connections. Three pairs fit the steady power budget, though some cooling tests still fail. |
| **A18 aggregation card** | Brings together up to 18 lower-speed 1 and 10 Gb/s Ethernet connections and hands their traffic to the transport equipment over 100 Gb/s links. It gives existing services a route onto a higher-capacity network. |
| **[E24 external aggregation](docs/manuals/AL-TD-E24.pdf)** | Moves lower-speed connections into separate rack units when shelf space is scarce. The study accounts for the extra power, cabling and rack space at each end. |
| **R2 optical routing proposal** | Lets selected wavelengths pass through an intermediate site as light while others start or finish there. Through traffic can avoid a local conversion to electronics and back. The design still needs to be integrated with the chassis model. |
| **Optical line system** | Combines and separates wavelengths, amplifies light along longer routes and controls which wavelengths travel in each direction. Studies cover passive filters, optical switches, amplifiers and monitoring. |
| **[Passive filters](docs/manuals/AL-TD-PB15.pdf)** | F8, F16 and F32 banks separate 8, 16 and 32 wavelengths. Linking banks lets a site add channels in stages. Each earlier bank and jumper costs the later channels another 0.75 dB per end in the model. |

### Two cards, two different jobs

| Q8 transport card | A18 aggregation card |
| :---: | :---: |
| ![Q8 render showing four pairs of optical module cages and the electronics behind them](images/q8.png) | ![A18 render showing its access ports and central switching electronics](images/a18.png) |
| Four independent paths between customer and line optics | Eighteen lower-speed connections feeding higher-speed links |

These 3D studies show the space available for connectors, electronics and cooling. The electrical layout is developed and checked separately.

One proposed configuration shows why the range matters. Each of two A18 cards collects twelve 1 Gb/s and six 10 Gb/s connections. That's 72 Gb/s per card. Add six direct 100 Gb/s connections and **42 customer services share one transport pair, carrying 744 Gb/s in total**. It's an efficient use of capacity. It also means a failure of that pair could affect all 42 services. That gives us a specific protection problem to solve.

## Inside the hardware

[![Exploded Q8 transport card showing the optical modules, cages, processors, heat sinks and main board](images/q8-exploded.png)](https://lebbeus1.github.io/Alderline-Labs/modules/#10)

*Q8 transport card · The exploded view shows how the parts fit together. The board shows component placement only. The copper paths are studied separately.*

![P800 D109 PCB study showing the discharge circuit and two monitoring sections](images/pcb.png)

*P800 D109 · An early printed circuit board (PCB) layout for a captive load test. This is a test circuit, separate from the full transport card.*

We draw circuit schematics, lay out PCBs and model how the electronics behave. We use real component references where available and record assumptions where information is missing. We check whether the connections in a schematic agree with the copper paths on the board and the circuit used in a simulation. We also test digital logic to see whether it handles traffic correctly and finishes its work in time.

<details>
<summary>Inspect two high-speed signal paths on the P800 board</summary>

![P800 internal routing study comparing the paths taken by lanes seven and eight](images/lanes.png)

The bends and distances in each route matter because the signals must arrive within a narrow timing window.

</details>

### Power and cooling

Two different kinds of power matter here.

- **Electrical power** determines how much energy the equipment draws and how much heat the chassis must remove. Fitting another card into an empty slot raises questions about the power supply, airflow and what happens if a fan fails.
- **Optical power** determines how much light reaches a receiver. Fibre, connectors and filters reduce signal levels. Amplifiers raise them and introduce noise. We need to know whether the signal stays clear enough to use and whether the receiver gets too little light or too much.

![AX2 chassis with one card partially withdrawn to show the space needed for servicing](images/service.png)

*AX2 service access study · 3D render*

The physical design matters too. Can an engineer reach the connector, route the fibre without bending it too tightly and remove a card without disturbing its neighbours? Rack drawings and 3D models help us investigate those questions alongside the electrical and optical work.

## The optical network

![AX2 chassis with the R2 optical routing design and its east and west fibre connections](images/r2.png)

*R2 design study · A site with two directions can pass a wavelength straight through or connect it to local equipment.*

How does that idea scale to a busy junction? In the hub simulation below, follow the green lines from the highlighted incoming direction. Each carries a different wavelength to one of nine other directions. Two additional wavelengths finish at the hub.

![Ten-direction network diagram with nine onward routes and a table assigning a frequency and ports to each destination](images/hub.png)

*P2118 · Screenshot of the simulated optical hub. This is a network routing study, separate from the two-direction R2 design.*

## Testing a network change

In study **P2157** we started with a single wavelength crossing three 20 km fibre spans. We then switched on 30 more wavelengths together. The original setup passed its power checks. Once the amplifiers settled, the fully loaded setup passed too.

**During the change, the original wavelength fell outside its receiver's permitted power range for 3.5 milliseconds.** Checking only the starting and finishing conditions would have missed it.

That finding led to a follow-up study of adding wavelengths one at a time and checking the impact on existing services before allowing each change. It's an example of how a test can change the way we plan to operate the network.

## How we build with AI

AI has been part of Alderline since the first day. We started without an existing Alderline product catalogue or an installed network to copy. We use AI to turn engineering questions into design options, write simulation code, generate test cases, review results and build the tools that make the network visible.

The important part is how we check that work. We keep the assumptions, inputs and failed cases alongside the results so we can repeat a study after a design changes. When a check wrongly accepts a design, we keep that example and use it to test the check itself. People set the direction, challenge the assumptions and decide what the evidence supports.

## What we are testing next

- **Q8 receiver power.** Do the route and card models measure power at the same point, and do both directions meet the power and noise limits there?
- **Two-site restart.** The replay assumes the clocks share a start time. How does clock drift affect the first frame to reach each receiver after reset?
- **Controller handover.** How can the standby controller verify that the other controller has stopped driving the bus before taking over?
- **Client migration.** Can the A18 layout stay within the shelf budget with full fan power reserved, and how can we protect the 18 services that share each trunk?
- **Shelf mounting.** How much clearance remains when we include rack post rotation, fastener heads and the weight of the installed shelf?
- **Sled fit.** After reconciling five changed module revisions, can we keep the contacts engaged without the connector ridges colliding?
- **R2 restart.** With the revised rear interface in the power model, can the shelf restart its fans and keep the switch within its 88 W allocation?
- **Q8 supply contacts.** Can the controller detect a failed contact, reduce the load and verify that current is balanced before restoring power?
- **Receiver recovery.** Can an independent check detect writes that the receiver missed before it releases buffered data? Can it detect when all three restart records have reverted to an earlier state?
- **Client timing.** With eight banks, does every frame arrive intact and exactly once through repeated clock pauses?
- **Access cooling.** How much does air pressure drop across the installed tray, and can the heat spreader fit once the packages are seated?
- **Hub capacity.** How much light does each route lose inside the switch? Can the remaining wavelengths stay within power and noise limits as other channels switch on and off?
- **Filter expansion.** Can we keep the weakest channel above the noise and the strongest below the receiver limit as wavelengths are added or removed?
- **Optical restoration.** Can we distinguish a failed monitor from a lost wavelength before switching traffic to another route?
- **Cooling and power.** How much heat leaves the shelf through the exhaust? Can we cool the Q8 and A18 together while keeping the fans and electronics within 500 W?
- **Power during a fault.** Can the hub maintain optical levels and electrical reserve while dropping and restoring services after losing a supply?
- **From inspection to replay.** The application shows recorded results. Can we change a route, rerun the same fault and trace the new outcome to each affected port?

## Roadmap

[Manual review and roadmap](https://lebbeus1.github.io/Alderline-Labs/review/) · Start with the evidence for each component, the selected specification checks and the outstanding assembly tests. The last complete integration run admitted no shelf configuration. The next milestone is a repeatable loaded assembly with matched interfaces.

The goal is a working optical engineering lab in an **interactive application**. An engineer or learner should be able to start with an empty rack, install cards, patch fibres, provision a service and watch its path through the network. Then they should be able to break something, diagnose the fault, restore service and see what traffic was affected.

| Stage | What we want to demonstrate |
| --- | --- |
| 1 · Connect two sites | Follow one 800 Gb/s service from transmitter to receiver and account for lost traffic during a fault. |
| 2 · Grow the site | Add mixed-speed services while checking port availability, electrical load and cooling. |
| 3 · Extend the optical line | Route wavelengths through intermediate sites and check signal levels and noise as the network changes. |
| 4 · Protect services | Break a route in a ring or mesh and establish which services can use the remaining capacity. |
| 5 · Integrate the application | Let someone build, operate, diagnose and restore the network in one repeatable exercise. |

Today, circuit studies, optical simulations, route-building exercises and service-planning tools cover parts of that journey. Connecting them into one reproducible experience is ongoing work. The figures here describe design targets and simulated results. No physical Alderline hardware has been qualified, and the software does not control a live network.
