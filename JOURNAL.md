# OmniFC-AIO build journal

Backup of my Hack Club Forge journal, kept here after the Forge database incident wiped the text of my entries.
Titles, dates and logged hours come from the Forge entry list.

**About the September entries:** the text of most of them was lost, so for those I wrote a simple summary of what
I *think* I did from the title and what I remember. I'm not totally sure about the details. The Sep 17 entry
"i forgot to journal :(" still had its original text, so that one is exactly what I wrote.
The December entries are written from my chat history with Claude (the AI assistant I used for the PCB work).
All screenshots are real screenshots from my own screen. No AI-generated images.

Logged on Forge: about 34 h 55 min (September 14 to 20, 2026). December hours were not logged.

---

# September 2026 - schematic

### Sep 14 - I started! (55m)
*What I think I did, not too sure:* started the project. I read up on how ESCs and flight controllers work and
began setting up the KiCad project.

### Sep 15 - UCHHH (45m)
*What I think I did, not too sure:* struggled with something in KiCad (the title is basically a groan), probably
getting parts or the first bit of the schematic to work.

### Sep 15 - I got Confused (3h 45m)
*What I think I did, not too sure:* spent a long time trying to understand the power and motor parts and wiring
things up. I had a bunch of stuff wired up, but it got confusing enough that I ended up **restarting** the wiring.

### Sep 15 - 3d Model Issue in Kicad (30m)
*What I think I did, not too sure:* fixed a problem with a part's 3D model not showing up or sitting wrong on the
footprint.

### Sep 15 - Ive Got The Power! (3h 35m)
*What I think I did, not too sure:* worked on the power section of the schematic (getting power from the battery
down to the voltages the board needs).

### Sep 16 - Continued with routing stuff in the schematic (45m)
*What I think I did, not too sure:* kept wiring the schematic again after the restart, connecting things up between
the blocks.

### Sep 16 - Yaya i finished the component! (no time logged)
*What I think I did, not too sure:* finished making one of the components I had been building (symbol and
footprint).

### Sep 16 - LMR51430 (50m)
*What I think I did, not too sure:* added the LMR51430 (a buck converter chip) and wired up its parts for the power
section.

### Sep 16 - BMP580 (35m)
*What I think I did, not too sure:* added the BMP580 barometer (pressure sensor) to the schematic.

### Sep 16 - ICM 45686 (35m)
*What I think I did, not too sure:* added the ICM-45686 IMU (gyro and accelerometer) to the schematic.

### Sep 17 - Use a weird software i dont really understand to do stuff i dont understand (1h 20m)
*What I think I did, not too sure:* used STM32CubeMX to pick which pins on the STM32 do what.

### Sep 17 - BIG BOY CHIP TIME (25m)
*What I think I did, not too sure:* placed the main STM32 microcontroller in the schematic.

### Sep 17 - X32252MOB4S1 (10m)
*What I think I did, not too sure:* added a supporting part by its part number (I think a crystal or timing part
for the microcontroller).

### Sep 17 - Q13FC1350000400 (5m)
*What I think I did, not too sure:* added another part by its part number (I think the other crystal or timing
part).

### Sep 17 - Buttons (15m)
*What I think I did, not too sure:* added buttons (probably boot/reset) for the microcontroller.

### Sep 17 - i forgot to journal :( (3h 35m)
*This one was not lost. It is my original text.*

I did the Servo output pins, two of them, then wired up everything i currently have to the STM32, which took
goddamned forever. it basically required me to go through everything i had wired previously and make sure it was
correct, then using split screen which made everything impossible to see, i had to reference the stmcube software and
connect everything in the schematic, i also had to redo the stmcube stuff becuase some pins werent cooperation with me,
and i also had to reference the tutorial, i wish i had another monitor but i dont. anyways yeah im sooo tired so imma
head to bed, i have so much physics to do.

*(The original screenshots on this entry were lost with the database.)*

### Sep 20 - Organized (10m)
*What I think I did, not too sure:* tidied up the schematic (titled boxes, labels and alignment) so it was easier
to read.

---

## Unposted draft - IM SO CONFUSED AGAIN
i read up on ESCs, picked out components, and started wiring based on ...

*(draft got cut off before I posted it)*

---

# December 2026 - PCB, review and fab files
*Written from my chat history with Claude. Dates are approximate and no hours were logged.*

### Dec 14-17 - Turned the schematic into a board and routed it
Made the OmniFC-AIO board, 110 x 85 mm and 6 layers, in Junction (my online KiCad). It is one board with the flight
controller and the 4-in-1 ESC (4-6S, up to 25.2 V). I placed the parts, put solder pads along the edges
(left/right symmetrical) and had Claude route most of it. I routed some myself and used the inner layers.
I also added labels for what each little pad is for. I used LCSC parts so JLCPCB can build the board.

### Dec 20-27 - Got the DRC errors down
Went through the KiCad design rule check results over and over (the DRC files). At the end the board was routed
with 0 unrouted connections and 0 errors. Started to understand the "does not match library" warnings and what the
schematic/PCB parity test checks.

![Board during routing](images/2026-12-27-board-routing.png)

### Dec 30 - Fixed the last DRC error (thermal pads)
The last error was on the thermal pads of three chips (U2, U3, U803). The little pads had no number or net. I
renumbered them to pad 9 and set them to GND, and the DRC came back clean.

![Pad properties for pad 9 set to GND](images/2026-12-30-pad-properties.png)

### Dec 30 - Renamed the test points and cleaned up tracks
Instead of TP1, TP2... the little pads are now named for what gets connected to them (M1_U, S1_SIG, SWD1_CLK,
BAT_P...). 61 of them. Also fixed mismatched track widths, widened the thin parts of the battery and 5 V paths, and
rounded off a few right-angle corners. Updated the part numbers so the schematic and board match.

### Dec 30 - Design review
Had the whole design reviewed. Still open: the servo power feed is a thin 0.15 mm track over a long run, the OSD
chip needs a bypass capacitor, and two 100 nF capacitors should be rated 100 V.

### Dec 30-31 - JLCPCB DFM check and fixing the fab files
Ran my Gerbers through JLCDFM. First it said the files could not be parsed, because of the file names JLC's own
export uses, so we renamed them. Then it showed annular ring warnings, so Claude made the vias bigger and re-checked.
Annular ring is still flagged (minimum 0.07 mm) and still needs investigating. The silkscreen warnings are
cosmetic and JLC trims them.

![JLCDFM file parsing error](images/2026-12-30-jlcdfm-parse-error.png)

![JLCDFM check list](images/2026-12-30-jlcdfm-list.png)

### Dec 31 - Put it on GitHub
Made this repository, uploaded the KiCad project and the JLCPCB Gerbers (`fab/`), made a cover image for Forge, and
added this journal.

---

## Template for new entries
```
### <date> - <title> (<time spent>)
What I did, what went wrong, what I learned. Screenshots go in images/.
```
