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
  AI-written journals), check the December hours (they are estimates). The Sep 17 screenshots are linked from Forge's own export.
-->

**About the September design:** before I started getting help from Claude, I was building my own flight controller in KiCad. The parts I had picked and wired up were an STM32F722 microcontroller, an ICM-45686 IMU, a BMP580 barometer, an LMR51430 buck converter, a TPS63070 buck-boost, a BQ25798 battery charger, a DRV8323H motor driver, a 25 MHz and a 32.768 kHz crystal, a microSD socket, a USB-C connector, ferrite beads and tactile buttons. The September entries below are about that design. In December I switched to the OmniFC-AIO board, which Claude helped me build with different parts.

# 2026-12-31: Put it on GitHub

**Total time spent: 1h 30m**

Made this repository with the KiCad project and the JLCPCB Gerbers in fab/, and made a cover image for Forge.

# 2026-12-30: JLCPCB DFM check

**Total time spent: 2h 30m**

Ran my Gerbers through JLCDFM. First it said it could not parse the files because of how JLC's export names them, so I renamed them. Then it flagged the annular ring, so I made the vias bigger. It is still flagged (minimum 0.07 mm) and I need to find out which holes cause it. The silkscreen warnings are cosmetic and JLC trims them.

![JLCDFM results list](images/2026-12-30-jlcdfm-list.png)

# 2026-12-30: Design review

**Total time spent: 45m**

Had the whole design reviewed. Still open: the servo power feed is a thin 0.15 mm track over a long run, the OSD chip needs a bypass capacitor, and two 100 nF capacitors should be rated 100 V. Failure: I almost missed the thin servo feed.

![inner layer 3](images/board-in3-render.png)

# 2026-12-30: Renamed the test points and cleaned up tracks

**Total time spent: 1h**

Replaced the generic TP1, TP2... names on the 61 little pads with what actually gets connected there (M1_U, S1_SIG, SWD1_CLK, BAT_P and so on). I also fixed mismatched track widths, widened the thin parts of the battery and 5 V paths, and rounded off a few right-angle corners.

![edge pads with their new names](images/edge-pads-labels-render.png)

# 2026-12-30: Fixed the last DRC error (thermal pads)

**Total time spent: 1h**

The last error was on the thermal pads of three chips (U2, U3 and U803). The little pads had no number or net, so I renumbered them to pad 9 and set them to GND. The DRC came back clean.

![one of the thermal pads with its 4 holes](images/thermal-pad-u3-render.png)

# 2026-12-20: Got the DRC errors down

**Total time spent: 4h**

Went through the DRC results again and again. By the end the board was fully routed with 0 unrouted connections and 0 errors. I also learned what the "does not match library" warnings and the schematic/PCB parity test mean.

![back of the board](images/board-bottom-render.png)

# 2026-12-14: Turned the schematic into a board and routed it

**Total time spent: 5h**

After my own September design, I switched to building this board with Claude's help. It is a 6-layer board (110 x 85 mm) in Junction, my online KiCad, and uses different parts from my September list. It is one board with the flight controller and the 4-in-1 ESC. I placed the parts, put solder pads along the edges (left and right matching) and routed most of it, with some help from Claude. I used LCSC parts so JLCPCB can build it.

![top of the board, rendered from my Gerbers](images/board-top-render.png)

# 2026-09-20: Organized

**Total time spent: 10m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: tidied up the schematic so it was easier to read, with titled boxes, labels and alignment. Maybe around the USB-C connector and microSD socket. I like having each block in its own labelled box so it is easier to find things and debug later. It was a short session, but it makes the whole schematic easier to read.

# 2026-09-17: I forgot to journal :(

**Total time spent: 3h 35m**

I did the Servo output pins, two of them, then wired up everything i currently have to the STM32, which took goddamned forever. it basically required me to go through everything i had wired previously and make sure it was correct, then using split screen which made everything impossible to see, i had to reference the stmcube software and connect everything in the schematic, i also had to redo the stmcube stuff becuase some pins werent cooperation with me, and i also had to reference the tutorial, i wish i had another monitor but i dont. anyways yeah im sooo tired so imma head to bed, i have so much physics to do.

