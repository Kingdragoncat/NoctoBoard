<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-lockup-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="images/logo-lockup.png">
    <img alt="NoctoBoard" src="images/logo-lockup.png" width="620">
  </picture>
</p>

We broke a BTT Octopus V1.1, so we designed our own replacement for our 1 m tall handmade delta printer. NoctoBoard Rev 0.5 is a 4-layer Klipper mainboard built around an STM32F446VET6 with 8 pluggable TMC2209 StepStick sockets, fused split 24V power inputs, reverse-polarity protection, CAN, USB-C, and an onboard ESP32-C3.

![NoctoBoard Rev 0.5 3D isometric render](images/3d_iso.png)

## renders

![NoctoBoard Rev 0.5 top 3D render](images/3d_top.png)

![NoctoBoard Rev 0.5 bottom 3D render](images/3d_bottom.png)

![NoctoBoard Rev 0.5 alternate 3D angle](images/3d_iso_alt.png)

## specs

- **MCU:** STM32F446VET6 (LQFP-100, 180 MHz) with 12 MHz crystal and VDDA/VREF+ ferrite filtering
- **Stepper drivers:** 8x TMC2209 StepStick sockets (`U7`–`U10`, `U13`–`U16`), per-driver UART + DIAG jumpers, 100 µF bulk cap each
- **Power inputs:** 3x HB9500 screw terminals (MAIN / MOTOR / BED), ATO blade fuse holders (10A / 10A / 15A), reverse-polarity P-FETs + zeners, SMBJ24A TVS diodes
- **Logic rails:** TPS5430 24V → 5V buck (3A), AMS1117-3.3 LDO
- **Heaters:** TC4427 gate driver feeding 2x IRLB8748 MOSFETs (5.08 mm screw terminal for hotend, HB9500 for bed), flyback diodes and ON LEDs
- **Fans:** 8 PWM channels + 2 always-on headers, individual 24V/5V selector jumpers, flyback diodes and ON LEDs
- **Thermistors:** 5 channels (T0 hotend, TB bed, T1, T2, T3 chamber) with 4.7k pull-ups, 1k series resistors, BAV99 clamps, and 100 nF filters
- **Sensors & probes:** 4 endstops + 2 filament runout ports (RC filtered), 3-pin inductive probe (24V/5V jumper), 5-pin BLTouch port
- **LEDs:** 74HCT125 5V level shifter driving APA102 (4P) and NeoPixel (3P) headers, internal or external 5V
- **Comms & extras:** USB-C (90 Ω differential pair, SRV05-4 ESD, DFU flashing), TJA1051T/3 CAN bus with 120 Ω jumper, ESP32-C3-MINI-1 (WiFi/BLE) with 4-layer antenna keepout, I2C header, Neptune 3 Pro screen port (`J42`), NC e-stop loop that cuts driver enable in hardware
- **Board:** 189.05 × 207.05 mm, 4 layers, 1.6 mm (JLC04161H-7628 stackup, black soldermask, white silkscreen), 289 parts, 255 nets, 0 back-side parts

## pcb layout

| Layer | Role |
|---|---|
| `F.Cu` | Signals, power pours, top-side SMT components + 3 fiducials (`FID1`–`FID3`) |
| `In1.Cu` | Solid GND reference plane |
| `In2.Cu` | `VMOT` under drivers, unbroken `+24V` perimeter ring, open routing window under MCU |
| `B.Cu` | Signals + stitched GND pour |

Routing highlights: 0-via 12 MHz crystal (`OSC_IN` 4.75 mm, `OSC_OUT` 8.15 mm), direct 0-via `VCAP1`/`VCAP2` decoupling, 0-via 90.1 Ω USB-C D+/D- pair (0.26 mm width / 0.15 mm gap on 7628 prepreg), 4-layer keepout under the ESP32-C3 antenna, 0 floating `B.Cu` GND islands, and 0 DRC / 0 ERC errors in KiCad 10.

![All copper layers](images/pcb_all_layers.png)

![In2.Cu power planes and MCU routing window](images/pcb_in2_planes.png)

![F.Cu and silkscreen](images/pcb_fcu_silk.png)

### build timelapse

![NoctoBoard build timelapse](images/timelapse.gif)

## schematic

