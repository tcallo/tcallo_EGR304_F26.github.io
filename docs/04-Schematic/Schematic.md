# Schematic

**Team 102 – Project Aurora** · Taylor Callo · Member C: Reminder & Alerts (Hub)

## Overview

This is the final schematic for my Reminder & Alerts hub board. My main subsystem is the **LM386 speaker amplifier** (bottom middle). The board also drives a bright red alert LED through an AO3400A MOSFET, has three status LEDs and two user buttons, and connects to the Weight, Cap/Lid and Environment boards over three 2x4 ribbon connectors (pin 8 = GND). The MCP7940N real-time clock (bottom right) is a **stretch goal**: it is in the schematic and on the PCB, but it is not populated.

[![Hub subsystem schematic](TC_Hub_Schematic.png)](TC_Hub_Schematic.png)

**Figure 1:** Final subsystem schematic for the Reminder & Alerts hub board. Click the image to enlarge it.

## How the Schematic Works

| Section | What it does |
|---|---|
| **Power Input** | The 9 V adapter plugs into J4. F1 (1 A fuse) protects against shorts and D1 (1N5819) blocks a backwards adapter. U1 (L7805CV, with heatsink HS1) makes the 5 V rail. C1 and C2 keep the regulator stable. TP1 and TP2 let me measure 9 V and 5 V. |
| **USB / VIN Protection** | Jumper JP1 connects the 5 V rail to the Nano's VBUS through D2. The diode stops the USB cable and the 5 V rail from fighting each other when both are plugged in. |
| **Microcontroller** | U2 is the PIC18F57Q43 Curiosity Nano. It makes the 3.3 V rail for the logic and runs all the firmware. C4 filters the 3.3 V rail. |
| **Buttons + LEDs** | SW1 (Take Dose), SW2 (Set / Mode) and SW3 (Debug) each have a 10 kΩ pull-up, a 1 kΩ resistor and a 1 µF capacitor that debounce the press in hardware. The Ready, Taken and Error LEDs (D3–D5) and the debug LED (D6) each have a 330 Ω resistor to limit current. |
| **Actuators: Speaker Amp (main subsystem)** | The PIC sends a square-wave tone (1 kHz or 2 kHz) on SPK_PWM. R11/R12 divide the 3.3 V signal down so the LM386 (gain 20) doesn't clip. C12 (220 µF) blocks DC from the speaker, R13 + C11 (Zobel network) keep the amp stable, D8/D9 clamp spikes, and C8/C9/C10 filter the amp's supply and bias. The speaker plugs into J8. |
| **Actuators: Alert LED** | ALERT_GATE turns on Q1 (AO3400A), which sinks current through D7 and R16 (150 Ω, about 20 mA) from the 5 V rail. R14 slows the gate edge and R15 keeps the LED off while the PIC is starting up. |
| **Ribbon Connectors + ADC Filters** | J1, J2 and J3 carry the signals to and from the three sensor boards. The two analog signals (WEIGHT_LEVEL and TEMP_LEVEL) pass through 1 kΩ / 0.1 µF low-pass filters before the PIC's ADC. |
| **UART + Expansion** | J5 and J6 are UART headers for debugging. J7 brings spare pins and 3.3 V out for later add-ons. |
| **Test Points** | TP3–TP6 are for 3.3 V, GND, the speaker tone and the alert gate, so I can probe them with a scope. |
| **Real-Time Clock (stretch goal)** | U4 (MCP7940N) with crystal Y1, load capacitors C14/C15, pull-ups R17–R19 and a CR2032 backup battery. Not populated in the final build. |

## How It Meets User Needs and Product Requirements

| Requirement | How the schematic meets it |
|---|---|
| **UX2** sound and light reminders | LM386 + speaker for sound, high-brightness LED + MOSFET for light |
| **UX1 / UX4** show ready and errors | Ready, Taken and Error LEDs |
| **UX3** 2 actions or fewer | One Take Dose button acknowledges the reminder |
| **SW5** weight sensing | Set / Mode button sends a debounced tare request to the Weight board |
| **SW5, SW6, SW7** react to the sensor boards | Ribbon connectors J1–J3 bring every sensor signal to the PIC |
| **M1** connections stay connected | Shrouded, keyed 2x4 box headers for the ribbon cables |
| **M4** basic functional check | Test points on every power rail and on the two actuator signals |
| **SF5** safe power | Fuse, reverse-polarity diode, and a regulator heatsink |

## Resources

- Schematic PDF: [TC_Hub_Schematic.pdf](TC_Hub_Schematic.pdf)
- KiCad schematic project (schematic and custom symbol library): [TC_Hub_Schematic_KiCad.zip](TC_Hub_Schematic_KiCad.zip)
- The full KiCad project with the PCB is on the [PCB Design](../06-PCB-Design/PCB-Design.md) page.
