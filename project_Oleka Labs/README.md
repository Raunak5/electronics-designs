# STM32G431 3.52″ E-Ink Display Board (`epd_g431_board`)

Custom 4-layer, single-sided SMT PCB designed in **KiCad 9.0.3** to drive a **Waveshare 3.52″ B/W (240 × 360) raw e-Paper panel (V1.1)** via 4-wire SPI, targeting a **JLCPCB `JLC04161H-7628`** manufacturing workflow.

---

#### Documentation & Schematic

- Full Schematic PDF (All Sheets): [docs/epd_g431_board.pdf](docs/epd_g431_board.pdf)

- Inline Schematic Previews:
  - 01_Power: docs/schematic_svg/epd_g431_board-01_Power.svg
  - 02_MCU_Debug: docs/schematic_svg/epd_g431_board-02_MCU_Debug.svg
  - 03_Eink_Display: docs/schematic_svg/epd_g431_board-03_Eink_Display.svg

---

## Hardware Overview

| Feature                   | Specification                                                                                                  |
|:------------------------- |:-------------------------------------------------------------------------------------------------------------- |
| **MCU**                   | `STM32G431CBT6` (Arm Cortex-M4, 170 MHz, LQFP-48)                                                              |
| **Display**               | Waveshare 3.52″ B/W V1.1 raw EPD panel (`240 × 360`, `54.41 × 84.70 mm` outline)                               |
| **Display Interface**     | 24-pin `0.5 mm` FPC (`Hirose FH12-24S-0.5SH`), 4-wire SPI (`BS` tied to `GND`, $\le 4\text{ MHz}$)             |
| **Power & USB**           | USB-C 2.0 (`GCT USB4105`), `USBLC6-2SC6` ESD protection, `500 mA` PPTC fuse, `AP2112K-3.3` LDO                 |
| **E-Ink Power Stage**     | `AO3401A` high-side load switch, `BSS138` boost driver (`68 µH`), `MBR0540` Schottky diodes                    |
| **Debug & UI**            | `2×5` 1.27 mm ARM SWD header (`J2`), `1×4` UART debug header (`J3`), `RESET`/`BOOT0` buttons, `PWR`/`USR` LEDs |
| **Board Size & Assembly** | `85 × 55 mm` rounded (`2 mm` radius), 4× `M3` corner mounting holes, single-sided `F.Cu` SMT                   |

---

## 4-Layer PCB Stackup (`JLC04161H-7628`)

| Layer                        | Role                         | Thickness            | Notes                                           |
|:---------------------------- |:---------------------------- |:--------------------:|:----------------------------------------------- |
| **`F.Cu`**                   | Top Signal + Components      | `0.035 mm` (1 oz)    | USB diff pair, SPI, boost switching loop        |
| *Dielectric 1*               | Prepreg `7628 × 1`           | `0.2104 mm`          | $\varepsilon_r \approx 4.4$                     |
| **`In1.Cu`** (`In1.Cu:GND`)  | Solid `GND` Plane            | `0.0152 mm` (0.5 oz) | Kept unbroken beneath `USB_DM`/`USB_DP` and MCU |
| *Dielectric 2*               | FR-4 Core                    | `1.065 mm`           | $\varepsilon_r \approx 4.6$                     |
| **`In2.Cu`** (`In2.Cu:+3V3`) | `+3V3` Power Plane           | `0.0152 mm` (0.5 oz) | Board-wide power pour                           |
| *Dielectric 3*               | Prepreg `7628 × 1`           | `0.2104 mm`          | $\varepsilon_r \approx 4.4$                     |
| **`B.Cu`**                   | Bottom Overflow + `GND` Pour | `0.035 mm` (1 oz)    | Minimal overflow routing + ground pour          |

### Netclasses

- **`Default`:** `0.20 mm` trace width, `0.15 mm` clearance, `0.60 / 0.30 mm` vias
- **`Power` (`*VBUS_RAW`, `+5V`, `+3V3`, `*EPD_3V3`):** `0.50 mm` width, `0.20 mm` clearance
- **`HV_EPD` (`*SW_BOOST`, `*CP_NEG`, `*VGH`, `*VGL`, `*VSH`, `*VSL`, `*VDHR`, `*VCOM`):** `0.30 mm` width, `0.20 mm` clearance
- **`USB_Diff` (`USB_DM`, `USB_DP`):** `0.244 mm` width, `0.15 mm` gap (`90 Ω` nominal on `JLC04161H-7628`)

---

## Project Structure

```text
project_Oleka Labs/
├── README.md
├── docs/                                # Schematic PDF / SVG exports & renders
├── firmware/                            # Firmware directory
└── hardware/
    └── epd_g431_board/
        ├── epd_g431_board.kicad_pro
        ├── epd_g431_board.kicad_sch     # Root hierarchical sheet
        ├── power.kicad_sch              # Sheet 1: 01_Power
        ├── MCU_Debug.kicad_sch          # Sheet 2: 02_MCU_Debug
        ├── Eink_Display.kicad_sch       # Sheet 3: 03_Eink_Display
        ├── epd_g431_board.kicad_pcb     # 4-layer PCB layout (85 × 55 mm)
        └── epd_g431_board.kicad_dru     # Scoped J1 USB4105 hole-clearance rule
```

---

## Verification & Known Rev 1.0 Notes

- **ERC & DRC:** `0` errors and `0` unconnected items in KiCad 9.0.3 (`kicad-cli pcb drc --schematic-parity`).
- **Scoped Custom Rule (`epd_g431_board.kicad_dru`):** Allows `0.19 mm` minimum `hole_clearance` *strictly* between `J1`'s (`USB4105`) NPTH locating pegs and its own `GND` SMD pads (`A1`, `A12`, `B1`, `B12`, actual `0.1944 mm`), preserving the global `0.2000 mm` rule across the rest of the board.
- **Schematic Parity:** `4` expected `extra_footprint` warnings for the mechanical `M3` corner mounting holes (`H1–H4`).
- **Waveshare 3.52″ V1.1 PDF (Sec. 11) Verification — Check Before Ordering:**
  - `L1` = `68 µH` (confirmed)
  - **`R10` (`RESE`)** = **`3 Ω`** in Sec. 11 (`R2`) — update from `0.47R (VERIFY)` before ordering
  - **`C15`** (flying cap) = **`4.7 µF / 50 V`** in Sec. 11 (`C3`) — update from `1uF` and verify voltage ratings
  - **`C14–C17`, `C21–C23`** — specify **`50 V X7R`** in BOM/`MPN` fields
  - `D3–D5` use `MBR0540` (40 V) as a drop-in upgrade over Waveshare's `MBR0530` (30 V)
  - Firmware SPI clock must remain **$\le 4\text{ MHz}$** (`t_cycle` min `250 ns`).

---

## Reference Documentation

- Waveshare `3.52inch e-Paper V1.1` User Manual (Mechanical drawing, Pinout, Timing, Sec. 11 Application Circuit)