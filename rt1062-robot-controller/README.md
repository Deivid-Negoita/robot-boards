# RT1062 robot controller

![3D view](../docs/rt1062-robot-controller-iso.png)

A 70 x 30 mm, four-layer controller for a multi-motor robot, built around the NXP i.MX RT1062 (Arm Cortex-M7 at 600 MHz) with the Teensy 4.1 bootloader chip, so it programs from the Arduino IDE over USB like a Teensy.

## What is on it

- **MIMXRT1062DVL6A** with **W25Q64JV** 8 MB flash and the **MKL02Z32VFG4** Teensy bootloader
- **4x MP6615** H-bridge motor drivers, each with its own 2-pin output header
- **LSM6DSOX** 6-axis IMU
- **SY8303** synchronous buck regulator for the 3.3 V rail, a reverse-polarity MOSFET on the battery input, a fuse and USB ESD protection
- USB-C, 15 three-pin I/O headers (ground, 3.3 V, signal) and a 4-pin header on pins 16 and 17
- 1.27 mm JTAG/SWD header, a program button, three user buttons and three LEDs

## Files

- [`schematic.pdf`](schematic.pdf) for reading without KiCad
- `rt1062-robot-controller.kicad_pro` opens the full project in KiCad 10

![Top view](../docs/rt1062-robot-controller-top.png)

The MCU core follows Jens Chr Brynildsen's MIT-licensed Teensy 4.1 example. See [ATTRIBUTION.md](../ATTRIBUTION.md).