Open `Noctoboard/Noctoboard.kicad_pro` in KiCad 10 — the project brings its own `sym-lib-table` and `fp-lib-table` so nothing global changes. All 19 sections read left-to-right, top-to-bottom on a single A0 sheet.

![Full schematic](images/schematic.png)

## connectors

Every JST header is vertical / top-entry (`B#B-XH-A`) so cables plug straight in from above.

| Connector | Type | Connects to |
|---|---|---|
| `J1` / `J2` / `J3` | HB9500 2P | MAIN 24V / MOTOR 24V / BED 24V in |
| `J13` | HB9500 2P | Heated bed out |
| `J12` | 5.08 mm screw terminal (`KF2EDGV-5.08-2P`) | Hotend heater (24V 40W) |
| `J8`–`J11`, `J43`–`J46` | JST-XH 4P vertical | Stepper motors 1–8 (`U7`–`U10`, `U13`–`U16`) |
| `J14`–`J18` | JST-XH 2P vertical | Thermistors T0, TB, T1, T2, T3 |
| `J21`–`J28` | JST-XH 2P vertical | PWM fans 1–8 (voltage via `JP8`–`JP17`) |
| `J29`–`J30` | JST-XH 2P vertical | Always-on fans |
| `J19` | JST-XH 3P vertical | Inductive probe (V, GND, SIG; voltage via `JP7`) |
| `J20` | JST-XH 5P vertical | BLTouch (5V, GND, SERVO, GND, SIG) |
| `J31`–`J34` | JST-XH 3P vertical | Endstops A / B / C / AUX |
| `J35`–`J36` | JST-XH 3P vertical | Filament sensors 1 / 2 |
| `J37` / `J38` | JST-XH 4P / 3P vertical | APA102 / NeoPixel RGB LEDs |
| `J39` | JST-VH 2P vertical | External 5V for LED strips (`JP18`) |
| `J7` | JST-XH 4P vertical | CAN bus (24V, GND, H, L; 120 Ω via `JP2`) |
| `J41` | JST-XH 2P vertical | NC e-stop loop (jumper if unused) |
| `J42` | JST-XH 4P vertical | Neptune 3 Pro screen (5V, GND, TX, RX → ESP32-C3) |
| `J4` | USB-C | Klipper host / DFU flashing (`JP1` powers logic from USB) |
| `J5` / `J6` / `J40` | 1x4 2.54 mm header | STM32 SWD / ESP32-C3 UART / I2C |

## Klipper pin map

A ready-to-edit starter config is in [`klipper/noctoboard-rev05.cfg`](klipper/noctoboard-rev05.cfg).

| Driver | Socket / Motor | STEP | DIR | UART | DIAG (jumper) |
|---|---|---|---|---|---|
| 1 | `U7` / `J8` | `PD6` | `PD7` | `PD5` | `PB3` (`JP3`) |
| 2 | `U8` / `J9` | `PD2` | `PD3` | `PC12` | `PD4` (`JP4`) |
| 3 | `U9` / `J10` | `PA15` | `PC10` | `PA10` | `PC11` (`JP5`) |
| 4 | `U10` / `J11` | `PC9` | `PA8` | `PC8` | `PA9` (`JP6`) |
| 5 | `U13` / `J43` | `PD15` | `PC6` | `PC7` | `PD14` (`JP19`) |
| 6 | `U14` / `J44` | `PD12` | `PD11` | `PD13` | `PD10` (`JP20`) |
| 7 | `U15` / `J45` | `PB13` | `PB12` | `PB15` | `PB10` (`JP21`) |
| 8 | `U16` / `J46` | `PE14` | `PE13` | `PE15` | `PE12` (`JP22`) |

| Function | Pin(s) | Function | Pin(s) |
|---|---|---|---|
| Shared stepper enable (not inverted, via e-stop FET) | `PA4` | Hotend / bed heater | `PA1` / `PA2` |
| T0 hotend / TB bed | `PC1` / `PC0` | T1 / T2 / T3 | `PC2` / `PC3` / `PA0` |
| Fans 1–4 (`J21`–`J24`) | `PE1` / `PE0` / `PE2` / `PE3` | Fans 5–8 (`J25`–`J28`) | `PE4` / `PE5` / `PE6` / `PC5` |
| Endstops A / B / C / AUX | `PE10` / `PE7` / `PE9` / `PE8` | Filament 1 / 2 | `PC4` / `PA6` |
| Probe (`J19`) | `PB1` | BLTouch sensor / servo (`J20`) | `PB0` / `PE11` |
| APA102 clk / data | `PA5` / `PA7` | NeoPixel | `PA3` |
| USB D- / D+ | `PA11` / `PA12` | CAN RX / TX | `PD0` / `PD1` |
| ESP32 link (USART3 RX / TX) | `PD8` / `PD9` | I2C SCL / SDA | `PB8` / `PB9` |
| Status LED `D7` (active low) | `PC13` | SWD | `PA13` / `PA14` |

