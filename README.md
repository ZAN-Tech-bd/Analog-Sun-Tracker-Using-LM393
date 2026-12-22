# Analog Sun-Tracker Using LM393 (No Microcontroller)

<p align="center">
  <img src="docs/images/final/sun-tracker-top-view.jpg" alt="ZAN Tech Analog Sun-Tracker Final Hardware Build" width="88%"/>
</p>

A **100% pure analog, microcontroller-free Sun-Tracker** built around an **`LM393` Dual Window Comparator** with **Dead-Band Control**, **Dual `5V` Active-LOW Relay H-Bridge**, **`LXW-16` Mechanical Limit Switches**, **Night-Drift & Indoor Flicker Filtering**, **`LM7805` Regulated `5V` Power**, and a **Yellow BO Gear Motor** with silicon-diode speed control.

Designed and bench-verified at **ZAN Tech BD** for university circuits courses, hands-on analog electronics education, and live sunlight / mobile-flashlight tracking demonstrations — **zero Arduino, zero firmware, zero coding**.

---

## Final Hardware Showcase & Live Demo

| Top View (Solar Panel, Dual LDRs, Limit Switches & Breadboard) | Reverse-Angle Full Assembly (2S Li-ion Pack & Relay H-Bridge) |
| :---: | :---: |
| <img src="docs/images/final/sun-tracker-top-view.jpg" alt="Analog Sun-Tracker Top View" width="420"/> | <img src="docs/images/final/sun-tracker-full-assembly.jpg" alt="Analog Sun-Tracker Full Assembly" width="420"/> |

> **Live Hardware Demonstration Video:** Watch the tracker smoothly follow a moving light source and stop at the mechanical limits in [`docs/videos/live-flashlight-tracking-demo.mp4`](docs/videos/live-flashlight-tracking-demo.mp4).

---

## Verified Circuit & Wiring Diagram

<p align="center">
  <img src="docs/diagrams/wiring_diagram.svg" alt="Analog Sun-Tracker Verified Wiring Diagram" width="100%"/>
</p>

*(For printable customer handouts, open [`docs/CUSTOMER_GUIDE.html`](docs/CUSTOMER_GUIDE.html) in any browser and click **Print / Save PDF**.)*

---

## Key Features

- **Zero Microcontroller / Pure Analog Design:** Runs entirely on an **`LM393`** dual open-collector voltage comparator IC — ideal for analog electronics and circuits courses.
- **Dead-Band Window Comparator (`2.06V – 3.04V`):** Precision `10kΩ – 4.7kΩ – 10kΩ` resistor ladder eliminates motor hunting/oscillation once the solar panel aligns with the light source.
- **Night-Drift Protection (`100kΩ` Parallel Balancing):** Two `100kΩ` resistors in parallel with `LDR1` and `LDR2` keep the sensor midpoint safely locked inside the dead-band in complete darkness, even if the two LDRs have mismatched dark resistances.
- **Classroom Flicker Filter (`2.2kΩ + 47µF`, `τ ≈ 0.1s`):** Smooths 100Hz indoor fluorescent/LED tube light flicker so the relays switch crisply without chattering.
- **Safe Relay H-Bridge + Dynamic Braking:** Two `5V` Active-LOW `SRD-05VDC-SL-C` relay modules reverse the Yellow BO Gear Motor cleanly with zero shoot-through risk and instant braking when both relays are OFF.
- **Mechanical End-Stop Protection:** Two `ZHONG SHUN LXW-16` micro limit switches wired in Normally Closed (`NC`) mode cut each relay's trigger signal at the physical travel limits while still permitting reverse travel when light shifts back.
- **Smooth Diode Speed Control (`3× 1N4007`):** Drops the `5V` rail to `~3.0V` (`V_motor`) so the Yellow BO Gear Motor turns gently without overshooting the target light.
- **Regulated Portable Power:** Powered by `2× 3.7V` 18650 Li-ion batteries in series (`7.4V–8.4V`) regulated to a rock-solid `5.0V` rail via `LM7805`.

---

## Operating Logic & Verified Bench Measurements

