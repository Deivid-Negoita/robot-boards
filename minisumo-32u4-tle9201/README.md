# Dual 6 A motor controller

![3D view](../docs/minisumo-32u4-tle9201-iso.png)

A 56 x 23 mm, four-layer robot controller with two 6 A motor drivers and its own switching supply.

## What is on it

- **ATmega32U4** with micro-USB and an ISP header
- **2x TLE9201SG** 6 A H-bridges
- **SY8303** synchronous buck converter behind a MOSFET power switch
- Twelve 3-pin headers for sensors, DIP switch for strategy select, start and reset buttons, status LEDs

## Files

- [`schematic.pdf`](schematic.pdf) for reading without KiCad
- `minisumo-32u4-tle9201.kicad_pro` opens the full project in KiCad 10

![Top view](../docs/minisumo-32u4-tle9201-top.png)
