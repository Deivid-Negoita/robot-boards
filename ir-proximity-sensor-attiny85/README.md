# IR proximity sensor

![3D view](../docs/ir-proximity-sensor-attiny85-iso.png)

A 19 x 18 mm, two-layer opponent detector for sumo robots. The ATtiny85 drives an IR LED from its timer output and a 40 kHz demodulating receiver picks up the reflection, which rejects ambient light and gives a clean digital output.

## What is on it

- **ATtiny85** generating the modulation on OC1A and reading the receiver on INT0
- **TSAL6100** IR emitter and **TSOP4840** demodulating receiver with an RC supply filter
- Status LED on the output line, reset button, 3-pin output header

## Files

- [`schematic.pdf`](schematic.pdf) for reading without KiCad
- `ir-proximity-sensor-attiny85.kicad_pro` opens the full project in KiCad 10

![Top view](../docs/ir-proximity-sensor-attiny85-top.png)
