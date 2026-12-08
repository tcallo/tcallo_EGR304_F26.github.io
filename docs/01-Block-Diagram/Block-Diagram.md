---
title: Block Diagram
---

# Block Diagram

**Team 102 – Project Aurora** · Taylor Callo · Member C: Reminder & Alerts (Hub)

My board is the hub of our system. It keeps the dose schedule, gives sound and light reminders, and talks to the three sensing boards (Weight, Cap / Lid, Storage Environment) over three 8-pin ribbon cables. My main subsystem is the **LM386 audio amplifier and speaker**. The battery-backed real-time clock is a **stretch goal**: it has a footprint on the PCB but is not populated in the final build.

![Taylor Callo block diagram](individual-block-diagram.png)

**Figure 1:** Final individual block diagram for the Reminder & Alerts hub board. Click the image to enlarge it.

**Source files:** [TC_Block_Diagram_Source.zip](TC_Block_Diagram_Source.zip) (draw.io file and PNG export)

## Updates Since the Initial Submission

| Change | Why |
|---|---|
| Filled in every part that was marked "Manufacturer / Part #" (buttons, status LEDs, alert LED, speaker) | All parts are now chosen and ordered, so the diagram shows the final design |
| Real-time clock shown in gray as a stretch goal | The audio amplifier is my graded subsystem. The clock's footprint is on the PCB, but the chip is not populated |
| Added the fuse and reverse-polarity diode to the barrel jack block, and the heatsink to the 5 V regulator | These protection and cooling parts were added to the schematic and PCB after the first submission |
| Cleaned up the regulator label and the legend | Easier to read, and the legend no longer mentions "part not chosen yet" |

## Power Supplies

| Supply | Regulated? | Max current | Source | Powers |
|---|---|---|---|---|
| 9 V | No | 1 A | 9 V wall adapter into a Same Sky PJ-102AH barrel jack | 5 V regulator input |
| 5 V | Yes | 1.5 A | STMicroelectronics L7805CV | Curiosity Nano, LM386N-1 audio amp, alert LED through the AO3400A MOSFET |
| 3.3 V | Yes | 500 mA | Curiosity Nano on-board regulator | PIC18F57Q43, buttons, status LEDs, ribbon-cable signals, real-time clock (stretch goal) |

## Major Components

| Block | Manufacturer | Part number | Notes |
|---|---|---|---|
| Microcontroller board | Microchip | PIC18F57Q43 Curiosity Nano (DM164150) | Required by the course |
| Barrel jack | Same Sky | PJ-102AH | 9 V input |
| 5 V regulator | STMicroelectronics | L7805CV | Linear regulator |
| Real-time clock (stretch goal) | Microchip | MCP7940N-I/P | I²C, coin-cell backup, alarm output; footprint only, not populated |
| Audio amplifier | Texas Instruments | LM386N-1 | Non-inverting, gain 20 |
| Speaker, 8 Ω | Same Sky | CMS-40558N-L152 | Driven by the LM386, plugs into J8 |
| N-channel MOSFET | Alpha & Omega Semiconductor | AO3400A | Switches the alert LED |
| High-brightness alert LED | Kingbright | WP7113SEC/J3 | 5 V side, switched by the MOSFET |
| Status LEDs (Ready, Taken, Error) | Kingbright | WP7113GD, WP7113QBC/D, WP7113ID | Driven from RA3–RA5 |
| Push buttons (Take Dose, Set / Mode) | TE Connectivity | 1825910-6 | Inputs on RB0 and RB1 |

## How Each Block Meets the Product Requirements

The requirement IDs are from our team's [Product Requirements](https://asu-egr304-2026-f-102.github.io/04-Product-Requirements/) page.

