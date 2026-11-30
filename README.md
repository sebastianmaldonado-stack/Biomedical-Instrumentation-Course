# Biomedical Instrumentation Course

Repository containing formal laboratory reports, SPICE circuit simulations, Python signal-processing scripts, and technical evidence developed for the **Biomedical Instrumentation** course at the Faculty of Electronic and Electrical Engineering (**FIEE – UNMSM**).

---

## Laboratory 4: Simulated sEMG Envelope Extraction
> **Folder:** [`LABORATORIO 4 DE IB`](./LABORATORIO%204%20DE%20IB)

### Summary
The main goal of this work is to provide an accessible, reproducible guide that allows anyone to simulate and understand a biomedical instrumentation circuit directly from a web browser—using **Google Colab**, **Python**, and **ngspice**—without needing physical lab equipment or costly components.

In this experience, real surface electromyography (**sEMG**) signals were reconstructed to extract their linear envelope and measure muscular activity across three states: **rest**, **index extension**, and **hand close**. By comparing the circuit behavior with and without a capacitive **AC coupling** stage prior to rectification and low-pass filtering, the simulation clearly demonstrates why removing the DC baseline offset is essential: without coupling, the output remains flat and indistinguishable, whereas adding the coupling stage centers the signal and allows clear differentiation between resting and active muscle contractions.

### Contents
* **Full Technical Report:** Step-by-step theoretical background, schematics, and visual analysis (`.pdf`).
* **Simulation Code:** Modular Python and ngspice scripts ready to run in Google Colab.

---

## Laboratory 5: Upcoming Report

### Summary
Coming soon.

