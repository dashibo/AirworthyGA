<p align="center"><img src="docs/images/logo.svg" width="128" alt="Wrench & Wings GA"></p>

# Wrench & Wings GA

**Fly it. Fix it. Log it.**

*Formerly AirworthyGA.*

Maintenance and logbook for the Black Square GA fleet in Microsoft Flight Simulator 2024: GO / CAUTION / NO-GO before every flight.

![Wrench & Wings GA](docs/images/01-status.png)

## Features

- **Airworthy or not:** GO, CAUTION or NO-GO before each flight, with the reasons and what you may still fly: VFR day, VFR night, IFR, known icing.
- **Logbook:** one airframe per registration with hobbs, tach, engine hours, starts, landings and a timeline of every flight.
- **Parts that wear:** about 100 parts per aircraft - exactly those its Black Square type has - wear by how you fly them: hard landings, shock cooling, overboost, hot starts, rough strips, cold starts. When one fails, it fails in the aircraft, through Black Square's own failure system.
- **Damage your way:** Wrench & Wings leads the failures, only keeps the logbook, or lets Black Square's own random failures decide (SETTINGS > DAMAGE).
- **Crashes and hard landings:** every touchdown is rated - hard, severe, gear-up or accident. A crash destroys what a crash destroys, drains the fluids and grounds the aircraft (AOG) until you repair it part by part, all at once, or write it off.
- **Squawks:** report, defer (FAA 91.213 / EASA) and fix.
- **Inspections** by FAA or EASA rules: annual / 100 h, ARC, oil changes, lubrication, ADs and TBO, each with its last and next date.
- **Engine shop:** an engine picture for every Black Square type - every part, cylinder and turbine section opens its own window - with compression test, borescope (cylinders, or compressor, combustion, CT and PT on turbines), oil analysis, top overhaul and new cylinders.
- **Service:** oil and fuel, tyres per wheel, hydraulic and brake fluid, oxygen, battery, engine preheat, chocks and covers, ground icing, CLEAN AIRCRAFT.
- **Wear you feel:** worn cylinders burn more oil, wear, dirt and insects cost real fuel, a worn propeller shakes the engine. Insects collect low and warm, dirt on rough strips, rain washes some of it off.
- **Circuit breakers:** every breaker of the aircraft by bus. A failed part trips its breaker - the aircraft does not show it, Wrench & Wings does.
- **Speed limits** from each variant's manual: flaps, gear, Vne, Vno and Vmc, from a line in the flight up to a failed flap motor.
- **Cockpit state (every Black Square aircraft, on by default):** switches, knobs, levers, breakers, lights, radios, chocks and covers, fuel and payload are saved when you shut down (engines off, battery off, parking brake set) and set again at the next load. Black Square's own State Saving is turned off, so only one brings the cockpit back.
- **Parking position:** park with the engines off and the parking brake set, and the aircraft is put back on that spot at the next load at the same airport.
- **Loading window:** while the aircraft is recognised, its logbook loaded, it is moved back to its spot and the cockpit restored, a progress window shows each step - on the EFB and in the browser.
- **Your own name per aircraft (ATC-REGID):** call an airframe D-HAM and Wrench & Wings shows D-HAM everywhere.
- **Work orders** in instant, fast or realistic time, with a quote for every job, invoices and a monthly statement per airframe.
- **On the EFB tablet** in the sim, and on your phone, tablet or browser.
- Units: US, metric or both.

| | |
|---|---|
| ![Engine](docs/images/03-engines.png) | ![Part](docs/images/04-part.png) |
| ![Maintenance](docs/images/05-maintenance.png) | ![Service](docs/images/06-service.png) |
| ![Wheel](docs/images/09-wheel.png) | ![Invoices](docs/images/10-fleet-invoices.png) |

## Requirements

- Microsoft Flight Simulator 2024 (Microsoft Store or Steam)
- Windows 10 or 11 (for the logbook, phone, tablet and browser: BusTie-Link, installed by the setup)
- At least one supported Black Square aircraft: Baron 58 / 58P / 58TC, Bonanza A36 / A36TC / B36TP, Grand Duke, B60 Duke, Turbine Duke, Commander 114 / 114TC, Caravan (wheels, cargo pod, amphibian, Super Cargomaster), TBM 850

## Installation

1. Download `AirworthyGA-Setup.exe` from [Releases](../../releases/latest).
2. Close the sim, run the setup and pick your Community folder. It also installs BusTie-Link if needed (this release includes BusTie-Link 1.2.12). An older AirworthyGA or Wrench & Wings GA is updated, your logbook stays.
3. Start the sim, load a supported aircraft and open Wrench & Wings GA on the EFB tablet.

## Phone, tablet and browser

Scan the QR code in the BusTie-Link window with your phone or tablet (same Wi-Fi) and open Wrench & Wings GA there. Add it to the home screen for a full-screen app. More about BusTie-Link: [github.com/dashibo/BusTie-Link-releases](https://github.com/dashibo/BusTie-Link-releases).

## Updates

BusTie-Link checks for updates (you decide when to install). A new version shows as a banner in Wrench & Wings, with a bell on SETTINGS. Changes: [CHANGELOG](CHANGELOG.md).

## Feedback and bug reports

Found a bug? SETTINGS > SEND A BUG REPORT sends what is needed to find it, with a report number for you - or open an [issue](../../issues) with a short description of what happened.

**What a bug report sends** (only when you tap SEND): the log of the last minutes and the log files of today and yesterday, what BusTie-Link shows now (aircraft, loading, cockpit state, failures), the versions of Wrench & Wings, BusTie-Link, the sim and Windows, your settings, and your description and e-mail if you give them. Your Windows user name, computer name, network addresses and access data are removed. It goes to the developer's report service (Cloudflare, mail via Resend), is kept 90 days and only used to find and fix the bug.

## Support

Freeware by kobiwaldi. If you like it: [ko-fi.com/devnull53891](https://ko-fi.com/devnull53891)

## Disclaimer

Not affiliated with Microsoft, Asobo, Black Square or Just Flight. Use at your own risk; for flight simulation only.
