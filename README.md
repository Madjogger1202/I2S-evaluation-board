# I2S-evaluation-board

> Compact board to compare two DACs side‑by‑side and practice using them in real builds.  
> **DAC A:** TM8211 • **DAC B:** CJC4344H.  
> Power from **USB Type‑C (5 V)** or direct **5 V**. On‑board **3.3 V** for DACs.  
> Separate analog outputs — common power only (no cross‑loading).


![alt text](img/image.png)

---

## What’s on the board
- Two independent DAC paths:
  - **TM8211** (I²S: BCK/WS/DIN)
  - **CJC4344H** (I²S‑like: SDIN/SCLK/LRCK + MCLK, with DEM pin)
- Power options (choose one): **USB‑C 5 V** or **5 V header**
- On‑board **3.3 V** regulator for the DACs
- **Separate analog outputs** for each DAC (L/R)

> ⚠️ Do **not** connect USB‑C and the 5 V header at the same time.

---

## Digital Audio Pinout (from your schematics)

### DA2 — CJC4344H (5‑pin)
| Pin | Signal   |
|---:|:---------|
| 1  | SDIN     |
| 2  | DEM/SCLK |
| 3  | LRCK     |
| 4  | MCLK     |
| 5  | GND      |

### J4 — TM8211 (4‑pin)
| Pin | Signal |
|---:|:-------|
| 1  | BCK    |
| 2  | WS     |
| 3  | DIN    |
| 4  | GND    |

---

## Outputs
- **OUT A (TM8211):** L/R to its own connector
- **OUT B (CJC4344H):** L/R to its own connector  
*(Add exact header refs once silkscreen is final.)*

---

## Quick Use
1. Select **one** power input (USB‑C **or** 5 V header).  
2. Wire your MCU/SoC I²S to the corresponding header (TM8211 or CJC4344H).  
3. Probe the **separate** L/R outputs and compare noise/THD/clipping/drive.  
4. Iterate with different sample formats or output loads as needed.

---