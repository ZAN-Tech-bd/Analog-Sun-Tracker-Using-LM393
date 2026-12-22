# Complete Pinout & Wiring Reference — Analog Sun-Tracker (`LM393`)

This document provides the exact physical pinouts, pin-by-pin connections, and verified multimeter test points for the **ZAN Tech Analog Sun-Tracker (`LM393` + `LM7805` + Dual `5V` Active-LOW Relays + `LXW-16` Limit Switches + Yellow BO Motor)**.

<p align="center">
  <img src="docs/diagrams/wiring_diagram.svg" alt="Complete Wiring Diagram" width="100%"/>
</p>

---

## 1. Physical Component Pinouts

### A. `LM7805` Voltage Regulator (TO-220)
Hold with the **black plastic printed face toward you** and legs pointing **down**:
```text
      ┌───────┐
      │ 7805  │
      └──┬┬┬──┘
         │││
   IN(1) ┘│└ OUT(3) -> +5.0V Rail
          │
       GND(2)
```
- **Pin 1 (Left):** `IN` (`+7.4V – 8.4V` from 2S Li-ion battery via ON/OFF switch)
- **Pin 2 (Middle):** `GND` (Common Ground)
- **Pin 3 (Right):** `OUT` (**Regulated `+5.0V` Rail**)

### B. `LM393` Dual Comparator (8-Pin DIP)
Hold with the **top notch / dot facing UP**, count counter-clockwise:
```text
         ┌───∪───┐
OUT1  ─ 1│       │8 ─ VCC (+5V)
IN1(-)─ 2│ LM393 │7 ─ OUT2
IN1(+)─ 3│       │6 ─ IN2(-)
GND   ─ 4│       │5 ─ IN2(+)
         └───────┘
```

### C. `ZHONG SHUN LXW-16` Limit Switch
Hold with the **`ZHONG SHUN` diagram side facing you** (see [`docs/images/components/limit-switch-lxw16-pinout.jpg`](docs/images/components/limit-switch-lxw16-pinout.jpg)):
- **Bottom separate metal tab (`1`):** `COM`
- **Upper side metal tab (`2`):** `NC` *(Normally Closed — used)*
- **Lower side metal tab (`3`):** `NO` *(Normally Open — leave unused)*

### D. Blue `5V` Active-LOW Relay Module (`SRD-05VDC-SL-C`)
Hold with the **3 blue screw terminals facing DOWN** and `IN / GND / VCC` header pins facing UP:
- **Left screw (`常开`):** `NO` (Normally Open)
- **Middle screw (`公共端`):** `COM` (Common)
- **Right screw (`常闭`):** `NC` (Normally Closed)
- **Trigger Behavior:** Active-LOW (`IN = GND` turns relay & Green LED **ON**; `IN = Open/HIGH` turns relay **OFF**).

### E. `1N4007` Silicon Diodes (Speed Control)
- **Black body end** = Anode (`+`)
- **Silver band end** = Cathode (`−`)
- All 3 series diodes have their **silver bands pointing toward `V_motor`** (away from `+5V`).

---

## 2. Stage-by-Stage Pin-by-Pin Wiring Tables

### Stage 1 — Power Supply (`2S Battery → LM7805 → +5V Rail`)

| From | To | Polarity / Notes |
| :--- | :--- | :--- |
| 2S Li-ion Battery `(+)` (`7.4V–8.4V`) | ON/OFF Switch → `LM7805 Pin 1 (IN)` | Keep cells charged `≥ 7.2V` |
| 2S Li-ion Battery `(-)` | `LM7805 Pin 2 (GND)` + Breadboard **`GND` Rail** | Common Ground |
| `LM7805 Pin 3 (OUT)` | Breadboard **`+5V` Rail** | Verified output: `4.95V – 5.10V` |
| `100µF 25V` Capacitor | `(+)` → `Pin 1 (IN)`, `(-)` white stripe → **`GND`** | Input decoupling |
| `470µF 25V` Capacitor | `(+)` → **`+5V` Rail**, `(-)` white stripe → **`GND`** | Motor surge buffer |
| `0.1µF (104)` Ceramic Cap | **`LM393 Pin 8 (+5V)`** ↔ **`LM393 Pin 4 (GND)`** | High-frequency noise decoupling |

---

### Stage 2 — Dual LDR Sensor, Night-Balance & RC Filter (`M` & `M_filt`)

