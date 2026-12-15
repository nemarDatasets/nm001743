# 137_Clean-data_EEG (Turoman et al., 2023)

Derivative preprocessed EEG data for project 137_2020_GVA_EEG (decoding of children's working memory content) from Zenodo 10.5281/zenodo.8425851.

- **Source:** https://doi.org/10.5281/zenodo.8425851 (Version 1, Zenodo record 8425851, 20 participants, 20 EEGLAB .set files)
- **License:** CC-BY-4.0
- **Modality:** EEG (epoched, 64 channels, 500 Hz, 5.56 h)
- **Task:** wm (working memory)
- **DatasetType:** derivative (preprocessing by depositing authors before deposit)

## Overview

This is a derivative BIDS dataset containing preprocessed EEG data from 20 school-aged children who participated in a visual working memory study. Data deposited by Turoman et al. in support of manuscript "Decoding the content of working memory in school-aged children."

All 20 preprocessed EEGLAB .set files from https://zenodo.org/records/8425851 were converted to BIDS (sub-01 through sub-20 sorted by recording date). No crosswalk between BIDS sub-IDs and original subject identifiers is included.

## Preprocessing (applied by depositing authors before Zenodo)

- Downsampling to 500 Hz
- Re-referencing to average reference
- Bandpass filtering 1-40 Hz
- Interpolating bad channels
- Epoching (variable epochs: 202-371 per participant)
- Bad epoch rejection
- ICA with bad component rejection
- Baseline correction
- EOG channel removal

Source raw recordings are not included.

## Ethics

exempt: IRB approval details were not included in the upstream Zenodo deposit 10.5281/zenodo.8425851 or in the README provided by the depositing authors (checked Zenodo description and readme file). Children participants; ethics documentation should be requested from depositing authors per original README. Data are anonymized as sub-01..20 and no directly identifying information in this BIDS release.

Neonatal/children working memory EEG - ethics statement absent upstream, documented as absent with provenance.

## Participants

20 participants (children), 20 recordings, ~5.56 h total (20008.9 s summed RecordingDuration from sidecars).

## References

- Turoman N, Fiave PA, Zahnd C, deBettencourt MT, Vergauwe E (2023). 137_Clean-data_EEG. Zenodo. https://doi.org/10.5281/zenodo.8425851
- OSF preprocessing details: https://osf.io/hrwtb/

## CHANGES

1.0.0 2026-12-15 - Initial BIDS conversion from Zenodo deposit 10.5281/zenodo.8425851 (20 .set files)
