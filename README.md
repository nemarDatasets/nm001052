[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001052-blue)](https://doi.org/10.82901/nemar.nm001052)

# Stroop-task fNIRS in a Tai Chi and brisk walking study

## What this dataset is

Prefrontal functional near-infrared spectroscopy (fNIRS) hemoglobin recordings from 6 older-adult participants (`sub-A` through `sub-F`) performing the Word-Color Stroop Test (WCST) at baseline and following rest control, Tai Chi, and brisk walking interventions, released on Mendeley Data (`doi:10.17632/wrmdw82nzr.1`) with Qi et al. (2024, *Physiology & Behavior*, doi:10.1016/j.physbeh.2023.114390).

Each recording stores continuous 24-channel oxygenated (`HbO2`) and deoxygenated (`HHb`) hemoglobin signals (48 BIDS channels; Artinis Medical Systems Brite 24, 10 sources x 8 detectors) sampled at 50.0 Hz across ~6-minute WCST sessions.

## Source and license

- Upstream dataset title: `"fNIRS data"` (replaced in `Name` with `"Stroop-task fNIRS in a Tai Chi and brisk walking study"` to describe the complete deposited Mendeley v1 release while keeping the upstream record title here in the citation)
- Source record (Version 1): https://data.mendeley.com/datasets/wrmdw82nzr/1 (`https://doi.org/10.17632/wrmdw82nzr.1`, `DOI: 10.17632/wrmdw82nzr.1`, `Version: 1`; all 24 released `.xlsx` recordings across the 6 participants in the Mendeley v1 record are included)
- Creator: Liping Qi
- License on the source record: CC-BY-4.0 (Creative Commons Attribution 4.0 International)
- Primary publication: Qi L et al. *Positive effects of brisk walking and Tai Chi on cognitive function in older adults: An fNIRS study.* Physiology & Behavior (2024), https://doi.org/10.1016/j.physbeh.2023.114390

## Contents

- Participants: 6 (`sub-A`, `sub-B`, `sub-C`, `sub-D`, `sub-E`, `sub-F`; `participants.tsv` lists `participant_id`).
- Recordings: 24 continuous SNIRF recordings (`nirs/`, 6 participants x 4 tasks: `baseline`, `control`, `taichi`, `briskwalking`), totaling 2.412 h (361.00-364.00 s per recording).
- Device and sampling: Artinis Medical Systems Brite 24, 50.0 Hz (`RecordingType`: `continuous`).
- Channels and optodes: 48 channels per recording (24 `NIRSCWHBO` + 24 `NIRSCWHBR`; 10 sources, 8 detectors; source units `mM*mm`, `channels.tsv` `units` = `n/a`, `wavelength_nominal` = `n/a`, `status` = `good`).

## Conversion

The 24 Excel (`.xlsx`) hemoglobin recordings from Mendeley Data (`doi:10.17632/wrmdw82nzr.1`) were converted into BIDS-NIRS SNIRF format (`sub-*/nirs/`) without filtering, resampling, or rescaling the signal values. `SamplingFrequency` is set to 50.0 Hz matching the 6-minute WCST duration (18,050-18,200 samples), 12 s trial periodicity (0.083 Hz peak), and ~85.8 BPM cardiac peak (1.39-1.55 Hz) verified in the data (the companion paper Methods Sec 2.3 states 10 Hz for NIRS-SPM analysis).

## Known limitations

- Signal representation: the source release provides continuous `HbO2` and `HHb` concentration signals (`mM*mm`) rather than raw optical intensities; `DatasetType` is kept as `raw` for BIDS-NIRS compatibility with the initial deposit.
- Upstream source quirks preserved verbatim: `subD_BW` `HbO2` (18,100 samples) vs `HHb` (18,054 samples) was trimmed to the common 18,054 samples; `subE_control` and `subE_BW` contain identical `HHb` sheets in the source archive (`HbO2` differs).
- Optode coordinates and exact channel wiring are unstated in the source release and are recorded as `n/a` / logical 10x8 pairing (`NIRSCoordinateSystem`: `Other`, `NIRSCoordinateUnits`: `n/a`).
- No `*_events.tsv` files or per-participant demographic columns are included in this deposit. Because the SNIRF files store hemoglobin concentration channels with 0 optical wavelengths, MNE-Python `read_raw_snirf` (which requires >=2 optical wavelengths for continuous-wave amplitude SNIRF) cannot load them for `derivatives/neuralreport/`.

## Ethics

> They all gave their informed consent in writing. Ethical approval for the study was obtained from the University Ethics Committee. The study conformed to the ethical requirements of the latest version of the Helsinki Declaration.

Source: Qi et al. (2024), *Physiology & Behavior*, https://doi.org/10.1016/j.physbeh.2023.114390.

## Citation and contact

Liping Qi (2019). "fNIRS data" (upstream Mendeley Data record title, Version 1). Mendeley Data, https://data.mendeley.com/datasets/wrmdw82nzr/1 (`https://doi.org/10.17632/wrmdw82nzr.1`, CC-BY-4.0), and Qi et al. (2024), *Physiology & Behavior*, https://doi.org/10.1016/j.physbeh.2023.114390.

## At a glance

- 6 participant(s); 24 SNIRF recording(s); 48 channels (24 HbO2 + 24 HHb; 10 sources, 8 detectors); device (sidecar): Artinis Medical Systems Brite 24; sampling 50.0 Hz; 2.412 h total; task(s): baseline, briskwalking, control, taichi (complete conversion of Mendeley Data 10.17632/wrmdw82nzr.1 Version 1; details in Conversion above).

## Licence and ethics status (2026-12-11)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: They all gave their informed consent in writing. Ethical approval for the study was obtained from the University Ethics Committee. The study conformed to the ethical requirements of the latest version of the Helsinki Declaration..
