# ToF distance sensor

![3D view](../docs/tof-sensor-attiny85-vl6180x-iso.png)

A 10 x 9 mm, two-layer time-of-flight sensor module, small enough to sit anywhere on a maze or sumo robot. An ATtiny85 reads a VL6180X and reports to the main controller over a 3-pin header.

## What is on it

- **VL6180X** time-of-flight range sensor over I2C
- **ATtiny85** to read the sensor
- **MIC5219-2.8** LDO for the sensor's 2.8 V supply
- 3-pin output header and ISP pads for programming

## Files

- [`schematic.pdf`](schematic.pdf) for reading without KiCad
- `micro_sensor_cool_maze_maybe_probably.kicad_pro` opens the full project in KiCad 10

![Top view](../docs/tof-sensor-attiny85-vl6180x-top.png)
