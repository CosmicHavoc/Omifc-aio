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

# September 14: I started!

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I started the project here. I read up on how ESCs and flight controllers work and set up the KiCad project. I'm not too sure about the details.

**Total time spent: 55 minutes**

# September 15: UCHHH

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I was struggling with something in KiCad, probably getting parts or the first bit of the schematic to work. Not too sure.

**Total time spent: 45 minutes**

# September 15: I got Confused

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I spent a long time trying to understand the power and motor parts and wiring things up. I had a bunch of stuff wired up, but it got confusing and I ended up restarting. Not too sure on the rest.

**Total time spent: 3 hours 45 minutes**

# September 15: 3D model issue in KiCad

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I fixed a part's 3D model not showing up or sitting wrong on its footprint. Not too sure.

**Total time spent: 30 minutes**

# September 15: I've got the power!

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I worked on the power section of the schematic, getting power from the battery down to the voltages the board needs. Not too sure.

**Total time spent: 3 hours 35 minutes**

# September 16: Continued with routing stuff in the schematic

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I kept wiring the schematic after the restart. Not too sure.

**Total time spent: 45 minutes**

# September 16: Finished the component!

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I finished making one of the components I'd been building, the symbol and footprint. Not too sure.

**Total time spent: no time logged**

# September 16: LMR51430

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I added the LMR51430 buck converter and wired its parts for the power section. Not too sure.

**Total time spent: 50 minutes**

# September 16: BMP580

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I added the BMP580 barometer to the schematic. Not too sure.

**Total time spent: 35 minutes**

# September 16: ICM-45686

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I added the ICM-45686 IMU to the schematic. Not too sure.

**Total time spent: 35 minutes**

# September 17: STM32CubeMX

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I used STM32CubeMX to pick which pins on the STM32 do what. Not too sure.

**Total time spent: 1 hour 20 minutes**

# September 17: Big boy chip time

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I placed the main STM32 microcontroller in the schematic. Not too sure.

**Total time spent: 25 minutes**

# September 17: X32252MOB4S1

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I added a supporting part by its part number, maybe a crystal or timing part for the microcontroller. Not too sure.

**Total time spent: 10 minutes**

# September 17: Q13FC1350000400

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I added another part by its part number, maybe the other crystal or timing part. Not too sure.

**Total time spent: 5 minutes**

# September 17: Buttons

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I added buttons for the microcontroller, probably boot and reset. Not too sure.

**Total time spent: 15 minutes**

# September 17: I forgot to journal :(

I did the Servo output pins, two of them, then wired up everything i currently have to the STM32, which took goddamned forever. it basically required me to go through everything i had wired previously and make sure it was correct, then using split screen which made everything impossible to see, i had to reference the stmcube software and connect everything in the schematic, i also had to redo the stmcube stuff becuase some pins werent cooperation with me, and i also had to reference the tutorial, i wish i had another monitor but i dont. anyways yeah im sooo tired so imma head to bed, i have so much physics to do.

*(The screenshots on this entry were lost too.)*

**Total time spent: 3 hours 35 minutes**

# September 20: Organized

*(Text lost in the Forge database incident. This is what I think I did, but I'm not too sure.)*

I think I tidied up the schematic so it was easier to read: titled boxes, labels and alignment.

**Total time spent: 10 minutes**

# December 14-17: Turned the schematic into a board and routed it

Made the 6-layer board (110 x 85 mm) in Junction, my online KiCad. It is one board with the flight controller and the 4-in-1 ESC. I placed the parts, put solder pads along the edges (left and right matching) and routed most of it, with some help from Claude. I used LCSC parts so JLCPCB can build it.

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

![cover image](images/cover.png)

**Total time spent: TODO hours (fill in)**
