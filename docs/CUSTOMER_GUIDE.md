# Analog Sun-Tracker (`LM393`) — Customer Build, Testing & Troubleshooting Guide

**Developed & Bench-Verified at ZAN Tech BD**  
**Print-Ready Version:** Open [`CUSTOMER_GUIDE.html`](CUSTOMER_GUIDE.html) in Chrome/Safari and click **Print / Save PDF**.

---

## 1. How the Circuit Works

This project tracks sunlight or a mobile flashlight automatically **without any microcontroller**:

1. **Dual-LDR Voltage Divider + Separator:** `LDR1` (Side A) and `LDR2` (Side B) sit on opposite edges of the solar panel head. When light hits one side stronger than the other, the voltage at node **`M`** rises (toward `5V`) or falls (toward `0V`).
2. **Night-Drift Protection & Flicker Filter:** Two **`100kΩ`** resistors in parallel with `LDR1` and `LDR2` anchor node **`M`** at `~2.5V` in total darkness so mismatched LDRs cannot falsely trigger a relay at night. A **`2.2kΩ + 47µF`** RC low-pass filter (`τ ≈ 0.1s`) removes 100Hz room light flicker.
3. **Window Comparator (`LM393`) with Dead-Band:** The `10kΩ – 4.7kΩ – 10kΩ` ladder sets **`H ≈ 3.04V`** and **`L ≈ 2.06V`**.
   - `2.06V < M_filt < 3.04V`: Both `LM393` outputs stay open (HIGH) → **Both relays OFF → Motor STOP**.
   - `M_filt > 3.04V`: `LM393 Pin 1` pulls **LOW** → **Relay 1 ON → Motor Forward**.
   - `M_filt < 2.06V`: `LM393 Pin 7` pulls **LOW** → **Relay 2 ON → Motor Reverse**.
4. **End-Stop Safety (`LXW-16`):** Each limit switch (`1:COM` and `2:NC`) breaks its relay's `IN` line when hit at the physical end-stop, while still allowing the opposite relay to return the panel.
5. **Diode Speed Control + Relay H-Bridge:** Three `1N4007` diodes in series drop `+5V` to **`~3.0V` (`V_motor`)** so the Yellow BO Gear Motor turns smoothly without overshooting, while the two `NC → GND` contacts provide instant electromagnetic braking when stopped.

---

## 2. Step-by-Step Modular Testing Procedure

Always test one stage at a time before moving on (refer to [`../PINOUT.md`](../PINOUT.md) and [`diagrams/wiring_diagram.svg`](diagrams/wiring_diagram.svg)):

1. **Stage 1 — Power Rail (`LM7805`):** Connect `2S Li-ion (7.4V–8.4V)` → ON/OFF switch → `LM7805` (`100µF` input, `470µF + 0.1µF` output). Confirm `+5V` rail reads **`4.95V – 5.10V`** and `LM7805` stays cool.
2. **Stage 2 — Relay Module Check:** Power both `SRD-05VDC-SL-C` modules (`VCC = +5V`, `GND = 0V`). Touch `IN` briefly to `GND` — Green LED lights up and relay clicks (**Active-LOW confirmed**).
3. **Stage 3 — Sensor & Dead-Band Check (without `LM393`):** Wire `LDR1/LDR2 || 100kΩ`, `2.2kΩ + 47µF`, and `10kΩ – 4.7kΩ – 10kΩ`. Verify with multimeter:
   - `H ≈ 3.04V`, `L ≈ 2.06V`
   - Normal room light `M_filt` sits strictly between `L` and `H`
   - Flashlight on `LDR1` → `M_filt > 3.5V`; Flashlight on `LDR2` → `M_filt < 1.5V`
4. **Stage 4 — `LM393` + `LXW-16` + Relay Test (without Motor):** Insert `LM393` and connect `LS1`, `LS2`, and both relays. Verify:
   - Normal room light → Both relay Green LEDs **OFF**
   - Flashlight on `LDR1` → Relay 1 **ON**; pressing `LS1` immediately turns it **OFF**
   - Flashlight on `LDR2` → Relay 2 **ON**; pressing `LS2` immediately turns it **OFF**
5. **Stage 5 — Speed Diodes + H-Bridge + Yellow BO Motor:** Wire `3× 1N4007` (`+5V → V_motor`) and connect Relay `NO/COM/NC` terminals to the BO motor. Verify smooth Forward/Reverse rotation and instant limit-switch stop.
6. **Stage 6 — Mechanical Direction & Calibration:**
   - Mount the mini solar panel and `LDR1/LDR2` on the rotating arm with flexible slack wires.
   - Shine a phone flashlight on `LDR1` — the panel MUST rotate **toward `LDR1`**. If it rotates away, simply **swap the two BO Motor wires** at Relay 1 `COM` and Relay 2 `COM`.
   - Confirm `LS1` sits at the travel end of Direction 1 and `LS2` at the travel end of Direction 2.

---

## 3. Troubleshooting Guide

| Symptom | Most Likely Cause | Solution |
| :--- | :--- | :--- |
| Panel rotates **away** from light | Motor polarity reversed | Swap the two BO Motor wires at Relay 1 `COM` & Relay 2 `COM`. |
| One relay stays ON in ambient room light | `M_filt` outside `[L, H]` | Increase `R2` from `4.7kΩ` to `5.6kΩ` or `6.8kΩ` to widen dead-band. |
| Motor spins too fast / overshoots | `V_motor` too high | Add a 4th `1N4007` diode in series (`≈ 2.3V`). |
| Motor too weak to click `LXW-16` | `V_motor` too low or weak battery | Remove 1 diode (`2× 1N4007 ≈ 3.7V`) and recharge 2S Li-ion (`≥ 7.4V`). |
| Relay drops out when motor starts | Battery `< 7.0V` or loose power wire | Recharge 18650 cells; verify `470µF` capacitor on `+5V` rail. |
| Pressing `LS1` stops the wrong direction | Limit switches swapped | Swap `LS1` and `LS2` physical positions or signal wires. |

---

## 4. University Presentation / Viva Q&A Points

- **Why use `LM393` instead of an Arduino?**  
  An `LM393` dual open-collector comparator implements a hardware **Window Comparator** with dead-band control — lower cost, zero software bugs, instant response, and pure analog circuit operation.
- **Why add `100kΩ` resistors across the LDRs and `2.2kΩ + 47µF` at `M`?**  
  Cheap LDRs vary widely in dark resistance (`500kΩ – 5MΩ`), which can cause false triggers at night; the parallel `100kΩ` resistors guarantee `M ≈ 2.5V` in the dark. The `2.2kΩ + 47µF` RC filter (`τ ≈ 0.1s`) rejects 100Hz classroom AC light flicker.
- **Why use `LM7805` and `3× 1N4007` diodes?**  
  `LM7805` keeps the `5V` relay coils and comparator thresholds rock-steady as the `7.4V` Li-ion pack discharges, while the `~2.1V` forward voltage drop across three silicon diodes slows the BO motor cleanly to prevent overshoot.
