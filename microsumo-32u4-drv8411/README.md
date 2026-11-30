# 40 x 20 mm dual-motor controller

![3D view](../docs/microsumo-32u4-drv8411-iso.png)

A 40 x 20 mm, four-layer controller with two rows of 0.1-inch pins, sized for a robot that fits in a 5 x 5 cm square.

## What is on it

- **ATmega32U4** with crystal and micro-USB
- **DRV8411** dual H-bridge for both drive motors
- **LM1117-5.0** regulator
- DIP switch for strategy select, three status LEDs, sensor headers

## Files

- [`schematic.pdf`](schematic.pdf) for reading without KiCad
- `microsumo-32u4-drv8411.kicad_pro` opens the full project in KiCad 10

## Build note

The DRV8411 nSLEEP pin (IC1 pin 15) is tied to 5V in the schematic. Route that one trace to the 5V pad of J9 in the layout before ordering, and the ratsnest in KiCad shows exactly where it goes.

![Top view](../docs/microsumo-32u4-drv8411-top.png)
