---
title: "Custom Drone Flight controller"
author: "Chase D"
description: "Im building a custom Flight controller with multiple servo ports, in the hopes i can build a cool useful drone that can drop/ pick stuff up, and maybe scan for potholes automatically and report them cause winnipeg has SOOOO many potholes its awful."
created_at: "2026-09-14"
---


<!--
Notes for me:
- My Forge journal text got wiped in a database incident. The September entries below are rebuilt from the entry list
  (titles, dates, hours). Where the text was lost I wrote a short "what I think I did" summary.
- TODO before syncing: rewrite the lost-entry summaries and the December entries in my own words (Forge rejects
  AI-written journals), fill in the December hours. The Sep 17 screenshots are linked from Forge's own export.
-->

**About the September design:** before I started getting help from Claude, I was building my own flight controller in KiCad. The parts I had picked and wired up were an STM32F722 microcontroller, an ICM-45686 IMU, a BMP580 barometer, an LMR51430 buck converter, a TPS63070 buck-boost, a BQ25798 battery charger, a DRV8323H motor driver, a 25 MHz and a 32.768 kHz crystal, a microSD socket, a USB-C connector, ferrite beads and tactile buttons. The September entries below are about that design. In December I switched to the OmniFC-AIO board, which Claude helped me build with different parts.

# 2026-12-31: Put it on GitHub

**Total time spent: TODO (fill in, e.g. 2h 30m)**

Made this repository with the KiCad project and the JLCPCB Gerbers in fab/, and made a cover image for Forge.

# 2026-12-30: JLCPCB DFM check

**Total time spent: TODO (fill in, e.g. 2h 30m)**

Ran my Gerbers through JLCDFM. First it said it could not parse the files because of how JLC's export names them, so I renamed them. Then it flagged the annular ring, so I made the vias bigger. It is still flagged (minimum 0.07 mm) and I need to find out which holes cause it. The silkscreen warnings are cosmetic and JLC trims them.

![JLCDFM results list](images/2026-12-30-jlcdfm-list.png)

# 2026-12-30: Design review

**Total time spent: TODO (fill in, e.g. 2h 30m)**

Had the whole design reviewed. Still open: the servo power feed is a thin 0.15 mm track over a long run, the OSD chip needs a bypass capacitor, and two 100 nF capacitors should be rated 100 V. Failure: I almost missed the thin servo feed.

![inner layer 3](images/board-in3-render.png)

# 2026-12-30: Renamed the test points and cleaned up tracks

**Total time spent: TODO (fill in, e.g. 2h 30m)**

Replaced the generic TP1, TP2... names on the 61 little pads with what actually gets connected there (M1_U, S1_SIG, SWD1_CLK, BAT_P and so on). I also fixed mismatched track widths, widened the thin parts of the battery and 5 V paths, and rounded off a few right-angle corners.

![edge pads with their new names](images/edge-pads-labels-render.png)

# 2026-12-30: Fixed the last DRC error (thermal pads)

**Total time spent: TODO (fill in, e.g. 2h 30m)**

The last error was on the thermal pads of three chips (U2, U3 and U803). The little pads had no number or net, so I renumbered them to pad 9 and set them to GND. The DRC came back clean.

![one of the thermal pads with its 4 holes](images/thermal-pad-u3-render.png)

# 2026-12-20: Got the DRC errors down

**Total time spent: TODO (fill in, e.g. 2h 30m)**

Went through the DRC results again and again. By the end the board was fully routed with 0 unrouted connections and 0 errors. I also learned what the "does not match library" warnings and the schematic/PCB parity test mean.

![back of the board](images/board-bottom-render.png)

# 2026-12-14: Turned the schematic into a board and routed it

**Total time spent: TODO (fill in, e.g. 2h 30m)**

After my own September design, I switched to building this board with Claude's help. It is a 6-layer board (110 x 85 mm) in Junction, my online KiCad, and uses different parts from my September list. It is one board with the flight controller and the 4-in-1 ESC. I placed the parts, put solder pads along the edges (left and right matching) and routed most of it, with some help from Claude. I used LCSC parts so JLCPCB can build it.

![top of the board, rendered from my Gerbers](images/board-top-render.png)

