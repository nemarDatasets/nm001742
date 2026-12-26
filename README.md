[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001742-blue)](https://doi.org/10.82901/nemar.nm001742)

# EEG/MEG recordings using german audio book

This BIDS repository is the MEG subset and only contains the MEG recordings of the upstream study.

This BIDS derivative contains 29 continuous, preprocessed MEG recordings from 29 participants. Each file contains 248 magnetometers sampled at 200 Hz. Together they cover 30.8684 hours, including pauses in the listening task.

## Source

Achim Schilling, Patrick Krauss and Nikola Kölbl, “EEG/MEG recordings using german audio book”, Zenodo, version 1. The dataset DOI is https://doi.org/10.5281/zenodo.15744486 and the release is available at https://zenodo.org/records/15744486.

The associated study is Kölbl et al., “Prediction, syntax and semantic grounding in the brain and large language models”, https://doi.org/10.1038/s41598-026-41532-0. Its Methods section describes the participants, apparatus, task and preprocessing.

## Scope and task

The Zenodo release contains 87 FIF files. This conversion includes all 29 processed MEG files (`*_fixed_ICA_prep_raw.fif`). It omits the 29 separate EEG files (`*_EEGdata_raw.fif`) and 29 separate stimulus files (`*_stimuli_channel_raw.fif`) to provide the MEG series alone. There are no EEG channels, gradiometers, trigger channels or event tables in this derivative.

The source reports four unusable acquisitions due to setup problems. The remaining 29 participants each have one recording and one row in `participants.tsv`. The gaps in the labels reflect those exclusions. The label `task-audiobook` denotes listening to continuous German speech from the audiobook *Vakuum* by Phillip P. Peterson, presented in segments.

## Acquisition and preprocessing

The study used a 4D Neuroimaging Magnes 3600WH MEG system. The authors describe interpolation of faulty sensors, 1–20 Hz bandpass filtering, downsampling to 200 Hz and ICA artifact removal with MNE-Python. They removed the two highest-variance components and components correlated with EOG or ECG. The paper reports the downsampled rate without giving the original MEG acquisition rate.

This conversion preserves the 200 Hz samples from the processed release. The FIF headers use the Neuromag head coordinate convention. The coordinate frame describes the stored geometry and does not identify the device manufacturer.

## Privacy

The source numbers participants in measurement order. The labels preserve that order. The conversion removed the measurement date tag and cleared timestamps and machine identifiers in the FIF file and measurement IDs. Acquisition times in the scan tables are `n/a`.

## Ethics

The study reports the following approval in its Methods section.

> The study protocol was approved by the Ethics Committee of the University Hospital Erlangen (No: 22-361-2, PK).

## File layout

- `dataset_description.json`, `CHANGES` and `LICENSE` document provenance, revisions and terms.
- `participants.tsv` and `participants.json` list participants and describe the columns.
- Each `sub-*/` folder contains a `*_scans.tsv` inventory. Its `meg/` folder contains the `*_meg.fif` recording, `*_meg.json` acquisition and processing metadata, `*_channels.tsv` sensor list and `*_coordsystem.json` coordinate information.
- `derivatives/neuralreport/` contains the quality report in `report.html`, with `summary.json`, `README.md` and `dataset_description.json`.
- `.bidsignore`, `.gitattributes`, `.gitignore`, `.github/workflows/` and `.nemar/metadata.json` support validation, storage and repository management.

## License

The data are distributed under Creative Commons Attribution 4.0 International (CC-BY-4.0). See `LICENSE` and cite the Zenodo release above.
