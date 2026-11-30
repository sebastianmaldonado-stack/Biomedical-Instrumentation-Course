Markdown
# Biomedical Instrumentation Course

Repository containing formal laboratory reports, SPICE circuit simulations, Python signal-processing scripts, and technical evidence developed for the **Biomedical Instrumentation** course at the Faculty of Electronic and Electrical Engineering (**FIEE – UNMSM**).

---

## Laboratory 4: Simulated sEMG Envelope Extraction
> **Folder:** [`LABORATORIO 4 DE IB`](./LABORATORIO%204%20DE%20IB)

### Summary
In this laboratory experience, a full analog signal conditioning and envelope extraction pipeline for surface electromyography (**sEMG**) was modeled and simulated using **Python** and **ngspice** inside **Google Colab**. Using real multi-gesture EMG recordings from the **GRABMyo** database (*Rest*, *Hand Close*, and *Index Extension* sampled at 2048 Hz), the ESP32 DAC output (GPIO25, 0–3.3 V with a 2.261 V DC offset) was reconstructed as a piecewise-linear (`PWL`) voltage source.

The analog front-end—comprising a **TL084N** quad operational amplifier, a **1N4148** precision half-wave rectifier, a voltage follower, and a first-order RC low-pass envelope filter ($10\text{ k}\Omega + 10\ \mu\text{F}$, $\tau = 0.1\text{ s}$)—was evaluated under two configurations:
* **Without AC Coupling (Stage B):** The 2.261 V DC offset prevented the rectifier from clipping negative excursions, resulting in an almost flat envelope ($V_E \approx 2.261\text{ V}$) incapable of distinguishing muscular rest from contraction.
* **With AC Coupling (Stages C & D):** Incorporating a high-pass coupling stage ($100\text{ nF} + 1\text{ M}\Omega$, $f_c \approx 1.59\text{ Hz}$) removed the DC offset ($V_{IN,\text{mean}} \approx 0.000\text{ mV}$), enabling clear differentiation across muscular states: **13.3 mV** (Rest), **34.6 mV** (Index Extension, $2.6\times$), and **48.8 mV** (Hand Close, $3.7\times$).

### Key Evidence & Files
* **Full Technical Report:** `Informe de Laboratorio 4 de I.B..pdf`
* **Reproducible Code & Netlists:** `Códigos de celdas utilizadas ...` (Python + ngspice simulation cells)


