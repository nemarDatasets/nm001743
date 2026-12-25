# 137_Clean-data_EEG (Turoman et al., 2023)

Derivative preprocessed EEG data for project 137_2020_GVA_EEG (decoding of children's working memory content) from Zenodo 10.5281/zenodo.8425851.

- **Source:** https://doi.org/10.5281/zenodo.8425851 (Version 1, Zenodo record 8425851, 20 participants, 20 EEGLAB .set files)
- **License:** CC-BY-4.0
- **Modality:** EEG (epoched, 64 channels per recording, 500 Hz, ~5.56 h total)
- **Task:** task-wm (working memory)
- **DatasetType:** derivative (preprocessing by depositing authors before deposit)

## Overview

This is a derivative BIDS dataset containing preprocessed EEG data from 20 school-aged children who participated in a visual working memory study. Data deposited by Turoman et al. in support of manuscript "Decoding the content of working memory in school-aged children."

All 20 preprocessed EEGLAB .set files from https://zenodo.org/records/8425851 were converted to BIDS as `sub-01` through `sub-20`. The signal files are byte-identical to the deposit, so their internal EEGLAB `filename` and `comments` fields still hold the upstream file name (testing date, project code and random participant number).

## Source

- Dataset record: https://zenodo.org/records/8425851 (DOI 10.5281/zenodo.8425851, version 1, CC-BY-4.0)
- Associated paper: https://doi.org/10.1016/j.cortex.2023.10.019

## Acquisition

According to the paper, EEG was recorded with a BioSemi ActiveTwo amplifier and a 64-electrode BioSemi gel headcap (10/20 layout), referenced online to Cz and digitized at 2048 Hz. The deposited signals are downsampled to 500 Hz and re-referenced to the average.

## Preprocessing (applied by depositing authors before Zenodo)

- Downsampling to 500 Hz
- Re-referencing to average reference
- Bandpass filtering 1-40 Hz
- Interpolating bad channels
- Epoching (`[-0.3, 2.998]` s relative to stimulus onset, 1,650 samples at 500 Hz; variable epochs: 202-371 per participant, 6,067 epochs total)
- Bad epoch rejection
- ICA with bad component rejection
- Baseline correction
- EOG channel removal

Source raw recordings are not included.

## Ethics

The associated paper (https://doi.org/10.1016/j.cortex.2023.10.019) states: "All research procedures were approved by the University of Geneva Ethical Commission (approval code: CUREG_2021-05-49). Informed consent was obtained from parents/caregivers and verbal assent was obtained from children before participating in the study."

Participants are labelled `sub-01` through `sub-20`. The upstream file names kept inside the `.set` files contain a testing date and a random participant number, and no participant names.

## Participants

20 participants (`sub-01` through `sub-20`), 20 EEGLAB `.set` recordings, 64 EEG channels per recording, 500 Hz, ~5.56 h total (`20,008.966 s` / `5.5580 h` summed `RecordingDuration` from sidecars using `(1650 - 1) / 500 * epochs`, corresponding to `20,021.1 s` / `5.5614 h` across `6,067` epochs × `1,650` samples at `500 Hz`).

## Events

No `*_events.tsv` files are present because these are pre-epoched EEGLAB `.set` files (`[-0.3, 2.998]` s, 1,650 samples/epoch) created by the depositing authors. Trial metadata (`12,129` embedded events across `6,067` epochs and `12` event types: `condition 1`–`condition 6`, `condition 11`–`condition 16`) is stored inside the EEGLAB `.set` `event` and `epoch` structures.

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

## References

- Turoman N, Fiave PA, DeBettencourt MT, Vergauwe E (2023). 137_Clean-data_EEG. Zenodo. https://doi.org/10.5281/zenodo.8425851
- Turoman N, Fiave PA, Zahnd C, deBettencourt MT, Vergauwe E (2023). Decoding the content of working memory in school-aged children. Cortex. https://doi.org/10.1016/j.cortex.2023.10.019
