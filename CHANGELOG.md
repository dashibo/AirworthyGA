# Changelog

All notable changes to Wrench & Wings GA (formerly AirworthyGA).

## [0.10.0] - Unreleased
### Changed
- New name: Wrench & Wings GA (formerly AirworthyGA) - "Fly it. Fix it. Log it." New logo: pilot wings with a wrench.

### Added
- BusTie-Link runs Wrench & Wings GA on the PC: logbook, wear and failures, phone and tablet. One setup installs both, and BusTie-Link starts with the sim.
- Update check in BusTie-Link (off until you turn it on). SETTINGS shows quietly when a new version is there.
- Save the cockpit state (Baron and Bonanza): switches, knobs, levers, lights, radios, fuel and payload are kept per aircraft and set again at the next load. SETTINGS > BLACK SQUARE, one switch per aircraft.
- A new registration becomes a new airframe on its own, once the sim has settled on it - no question in between.
- FLEET: merge an airframe created by mistake into the right one, or delete it (asked first, with a backup).
- Uninstall in Windows Settings > Apps; your logbook stays.
### Changed
- Coming from 0.9: the setup takes over your logbook and replaces the old AirworthyGA Link. A backup is made first.
- On the EFB tablet the Ko-fi button is a QR code to scan with your phone.
- EFB tabs get a row of their own when they do not fit.
- On the EFB tablet nothing scrolls under the tablet's bottom bar any more.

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
