# NeuralReport Quality Control & Feasibility Report

Automated signal quality and feasibility summary for `137_Clean-data_EEG (Turoman et al., 2022)`.

- **QC Status**: PASSED
- **Modality**: EEG
- **Tier**: light
- **NeuralReport Mode**: route_study+validate_study
- **Subjects Analyzed**: 20
- **Recordings Loaded**: 20 / 20
- **Total Recording Duration**: 5.5614 hours
- **Sampling Frequencies (Hz)**: 500.0
- **Channel Counts**: {'min': 64, 'max': 64, 'median': 64.0, 'unique': [64]}
- **Bad Channel Fraction**: 0.0000

MNE read all 20 EEGLAB files as epochs. For signal checks, retained trials were joined in memory in their original order. The resulting time axis excludes gaps between trials. Discontinuities at trial boundaries can affect spectra. The light report uses a subset of up to three participants for plots. It does not assess event timing or trial-level decoding.
