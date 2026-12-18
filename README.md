# TTau-AMI

<p align="center">
  <img src="figures/scaringi_fig2_ttau.png" alt="T Tau AMI-LA PSD" width="49%">
  <img src="figures/ttau_k2_psd.png" alt="T Tau K2 PSD" width="49%">
</p>

AMI-LA monitoring of T Tau analysis

This repository contains full code to reproduce the analysis in:

*Accretion-like variability in the radio emission of T Tau*, journal details...

---

The code is structured into notebooks:

| No. | Notebook | What it does | Paper sections | Figures | Tables |
|---|---|---|---|---|---|
| 01 | Data overview | Reproduces the AMI-LA light curve; implements the flare identification and the spectral-index analysis | 2, 3 | 1 | — |
| 02 | Periodograms | Lomb–Scargle periodogram of the full dataset, sliding-window periodogram and local analysis | 4.1, 4.2 | 2, 3, 4 | — |
| 03 | Calibrator | Sliding-window analysis applied to the calibrator data | 4.3 | — | — |
| 04 | Solar | Solar-proximity checks | 4.4 | — | 3 |
| 05 | Period drift | Chirp analysis | 5 | 5 | 4 |
| 06 | Red noise | Red-noise models | 6 | 6 | 5 |
| 07 | Radio PSD | T Tau Power Spectral Density (PSD) and rms-amplitude correlation analysis for the AMI-LA light-curve | 7 | 7 | - |
| 08 | K2 PSD | T Tau Power Spectral Density (PSD) and rms-amplitude correlation analysis for the K2 light-curve | 8 | 8 | - |
| 09 | Radio-Optical | Cross-analysis of overlapping K2 and AMI-LA light-curve data | 8.1 | - | - |
