# Laboratory 4: Simulated sEMG Envelope Extraction

**Course:** Biomedical Instrumentation — FIEE, Universidad Nacional Mayor de San Marcos (UNMSM)  
**Author:** Sebastian Andre Maldonado Salvatierra  
**Tools:** Google Colab, Python (`wfdb`, `NumPy`, `Matplotlib`), ngspice

---

## 1. Objective
Implement a browser-based, hardware-free virtual testbench to simulate and characterize an analog sEMG envelope detector, demonstrating the critical role of capacitive AC coupling prior to precision rectification.

---

## 2. Simulated Hardware Architecture
* **Signal Source:** ESP32 DAC (`GPIO25`, 8-bit resolution, $0\text{–}3.3\text{ V}$, $f_s = 2048\text{ Hz}$, 15 s sequence from PhysioNet *GRABMyo* dataset, Channel F12).
* **AC Coupling Stage:** $100\text{ nF}$ ceramic capacitor in series + $1\text{ M}\Omega$ resistor to GND ($f_c \approx 1.59\text{ Hz}$).
* **Precision Half-Wave Rectifier:** `TL084N` op-amp ($\pm 9\text{ V}$ dual supply) + `1N4148` switching diode + $10\text{ k}\Omega$ load resistor.
* **Buffer & Envelope Filter:** Unity-gain voltage follower (`TL084N`) + passive RC low-pass filter ($10\text{ k}\Omega$ + $10\ \mu\text{F}$ electrolytic capacitor, $\tau = 0.1\text{ s}$).

---

## 3. Experimental Simulation Results

### Comparison: Without vs. With AC Coupling ($V_E$ Envelope Output)

| Muscular Activity (5 s intervals) | Uncoupled $V_E$ Mean (Stage B) | Coupled $V_E$ Median (Stage D) | Coupled $V_E$ Peak (Stage D) | $V_{IN}$ RMS (Stage D) |
| :--- | :---: | :---: | :---: | :---: |
| **Rest** (0–5 s) | 2.261 V | **13.3 mV** | 20.5 mV | 35.0 mV |
| **Hand Close** (5–10 s) | 2.261 V | **48.8 mV** | 81.4 mV | 132.0 mV |
| **Index Extension** (10–15 s) | 2.261 V | **34.6 mV** | 67.8 mV | 95.4 mV |

### Key Findings
1. **DC Offset Bottleneck:** Without capacitive coupling, the DAC baseline ($2.261\text{ V}$) keeps $V_{IN} > 0\text{ V}$ at all times, rendering the half-wave rectifier inactive and compressing all three gestures into the same DC level.
2. **Envelope Separation:** Removing the DC offset centers $V_{IN}$ at $0\text{ V}$, yielding a clean monotonic relationship ($\text{Rest} < \text{Index Extension} < \text{Hand Close}$), with Hand Close reaching **$3.7\times$** and Index Extension **$2.6\times$** the resting baseline.

---

## 4. Repository Files
* `Informe de Laboratorio 4 de I.B..pdf` — Complete laboratory report, schematics, pinouts, and waveform analysis.
* `Códigos de celdas utilizadas ...` — Step-by-step Python and ngspice SPICE netlist implementation (Cells 1 to 7).
