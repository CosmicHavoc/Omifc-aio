---
title: "OmniFC-AIO"
author: "CosmicengineerC"
description: "All-in-one flight controller and 4-in-1 ESC (4-6S, 6-layer, 110 x 85 mm) for drones and planes"
created_at: "2026-09-14"
---

<!--
Notes for me:
- My Forge journal text got wiped in a database incident. The September entries below are rebuilt from the entry list
  (titles, dates, hours). Where the text was lost I wrote a short "what I think I did" summary.
- TODO before syncing: rewrite the lost-entry summaries and the December entries in my own words (Forge rejects
  AI-written journals), fill in the December hours, and add a screenshot to each September entry if I have one.
-->

**About the September design:** before I started getting help from Claude, I was building my own flight controller in KiCad. The parts I had picked and wired up were an STM32F722 microcontroller, an ICM-45686 IMU, a BMP580 barometer, an LMR51430 buck converter, a TPS63070 buck-boost, a BQ25798 battery charger, a DRV8323H motor driver, a 25 MHz and a 32.768 kHz crystal, a microSD socket, a USB-C connector, ferrite beads and tactile buttons. The September entries below are about that design. In December I switched to the OmniFC-AIO board, which Claude helped me build with different parts.

# September 14: I started!

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: this was the first session. I read up on how flight controllers and 4-in-1 ESCs work, decided to build one board that does both, and created the KiCad project and schematic. I was mostly figuring out what blocks the board needs (MCU, motor drivers, power, sensors).

**Total time spent: 0.92 hours**

# September 15: UCHHH

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: a short, frustrating session fighting with KiCad. I think it was getting symbols and footprints to work and wiring the first parts, because it wasn't behaving.

**Total time spent: 0.75 hours**

# September 15: I got Confused

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: a long session on the power and motor parts. I had a bunch of stuff wired up from my parts list, but I lost track of what connected to what, so I decided to restart the wiring and do it more cleanly.

**Total time spent: 3.75 hours**

# September 15: 3D model issue in KiCad

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: a part's 3D model wasn't showing or was sitting wrong on its footprint, so I spent a bit sorting out the model path and offset.

**Total time spent: 0.5 hours**

# September 15: I've got the power!

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: worked on the power part of the schematic, getting the battery voltage down to the lower voltages the chips need. I think this is where the power chips from my parts list (the buck and buck-boost converters and the battery charger) went in.

**Total time spent: 3.58 hours**

# September 16: Continued with routing stuff in the schematic

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: carried on wiring the schematic after the restart, connecting the blocks together.

**Total time spent: 0.75 hours**

# September 16: Finished the component!

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: finished a custom component I had been making (its symbol and footprint) so I could use it in the design.

**Total time spent: 0 hours**

# September 16: LMR51430

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the LMR51430, a TI buck converter (36 V in, 3 A out), and wired up its inductor, capacitors and feedback resistors for the power section of my own design.

**Total time spent: 0.83 hours**

# September 16: BMP580

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the BMP580, a Bosch barometer, so the flight controller can measure altitude, and connected it to the microcontroller.

**Total time spent: 0.58 hours**

# September 16: ICM-45686

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the ICM-45686, a TDK IMU (gyro and accelerometer), which the flight controller needs to know how it is tilting, and connected it to the microcontroller.

**Total time spent: 0.58 hours**

# September 17: STM32CubeMX

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: used STM32CubeMX, a program I didn't really understand yet, to choose which STM32 pins do what (timers for motors, SPI for the sensors).

**Total time spent: 1.33 hours**

# September 17: Big boy chip time

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: placed the main STM32 microcontroller in the schematic (I think the STM32F722, a 216 MHz Cortex-M7).

**Total time spent: 0.42 hours**

# September 17: X32252MOB4S1

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added a 25 MHz crystal (X322525MOB4SI) for the microcontroller's clock.

**Total time spent: 0.17 hours**

# September 17: Q13FC1350000400

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added a 32.768 kHz crystal (Q13FC13500004) for the microcontroller's real-time clock.

**Total time spent: 0.08 hours**

# September 17: Buttons

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added tactile buttons for the microcontroller, probably boot and reset.

**Total time spent: 0.25 hours**

# September 17: I forgot to journal :(

I did the Servo output pins, two of them, then wired up everything i currently have to the STM32, which took goddamned forever. it basically required me to go through everything i had wired previously and make sure it was correct, then using split screen which made everything impossible to see, i had to reference the stmcube software and connect everything in the schematic, i also had to redo the stmcube stuff becuase some pins werent cooperation with me, and i also had to reference the tutorial, i wish i had another monitor but i dont. anyways yeah im sooo tired so imma head to bed, i have so much physics to do.

*(The screenshots on this entry were lost too.)*

**Total time spent: 3.58 hours**

# September 20: Organized

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: tidied up the schematic so it was easier to read, with titled boxes, labels and alignment.

**Total time spent: 0.17 hours**

# December 14-17: Turned the schematic into a board and routed it

After my own September design, I switched to building this board with Claude's help. It is a 6-layer board (110 x 85 mm) in Junction, my online KiCad, and uses different parts from my September list. It is one board with the flight controller and the 4-in-1 ESC. I placed the parts, put solder pads along the edges (left and right matching) and routed most of it, with some help from Claude. I used LCSC parts so JLCPCB can build it.

![top of the board, rendered from my Gerbers](images/board-top-render.png)

**Total time spent: TODO hours (fill in)**

# December 20-27: Got the DRC errors down

Went through the DRC results again and again. By the end the board was fully routed with 0 unrouted connections and 0 errors. I also learned what the "does not match library" warnings and the schematic/PCB parity test mean.

![back of the board](images/board-bottom-render.png)

**Total time spent: TODO hours (fill in)**

# December 30: Fixed the last DRC error (thermal pads)

The last error was on the thermal pads of three chips (U2, U3 and U803). The little pads had no number or net, so I renumbered them to pad 9 and set them to GND. The DRC came back clean.

![one of the thermal pads with its 4 holes](images/thermal-pad-u3-render.png)

**Total time spent: TODO hours (fill in)**

# December 30: Renamed the test points and cleaned up tracks

Replaced the generic TP1, TP2... names on the 61 little pads with what actually gets connected there (M1_U, S1_SIG, SWD1_CLK, BAT_P and so on). I also fixed mismatched track widths, widened the thin parts of the battery and 5 V paths, and rounded off a few right-angle corners.

![edge pads with their new names](images/edge-pads-labels-render.png)

**Total time spent: TODO hours (fill in)**

# December 30: Design review

Had the whole design reviewed. Still open: the servo power feed is a thin 0.15 mm track over a long run, the OSD chip needs a bypass capacitor, and two 100 nF capacitors should be rated 100 V. Failure: I almost missed the thin servo feed.

![inner layer 3](images/board-in3-render.png)

**Total time spent: TODO hours (fill in)**

# December 30-31: JLCPCB DFM check

Ran my Gerbers through JLCDFM. First it said it could not parse the files because of how JLC's export names them, so I renamed them. Then it flagged the annular ring, so I made the vias bigger. It is still flagged (minimum 0.07 mm) and I need to find out which holes cause it. The silkscreen warnings are cosmetic and JLC trims them.

![JLCDFM results list](images/2026-12-30-jlcdfm-list.png)

**Total time spent: TODO hours (fill in)**

# December 31: Put it on GitHub

Made this repository with the KiCad project and the JLCPCB Gerbers in fab/, and made a cover image for Forge.

**Total time spent: TODO hours (fill in)**
