# Changelog

All notable changes to Wrench & Wings GA (formerly AirworthyGA).

## [0.15.3] - 2026-12-12
### Added
- FERRYSYSTEM page (with the FerrySystems24k ferry kit): a picture of the cabin of each type with the kit drawn in (ferry tank, pump module, lines, selector). Tap a number for the part name and its row (life, replace / repair). The pump, bus, flow and cabin tanks, the kit's own verdict, ferry squawks and ferry service jobs (fuel screen, fuel sample, line pressure, pump flow test, tank cleaning, GPU), each with its own pictogram and a progress bar while it runs.
- Engine view: the parts are named left and right of the engine with a line to the part, and every name and ring can be tapped. The assemblies are grouped (ignition, propeller, fuel system, turbocharger, oil and cooling): one name and ring, the worst part wins.
- Engine view: each cylinder ring shows the worst of its group (piston by compression, spark plugs by life and fouling). The whole cylinder head takes the colour of its temperature. Rings that turn yellow, orange or red pulse gently (red faster).
- Engine service panel under the engine picture (folds, closed by default): borescope, oil analysis, compression, trend, oil filter cut, magneto check (piston) / power check (turbine), each with its own animation. Folded, it names what needs a look.
- SERVICE: a walk-around (engine bay, exhaust, propeller, intake) and engine and long-term service jobs.
- Preheat card for turbines (recommended from -30 C, required below -40 C), with a thermometer and the oil temperature in the units of the settings.
- A cool start counts: a start with cold oil now wears the engine a little from about +10 C down, rising to a full cold start at the preheat limit (more with single grade oil). The flight log notes "cool start - oil cold".
- The part window shows LIFE LEFT as a ring; the cylinder window lists piston / cylinder and spark plugs.

### Changed
- Inspections: a checklist sheet instead of the clipboard; the sheet turns green when the inspection is complete and red / orange / yellow when something is open.
- SQUAWKS: the list of fixed squawks folds (closed by default, the head names the newest).
- Propellers with 4 blades are drawn as an X.
- Temperatures follow the units of the settings everywhere (Celsius, Fahrenheit or both).
- Performance: the page and its overlay are only redrawn when something changed; the EFB app asks for the state only when it changed, and the animation timer stops while the app is paused.
- Brakes: hard braking counts from the start of the deceleration (not only from 31 kt), scaled by the energy, and is sampled faster on the ground once the parking brake is released.
- Includes BusTie-Link 1.2.16.

### Fixed
- Save the cockpit state (Black Square Commander 114): the magneto key is put back before the ignition - the ignition stayed off after a cold load.
- Save the cockpit state: trim and throttle positions no longer count as changed by a tiny difference; the heading bug is no longer saved.

## [0.15.2] - 2026-12-11
**Hotfix**

### Fixed
- Engine page in the sim tablet: the numbered rings of the part list filled the whole row and hid the part names - now small rings with the names, for every engine type.
- Turbine hot starts (Black Square Caravan, TBM 850, Turbine Duke, Bonanza B36TP): a hot start above Black Square's limit no longer gets lost - its engine damage stays, and at 100 % the engine fails and is shown as ENGINE DESTROYED, with a squawk "Engine destroyed - hot start" (engine overhaul before the next flight).
- Above the start limit of the flight manual (e.g. 1000 C for 5 s) the hot section wears and a squawk asks for a hot section inspection (borescope).

### Added
- A note on the engine card when the engine is destroyed but still runs: the MSFS option "Disable Engine Stress Damage" (Options - Assistance - Realism) stops the sim from failing the engine.

### Changed
- Includes BusTie-Link 1.2.15.

## [0.15.1] - 2026-12-11
### Fixed
- Save the cockpit state works whatever the aircraft's folder is called: the switch list follows the recognised type (e.g. a Black Square aircraft bought from another shop lies in a folder of its own name - nothing was saved, and SAVE NOW said "still being restored").

### Changed
- Includes BusTie-Link 1.2.14.

