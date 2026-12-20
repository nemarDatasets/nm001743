# 137_Clean-data_EEG (Turoman et al., 2023)

Derivative preprocessed EEG data for project 137_2020_GVA_EEG (decoding of children's working memory content) from Zenodo 10.5281/zenodo.8425851.

- **Source:** https://doi.org/10.5281/zenodo.8425851 (Version 1, Zenodo record 8425851, 20 participants, 20 EEGLAB .set files)
- **License:** CC-BY-4.0
- **Modality:** EEG (epoched, 64 channels per recording, 500 Hz, ~5.56 h total)
- **Task:** task-wm (working memory)
- **DatasetType:** derivative (preprocessing by depositing authors before deposit)

## Overview

This is a derivative BIDS dataset containing preprocessed EEG data from 20 school-aged children who participated in a visual working memory study. Data deposited by Turoman et al. in support of manuscript "Decoding the content of working memory in school-aged children."

All 20 preprocessed EEGLAB .set files from https://zenodo.org/records/8425851 were converted to BIDS as `sub-01` through `sub-20`. No crosswalk between BIDS sub-IDs and original subject identifiers is included.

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

This study was approved by the University of Geneva Ethical Commission (approval code: CUREG_2021-05-49). Informed consent was obtained from parents/caregivers and verbal assent was obtained from children before participating in the study.

Data are anonymized as `sub-01` through `sub-20` and contain no directly identifying information in this BIDS release.

## Participants

20 participants (`sub-01` through `sub-20`), 20 EEGLAB `.set` recordings, 64 EEG channels per recording, 500 Hz, ~5.56 h total (20008.9 s summed `RecordingDuration` from sidecars).

## Events

No `*_events.tsv` files are present because these are pre-epoched EEGLAB `.set` files created by the depositing authors. Epoch/trial metadata is embedded inside the EEGLAB `.set` epoch structures.

## Directory layout

```text
dataset_description.json
LICENSE
README.md
CHANGES
participants.tsv
participants.json
sub-01..sub-20/
├── sub-*_scans.tsv
└── eeg/
    ├── sub-*_task-wm_eeg.set
    └── sub-*_task-wm_eeg.json
derivatives/neuralreport/
├── README.md
├── dataset_description.json
├── report.html
└── summary.json
```

There are no `code/` or `sourcedata/` directories in this repository.

## References

- Turoman N, Fiave PA, Zahnd C, deBettencourt MT, Vergauwe E (2023). 137_Clean-data_EEG. Zenodo. https://doi.org/10.5281/zenodo.8425851
- Turoman N, Fiave PA, DeBettencourt MT, Vergauwe E (2023). Decoding the content of working memory in school-aged children. *Cortex*. https://doi.org/10.1016/j.cortex.2023.10.019
- OSF preprocessing details: https://osf.io/hrwtb/
