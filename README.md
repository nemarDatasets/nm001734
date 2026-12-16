[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001734-blue)](https://doi.org/10.82901/nemar.nm001734)

# Dataset for the paper "Non-linear relationships between auditory mismatch responses and the inharmonicity of complex sounds"

## What this dataset is

BIDS (raw) EEG dataset: Dataset for the paper "Non-linear relationships between auditory mismatch responses and the inharmonicity of complex sounds". This deposit contains 35 participant(s); 35 EEG recording(s); task(s): hm. Source record: https://zenodo.org/records/15341474.
This dataset contains raw, anonymised EEG data collected from 35 healthy participants that took part in an auditory roving oddball task. Data was collected with an active BioSemi EEG, using 64 scalp channels and 2 EOG channels. The sampling frequency is 2048 Hz. The particiapnts consented to sharing their data in an open repository.

This BIDS dataset contains 35 recordings (35 BDF) from 35 subject labels, 66.8 h of data in total (measured from the file headers).


## Citation and contact

Basiński, Krzysztof. "Dataset for the paper "Non-linear relationships between auditory mismatch responses and the inharmonicity of complex sounds"". https://zenodo.org/records/15341474. This deposit is a converted from upstream recordings BIDS conversion of that release.

## Source
Upstream record: Dataset for the paper "Non-linear relationships between auditory mismatch responses and the inharmonicity of complex sounds", https://doi.org/10.5281/zenodo.15341474 (CC-BY-4.0), retrieved 2026-12-15.
Associated publication: https://doi.org/10.1038/s41598-026-41129-7

## What was converted
- Every EEG/physiological recording in EDF, BDF, BrainVision or WFDB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 1 .p file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 2048.0 Hz.

## Licence and ethics status (2026-12-15)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The protocol for this study was approved by the Scientific Research Bioethics Committee of the Medical University of Gdańsk (reference number KB/489/2024) and followed the Declaration of Helsinki.

## At a glance

- 35 participant(s); 35 EEG recording(s); task(s): hm; device (sidecar): Biosemi; sampling 2048.0 Hz (conversion is converted from upstream recordings; details in Conversion above).
