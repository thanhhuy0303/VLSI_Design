# VLSI_Design

A collection of coursework projects for **Digital IC Design**, implemented in CMOS 90nm technology using **Synopsys Custom Designer**. The repo contains two projects: the design and comparison of two implementations of a 2-bit 4-to-1 MUX, and the design of a 2-bit synchronous counter using JK Flip-Flops.

Both projects follow the same full-custom design flow:
**Schematic → Parametric Sweep (transistor sizing) → Functional simulation → Layout → DRC/LVS → Parasitic extraction (PEX) → Post-layout simulation.**

---

## 📁 Repo contents

### 1. Project: Design, Optimization and Evaluation of a 2-Bit 4-to-1 Multiplexer
`2_BIT_4_TO_1_MULTIPLEXER.pdf`

Compares two transistor-level CMOS implementations of a 2-bit-wide 4:1 MUX:

| Criterion | NAND-NAND | Transmission Gate |
|---|---|---|
| Transistor count | 68 | 28 |
| Layout area | 95.20 µm² | 64.28 µm² |
| Worst-case delay (extracted) | 97.9 ps | 47.0 ps |

➡️ Conclusion: the **Transmission Gate** implementation is smaller, uses fewer transistors, and is faster; the NAND-NAND implementation offers better static logic-level restoration.

*Note: the report also derives a maximum operating frequency (`f_max = 1/(tpLH+tpHL)`) from the measured delay, but this is only a rough estimate for a single combinational path — a purely combinational circuit has no clock and therefore no true operating frequency in the sequential sense.*

### 2. Lab: 2-Bit Synchronous Counter Using JK Flip-Flops
`2-BIT_SYNCHRONOUS_COUNTER_USING_JK_FLIP-FLOPS.pdf`

Built bottom-up: Inverter → NAND2 → D Latch → D Flip-Flop (master-slave) → JK Flip-Flop (D FF + NAND2 logic derived via De Morgan's theorem) → 2-bit synchronous counter following the state sequence `10 → 11 → 00 → 01 → 11`.

Control equations:
```
J1 = K1 = Q0
J0 = 1
K0 = Q1
```

---

## 🛠️ Technology & tools
- **Technology:** CMOS PDK 90nm
- **Tool:** Synopsys Custom Designer (Schematic Editor, SPICE simulator, Layout Editor, DRC/LVS)
- **Scope:** Full-custom design (no automated logic synthesis or place-and-route)

## 👥 Authors
- Nguyen Nhat Huy – 23520636
- Nguyen Thanh Huy – 23520638

University of Information Technology – Vietnam National University HCMC, Faculty of Computer Engineering.

## 📄 License
For educational purposes only.
