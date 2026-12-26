[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001743-blue)](https://doi.org/10.82901/nemar.nm001743)

# 137_Clean-data_EEG (Turoman et al., 2022)

This BIDS derivative contains preprocessed, epoched EEG from 20 school-aged children who played a working memory game. The label `task-wm` covers visual, spatial and verbal conditions.

## Source

Turoman, Fiave, DeBettencourt and Vergauwe deposited *137_Clean-data_EEG* on Zenodo. This conversion uses [record 8425851](https://zenodo.org/records/8425851), the third release in the Zenodo version history, DOI [10.5281/zenodo.8425851](https://doi.org/10.5281/zenodo.8425851), under CC-BY-4.0.

The [Cortex paper](https://doi.org/10.1016/j.cortex.2023.10.019) reports five exclusions and a final sample of 20 children. All 20 EEGLAB recordings from that final sample are included, one per participant. The source text inventory is omitted because its filenames contain testing dates and participant codes. Raw recordings and the excluded participants are outside this release.

## Acquisition and processing

The authors recorded 64 EEG channels with a BioSemi ActiveTwo system at 2048 Hz, referenced online to Cz. They downsampled to 500 Hz, re-referenced to the average, filtered at 1–40 Hz, interpolated bad channels, segmented trials, rejected bad epochs and ICA components, corrected the baseline and removed EOG channels.

For this conversion, the EEGLAB dataset and file names use BIDS labels. The current files omit local paths, comments, command history and file creation timestamps. The six values in each EEGLAB `etc.T0` clock vector are zero. The preprocessing script (archived in OSF project `hrwtb`, file `6372653007a7d420f7b95dec`) specifies a baseline from −300 to 0 ms.

## Epochs and events

Each of the 6,067 retained epochs has 1,650 samples at 500 Hz. Sample times run from −0.300 to 2.998 seconds relative to stimulus onset. Each epoch contributes 3.300 seconds of samples, for 20,021.1 seconds (5.5614 hours) across the dataset. Individual recordings contain 202 to 371 epochs. These durations exclude the gaps between trials.

EEGLAB stores 12,129 events in the recordings. There are no separate events tables. The authors’ analysis script (archived in OSF project `hrwtb`, file `63e52c453db09503f71cf417`) groups the stimulus codes at time zero as follows.

| Working memory content | Onset labels | Epochs |
| --- | --- | ---: |
| Visual | `condition 1`, `condition 2` | 1,999 |
| Spatial | `condition 3`, `condition 4` | 2,035 |
| Verbal | `condition 5`, `condition 6` | 2,033 |

In 6,062 epochs, a second marker appears about one second after onset. Its numeric code is the onset code plus ten (`condition 11` through `condition 16`). Five spatial epochs contain only `condition 4`. Count trials using the onset markers alone.

See `derivatives/neuralreport/report.html` for signal quality checks.

## Ethics

The [full-text study preprint](https://pmc.ncbi.nlm.nih.gov/articles/PMC9934641/) reports the following in Methods.

> All research procedures were approved by the University of Geneva Ethical Commission (approval code: CUREG_2021-05-49). Informed consent was obtained from parents/caregivers and verbal assent was obtained from children before participating in the study.

## File Layout

```text
dataset_description.json
participants.tsv
participants.json
README.md
CHANGES
LICENSE
sub-<label>/
  eeg/
    sub-<label>_task-wm_eeg.set
    sub-<label>_task-wm_eeg.json
    sub-<label>_task-wm_channels.tsv
derivatives/
  neuralreport/
    report.html
```