| Block | What it does | Requirements it helps meet |
|---|---|---|
| Audio amplifier (LM386N-1) + speaker | Plays the reminder beep loud enough to hear from another room | **UX2** sound reminder |
| High-brightness alert LED + AO3400A MOSFET | Flashes a bright red light so a user who can't hear the beep still sees the reminder | **UX2** light reminder |
| Status LEDs (Ready, Taken, Error) | Show at a glance whether a dose is ready, was taken, or something went wrong | **UX1** show medication is ready, **UX4** clearly show errors |
| Take Dose button | One press to acknowledge a reminder | **UX3** no more than 2 actions to get a dose |
| Set / Mode button | Sends a tare request to the Weight board in the current firmware; meant for setting dose times later | **SW5** (keeps the weight reading accurate); **C1**, **C2** in a later version |
| PIC18F57Q43 Curiosity Nano | Runs the dose state machine (idle, dose due, taken, fault) and decides when to remind | **SW1** start events on time, **SW3 / SF2** a dose is only marked taken once, **SW8** works with no internet |
| Real-time clock (stretch goal) | Would keep the time running on a coin cell when unplugged | **SW1**, **SW4** (time survives a power loss) |
| Ribbon cables J1–J3 | Carry DOSE_READY, DOSE_REMOVED, LID_OPEN, TEMP_ALERT and the other signals between boards | **SW5**, **SW6**, **SW7** (the hub reacts to the sensor boards), **M1** keyed connectors stay connected |
| Heartbeat inputs (HEARTBEAT_A, _B, _D) | Tell the hub that each sensor board is still alive | **UX4**, **SF4** warn the user when a board stops responding |
| 9 V jack, fuse, diode, 5 V regulator | Power the whole board safely; the fuse and diode protect against shorts and a backwards adapter | **M4** power system passes the basic check, **SF5** no exposed powered connections |

## Microcontroller Pin Use

| Pin(s) | Peripheral | Connects to | Signal |
|---|---|---|---|
| RB0 | DI | Take Dose / Acknowledge button | Digital - Parallel (3.3 V, 1 pin) |
| RB1 | DI | Set / Mode button | Digital - Parallel (3.3 V, 1 pin) |
| RC3, RC4 | I2C | Real-time clock (SCL, SDA), stretch goal | Digital - Serial (I²C, 2 pins) |
| RB2 | DI | Real-time clock alarm (MFP), stretch goal | Digital - Parallel (3.3 V, 1 pin) |
| RA3–RA5 | DO | Status LEDs | Digital - Parallel (3.3 V, 3 pins) |
| RC5 | DO | AO3400A MOSFET gate | Digital - Parallel (3.3 V, 1 pin) |
| RC2 | DO | LM386N-1 input | Digital square-wave tone (0–3.3 V, 1 pin) |
| RD0–RD4, RA0 | DI / DO / ADC | J1 → Weight board | Digital - Parallel (3.3 V, 5 pins), Analog (0–3.3 V, 1 pin) |
| RD5–RD7, RE0 | DO / DI | J2 → Cap / Lid board | Digital - Parallel (3.3 V, 4 pins) |
| RE1, RE2, RF2, RA1 | DI / ADC | J3 → Environment board | Digital - Parallel (3.3 V, 3 pins), Analog (0–3.3 V, 1 pin) |
| RC6, RC7 | UART | J6 / J5 debug UART headers (not shown on the diagram) | Digital - Serial (UART, 2 pins) |
| RF0, RF3 | DI / DO | Debug button and debug LED (not shown on the diagram) | Digital - Parallel (3.3 V, 2 pins) |

## Ribbon Cable Signals

| Cable | Pin | Signal | Direction | Hub pin |
|---|:-:|---|---|:-:|
| J1 (Weight) | 1 | DOSE_READY | Weight → Hub | RD0 |
| J1 (Weight) | 2 | DOSE_REMOVED | Weight → Hub | RD1 |
| J1 (Weight) | 3 | WEIGHT_FAULT | Weight → Hub | RD2 |
| J1 (Weight) | 4 | TARE_REQ | Hub → Weight | RD3 |
| J1 (Weight) | 5 | HEARTBEAT_A | Weight → Hub | RD4 |
| J1 (Weight) | 6 | WEIGHT_LEVEL | Weight → Hub | RA0 |
| J2 (Cap / Lid) | 1 | DOSE_READY | Hub → Cap | RD5 |
| J2 (Cap / Lid) | 2 | LID_OPEN | Cap → Hub | RD6 |
| J2 (Cap / Lid) | 3 | LID_FAULT | Cap → Hub | RD7 |
| J2 (Cap / Lid) | 5 | HEARTBEAT_B | Cap → Hub | RE0 |
| J3 (Environment) | 2 | TEMP_ALERT | Env. → Hub | RE1 |
| J3 (Environment) | 3 | LIGHT_ALERT | Env. → Hub | RE2 |
| J3 (Environment) | 5 | HEARTBEAT_D | Env. → Hub | RF2 |
| J3 (Environment) | 6 | TEMP_LEVEL | Env. → Hub | RA1 |

Pin 8 on every cable is ground, and unused pins are spare. The full cable tables are on our [team block diagram page](https://asu-egr304-2026-f-102.github.io/06-team-block-diagram/).