## [0.15.0] - 2026-12-11
### Added
- Black Square TBM 850: recognised by its title (the registration from the sim or the livery), its own engine picture (PT6A-66D: four axial compressor stages, a two-stage power turbine, bleed air for the pressurised cabin, starter and main generator apart, standby generator, aux boost pump, torque limiter, compressor surge margin), its top view and its Hartzell 4-blade propeller.
- TBM 850: a part for every system Black Square can fail - cabin pressurisation (environmental control unit, safety, outflow and bleed air valves, inflow control unit), the automatic fuel selector, the oxygen isolation valve, gear controller, trim servos, gyros, radar altimeters, terrain and traffic, annunciators, lights and more. Each of its 71 circuit breakers belongs to its part.
- TBM 850: its own engine damage after Black Square (ITT, torque, Ng, propeller speed, oil temperature, stones by the surface and the inertial separator, starter overheat), its own speeds (flaps 178 / 122 kt, gear down to 178 kt, gear up only below 128 kt, inertial separator below 200 kt; "850 Mode" never counts as flaps) and a hot section inspection at 1,750 h.
- TBM 850: Save the cockpit state - every switch, breaker, light and de-ice switch, the crash bar first, the radio selector too.
- A new engine view for every type: the nose or nacelle of the aircraft in its default livery, the cowling cut open, the engine inside as a cutaway. Each part has a number on the picture with a ring that runs down and takes the colour of its wear; the list of the numbers is below (folded - tap to open, then tap a part). The parts under the engine (air filter, alternate air, cowl flaps, inertial separator / ice door, oil cooler door, gauges) with their pictograms.
- Every save of the cockpit shows "Cockpit saved" with its time - also when a switch is changed while the aircraft is parked and shut down.

### Changed
- The loading window names its steps: Preparing Flight, Finding Aircraft Type, Searching for registration, Setting up Wrench & Wings, Loading Aircraft state.
- Save the cockpit state also keeps the sim's own de-ice switches (propeller de-ice, pitot heat) and three-position selectors that set several things at once.
- The pictograms and info texts of the belly skin, wing spar, firewall and crankshaft / gearbox parts (after an accident).
- Includes BusTie-Link 1.2.13.

## [0.14.1] - 2026-12-11
### Added
- Update notice: when a new version of Wrench & Wings is out, a banner shows it at the top (close it with x - it comes back only for a newer version), a small bell swings on the SETTINGS tab, and SETTINGS ends with the UPDATE panel. "What is new" opens the release page - in the sim it opens on your PC.

### Changed
- Includes BusTie-Link 1.2.12.
- SETTINGS shows the app version at the bottom in every build.

