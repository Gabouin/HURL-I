<h1 align="center">HURL-I</h1>

<h4 align="center">
A CubeSat-style payload for a stratospheric balloon, made of custom stacked PCBs.
</h4>

> **Work in progress.** The Heart schematic is finished, its layout is next. Nothing has been built or tested yet.

## About the project

The goal is to learn how to design technical PCBs. Each function of the satellite gets its own board, and the boards stack on top of each other through one shared 40-pin connector. During the flight it will also record some data and take pictures.

## Boards

| Board | Role | Status |
|---|---|---|
| **Heart** | battery, charging, protection, 3.3 V supply | schematic done, layout next |
| **Brain** | STM32G4, GPS, LoRa radio, data storage, USB-C | planned |
| **Eyes** | motion, pressure and temperature sensors, camera | planned |
| **Ext air / Ext UV** | small outside boards: air temperature, humidity, UV | planned |
| **Geiger** | radiation counter | planned |
| **Ground** | ground station receiver | planned |

## Heart

<img width="100%" alt="Heart schematic" src="images/heart-schematic.png" />

[Open the schematic as a PDF](docs/heart-schematic.pdf)

| Block | Main part | What it does |
|---|---|---|
| Battery | AO3401A | blocks a battery connected the wrong way round |
| Protection | DW01A + FS8205A | cuts the cell on overcharge, overdischarge or overcurrent |
| Current sense | INA226 | measures battery voltage and current over I2C |
| USB charger | BQ24074 | charges the cell at about 1 A and powers the satellite |
| 3V3 regulator | TPS63802 | keeps 3.3 V stable from a full to a nearly empty battery |
| Camera switch | TPS22918 | turns the camera supply on and off |
| Bulk + bat temp | 470 uF, 10k NTC | absorbs current peaks, measures the battery temperature |
| Board bus | 2x20 header | connects to the other boards, see [docs/board-bus.md](docs/board-bus.md) |

The "remove before flight" jumper (`RBF`) turns the 3.3 V regulator off while it is fitted. The battery can still charge.

## Repository structure

- `kicad/heart/` - Heart board (KiCad 10 project)
- `kicad/lib/` - symbols shared by all the boards
- `docs/` - connector pinout and schematic PDFs
- `images/` - pictures used in this README

Each new board gets its own folder in `kicad/`.
