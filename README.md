# 555 LED Blinker PCB

A small single-board LED blinker built around a 555 timer (ICM7555, the low-power CMOS version) running as an astable oscillator. The board was designed in **KiCad 9** and this repo holds the full design: schematic, PCB layout and the files a fab house needs to make it.

> Originally saved as "SEP PCB". The project was renamed to `555-led-blinker` inside the KiCad files for this repo. Nothing else in the design was changed.

## What's in this repo

```
hardware/
  kicad/                     KiCad 9 project (open the .kicad_pro)
    555-led-blinker.kicad_pro
    555-led-blinker.kicad_sch    schematic
    555-led-blinker.kicad_pcb    PCB layout
  fabrication/
    gerbers/                 Gerber layers, drill files and job file
    assembly/                pick-and-place (.pos) files, top and bottom
```

## How it works

The 555 timer is wired as an **astable multivibrator**: it keeps switching its output pin high and low on its own, so the LED blinks without any microcontroller.

1. The timing capacitor (C2) charges from +5 V through RA (R3) and RB (R2).
2. When C2 reaches 2/3 of the supply, the 555 output (pin 3) goes low and the discharge pin (pin 7) starts draining C2 through RB.
3. When C2 falls to 1/3 of the supply, the output goes high again and the cycle repeats.
4. The output drives the LED through a current-limiting resistor (R1).

Blink rate and duty cycle:

```
f        ≈ 1.44 / ((RA + 2·RB) · C)
t_high   ≈ 0.693 · (RA + RB) · C
t_low    ≈ 0.693 · RB · C
```

Example: RA = 10 kΩ, RB = 68 kΩ, C = 10 µF gives roughly 1 blink per second. These are **example values only**; the schematic does not set them yet (see "Before you build" below).

## Circuit (from the schematic)

| 555 pin | Name | Connected to |
|---|---|---|
| 1 | GND | GND |
| 2 | TRIG | joined to pin 6, top of C2 |
| 3 | OUT | R1 → LED anode, LED cathode → GND |
| 4 | RESET | +5 V (always enabled) |
| 5 | CV | C1 → GND (noise filter) |
| 6 | THR | joined to pin 2, top of C2 |
| 7 | DIS | between R3 and R2 |
| 8 | VCC | +5 V |

## Parts list (by reference)

| Ref | Part | Purpose | Footprint in design |
|---|---|---|---|
| U1 | ICM7555 (555 timer) | oscillator | SOIC-8 |
| R3 | resistor, RA | +5 V → DIS, sets charge time | 0201 |
| R2 | resistor, RB | DIS → THR/TRIG, sets charge and discharge time | 0201 |
| C2 | capacitor | timing capacitor, THR/TRIG → GND | 0201 |
| C1 | capacitor (10 nF typical) | control-voltage decoupling | 0201 |
| R1 | resistor (330 Ω–1 kΩ typical) | LED current limit | 0201 |
| D1 | LED | indicator | 0201 |
| J1 | 2-pin connector | pin 1 = +5 V input | |
| J2 | 2-pin connector | pin 2 = GND | |

Board size: **32.45 mm × 39.8 mm**. Plated holes 1.0 mm, non-plated holes 2.1 mm.

## Viewing and ordering the board

1. Install [KiCad 9](https://www.kicad.org/download/).
2. Open `hardware/kicad/555-led-blinker.kicad_pro`.
3. Use the Schematic Editor and PCB Editor to inspect or change the design. Use **View → 3D Viewer** to see the board.
4. To order boards, zip the contents of `hardware/fabrication/gerbers/` and upload the zip to a PCB fab (for example JLCPCB or PCBWay).
5. If the fab also does assembly, upload the `.pos` files from `hardware/fabrication/assembly/` along with a BOM.

If you change the design, regenerate the Gerbers from the PCB Editor with **File → Fabrication Outputs**.

## Before you build: open items

These came up while preparing the repo. They are notes for review, not confirmed faults.

- **Component values are not set.** The resistors, capacitors and LED show generic values ("R", "C", "LED"). Pick RA, RB and C2 for the blink rate you want, and R1 for the LED current.
- **J1 pin 2 and J2 pin 1 only connect to each other.** That net goes nowhere else on the board. Check whether it was meant to be a switch or a pass-through, or whether it should join GND or +5 V.
- **Duplicate references on the PCB:** `FID2` and `H3` each appear twice in the layout (probably copied footprints). Run KiCad's annotation and ERC/DRC before ordering.
- **0201 footprints are very small** (0.6 mm × 0.3 mm) and are hard to solder by hand. 0805 or 0603 is usually easier for a hand-built board.
- The Gerber files still carry the old project name "SEP PCB" in their header comments. This does not affect manufacturing.

## Status

Design complete in KiCad, with fabrication files exported. Component values are still to be chosen. No build or test results are included in this repo.

## License

MIT, see [LICENSE](LICENSE).
