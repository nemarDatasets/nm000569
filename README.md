# A New Benchmark Dataset Towards Ubiquitous P300 ERP-based BCI Applications

This BIDS dataset contains 180 raw EEG recordings from 18 participants performing a visual P300 speller task. Each participant completed one session with 10 blocks, giving 18 sessions in total.

## Source

mehmet yagan (2022), *A New Benchmark Dataset Towards Ubiquitous P300 ERP-based BCI Applications*, Mendeley Data version 1, https://data.mendeley.com/datasets/vyczny2r4w/1 (DOI 10.17632/vyczny2r4w.1). The data are licensed under CC BY 4.0 (CC-BY-4.0). See LICENSE.

The conversion covers all 18 participants and all 180 blocks. The original BrainVision files, archive, source documentation and local provenance files are excluded from the current release. The recordings here are EDF. The study metadata are in `code/Yagan2023.metadata.yaml`.

## Acquisition and task

Yağan et al. (2023) recorded 32 EEG channels at 1000 Hz using a Brain Products amplifier with FCz as reference. The BIDS task label `p300` denotes copy spelling on a 5 × 8 matrix. The sole session is labelled `ses-0`, and `run-0` through `run-9` index the ten blocks in order. Each flash intensified a row or column. Target (2) includes the cued character and NonTarget (1) does not.

Each EDF has a recording sidecar, channel table and event table. The event sidecars provide HED annotations. Electrode coordinates and scan tables are provided per session. The NeuralReport quality checks are in `derivatives/neuralreport/`.

## Ethics

Yağan et al. (2023), [A new benchmark dataset for P300 ERP-based BCI applications](https://doi.org/10.1016/j.dsp.2023.103950)

> Our experimentation set-up and data acquisition processes are approved by the Research Ethics Committee of Sabanci University, Istanbul, Turkey.

## Directory layout

The root contains participant tables and dataset metadata. Each `sub-*/ses-0/eeg/` directory contains the EDF runs and accompanying sidecars. Quality reports are under `derivatives/neuralreport/`.
