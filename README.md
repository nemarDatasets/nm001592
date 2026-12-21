[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001592-blue)](https://doi.org/10.82901/nemar.nm001592)

# miRPNI: A dataset of intramuscular electromyography from Regenerative Peripheral Nerve Interfaces and residual muscles

This derivative contains the upstream downsampled intramuscular EMG CSV exports from four human participants. Structural counts: 4 subjects (sub-P1 to sub-P4), 42 sessions, 42 BDF recordings, sampling rate 1000 Hz, and 4.9247 hours of stored samples. Channel counts per recording: 8 channels for sub-P1 and sub-P2, and 12 channels for sub-P3 and sub-P4.

Source: miRPNI: A dataset of intramuscular electromyography from Regenerative Peripheral Nerve Interfaces and residual muscles
Pinned release: https://doi.org/10.5281/zenodo.23377398 (version 8.0).

Scope: all 42 unfiltered 1 kHz EMG CSV exports from the four participant CSV archives are converted to 24-bit BDF. The source acquired signals at 30000 Hz and downsampled them to 1000 Hz using MATLAB resample. The separately filtered CSV exports, MAV summaries, 30 kHz MATLAB recordings, source archives, participant notes, images, and original metadata JSON files are omitted. Channel names from the source channel metadata are retained in channels.tsv target_muscle fields. Participants have 8, 8, 12, and 12 channels respectively.

The task label phantomhandmovement means mirroring visually displayed finger, wrist, and functional hand movements with the phantom limb. Session labels retain the source session numbers. Each session file concatenates the trial segments already present in the upstream CSV; elapsed gaps between trials are unknown and not reconstructed. Events retain the actual MovementCue boundaries, source trial numbers, and generic rest/movement labels from the CSV itself. The companion trial metadata has more trials than several CSV exports; specific gesture names are therefore not assigned, and completeness relative to the MATLAB recordings is not claimed. RecordingType is discontinuous. Hours sum stored samples at 1000 Hz, excluding omitted recordings and without counting filtered duplicates.

Signal units are microvolts, following the commented amplitude-axis label in the authors' CSV and MATLAB plotting scripts at https://github.com/gateslabs/miRPNI-processing/tree/3b76a0afa3c4b618d66d8bebfc1de0fa2909f2d0 (plot_emg_csv.m and plot_emg_mat.m). Conversion preserves those values, with only BDF 24-bit quantization; no amplitude normalization, clipping, filtering, or further resampling is applied. The converter checks every output sample against the input within half a quantization step.

Ethics statement quoted from this release's README:
Approval of all ethical and experimental procedures and protocols was granted by the University of Michigan's Medical School IRB (IRB-MED) under Application No. HUM00124839, and performed in line with the Declaration of Helsinki.

Licence: CC BY-NC-SA 4.0, https://creativecommons.org/licenses/by-nc-sa/4.0/ .

NeuralReport QC loaded all 42 recordings successfully. Its JSON summary and README are included under derivatives/neuralreport. The generated large HTML report is omitted because the upload tool rejects it under the required regular-Git HTML storage policy.

## Directory layout

- `dataset_description.json`: BIDS dataset metadata (Name, Version 1.0.1, License, SourceDatasets, GeneratedBy, EthicsApprovals).
- `README`: this file.
- `CHANGES`: version history.
- `LICENSE`: CC-BY-NC-SA-4.0 license text.
- `participants.tsv`: `participant_id` column listing sub-P1 to sub-P4.
- `task-phantomhandmovement_events.json`: sidecar describing the `events.tsv` columns.
- `derivatives/neuralreport/`: NeuralReport QC `README.md`, `dataset_description.json` and `summary.json`.
- `sub-P1/`, `sub-P2/` (12 sessions each) and `sub-P3/`, `sub-P4/` (9 sessions each): `ses-NN/emg/` folders. Each recording has `*_emg.bdf`, `*_emg.json`, `*_channels.tsv` and `*_events.tsv`.
- `.bidsignore`, `.gitattributes`, `.gitignore` and `.nemar/` (`.nemar/metadata.json`): repository and NEMAR tooling files.
