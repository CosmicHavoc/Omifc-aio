# OmniFC-AIO

All-in-one flight controller and 4-in-1 ESC for drones and planes. 4-6S (25.2 V max).

- Board: 110 x 85 mm, 6 layers, designed for JLCPCB with LCSC parts
- Outputs: 2 servo, 2 motor, 2 motor/servo (software-switchable)
- Built in: RC receiver, telemetry radio, GPS + compass, airspeed sensor, OSD
- Servo BEC: selectable 5 / 6 / 7.4 V

## Files
- `OmniFC-AIO.kicad_sch`, `.kicad_pcb`, `.kicad_pro`: KiCad project (exported from Junction)
- `fab/gerbers/`: Gerber and drill files (JLCPCB naming)
- `fab/OmniFC-AIO-gerbers.zip`: the same files, zipped for upload

## Status
KiCad DRC clean. A JLCDFM check still reports silkscreen warnings and some tight spacing (0.1 mm). It also reports an annular-ring flag on plated holes that is still being investigated, so not yet verified for ordering.
