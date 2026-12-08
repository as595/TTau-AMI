# TTau-AMI
AMI-LA monitoring of T Tau analysis

This repository contains full code to reproduce the analysis in:

*Accretion-like variability in the radio emission of T Tau*, journal details...

The code is structured into notebooks:

01 - Data overview : this notebook reproduces the AMI-LA light-curve shown in Figure 1 and described in Section 2, and implements the flare identification described in Section 3, as well as the spectral index analysis.

02 - Periodograms : this notebook produces the Lomb-Scargle periodogram for the full dataset shown in Figure 2, and described in Section 4.1; the sliding window periodogram shown in Figure 3 as well as the local analysis shown in Figure 4, both of which are described in Section 4.2.

03 - Calibrator : this notebook produces the sliding window analysis applied to the calibrator data, described in Section 4.3.

04 - Solar : this notebook runs the solar proximity checks described in Section 4.4 and produces Table 3.

