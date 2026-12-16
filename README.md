# EEG/MEG recordings using german audio book

## What this dataset is

BIDS (derivative) MEG dataset: EEG/MEG recordings using german audio book. This deposit contains 29 participant(s); 29 MEG recording(s); task(s): audiobook. Source record: https://doi.org/10.5281/zenodo.15744486 (version 1, CC-BY-4.0, Zenodo).

## Scope and content

- Source: Zenodo record 15744486 version 1, 29 participants with MEG recordings (task audiobook listening to German audio book). The source contains raw MEG and EEG plus stimulus channels and *_fixed_ICA_prep_raw.fif (ICA-preprocessed). 
- Converted: 29 MEG recordings (one per participant, task audiobook) from the ICA-preprocessed *_fixed_ICA_prep_raw.fif files. Each recording is MEG-only (248 magnetometer/gradiometer channels, Elekta, 200 Hz) after ICA artifact removal. EEG channels were not included to keep dataset MEG-consistent; this reconciles EEGChannelCount=0 and no eeg/ directories (MEG-only derivative). Stimulus-channel-only recordings (*_stimuli_channel_raw.fif) and raw EEG-only recordings (*_EEGdata_raw.fif subset) were omitted as described in previous README quarantine note.
- Omitted: stimulus-channel-only files and EEG-only files (see quarantine note). No signal data altered beyond ICA preprocessing already present in source *_fixed_ICA_prep_raw.fif files; sampling rates: acquisition Elekta typical >1000 Hz, source processed 200 Hz, deposited 200 Hz (no additional resampling).

## Participants

- Upstream states 29 participants. This BIDS tree contains 29 participants (sub-01,02,03,04,05,06,08,09,10,11,12,15,16,17,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33) matching source. Each sub- label corresponds to one real person.

## Task and labels

- task-audiobook: listening to German audio book, as described in Schilling et al. source. Single run per participant. Session labels absent.

## Recording details

- Device: Elekta (sidecar deviceSerialNumber and other hardware fields as per source)
- Sampling: 200 Hz deposited (source ICA-prep also 200 Hz)
- Channels: 248 MEG channels per file (magnetometer/gradiometer), no EEG channels (EEGChannelCount 0)
- Duration: total 29.989 hours across 29 recordings (header-measured)
- Filtering: ICA artifact removal applied in source files (MNE-Python ICA description in GeneratedBy); no additional filtering applied during BIDS conversion

## Ethics

"The study protocol was approved by the Ethics Committee of the University Hospital Erlangen (No: 22-361-2, PK)." Source: paper associated with Zenodo 15744486.

## License

CC-BY-4.0 as per source record https://doi.org/10.5281/zenodo.15744486.

## Source citation

Versioned DOI https://doi.org/10.5281/zenodo.15744486 version 1, title "EEG/MEG recordings using german audio book", authors Schilling, Achim; Krauss, Patrick; Kölbl, Nikola. Reference publication https://doi.org/10.1038/s41598-026-41532-0.

## Conversion

Converted to BIDS MEG derivative using MNE-Python: source *_fixed_ICA_prep_raw.fif already ICA-preprocessed, no converted from upstream recordings claim (source processed, derivative). Non-MEG channels omitted for consistency.

## Privacy

FIF measurement dates coarsened/removed for identifier screening (fif_headers_scrubbed). No participant identifiers in sidecars.

