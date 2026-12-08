---
title: Hardware V2.0
---

# Hardware V2.0

**Team 102 – Project Aurora** · Taylor Callo · Member C: Reminder & Alerts (Hub)

My hub board works, but building and testing it showed several things I would change in a second version. The changes are listed from most to least important. Each one points to the part of the schematic below that it would change.

[![Version 1.0 hub schematic](TC_Hub_Schematic.png)](TC_Hub_Schematic.png)

**Figure 1:** Version 1.0 schematic of the hub board. The sections named below (Power Input, Actuators, Real-Time Clock, and so on) are the blue boxes in this schematic.

## 1. Fix the Curiosity Nano Footprint (Microcontroller section)

The most important fix is U2. On the board I built, the Nano footprint's two pin rows are about 17.8 mm apart, but the real Curiosity Nano's rows are 15.24 mm (0.6 in) apart. Because of that, the Nano can't plug straight into the board and has to be connected beside it, which means every signal to the PIC depends on a temporary connection. I have already corrected the footprint in my KiCad files. Version 2.0 would be fabricated with the fixed footprint and female headers, so the Nano plugs straight in and can still be removed. Before ordering, I would print the layout 1:1 and lay the real Nano on it to check the fit.

## 2. Add a Display (Microcontroller / Real-Time Clock sections)

Our team requirement **UX1** says the device must clearly show the current time and whether medication is ready. Version 1.0 only has three status LEDs, so it can show "ready" but it can't show the time or which dose is next. In Version 2.0 I would add a small I²C OLED or character LCD. It can share the I²C bus (RC3/RC4) and pull-up resistors R17/R18 that are already on the board for the real-time clock, so it only needs a 4-pin header. This would also make setting dose times with the Set / Mode button much easier, since the user could see what they are changing.

## 3. Make the Real-Time Clock Part of the Main Design (Real-Time Clock section)

In Version 1.0 the MCP7940N is a stretch goal and is not populated, so the PIC counts time in a 10 ms software loop. If the adapter is unplugged, the time is lost and has to be set again. That fails requirement **SW4** (schedule kept after power off) and makes **SW1** (±1 minute accuracy) harder over long periods. Version 2.0 would populate U4, Y1 and the CR2032 battery and use the RTC's alarm output (RB2) to wake the PIC. I would also fix the battery holder footprint: the board uses a Keystone 103 footprint, but the part I ordered is a Keystone 1066, so the footprint should match the part being bought.

## 4. Replace the Linear Regulator With a Switching Regulator (Power Input section)

My [power budget](../05-Power-Budget/Power-Budget.md) showed that the L7805CV turns about 2.1 W into heat at full load (9 V in, 5 V out, 0.51 A), so it needs heatsink HS1 to stay under 125 °C. A drop-in switching regulator like the RECOM R-78E5.0-1.0 has the same 3-pin layout but is about 92% efficient. It would remove almost all of that heat, so the heatsink could go away, and the board would use less power while waiting between doses. The course required a linear regulator for Version 1.0, so this change only makes sense for a product version.

## 5. Improve the Speaker Amplifier (Actuators: Speaker Amp section)

The LM386 works, but it has two weaknesses:

- **Tone and volume.** The firmware makes the beep by toggling RC2 in a delay loop, so it is a harsh square wave, the volume is fixed, and the PIC can't do anything else while it beeps. Using the PWM peripheral (CCP + TMR2) would free up the PIC and let the duty cycle set the volume, which meets requirement **C3**. Adding a simple RC low-pass filter after R11, or using the PIC's built-in DAC, would make a smoother tone that is easier on older users' ears.
- **Efficiency.** The LM386 is a class-AB amplifier and can draw up to 258 mA, the biggest load on my 5 V rail. A class-D amplifier such as the PAM8302A is louder (up to 2.5 W) and up to 88% efficient. It is surface-mount, but now that I have soldered the SOT-23 MOSFET, I would be comfortable with one more small surface-mount part.

## 6. Make the Board Smaller and Easier to Assemble (whole board)

The Version 1.0 board is 100 mm × 100 mm with a lot of empty space, which is too big for the hub's case. With the layout experience I have now, the same circuit could fit on about 80 mm × 60 mm. I would also:

- Use a **keyed 2-pin connector** (like a JST-XH) for the speaker instead of plain header J8, so it can't be plugged in backwards or shake loose (requirement **M1**).
- Add **mounting holes in all four corners** so the board can be screwed into the enclosure.
- Put **labels on the silkscreen** for every connector and test point, so testing and the M4 functional check are faster.

## Summary

| Change | Schematic section | Requirement it improves |
|---|---|---|
| Fix the Nano footprint (15.24 mm rows) and use female headers | Microcontroller | M1, M4 |
| Add an I²C display | Microcontroller / RTC | UX1, C1, C2 |
| Populate the real-time clock, fix the battery holder footprint | Real-Time Clock | SW1, SW4 |
| Switching regulator instead of the L7805CV | Power Input | M4, lower heat and power |
| PWM tone with volume control, filtered tone or class-D amplifier | Actuators: Speaker Amp | UX2, C3 |
| Smaller board, keyed speaker connector, mounting holes | Whole board | M1, M4 |
