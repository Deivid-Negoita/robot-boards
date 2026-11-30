# Robot boards

Seven printed circuit boards I designed for competition robots, from a 10 mm time-of-flight sensor to a 600 MHz robot controller. Every board is a complete KiCad project with schematic, layout and a PDF of the schematic for reading without KiCad.

| | |
|---|---|
| [![RT1062 robot controller](docs/rt1062-robot-controller-iso.png)](rt1062-robot-controller/) **[RT1062 robot controller](rt1062-robot-controller/)** i.MX RT1062 Cortex-M7, four motor drivers, 32 servo channels, IMU | [![Dual 6 A motor controller with radio](docs/minisumo-32u4-nrf24-iso.png)](minisumo-32u4-nrf24/) **[Dual 6 A motor controller with radio](minisumo-32u4-nrf24/)** ATmega32U4, two 6 A TLE9201 drivers, 2.4 GHz nRF24 link |
| [![Dual 6 A motor controller](docs/minisumo-32u4-tle9201-iso.png)](minisumo-32u4-tle9201/) **[Dual 6 A motor controller](minisumo-32u4-tle9201/)** ATmega32U4, two 6 A TLE9201 drivers, on-board buck supply | [![40 x 20 mm dual-motor controller](docs/microsumo-32u4-drv8411-iso.png)](microsumo-32u4-drv8411/) **[40 x 20 mm dual-motor controller](microsumo-32u4-drv8411/)** ATmega32U4, DRV8411 and a 5 V regulator on 0.1-inch pins |
| [![20 x 20 mm robot controller](docs/nanosumo-32u4-drv8833-iso.png)](nanosumo-32u4-drv8833/) **[20 x 20 mm robot controller](nanosumo-32u4-drv8833/)** ATmega32U4 and DRV8833, a full robot brain on 20 x 20 mm | [![ToF sensor](docs/tof-sensor-attiny85-vl6180x-iso.png)](tof-sensor-attiny85-vl6180x/) **[ToF distance sensor](tof-sensor-attiny85-vl6180x/)** VL6180X with an ATtiny85 on 10 x 9 mm |
| [![IR proximity sensor](docs/ir-proximity-sensor-attiny85-iso.png)](ir-proximity-sensor-attiny85/) **[IR proximity sensor](ir-proximity-sensor-attiny85/)** modulated IR opponent detector | |

## At a glance

| Board | Size | Copper layers | Parts | Main ICs |
|---|---|---|---|---|
| [RT1062 robot controller](rt1062-robot-controller/) | 139.2 x 30.1 mm | 4 | 193 | MIMXRT1062, MKL02Z32, 4x MP6615, 2x PCA9685, LSM6DSOX, W25Q64 |
| [Dual 6 A motor controller with radio](minisumo-32u4-nrf24/) | 80.5 x 30.8 mm | 4 | 109 | ATmega32U4, nRF24L01, 2x TLE9201, SY8303 |
| [Dual 6 A motor controller](minisumo-32u4-tle9201/) | 56 x 23 mm | 4 | 66 | ATmega32U4, 2x TLE9201, SY8303 |
| [40 x 20 mm dual-motor controller](microsumo-32u4-drv8411/) | 40 x 20 mm | 4 | 37 | ATmega32U4, DRV8411, LM1117-5.0 |
| [20 x 20 mm robot controller](nanosumo-32u4-drv8833/) | 20 x 20 mm | 4 | 34 | ATmega32U4, DRV8833 |
| [ToF distance sensor](tof-sensor-attiny85-vl6180x/) | 10 x 9.1 mm | 2 | 17 | ATtiny85, VL6180X, MIC5219-2.8 |
| [IR proximity sensor](ir-proximity-sensor-attiny85/) | 19.1 x 18.4 mm | 2 | 11 | ATtiny85, TSOP4840, TSAL6100 |

## Toolchain

All projects open in **KiCad 10**. They were drawn in KiCad 7 and migrated to the KiCad 10 file format, and every schematic passes the electrical rules check with zero errors. Power nets carry explicit power flags, unused pins carry no-connect markers, and regulator outputs are typed as power outputs, so the check reflects the real circuit.

Every schematic is laid out on the 1.27 mm KiCad grid in titled functional blocks (power supply, USB, microcontroller, programming, motor drivers, sensors, user interface, connectors) on the smallest standard sheet that holds them, from A4 for the sensors to A1 for the RT1062 controller. No symbol, label or field overlaps another, no wire crosses a symbol body, and each title block carries the board name, revision and date. Each project also ships its own symbol and footprint libraries, so it opens complete without any global library setup.

Each board folder carries its own `3d/` models, linked through `${KIPRJMOD}`, so the 3D viewer shows every part straight after cloning. The layouts follow a common 4-layer fab profile with 0.15 mm net clearance, 0.1 mm pad spacing inside fine-pitch QFN and LGA parts, and 0.05 mm solder mask expansion on those parts so the mask web between pins survives. Silkscreen is clipped clear of pads, mask openings and the board edge, and each board's `.kicad_dru` records the two project rules. The board design check runs with zero shorts, zero clearance faults and zero silkscreen collisions on all seven boards.

To reproduce the renders and PDFs

```sh
kicad-cli sch erc --severity-error <board>/<board>.kicad_sch
kicad-cli sch export pdf -o <board>/schematic.pdf <board>/<board>.kicad_sch
kicad-cli pcb render --quality high --rotate "-35,0,25" -o docs/<board>-iso.png <board>/<board>.kicad_pcb
```

## Credits

The RT1062 controller builds on Jens Chr Brynildsen's MIT-licensed Teensy 4.1 KiCad example. See [ATTRIBUTION.md](ATTRIBUTION.md).
