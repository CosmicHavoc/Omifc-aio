# OmniFC-AIO build journal

Backup of my Hack Club Forge journal, kept here after the Forge database incident wiped the text of my entries.
Titles, dates and logged hours come from the Forge entry list. The write-ups were lost, so most entries are marked
**[text lost]**. I'll fill them back in from memory, and new entries go in here first.

Logged on Forge: about 34 h 55 min (September 14 to 20, 2026).

---

## September 2026 (schematic)

### Sep 14 - I started! (55m)
[text lost]

### Sep 15 - UCHHH (45m)
[text lost]

### Sep 15 - I got Confused (3h 45m)
[text lost]

### Sep 15 - 3d Model Issue in Kicad (30m)
[text lost]

### Sep 15 - Ive Got The Power! (3h 35m)
[text lost]

### Sep 16 - Continued with routing stuff in the schematic (45m)
[text lost]

### Sep 16 - Yaya i finished the component! (no time logged)
[text lost]

### Sep 16 - LMR51430 (50m)
[text lost]

### Sep 16 - BMP580 (35m)
[text lost]

### Sep 16 - ICM 45686 (35m)
[text lost]

### Sep 17 - Use a weird software i dont really understand to do stuff i dont understand (1h 20m)
[text lost]

### Sep 17 - BIG BOY CHIP TIME (25m)
[text lost]

### Sep 17 - X32252MOB4S1 (10m)
[text lost]

### Sep 17 - Q13FC1350000400 (5m)
[text lost]

### Sep 17 - Buttons (15m)
[text lost]

### Sep 17 - i forgot to journal :( (3h 35m)
I did the Servo output pins, two of them, then wired up everything i currently have to the STM32, which took
goddamned forever. it basically required me to go through everything i had wired previously and make sure it was
correct, then using split screen which made everything impossible to see, i had to reference the stmcube software and
connect everything in the schematic, i also had to redo the stmcube stuff becuase some pins werent cooperation with me,
and i also had to reference the tutorial, i wish i had another monitor but i dont. anyways yeah im sooo tired so imma
head to bed, i have so much physics to do.

*(Screenshots from this entry were lost too.)*

### Sep 20 - Organized (10m)
[text lost]

---

## Unposted draft - IM SO CONFUSED AGAIN
i read up on ESCs, picked out components, and started wiring based on ...

*(draft cut off; finish and move into the right date)*

---

## December 2026 (PCB, review and fab files)
Rough notes on what happened, from the project history. Fill in your own dates, hours and thoughts.

- Routed the 6-layer board (110 x 85 mm) and fixed the KiCad DRC down to 0 errors and 0 unrouted.
- Renumbered the thermal-hole pads on U2, U3 and U803 and set them to GND, which cleared the last starved-thermal error.
- Renamed the 61 generic TP test points to meaningful names (M1_U, S1_SIG, SWD1_CLK, BAT_P and so on).
- Cleaned up track width mismatches, widened the thin parts of the BAT+ and +5V paths, and chamfered a few right-angle corners.
- Ran a design review. Still open: the SERVO_V feed is only 0.15 mm wide, U701 needs a bypass cap, and C830/C832 should be 100 V parts.
- Ran the board through JLCDFM and enlarged the vias for annular ring. The annular-ring flag (min 0.07 mm) is still being investigated.
- Exported the JLCPCB Gerbers (`fab/`) and pushed everything to GitHub.

## Template for new entries
```
### <date> - <title> (<time spent>)
What I did, what went wrong, what I learned. Screenshots go in images/.
```
