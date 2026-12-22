# NeuralReport Quality Control & Feasibility Report

Automated signal quality and feasibility summary for `137_Clean-data_EEG (Turoman et al., 2023)`.

- **QC Status**: PASSED
- **Modality**: EEG (epoched)
- **Tier**: light
- **NeuralReport Mode**: route_study+validate_study
- **Subjects Analyzed**: 20
- **Recordings Loaded**: 20 / 20
- **Total Recording Duration**: 5.5614 hours (20,021.1 s across 6,067 epochs × 1,650 samples @ 500 Hz; ~5.56 h)
- **Sampling Frequencies (Hz)**: 500.0
- **Channel Counts**: {'min': 64, 'max': 64, 'median': 64.0, 'unique': [64]}
- **Bad Channel Fraction**: 0.0
- **Note**: Data are epoched (`[-0.3, 2.998] s`) EEGLAB `.set` files (`12,129` embedded events; preprocessed by depositing authors: downsample 500 Hz, average ref, 1-40 Hz bandpass, bad channel interpolation, epoching, bad epoch rejection, ICA, baseline correction, EOG removal). RecordingDuration sum from sidecars.