Each TMC2209 gets its own UART pin, so leave `uart_address` at `0`.

## Neptune 3 Pro toolhead

This board is wired for our salvaged Neptune 3 Pro hotend/extruder, bed, and screen:

- **Heater (24V 40W):** `J12` (`PA1`)
- **Hotend thermistor (EPCOS 100K):** `J14` (`PC1`)
- **Bed thermistor:** `J15` (`PC0`)
- **Heatbreak / part-cooling fans:** `J21` (`PE1`) / `J22` (`PE0`)
- **Filament runout sensor:** `J35` (`PC4`)
- **Probe:** `J19` (`PB1`, verify 5V vs 24V and set `JP7`)
- **Screen:** `J42` (5V, GND, TX, RX routed to the ESP32-C3)

Double-check wire colors and pin order before plugging any factory harness in.

## flashing

**STM32F446 (Klipper):**
1. In `make menuconfig`, select **STM32F446**, **12 MHz crystal**, **USB (PA11/PA12)**, and **No bootloader** (or 32 KiB if using Katapult).
2. Hold **BOOT** (`SW2`), tap **RESET** (`SW1`), and release **BOOT** to enter DFU mode.
3. Run `make flash FLASH_DEVICE=0483:df11` over USB-C. Fit `JP1` if powering logic over USB without 24V.

ST-Link recovery is on `J5`.

**ESP32-C3 (`U5`):**
1. Connect a USB-UART adapter to `J6` (`GND`, `TX`, `RX`, `3V3`).
2. Hold **ESP BOOT** (`SW3`), tap **ESP RESET** (`SW4`), and flash via `esptool` or Arduino/PlatformIO.
3. Communicate with the STM32 over UART1 (`PD8`/`PD9` on the STM32 side).

## safety

- Opening `J41` (NC e-stop loop) disables all 8 stepper drivers in hardware.
- Heaters stay pulled off and drivers stay disabled during reset/boot until Klipper takes control.
- All three 24V inputs have fuses, reverse-polarity protection, and TVS diodes; thermistor inputs use BAV99 clamps.
- Still recommended off-board: a mains e-stop switch on your PSU and an AC-rated ~130 °C thermal cutoff for heated beds.

## fabrication & ordering

All JLCPCB fabrication files are in [`production/`](production/):

- `production/NoctoBoard-gerbers.zip` — 4-layer Gerbers + Excellon drill files
- `production/jlc-bom.csv` — unified 57-line BOM (298 placed parts, all with LCSC numbers)
- `production/jlc-cpl.csv` — top-side pick-and-place file
- `production/plug-in-parts.csv` — fuses, jumper caps, 8x TMC2209 StepSticks, and JST housings
- [`production/ORDERING.md`](production/ORDERING.md) — JLCPCB order settings, preview checks, and current LCSC stock notes
- [`BOM.csv`](BOM.csv) — full parts list with unit pricing and stock snapshot

## tooling & ai disclosure

![AI-Assisted](https://img.shields.io/badge/AI-Assisted-blue)

**Tooling & AI Disclosure:** NoctoBoard's architecture, part selection, schematic design, board layout, and hand-routed power/fan stages were designed by Jonah N & Chase D. AI tools (Gemini / Antigravity) were used as an engineering assistant along the way for datasheet sanity checks, DRC/ERC review, debugging helper Python scripts (like silkscreen formatting and BoardSnap), and experimenting with scripted layout cleanup.

(most automated scripts used to route ect were redone by me) 

## license

Do whatever you want with it — open hardware, no warranty.

---

made by Jonah Novoseller ([Kingdragoncat](https://github.com/Kingdragoncat)) & Chase D
