# PCB Design

**Team 102 – Project Aurora** · Taylor Callo · Member C: Reminder & Alerts (Hub)

## Overview

This is the final printed circuit board for my Reminder & Alerts hub board, designed in KiCad from my [final schematic](../04-Schematic/Schematic.md). The board is 2 layers (top and bottom copper), 100 mm x 100 mm, with a ground pour on both sides. The board was fabricated with solder mask and silkscreen, then hand-soldered. Every part is through-hole except the AO3400A MOSFET (SOT-23). Custom footprints are in my `TC_Footprints` library, and my initials are on the top copper layer. The design passes KiCad's Design Rules Check with 0 errors.

## Final PCB Design (KiCad)

[![PCB top layer](TC_Hub_PCB_Top.png)](TC_Hub_PCB_Top.png)

**Figure 1:** Front (top copper) of the final PCB design in KiCad. Click the image to enlarge it.

[![PCB bottom layer](TC_Hub_PCB_Bottom.png)](TC_Hub_PCB_Bottom.png)

**Figure 2:** Back (bottom copper) of the final PCB design in KiCad. Click the image to enlarge it.

## Raw PCB (Before Population)

[![Raw PCB front](TC_Hub_PCB_Raw_Front.jpg){ width="340" }](TC_Hub_PCB_Raw_Front.jpg)
[![Raw PCB back](TC_Hub_PCB_Raw_Back.jpg){ width="340" }](TC_Hub_PCB_Raw_Back.jpg)

**Figure 3:** The bare board before any parts were soldered, front (left) and back (right).

## Finished PCB (After Soldering and Testing)

[![Finished PCB front](TC_Hub_PCB_Assembled_Front.jpg){ width="340" }](TC_Hub_PCB_Assembled_Front.jpg)
[![Finished PCB back](TC_Hub_PCB_Assembled_Back.jpg){ width="340" }](TC_Hub_PCB_Assembled_Back.jpg)

**Figure 4:** The finished board after soldering and testing, front (left) and back (right), with the speaker and two ribbon cables connected. The real-time clock section (BT1, Y1, U4, C13–C15, R17–R19) is left unpopulated because it is a stretch goal.

## What I Learned From the Built Board

| Finding | What I did |
|---|---|
| The Curiosity Nano footprint on the fabricated board has its two pin rows about 17.8 mm apart, but the real Nano's rows are 15.24 mm (0.6 in) apart, so the Nano can't plug straight into U2 | The Nano is connected beside the board for testing (see Figure 4). I corrected the footprint to 15.24 mm in the final KiCad files below, and it is the first change on my [Hardware V2.0](../07-Hardware-V2/Hardware-V2.md) page |
| Everything else (power input, LM386 amplifier, alert LED, buttons, status LEDs, ribbon connectors) fit and soldered as designed | No change needed |
| The board has a lot of empty space, especially around the unpopulated clock | Listed as a size reduction in Hardware V2.0 |

## Resources

- PCB layout (top and bottom) as a PDF: [TC_Hub_PCB_Layout.pdf](TC_Hub_PCB_Layout.pdf)
- Final KiCad project with the corrected Nano footprint, including custom symbol and footprint libraries: [TC_Hub_KiCad_Project.zip](TC_Hub_KiCad_Project.zip)
- Gerber and drill files submitted for this assignment: [TC_Hub_Gerbers.zip](TC_Hub_Gerbers.zip)