| Component | End 1 | End 2 | Role |
| :--- | :--- | :--- | :--- |
| `LDR1` + `100kΩ` (parallel) | **`+5V` Rail** | Node **`M`** | Side A sensing + dark balance |
| `LDR2` + `100kΩ` (parallel) | Node **`M`** | **`GND` Rail** | Side B sensing + dark balance |
| `2.2kΩ` Resistor | Node **`M`** | Node **`M_filt`** | RC low-pass filter (`τ ≈ 0.10s`) |
| `47µF 25V` Capacitor | `(+)` → **`M_filt`** | `(-)` white stripe → **`GND`** | Suppresses 100Hz indoor light flicker |

---

### Stage 3 — Dead-Band Threshold Ladder (`H` & `L`)

| Resistor | End 1 | End 2 | Verified Node Voltage (at `5.10V`) |
| :--- | :--- | :--- | :--- |
| `R1 (10kΩ)` | **`+5V` Rail** | Node **`H`** | **`H ≈ 3.04V`** |
| `R2 (4.7kΩ)` | Node **`H`** | Node **`L`** | Dead-band width `≈ 0.98V` |
| `R3 (10kΩ)` | Node **`L`** | **`GND` Rail** | **`L ≈ 2.06V`** |

---

### Stage 4 — `LM393` Comparator + `LXW-16` Limit Switches + Relay Control

| LM393 Pin | Connects To | Function |
| :---: | :--- | :--- |
| **Pin 8** | **`+5V` Rail** | IC VCC |
| **Pin 4** | **`GND` Rail** | IC GND |
| **Pin 3 (`IN1+`)** | Node **`H`** (`≈3.04V`) | Upper dead-band reference |
| **Pin 2 (`IN1-`)** | Node **`M_filt`** | Filtered sensor input |
| **Pin 5 (`IN2+`)** | Node **`M_filt`** | Filtered sensor input |
| **Pin 6 (`IN2-`)** | Node **`L`** (`≈2.06V`) | Lower dead-band reference |
| **Pin 1 (`OUT1`)** | `LS1 (1 COM)` → `LS1 (2 NC)` → **`Relay 1 IN`** | Active-LOW trigger for Relay 1 |
| **Pin 7 (`OUT2`)** | `LS2 (1 COM)` → `LS2 (2 NC)` → **`Relay 2 IN`** | Active-LOW trigger for Relay 2 |
| **Relay 1 & 2 Power** | `VCC` → **`+5V` Rail**, `GND` → **`GND` Rail** | Module coil & LED power |

---

### Stage 5 — Speed-Control Diodes + Relay H-Bridge + Yellow BO Gear Motor

| Connection | From | To | Notes |
| :--- | :--- | :--- | :--- |
| `V_motor` Drop Chain | **`+5V` Rail** → `D1` → `D2` → `D3` (`3× 1N4007`) | Node **`V_motor`** (`≈3.0V`) | All 3 silver bands point toward `V_motor` |
| Relay 1 `NO` (`常开`) | Relay 1 Left Screw | Node **`V_motor`** | Forward power |
| Relay 2 `NO` (`常开`) | Relay 2 Left Screw | Node **`V_motor`** | Reverse power |
| Relay 1 `NC` (`常闭`) | Relay 1 Right Screw | **`GND` Rail** | Ground / dynamic brake |
| Relay 2 `NC` (`常闭`) | Relay 2 Right Screw | **`GND` Rail** | Ground / dynamic brake |
| Relay 1 `COM` (`公共端`) | Relay 1 Middle Screw | **Yellow BO Motor Wire A** | Swap Wire A & B if turning away from light |
| Relay 2 `COM` (`公共端`) | Relay 2 Middle Screw | **Yellow BO Motor Wire B** | |

---

## 3. Verified Multimeter Checkpoints (Black Probe on `GND`)

| Test Point | Expected Value | Meaning |
| :--- | :---: | :--- |
| Battery Pack Input (`LM7805 Pin 1`) | `7.2V – 8.4V` | Healthy 2S Li-ion pack |
| `+5V` Rail (`LM7805 Pin 3`) | `4.95V – 5.10V` | Regulated supply healthy |
| Node `H` | `≈ 3.04V` | High threshold set |
| Node `L` | `≈ 2.06V` | Low threshold set |
| `M_filt` (Normal Room Light / Dark) | `2.15V – 2.95V` | Inside dead-band (Both Relays OFF) |
| `M_filt` (Flashlight on `LDR1`) | `> 3.50V` | Relay 1 ON (Motor Forward) |
| `M_filt` (Flashlight on `LDR2`) | `< 1.50V` | Relay 2 ON (Motor Reverse) |
