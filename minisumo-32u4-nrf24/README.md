# Dual 6 A motor controller with radio

![3D view](../docs/minisumo-32u4-nrf24-iso.png)

An 80 x 31 mm, four-layer controller with two 6 A motor drivers and a 2.4 GHz radio link.

## What is on it

- **ATmega32U4** (TQFP-44) with USB Mini-B, programmable over USB or the ISP header
- **2x TLE9201SG** 6 A H-bridges for the two drive motors
- **nRF24L01** radio with a tuned matching network, a printed antenna and an SMA connector option
- **SY8303** buck converter from the battery and a **REG1117-3.3** for the 3.3 V rail
- Buzzer, trimmer potentiometer, DIP switch, start and reset buttons, sensor headers

## Files

- [`schematic.pdf`](schematic.pdf) for reading without KiCad
- `minisumo-32u4-nrf24.kicad_pro` opens the full project in KiCad 10

![Top view](../docs/minisumo-32u4-nrf24-top.png)