| Condition | Filtered Sensor (`M_filt`) | LM393 Outputs | Relay State | Yellow BO Motor |
| :--- | :---: | :---: | :---: | :---: |
| **Ambient / Balanced / Dark** | `2.06V < M_filt < 3.04V` *(bench: `2.24V`)* | `OUT1 = OPEN`, `OUT2 = OPEN` | Both OFF | **STOP (Braked)** |
| **Bright Light on `LDR1`** | `M_filt > 3.04V` *(bench: `3.76V`)* | `OUT1 = LOW`, `OUT2 = OPEN` | **Relay 1 ON** | **FORWARD** |
| **Bright Light on `LDR2`** | `M_filt < 2.06V` *(bench: `0.71V`)* | `OUT1 = OPEN`, `OUT2 = LOW` | **Relay 2 ON** | **REVERSE** |
| **`LS1` or `LS2` Pressed** | Any | Trigger line cut (`NC` opens) | That Relay OFF | **END-STOP** |

---

## Hardware Components (BOM)

| Component | Specification / Value | Qty | Photo |
| :--- | :--- | :-: | :---: |
| **Dual Comparator IC** | `LM393` (8-Pin DIP) + 8-Pin IC Base | 1 | — |
| **Voltage Regulator** | `LM7805` (`5V` Linear Regulator, TO-220) | 1 | — |
| **5V Relay Module** | `SRD-05VDC-SL-C` 1-Channel (**Active-LOW**) | 2 | <img src="docs/images/components/relay-5v-srd-active-low.jpg" width="120"/> |
| **Limit Switch** | `ZHONG SHUN LXW-16` SPDT (`COM / NC / NO`) | 2 | <img src="docs/images/components/limit-switch-lxw16-pinout.jpg" width="120"/> |
| **Gear Motor** | Yellow BO DC Gear Motor (`3V–6V`) | 1 | — |
| **Light Sensors** | `5mm` Photoresistor (LDR — matched pair) | 2 | — |
| **Diodes** | `1N4007` Silicon Rectifier Diode (speed drop) | 3 | — |
| **Resistors (¼W)** | `10kΩ` (×2), `4.7kΩ` (×1), `2.2kΩ` (×1), `100kΩ` (×2) | 6 | — |
| **Capacitors** | `470µF 25V`, `100µF 25V`, `47µF 25V`, `0.1µF (104)` | 4 | — |
| **Power Pack** | `2× 3.7V` 18650 Li-ion + 2S Holder + Rocker Switch | 1 set | — |
| **Panel & Base** | Mini Solar Panel, PVC/Foamboard Frame, Breadboard & Wires | 1 set | — |

---

## Repository Structure

```text
Analog-Sun-Tracker-Using-LM393/
├── README.md                                   # Project overview, photos, diagram & BOM
├── PINOUT.md                                   # Complete pin-by-pin wiring & test voltages
├── .gitignore
└── docs/
    ├── CUSTOMER_GUIDE.md                       # Full build, testing, troubleshooting & viva guide
    ├── CUSTOMER_GUIDE.html                     # Print-ready PDF customer manual (with inline SVG)
    ├── diagrams/
    │   └── wiring_diagram.svg                  # Verified color-coded circuit & pinout diagram
    ├── images/
    │   ├── components/
    │   │   ├── limit-switch-lxw16-pinout.jpg   # LXW-16 terminal markings (1:COM, 2:NC, 3:NO)
    │   │   ├── limit-switch-lxw16-specs.jpg    # LXW-16 ratings (16A 250V~)
    │   │   └── relay-5v-srd-active-low.jpg     # Blue 5V Active-LOW relay module
    │   └── final/
    │       ├── sun-tracker-top-view.jpg        # Completed build (top view)
    │       └── sun-tracker-full-assembly.jpg   # Completed build (full view)
    └── videos/
        └── live-flashlight-tracking-demo.mp4   # Live hardware demonstration video
```

---

## Quick Start & Documentation

1. **Identify all pins & wire step-by-step:** Follow [PINOUT.md](PINOUT.md).
2. **Modular bench testing, calibration & troubleshooting:** Read the full [Customer Build & User Guide](docs/CUSTOMER_GUIDE.md).
3. **Print / export customer PDF manual:** Open [docs/CUSTOMER_GUIDE.html](docs/CUSTOMER_GUIDE.html) in a web browser and click **Print / Save PDF**.

---

<p align="center">
  Developed &amp; Verified by <strong>ZAN Tech BD</strong>
</p>
