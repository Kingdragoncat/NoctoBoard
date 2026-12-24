# Ordering NoctoBoard (Rev 0.5) from JLCPCB

| File | What it is |
|---|---|
| `NoctoBoard-gerbers.zip` | 4-layer Gerbers + Excellon drill files exported from the final Rev 0.5 board (also unzipped in `gerbers/`). Upload this to JLCPCB |
| `jlc-bom.csv` | Unified BOM (57 lines, 298 placed parts including all SMD + through-hole connectors, sockets, fuse holders, and TO-220 MOSFETs) |
| `jlc-cpl.csv` | Top-side pick-and-place coordinates in mm. Each of the 8 driver sockets expands to `U#`, `U#B` (1x8 rows), and `U#C` (1x2 DIAG row) |
| `plug-in-parts.csv` | Parts you plug in after delivery with no soldering: fuses, jumper caps, 8x TMC2209 StepSticks, and JST cable housings |

## 1. Pre-order checks

- **Board size:** 189.05 x 207.05 mm, 4 layers, 1.6 mm thickness
- **DRC / ERC:** 0 errors, 0 unconnected pads, 0 actionable warnings (KiCad 10)
- **Fiducials:** 3x top-side SMT fiducials (`FID1`–`FID3`) added for pick-and-place alignment
- **Single-sided SMD:** 0 back-side parts (eligible for JLCPCB Economic PCBA)

If you modify the PCB, re-export Gerbers/drill files and regenerate `jlc-bom.csv` and `jlc-cpl.csv`.

## 2. JLCPCB order settings

| Setting | Selection |
|---|---|
| Layers | **4** |
| Thickness | **1.6 mm** |
| Stackup | **JLC04161H-7628** (used for the 90 ohm USB D+/D- pair: 0.26 mm width / 0.15 mm gap) |
| PCB Color | **Black** (white silkscreen) |
| Surface finish | **HASL lead-free** (or ENIG if you prefer flat pads for the LQFP-100) |
| Outer copper | **1 oz** |
| PCB Assembly | **Economic**, top side only |
| Tooling holes | Added by JLCPCB |

Upload `jlc-bom.csv` and `jlc-cpl.csv` during the assembly step.

## 3. Placement preview checks

Before confirming the order, double-check rotations in JLCPCB's preview:

- **U1 (STM32F446VET6):** pin-1 dot matches the silkscreen mark
- **U5 (ESP32-C3-MINI-1):** PCB antenna faces outward over the 4-layer keepout
- **Diodes, LEDs, polarised caps (C1, C2, C5, C29–C32, C48–C52), SOT-23 FETs:** polarity marks
- **U2 (TPS5430), U3 (AMS1117), U4 (SRV05-4), U6 (TJA1051), U11 (TC4427), U12 (74HCT125):** pin 1
- **J4 (USB-C):** port opening faces off the bottom edge
- **StepStick sockets (U7–U10, U13–U16):** each driver uses two 1x8 headers plus the 1x2 DIAG socket at the EN corner

## 4. Stock notes (checked Dec 19, 2026)

LCSC parts total is roughly **~$27 USD / board** (before PCB fab, setup fees, extended-part fees, shipping, and duties).

- **F1–F3 (`C352820`, THT ATO blade fuse holder):** showed **0 stock** at last check. Swap for an equivalent in-stock 3557-2 style holder on the order page or hand-solder them after arrival.
- **U1 (`C91929`, STM32F446VET6):** **97 in stock** at last check — double-check availability before ordering.
- **Q3, Q4 (`C151540`, THT IRLB8748PBF):** **148 in stock** at last check.
- **R27, R31, R35** and the other 1k 0805 resistors are unified on Basic part **`C17513`**.

## 5. Plug-in parts after delivery

See `plug-in-parts.csv`:

- **Fuses:** F1/F2 10A ATO (`C142683`), F3 15A ATO (`C142684`)
- **Jumper caps:** 2.54 mm (`C5305`) for JP7–JP18 voltage selectors + JP1/JP2/JP3–JP6/JP19–JP22
- **8x TMC2209 StepStick modules:** align the EN pin with the square pad / silkscreen label and set Vref before powering motors
- **JST XH cable housings + crimps** (2P/3P/4P/5P) for your harnesses
