# HUD Motorcycle Helmet 🏍️⌬

A low-cost heads-up display (HUD) that projects turn-by-turn navigation arrows into a motorcyclist's peripheral vision, so the rider never has to look away from the road.

![Block Diagram](Technical/block_diagram.png)

## Overview

This project prototypes a wearable navigation system that mounts inside a standard motorcycle helmet. A paired smartphone computes routes from the Open Source Routing Machine (OSRM), the navigation cue is sent over Bluetooth Low Energy (BLE) to a Raspberry Pi Zero 2W, and the Pi renders a directional arrow on a 0.96-inch SSD1306 OLED. A 50 mm biconvex lens collimates the OLED image to optical infinity so the rider can read it without refocusing their eyes.

## Status

**Phase 1 — Complete ✅**
Core data pipeline and foundational hardware proven end-to-end on a bench rig.

**Phase 2 — Planned 🚧**
Miniaturize the electronics onto a custom PCB, integrate the optical assembly inside a helmet shell, and validate the system under real riding conditions.

## System Architecture

```markdown
[Smartphone]                          [Helmet-mounted unit]
   |                                          |
   | GPS coords                                |
   v                                          |
OSRM routing API                              |
   |                                          |
   v                                          |
JSON maneuver + distance                      |
   |                                          |
   v                                          |
BLE 3-byte packet  ─────────────────────►  Raspberry Pi Zero 2W
                                              |
                                              v
                                          luma.oled
                                              |
                                              v
                                         0.96" SSD1306 OLED
                                              |
                                              v
                                      50 mm biconvex lens
                                              |
                                              v
                                       Rider's eye (∞)
```

## Bill of Materials

| Component | Role |
| --- | --- |
| Raspberry Pi Zero 2W | Compute + on-board BLE |
| 0.96" SSD1306 OLED (128×64, I²C) | Display source |
| 50 mm biconvex lens | Collimating optic (≈ 50 mm focal length assumed) |
| TP4056 charging module | Li-Po charge management (CC/CV, no built-in over-discharge protection) |
| MT3608 boost converter | 3.7 V → 5 V step-up |
| 3.7 V 1000 mAh Li-Po cell | Battery |
| Breadboard, jumper wires, headers | Phase 1 prototype substrate |

> **Note on the schematic:** the *Raspberry Pi Zero 2W* board image in `Technical/1_schem.pdf` and `Technical/1_bb.pdf` is rendered with Fritzing's generic Pi pin labels (BCM 2, BCM 3). On the physical header, these map to **GPIO 2 (SDA) on Pin 3** and **GPIO 3 (SCL) on Pin 5**, which matches the wiring table below.

## Repository Layout

```markdown
.
├── README.md
└── Technical/
    ├── block_diagram.png     # System block diagram (Figure 1)
    ├── 1_schem.pdf           # Circuit schematic — vector source (Figure 2)
    ├── 1_schem-1.png         # Circuit schematic — 300 DPI render (Figure 2)
    ├── 1_bb.pdf              # Breadboard layout — vector source (Figure 3)
    ├── 1_bb-1.png            # Breadboard layout — 300 DPI render (Figure 3)
    ├── Optical Assembly.png  # Optical light-path diagram (Figure 4)
    └── flowchart1.0.png      # Software pipeline flowchart (Figure 5)
```

## Technical Diagrams

### Circuit Schematic

![Schematic](Technical/1_schem-1.png)

### Breadboard Layout

![Breadboard](Technical/1_bb-1.png)

### Optical Assembly

![Optical Assembly](Technical/Optical%20Assembly.png)

### Software Pipeline

![Flowchart](Technical/flowchart1.0.png)

## Software Pipeline

Each navigation update flows through six stages:

1. **GPS Trigger** — The phone polls its GPS receiver at 1 Hz.
2. **API Request** — The phone issues an HTTP GET to an OSRM endpoint with the current coordinates.
3. **Raw Data Response** — OSRM returns a JSON payload describing the upcoming maneuver.
4. **Parsing Phase** — The phone extracts a compact 3-byte maneuver descriptor (1-byte type + 2-byte distance).
5. **Transmission** — The packet is sent over BLE to the Pi Zero 2W.
6. **Unpacking & Rendering** — The Pi decodes the byte codes (`0x02` → left arrow, etc.) and pushes the resulting framebuffer to the OLED via the `luma.oled` Python library.

## Hardware Details

### Power Path

3.7 V Li-Po → TP4056 charger (CC/CV, 4.2 V max) → MT3608 boost converter → 5 V rail into the Raspberry Pi Zero 2W's 5 V pin (the Pi's onboard 3.3 V LDO derives the logic rails from there). A soft-start capacitor on the MT3608's EN pin prevents inrush brownouts that would otherwise reset the Pi.

> **TP4056 caveat:** the bare TP4056 module does **not** include over-discharge / over-current protection. Phase 2 should add a DW01A + dual-MOSFET (FS8205) protection circuit, or migrate to a TP4056 + DW01 carrier board.

### I²C Wiring

The OLED connects to the Pi over four wires:

| OLED pin | Pi header pin | Pi BCM / GPIO |
| --- | --- | --- |
| GND | Pin 6 (GND) | — |
| VCC | Pin 1 (3.3 V) — 5 V is also acceptable on SSD1306 breakouts with on-board regulator | — |
| SCK | Pin 5 | GPIO 3 (SCL) |
| SDA | Pin 3 | GPIO 2 (SDA) |

Default I²C address: **0x3C** (7-bit).

## Phase 1 Results

- Power chain delivers stable 5 V under Pi load (no brownouts during boot or OLED refresh bursts).
- Raspberry Pi Zero 2W boots and drives the SSD1306 over I²C with no bus errors (`i2cdetect -y 1` shows `0x3C`).
- BLE pairing with the companion smartphone is reliable at 1 m.
- OSRM → JSON → BLE → OLED chain has been demonstrated end-to-end on the bench.
- 50 mm biconvex lens produces a focused virtual image at viewing distances from 0.5 m to infinity (achieved by placing the OLED at approximately the lens focal point).
- OLED edge glare suppressed via a software circular mask drawn on the framebuffer before transmission.

## Phase 2 Roadmap

- [ ] Add a destination search bar + geocoding API (Nominatim or commercial) to the companion app
- [ ] Add a DW01A protection circuit to the Li-Po path
- [ ] Migrate electronics from breadboard to a custom perfboard / 2-layer PCB
- [ ] 3D-print a rigid enclosure for the OLED + lens + beam-splitter at the correct 45° angle
- [ ] Add a physical light-sealing baffle to kill remaining stray light
- [ ] Mount the optical assembly near the chin bar, battery at the rear of the helmet
- [ ] Conduct outdoor field tests on a bicycle in a safe area
- [ ] Tune daylight readability (anti-glare film / brightness auto-step)

## License

TBD

## Acknowledgements

- [OSRM](http://project-osrm.org/) — open-source routing engine
- [`luma.oled`](https://github.com/rm-hull/luma.oled) — Python OLED driver library
- [Fritzing](https://fritzing.org/) — circuit diagrams