## [0.14.0] - 2026-12-10
### Added
- An engine picture for every Black Square type - Baron 58 / 58TC / 58P, Bonanza A36 / A36TC / B36TP, Commander 114 / 114TC, Duke B60 / Grand Duke, Turbine Duke and the Caravans - with exactly the parts that type has, each where it sits on the engine. Tap any part, cylinder, plug, the gearbox or the instruments for its own window.
- Turbines (PT6A): the compressor, the combustion chamber, the compressor turbine (CT) and the power turbine (PT) each open their own window - the core's condition, hot starts, time over the ITT limit, stones from rough strips, the last borescope look and their parts.
- The parts each type really has, after Black Square's own aircraft: standby alternator, standby vacuum pump, pre-oiler, intercooler, cowl flaps, alternate air door, unfeathering accumulator, propeller synchroniser, fuel control unit (FCU), fuel heater, fuel filter, fuel nozzles, chip detector, oil cooler door, inertial separator, compressor bleed valves, fire detector, fire bottle and the electric fuel pumps of each type - each with its life, its Black Square failure, a price and a repair. Your airframes get them with wear from their hours.
- Borescope on turbines: compressor, combustion liner and fuel nozzles, CT and PT - with a hot section verdict.
- SETTINGS > DAMAGE: choose who decides what fails in the aircraft - Wrench & Wings leads (full failures), Wrench & Wings only tracks (logbook only, nothing changes in the aircraft) or Black Square leads (Black Square's own random failures, shown as squawks). Switching asks first and says what happens.
- SEND A BUG REPORT (SETTINGS, and on a page that cannot be drawn): sends the log of the last minutes, the log files, what BusTie-Link shows now and the versions - with an optional description (300 characters) and e-mail. You get a report number. Your user name, computer name, network addresses and access data are removed; the report is kept 90 days.
- The Turbine Duke's second battery on SERVICE.
- The version and the build time at the bottom of SETTINGS.

### Changed
- The propellers carry their real names: maker, blades, diameter, reversing.
- Duke B60 / Grand Duke: generators instead of alternators. Caravan: PT6A-114A, 675 SHP. Propeller heat on the A36, A36TC and B36TP. Oxygen as Black Square has it (the 58P has none). Caravan and Turbine Duke: one starter-generator per engine.
- The engine condition is weighed per type, with the new parts.
- Turbines have no piston rules any more: preheat only below -40 C, no cold-start wear, and HOW ENGINES WEAR shows what wears a turbine.
- The head shows Sim and BusTie-Link with a dot - green when connected, red when not. "Waiting for the sim" is shown as a warning.
- Where two columns would cut a text (the EFB tablet), the page is shown in one column - twin engines one under the other.

### Fixed
- ENGINES of the B36TP and the Turbine Duke could not be drawn, and the page then kept the app without its tabs.
- A supported aircraft could stay "not supported" after an error while it was recognised - BusTie-Link now tries again and the app says why.
- After typing in a text field the sim's keyboard (Esc) could stay blocked.
- The borescope showed cylinders on turbines.
- Cut texts on the EFB tablet showed a box instead of the end of the text.

## [0.13.0] - 2026-12-10
### Added
- A loading window on the EFB tablet and in the browser: from the moment the flight runs until your aircraft is recognised, its logbook and failures are set, it is back on its parking spot and the cockpit is restored - with the steps and a progress bar. Nothing is shown in the sim's menu, the hangar or the world map.
- ATC-REGID on FLEET: give an airframe your own name (e.g. D-HAM). Wrench & Wings shows it everywhere instead of the registration it was recognised by. Only a name - the sim, ATC and the recognition keep the registration.
- Cockpit state: SETTINGS has its own COCKPIT STATE panel - the switch, when it was last saved, SAVE NOW and DELETE. Saving shows a violet "Saving the cockpit", then a green "Cockpit saved" for 2 seconds.
- The cockpit is saved when you shut down: on the ground, standing, engines off, battery off and parking brake set. Never in flight; a flight left in the middle keeps the state of the last shutdown. A crash is always kept.
- With "Save the cockpit state" on, the EFB turns Black Square's own State Saving off (Commander, Dukes, Caravan), so only Wrench & Wings brings the cockpit back.
- "Cockpit restored - not everything" says which levers or switches were not reached (e.g. Propeller lever L, Elevator trim) and stays until you tap it.
- TELEMETRY: START / STOP RECORDING also switches the log file on and off; the card shows where it is written (the logs folder of the package). Errors are always written there.
- In the browser, switching to another app of the BusTie-Link bar and back opens the page you came from.

### Changed
- "Save the cockpit state" is on by default for every aircraft (also for those you have).
- The aircraft is recognised in a few seconds: the registration is the one the sim reports when the flight starts - no more waiting up to 45 seconds for a later one. A livery whose tail number the sim sets later keeps the registration of its title; give it your own name with ATC-REGID, or merge it on FLEET.
- Restoring the cockpit is much faster, and the propeller levers and the elevator trim of the Turbine Duke come back.
- Bonanza A36 / A36TC: only the two main tanks, unless Black Square's tip tank option is on.

### Fixed
- Caravan and Super Cargomaster: the pages stayed empty after the aircraft was recognised.
- In MSFS 2024's main menu the last aircraft stayed recognised and the loading window started.
- Turbine Duke "Boost Pump L / R" and Cargomaster "Reading Lights" breakers showed as out and could not be pushed in - Black Square never wired them to a circuit; they are not listed any more.
- A yellow "not everything" right after a load although every lever was set.

## [0.12.0] - 2026-12-09
### Added
- Crashes and hard landings: every touchdown is rated - hard, severe, gear-up or accident - by sink rate, the G peak (measured every frame), gear, bank and pitch, and the sim's own crash detection.
  - Gear-up landing: the propeller is gone and the engine needs a teardown inspection after the sudden stoppage (NO-GO); until then Black Square's engine runs rough.
  - Severe landing: gear, attach points and structure take the hit - grounded until the structural inspection.
  - Accident: engine, propeller, gear, flaps and structure destroyed, avionics shaken, Black Square's engine at 0 %, oil, hydraulic and brake fluid and the fuel run out. The aircraft is AOG.
- After an accident a red banner on every page, the flight marked ACCIDENT, and one work order for every damaged part plus one for the whole aircraft: repair it part by part, or all at once with MAJOR REPAIR - or write it off and start again with a new airframe (the logbook stays).
- After the repair the fluids stay empty until you fill them up - or switch on SETTINGS > MAINTENANCE > Refill fluids after an accident repair (off by default). Fuel is always yours.
- The parking position is forgotten after an accident (SETTINGS, on by default), and the crash site is never saved as one. Saving the parking position is now on for new airframes.
- Progress bars on REPAIR, REPLACE, FIX, PERFORM and MAJOR REPAIR - a few seconds with instant maintenance times, the real job with fast and realistic times.
- STATUS > failures opens the list of every failed part, each with OPEN PART to repair or replace it.
- A circuit breaker that is out is a reason of its own (CAUTION) with OPEN BREAKERS.

### Changed
- The verdict says GO instead of AIRWORTHY, everywhere the same: GO, CAUTION, NO-GO, AOG. The line under it now says what to do first, e.g. "Check all circuit breakers" or "Fix: Propeller".
- Repairs clear the Black Square failures by themselves, and push in the breakers their failure had tripped - you never have to go to the tablet for that. Failures set outside Wrench & Wings are taken back while Wrench & Wings leads.

### Fixed
- After loading another aircraft the app could show - and write into - the aircraft before: the sim still reports the previous aircraft in the menu and the loading screen. Now nothing is shown or written until the flight runs and the aircraft is recognised.
- A crash landing without gear was rated as a normal gear-up landing and left the engine almost untouched.
- The engine repair done by Wrench & Wings itself was billed a second time as a Black Square tablet repair.

## [0.11.1] - 2026-12-09
### Fixed
- The app no longer shows the BETA sign next to its name - 0.11 is a release.

## [0.11.0] - 2026-12-08
The first release as Wrench & Wings GA (it includes the unreleased 0.10.0).
### Changed
- New name: Wrench & Wings GA (formerly AirworthyGA) - "Fly it. Fix it. Log it." New logo: pilot wings with a wrench. Your logbook, your settings and the update channel stay as they are.

### Added
- BusTie-Link runs Wrench & Wings GA on the PC: logbook, wear and failures, phone and tablet. One setup installs both, and BusTie-Link starts with the sim.
- Update check in BusTie-Link (off until you turn it on). SETTINGS shows quietly when a new version is there.
- Save the cockpit state, for every Black Square aircraft: switches, knobs, levers, circuit breakers, lights and dimmers, radios, the battery charge, the tablet's chocks, covers, engine heater and ground power, fuel and payload are kept per aircraft and set again at the next load. Parked with the engines off everything comes back; started on the runway or in the air only the cabin, the lights and the avionics. Where Black Square saves its own state (Commander, Dukes, Caravan), Wrench & Wings leads. SETTINGS > BLACK SQUARE, one switch per aircraft.
- While the saved cockpit is put back, a banner "Restoring your cockpit" on every page and an EFB notification; then "Cockpit restored" with what was set.
- Save the parking position: parked with the engines off and the parking brake set, the aircraft is put back on that spot at the next load at the same airport (within 5 NM).
- Circuit breakers: STATUS > SYSTEMS > BREAKERS lists every breaker by bus, with PUSH IN. A failed part trips its breaker (a worn one now and then); pushed in while still broken it trips again, the second time with a squawk.
- Speed limits from each variant's manual: flaps (per position, extended and moving), landing gear, Vne, Vno in turbulence and Vmc. From a line in the flight, to wear, to an overspeed inspection squawk, up to a failed flap or gear motor at large exceedances.
- The engine condition Black Square shows comes from Wrench & Wings: its share of the engine (the cylinders and the engine parts without a failure of their own in the aircraft). ENGINES shows it as BLACK SQUARE next to the full condition, and POWER is what the aircraft really loses.
- What you do in the Black Square tablet comes back to the logbook, billed like the same job: Repair Engine, Clean Plugs, Recharge Battery, Refill Oxygen, a failure switched off.
- Oil: worn cylinders, turbo seals and a leaking oil cooler burn more oil. Fuel: the extra fuel of a worn engine, a worn propeller, dirt and insects is really burnt.
- Propellers drawn with their damage (nicks and dents, a bent blade, broken tips) and insects and dirt, with the right number of blades. A propeller below 30 % vibrates and wears the engine mounts, the vacuum pump and the gyros.
- Dirt and insects: insects collect in flight low down, in warm air, at dusk and dawn and the faster you fly; dirt on rough strips (mud in the rain) and from the exhaust; salt on water. Rain in flight washes some of it off. SERVICE > CLEAN AIRCRAFT takes it all off.
- A new registration becomes a new airframe on its own, once the sim has settled on it - no question in between.
- FLEET: merge an airframe created by mistake into the right one, or delete it (asked first, with a backup).
- Uninstall in Windows Settings > Apps; your logbook stays.
### Changed
- Coming from 0.9: the setup takes over your logbook and replaces the old AirworthyGA Link. A backup is made first.
- On the EFB tablet the Ko-fi button is a QR code to scan with your phone.
- EFB tabs get a row of their own when they do not fit.
- On the EFB tablet nothing scrolls under the tablet's bottom bar any more.
- ENGINES: the list of engine parts folds away (closed at first, the worst part in one line).
- MAINTENANCE: tap anywhere on an inspection to perform it; a pressed button shows STARTING until the work has started, and there is always a message.
- SERVICE: one CLEAN AIRCRAFT for dirt, insects and salt, with its own picture and animation.
### Fixed
- Loading an aircraft no longer counts as a takeoff: no "Took off with ice" squawks, landings or wear from the loading screen. Wrongly raised ice squawks are removed once.
- The cockpit state is set only once you are really flying ("Ready to fly") and never saved from the loading screen. The six overhead cabin lights each keep their own value.

## [0.9.5] - 2026-12-06
### Added
- Ko-fi support button on the start page and at the bottom of SETTINGS.

## [0.9.4] - 2026-12-06
### Added
- All Black Square aircraft: Baron 58 / 58P / 58TC, Bonanza A36 / A36TC / B36TP, Grand Duke, B60 Duke, Turbine Duke, Commander 114 / 114TC, Caravan.
- Stress on the parts that Black Square does not model: hard landings, over-G, Vne, flap and gear speeds, overboost, detonation, shock cooling, long cranking, hard braking, fast taxi, crosswind, rough strips and more. Each wears the parts it really hurts.
- REPLACE CYLINDER next to TOP OVERHAUL.
- External power, engine heater and battery charging shown with animations.
- Telemetry recorder for test flights.
### Changed
- Ice or frost on the aircraft is NO-GO (clean aircraft rule).
- An inoperative landing light blocks VFR at night; equipment ratings checked against FAA 91.205 and EASA NCO.IDE.
- Engine oil recommendation follows the weather.
- Work on one cylinder repairs that cylinder, not the whole engine. Each engine of a twin wears on its own.
- Inspections show a clipboard that fills with the time left. The CAUTION field is red.
- Buttons react at once.
### Fixed
- A repair done while the aircraft was not loaded is written to the aircraft at the next load.
- Engine damage is no longer counted twice with Black Square's own engine model.
- A cold aircraft starts with the outside air temperature as its oil temperature.
- Departure airport is the one of the runway used for takeoff.

## [0.7.0] - 2026-12-05
### Added
- First public beta for the Black Square Commander 114 / 114TC: logbook, GO / CAUTION / NO-GO, squawks, FAA / EASA inspections, wearing parts with failures in the aircraft, engine page, service, work orders, costs.
