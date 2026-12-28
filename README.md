# charge-pump-ltspice
LTspice transient comparison of 1N4148 diode and NMOS charge pumps from a 1.8 V input.
<div align="center">

# Charge Pump Architectures in LTspice

**1N4148 Diode Pump vs. Behavioral NMOS Charge Pump (1.8 V Nominal Input)**

[![Simulator](https://img.shields.io/badge/Simulator-LTspice-blue?logo=circuitverse&logoColor=white)](#how-to-reproduce)
[![Domain](https://img.shields.io/badge/Domain-Analog%20%26%20Mixed--Signal-0A66C2)](#architecture-comparison)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

</div>

> **Quick note on measurement fairness:** Both simulations start from a **1.8 V** DC reference (`V1`), but the **MOSFET** circuit uses an auxiliary **5.4 V** pulse rail (`V3`) alongside 1.8 V pulses (`V2`, `V4`) and an ideal `Vto=0` NMOS model. Treat the MOSFET gain as a **behavioral/bootstrapped reference**, not a strict single-rail 1.8 V apples-to-apples boost.

---

## Executive Summary & Gain Metrics

| Metric | 1N4148 Diode Pump (`Diode.asc`) | NMOS Charge Pump (`MOSFET.asc`) | Delta (MOSFET − Diode) |
| :--- | :---: | :---: | :---: |
| **Measured Output** | **2.691 V** (`V(o/p)` @ `97.235 ms`) | **3.541 V** (`V(n002)` @ `2.5 ms`) | **+0.850 V** |
| **Voltage Gain ($V_{out} / 1.8\text{ V}$)** | **1.495×** (+3.48 dB) | **1.967×** (+5.88 dB) | **+0.472×** (+2.40 dB) |
| **Net Boost ($\Delta V = V_{out} - 1.8\text{ V}$)** | **+0.891 V** | **+1.741 V** | **+0.850 V** |
| **Cursor Time Reference** | `97.235 ms` (in `200 ms` sweep) | `2.500 ms` (in `5 ms` sweep) | ~38.9× faster cursor mark |
| **Load Resistor (`R1`)** | `100 kΩ` | `100 kΩ` | Matched |

---

## Architecture Comparison

| Dimension | Diode Charge Pump | NMOS Charge Pump |
| :--- | :--- | :--- |
| **Switching Elements** | `D1`, `D2` (`1N4148` diodes) | `M3`, `M4` (`testnmos`, `.model testnmos NMOS(Vto=0 Kp=0.1)`) |
| **Capacitors** | `C1 = 1 µF`, `C2 = 10 µF` | `C1 = 10 nF`, `C2 = 100 nF` |
| **Sources / Clocks** | `V1 = 1.8 V`, `V2 = PULSE(0 1.8 0 10n 10n 5u 10u)` | `V1 = 1.8 V`, `V2 = PULSE(0 1.8 5u 10n 10n 5u 10u)`, `V4 = PULSE(0 1.8 0 10n 10n 5u 10u)`, `V3 = PULSE(0 5.4 5u 10n 10n 5u 10u)` |
| **Transient Directive** | `.tran 0 200m 0 100n` | `.tran 0 5m 0 10n` |
| **Primary Trade-Off** | Simple, zero extra rails, but loses headroom to diode drops | Higher output & faster settling here, but relies on `Vto=0` and a `5.4 V` pulse source |

---

## Schematics & Transient Captures

| Topology | Transient & Schematic Snapshot | Cursor Reading |
| :--- | :---: | :--- |
| **Diode Pump** | ![Diode LTspice schematic and transient](docs/diode_cursor_tran.png) | `V(o/p) = 2.6910038 V` at `97.235023 ms` |
| **MOSFET Pump** | ![MOSFET LTspice schematic and transient](docs/mosfet_cursor_tran.png) | `V(n002) = 3.5406616 V` at `2.5 ms` |

<details>
<summary><strong>Engineering Notes & Caveats (click to expand)</strong></summary>

- **Threshold / body-effect realism:** `testnmos` sets `Vto=0` and `Kp=0.1`, which removes realistic threshold voltage loss and sub-threshold leakage found in silicon processes.
- **Rail asymmetry:** `V3` swings to `5.4 V` (`3×` the `1.8 V` nominal supply), so part of the `+0.850 V` advantage over the diode circuit comes from drive/rail assumptions rather than pure switching efficiency.
- **Capacitor sizing:** The diode stage uses `1 µF` / `10 µF` (much larger RC/charge-transfer time constants) versus `10 nF` / `100 nF` on the NMOS stage.
- **Repo hygiene:** Rename `n002` to `vout` in `MOSFET.asc` and crop out OS/window chrome for final portfolio shots.

</details>

---

## Repository Layout

```text
charge-pump-ltspice/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── diode_cursor_tran.png
│   └── mosfet_cursor_tran.png
└── projects/
    ├── 01-diode-charge-pump/
    │   └── Diode.asc
    └── 02-mosfet-charge-pump/
        └── MOSFET.asc