# 2026-09-20: Organized

**Total time spent: 10m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: tidied up the schematic so it was easier to read, with titled boxes, labels and alignment.

# 2026-09-17: I forgot to journal :(

**Total time spent: 3h 35m**

I did the Servo output pins, two of them, then wired up everything i currently have to the STM32, which took goddamned forever. it basically required me to go through everything i had wired previously and make sure it was correct, then using split screen which made everything impossible to see, i had to reference the stmcube software and connect everything in the schematic, i also had to redo the stmcube stuff becuase some pins werent cooperation with me, and i also had to reference the tutorial, i wish i had another monitor but i dont. anyways yeah im sooo tired so imma head to bed, i have so much physics to do.

![image.png](https://cdn.hackclub.com/01a0b28b-6ce5-7a0a-aba5-5374db14cd6c/image.png)![image.png](https://cdn.hackclub.com/01a0b28b-a5c3-71f2-887b-9c3513e0a318/image.png)![image.png](https://cdn.hackclub.com/01a0b28b-e4a4-76ef-a1b9-4c9ac1247966/image.png)![image.png](https://cdn.hackclub.com/01a0b28c-2c9e-7f07-9abd-33eda2c1b60d/image.png)

# 2026-09-17: Buttons

**Total time spent: 15m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added tactile buttons for the microcontroller, probably boot and reset.

# 2026-09-17: Q13FC1350000400

**Total time spent: 5m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added a 32.768 kHz crystal (Q13FC13500004) for the microcontroller's real-time clock.

# 2026-09-17: X32252MOB4S1

**Total time spent: 10m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added a 25 MHz crystal (X322525MOB4SI) for the microcontroller's clock.

# 2026-09-17: BIG BOY CHIP TIME

**Total time spent: 25m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: placed the main STM32 microcontroller in the schematic (I think the STM32F722, a 216 MHz Cortex-M7).

# 2026-09-17: Use a weird software i dont really understand to do stuff i dont understand

**Total time spent: 1h 20m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: used STM32CubeMX, a program I didn't really understand yet, to choose which STM32 pins do what (timers for motors, SPI for the sensors).

# 2026-09-16: ICM 45686

**Total time spent: 35m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the ICM-45686, a TDK IMU (gyro and accelerometer), which the flight controller needs to know how it is tilting, and connected it to the microcontroller.

# 2026-09-16: BMP580

**Total time spent: 35m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the BMP580, a Bosch barometer, so the flight controller can measure altitude, and connected it to the microcontroller.

# 2026-09-16: LMR51430

**Total time spent: 50m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the LMR51430, a TI buck converter (36 V in, 3 A out), and wired up its inductor, capacitors and feedback resistors for the power section of my own design.

# 2026-09-16: Yaya i finished the component!

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: finished a custom component I had been making (its symbol and footprint) so I could use it in the design.

# 2026-09-16: Continued with routing stuff in the schematic

**Total time spent: 45m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: carried on wiring the schematic after the restart, connecting the blocks together.

# 2026-09-15: Ive Got The Power!

**Total time spent: 3h 35m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: worked on the power part of the schematic, getting the battery voltage down to the lower voltages the chips need. I think this is where the power chips from my parts list (the buck and buck-boost converters and the battery charger) went in.

# 2026-09-15: 3d Model Issue in Kicad

**Total time spent: 30m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: a part's 3D model wasn't showing or was sitting wrong on its footprint, so I spent a bit sorting out the model path and offset.

# 2026-09-15: I got Confused

**Total time spent: 3h 45m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: a long session on the power and motor parts. I had a bunch of stuff wired up from my parts list, but I lost track of what connected to what, so I decided to restart the wiring and do it more cleanly.

# 2026-09-15: UCHHH

**Total time spent: 45m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: a short, frustrating session fighting with KiCad. I think it was getting symbols and footprints to work and wiring the first parts, because it wasn't behaving.

# 2026-09-14: I started!

**Total time spent: 55m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: this was the first session. I read up on how flight controllers and 4-in-1 ESCs work, decided to build one board that does both, and created the KiCad project and schematic. I was mostly figuring out what blocks the board needs (MCU, motor drivers, power, sensors).
