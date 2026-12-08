---
title: Resources
---

# Resources

**Team 102 – Project Aurora** · Taylor Callo · Member C: Reminder & Alerts (Hub)

## Code

My final MPLAB X project for the PIC18F57Q43 Curiosity Nano (XC8 compiler, MCC for the clock and pins): [TC_Hub_Firmware.zip](TC_Hub_Firmware.zip)

All of the hub logic is in `main.c`. The PIC runs one main loop every 10 ms and counts seconds from those ticks, since the real-time clock is a stretch goal.

### How the firmware works

| State | What the hub does | How it leaves the state |
|---|---|---|
| **Idle** | Debug LED blinks as a heartbeat | After the dose interval (60 s for the demo), or when Take Dose (SW1) is pressed |
| **Dose Due** | Ready LED and alert LED on, DOSE_READY sent to the Cap/Lid board, 1 kHz reminder beep every 5 s through the LM386 | The Weight board reports DOSE_REMOVED, or SW1 is pressed. Plays a 2 kHz "OK" chirp |
| **Taken** | Taken LED on for 5 s | Goes back to Idle |
| **Fault** (any state) | Alert LED flashes at 2 Hz and a warning chirp plays every 3 s | Clears when WEIGHT_FAULT or LID_FAULT goes away (heartbeat checking can be turned on with `CHECK_HEARTBEATS`) |

### Other functions

- **Set / Mode (SW2):** sends a 200 ms TARE_REQ pulse to the Weight board so it can re-zero the scale.
- **Ribbon test (hold SW3):** toggles the hub's outputs at 2 Hz and lights the LEDs from the teammates' inputs, so all three ribbon cables can be checked at once.
- **ADC:** reads WEIGHT_LEVEL (RA0) and TEMP_LEVEL (RA1) once per second (12-bit, 0–3.3 V).
- **Team integration:** in the build used for the demo, the Error LED shows the Environment board's TEMP_ALERT signal and the blue LED shows the signal from the Weight board on J1 pin 1.
- **Settings:** the dose interval, reminder period, input polarity and heartbeat checking are `#define` values at the top of `main.c`.

## 3D-Printed Parts

My hub subsystem does not have any 3D-printed parts, so there are no CAD files for this section.

## Design Files

| File | Page |
|---|---|
| [Block diagram source (draw.io + PNG)](../01-Block-Diagram/TC_Block_Diagram_Source.zip) | [Block Diagram](../01-Block-Diagram/Block-Diagram.md) |
| [BOM spreadsheet](../03-BOM/TC_Hub_BOM.csv) | [Bill of Materials](../03-BOM/BOM.md) |
| [Schematic PDF](../04-Schematic/TC_Hub_Schematic.pdf) · [KiCad schematic project](../04-Schematic/TC_Hub_Schematic_KiCad.zip) | [Schematic](../04-Schematic/Schematic.md) |
| [KiCad project (as built)](../06-PCB-Design/TC_Hub_KiCad_Project.zip) · [Gerbers](../06-PCB-Design/TC_Hub_Gerbers.zip) · [PCB layout PDF](../06-PCB-Design/TC_Hub_PCB_Layout.pdf) | [PCB Design](../06-PCB-Design/PCB-Design.md) |
