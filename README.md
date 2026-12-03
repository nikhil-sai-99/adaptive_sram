# 45nm 6T SRAM with PVT-Aware Ring-Oscillator AWAC & SIMSA

**Author:** Nikhil Sai Pathakamuri  
**Project Guide:** Mr. Pooran Singh  
**Simulator:** LTspice 26.1.1 (45nm-style CMOS, `VDD = 1.0 V`, `L = 45 nm`)

## Overview
Starting from the *PVT-Aware Write-Assist for Low-Voltage SRAM* proposal and building on Qiu et al. (*IEEE Trans. Circuits Syst. I*, May 2026), this repository contains the complete 45nm LTspice design, corner/PVT sweeps, 100-run Monte Carlo testbenches, final report, and presentation deck:

- **6T SRAM Bitcell (`ltspice/6T_SRAM_gpdk45.cir`):** Sized for `CR = 1.67` and `PR = 0.67`; verified across Write 1, Hold, Read (`~270 mV` bitline differential, zero read disturb), and Write 0.
- **Adaptive Write-Assist (`ltspice/6T_SRAM_AWAC_Measure_gpdk45.cir`, `AWAC_vs_NBL_Corners_gpdk45.cir`, `6T_SRAM_AWAC_MC_gpdk45.cir`):** Cuts stalled-write power by `26.6%` (`0.62 V`) and `72.6%` (`0.75 V`), sleeps at `1.00 V` (`0.375 uW`), and lifts 100-run Monte Carlo write yield from **1% to 100%**.
- **5-Stage Ring Oscillator PVT Sensor (`ltspice/RO_PVT_Sensor_AWAC_gpdk45.cir`):** NMOS-weighted RO (`2.28 GHz` FF, `1.30 GHz` TT, `1.11 GHz` SF, `0.58 GHz` SS) drives a digital corner flag (`0 V` FF/TT, `1.0 V` SF/SS) to gate AWAC off on fast/typical silicon.
- **Offset-Compensated Sense Amplifier (`ltspice/SIMSA_45nm_gpdk45.cir`, `SIMSA_MC_gpdk45.cir`, `SIMSA_VDD_Temp_Sweep_gpdk45.cir`):** Resolves a `35 mV` `Vth` mismatch in `40.0 ps` (`MODE = 2`) and achieves **9/9 (100%)** pass rate across `VDD = 0.70–1.00 V` and `T = -40°C–125°C`.

## Repository Structure
- `ltspice/` — Ready-to-run LTspice `.cir` netlists
- `docs/` — Final Project Report PDF, Simulation Results Compendium PDF, Viva Study Guide PDF, and PowerPoint Presentation (`.pptx`)
- `figures/` — LTspice schematic and waveform screenshots

## Quick Push to GitHub
```bash
git init
git add .
git commit -m "Add 45nm 6T SRAM, RO PVT sensor, AWAC, and SIMSA project"
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```