![image.png](https://cdn.hackclub.com/01a0b28b-6ce5-7a0a-aba5-5374db14cd6c/image.png)![image.png](https://cdn.hackclub.com/01a0b28b-a5c3-71f2-887b-9c3513e0a318/image.png)![image.png](https://cdn.hackclub.com/01a0b28b-e4a4-76ef-a1b9-4c9ac1247966/image.png)![image.png](https://cdn.hackclub.com/01a0b28c-2c9e-7f07-9abd-33eda2c1b60d/image.png)

# 2026-09-17: Buttons

**Total time spent: 15m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the tactile buttons (TS-1088) for the microcontroller, probably boot and reset, and wired them to the STM32F722. A boot button lets the chip enter its bootloader so I can load firmware over USB, and a reset button restarts it. It was a quick session, since a button is just a switch to ground with a pull-up or pull-down resistor.

# 2026-09-17: Q13FC1350000400

**Total time spent: 5m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the 32.768 kHz crystal (Q13FC13500004) for the microcontroller's real-time clock. Maybe I wired it to the STM32F722's RTC pins. The 32.768 kHz crystal runs the real-time clock, which keeps time even when the main clock is off. Like the other crystal, it needs load capacitors, which I think I added.

# 2026-09-17: X32252MOB4S1

**Total time spent: 10m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the 25 MHz crystal (X322525MOB4SI) for the microcontroller's clock. Maybe I wired it to the STM32F722's oscillator pins. A crystal gives the microcontroller a steady clock, and it needs two small load capacitors to oscillate at the right frequency. I probably looked up the load capacitance in the datasheet to pick them.

# 2026-09-17: BIG BOY CHIP TIME

**Total time spent: 25m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: placed the main STM32 microcontroller (the STM32F722) in the schematic. Maybe I also placed the USB-C connector next to it. It is a big chip with many pins, so it took a while to place and label them all. I think I started by connecting its power pins and leaving the rest for later.

# 2026-09-17: Use a weird software i dont really understand to do stuff i dont understand

**Total time spent: 1h 20m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: used STM32CubeMX to choose which STM32F722 pins do what. Maybe that included the pins for the 25 MHz crystal and the USB-C connector. CubeMX lets you click a pin and choose its function, then it checks for conflicts, which I found confusing at first. I probably followed a tutorial to understand what the pin settings meant.

# 2026-09-16: ICM 45686

**Total time spent: 35m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the ICM-45686 IMU (gyro and accelerometer), which the flight controller needs to know how it is tilting, and connected it to the microcontroller. Maybe I also added a ferrite bead for its power. The IMU also talks to the microcontroller over SPI or I2C, and I probably connected the interrupt pin as well. This part matters a lot for flight, because the controller uses it to keep the drone level.

# 2026-09-16: BMP580

**Total time spent: 35m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the BMP580 barometer so the flight controller can measure altitude, and connected it to the microcontroller. Maybe I also added a ferrite bead on its supply. It is a tiny pressure sensor that talks to the microcontroller over a digital bus (I2C or SPI), and the pressure reading gives the altitude. I think I added the small decoupling capacitor next to its power pin as the datasheet says.

# 2026-09-16: LMR51430

**Total time spent: 50m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: added the LMR51430 buck converter (36 V in, 3 A out) and wired up its inductor, capacitors and feedback resistors. Maybe I also added a ferrite bead on its output. A buck converter needs the right inductor, input and output capacitors and a feedback divider to set the output voltage, so I had to read the datasheet carefully. I think I used the datasheet's example circuit as a guide.

# 2026-09-16: Yaya i finished the component!

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: finished adding one more of my LCSC parts to the design (I only used LCSC parts, no custom ones). Maybe the STM32F722 or the DRV8323H. Getting a part from LCSC into the schematic means checking that its symbol, footprint and pins match the datasheet. I was clearly happy to be done with it, since I wrote a celebratory title.

# 2026-09-16: Continued with routing stuff in the schematic

**Total time spent: 45m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: carried on wiring the schematic after the restart, maybe the DRV8323H motor driver and its ferrite beads, connecting the blocks together. After restarting, I was reconnecting things in a cleaner order and checking each connection as I went. It was a shorter session, mostly steady wiring, not new parts.

# 2026-09-15: Ive Got The Power!

**Total time spent: 3h 35m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: worked on the power section, getting the battery voltage down to the voltages the chips need. I think this is where the TPS63070 buck-boost and the BQ25798 battery charger went in. The board runs from a battery, so the battery voltage has to be regulated down to a few lower voltages for the chips, which took a lot of thinking. This was a long session, which fits the number of connections and capacitors a power section needs.

# 2026-09-15: 3d Model Issue in Kicad

**Total time spent: 30m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: a part's 3D model wasn't showing or sat wrong on its footprint, maybe the BQ25798 charger or the USB-C connector, so I spent a bit fixing it. I think the model was missing or tilted, so I checked the model path and rotation in the footprint settings. It doesn't affect the circuit, but I wanted the 3D view to match the real part.

# 2026-09-15: I got Confused

**Total time spent: 3h 45m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: a long session on the power and motor parts. I had a bunch of stuff wired up from my parts list, maybe the DRV8323H motor driver and the NVMFS5C628NL MOSFETs, but I lost track of what connected to what, so I restarted the wiring and did it more cleanly. The motor driver and MOSFETs have a lot of pins that need to connect in the right order, which is easy to mix up. Restarting felt like a setback, but I think it helped me understand what each part was actually doing.

# 2026-09-15: UCHHH

**Total time spent: 45m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: a short, frustrating session fighting with KiCad. Maybe I was wiring the microSD socket and a ferrite bead and it wasn't behaving. The title makes me think it was mostly small annoying problems like pins not lining up or a symbol not matching its footprint. I think I got through it, but it didn't feel like much progress.

# 2026-09-14: I started!

**Total time spent: 55m**

*(Text lost in the Forge database incident.)*

Reconstructed from my entry list, not exact: first session. I read up on how flight controllers work and set up the KiCad project. Maybe I placed the STM32F722 and the USB-C connector to get started. I wanted one board that could drive several servos and carry sensors, so I was figuring out which blocks it needed before drawing anything. I probably spent most of this session on picking parts and getting comfortable with KiCad.
