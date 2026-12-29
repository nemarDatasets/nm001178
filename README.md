[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001178-blue)](https://doi.org/10.82901/nemar.nm001178)

# Replication Data for: Neural oscillations guiding action during effect imagery

The original source files (sourcedata/) are not part of this NEMAR copy: they were removed on 2026-12-25. The upstream files are available from the Harvard Dataverse record cited below.

## Dataset overview

Raw continuous BrainVision recordings (`DatasetType: "raw"`, `1000.0 Hz`, `59` scalp EEG channels from a 60-electrode equidistant cap [`FCz` online reference not stored] plus `4` ocular EOG channels `LO1`, `LO2`, `SO2`, `IO2`) from 13 adult participants (`17` recordings, `task-pursuittracking`) performing joystick pursuit tracking and motor-effect imagery:

- Converted Harvard Dataverse release: Saskia Wilken, v1.0 (2024-05-22), https://doi.org/10.7910/DVN/WJZ0CV (`10.7910/DVN/WJZ0CV`, `CC0-1.0`)
- Companion article: Saskia Wilken et al. (2024), *Behavioural Brain Research* 469:115063, https://doi.org/10.1016/j.bbr.2024.115063 (note: the article's Data Availability statement also references companion project link https://osf.io/t7h45/)

Total duration across all 17 `.eeg` recordings is `15.96 hours` (`15.961083 h`) measured directly from the BrainVision headers.

## Source

- Dataset record: https://doi.org/10.7910/DVN/WJZ0CV (DOI `10.7910/DVN/WJZ0CV`, version 1.0)
- Article: https://doi.org/10.1016/j.bbr.2024.115063

## Task and run label mapping

- `task-pursuittracking`: Two-segment sine/cosine joystick pursuit tracking paradigm (Wilken et al., 2024, Section 2.2) comprising four sequential parts: execution task (`A`, 54 trials), two tracking variations (`B` and `C`, 114 trials), and motor-effect imagery task (`D`, 100 trials: 60 imagery, 30 check, 10 maintenance).
- For 11 participants (`sub-20, 22, 23, 26, 28, 30, 32, 35, 40, 42, 66`), upstream `_SW_SXX_FULL` stores parts `A`–`D` in a single BrainVision file (`sub-XX_task-pursuittracking_eeg.*`). For `sub-21` and `sub-31`, the session was saved in three sequential files mapped to `run-1` (upstream `_A_B` / `_A-B`), `run-2` (upstream `_C`), and `run-3` (upstream `_D`). Several recordings contain multiple BrainVision Recorder pause/resume `New Segment` markers (e.g., `98` `New Segment` markers in `sub-32`, and `43`, `20`, and `50` in `sub-31` `run-1`..`run-3`, including one `New Segment/LostSamples: 5332` marker in `sub-31` `run-3`, plus hardware comment `New Segment/USB Connected (timestamp removed in this NEMAR copy)` in `sub-21` `run-2`). Because neither `README.txt` nor the paper provides a numeric lookup table for the `Stimulus/S*` trigger codes in `.vmrk`, those levels are marked `'not documented upstream'` in root `events.json`. In the `*_events.tsv` files, `trial_type` holds the original BrainVision marker text (for example `Stimulus/S 10`), and `value` repeats the same text in every row.

## Participant count and omitted files

Participant count: Wilken et al. (2024) recruited 46 adults and analyzed 37 adults (18 females, ages 20-36 years), whereas Harvard Dataverse DVN/WJZ0CV v1.0 contains raw BrainVision (.eeg/.vhdr/.vmrk) recordings for 13 participants (sub-20..sub-66, 17 recordings). The companion online pre-screening CSV (`data_project_898486_2023_04_28.csv`, `72.9 KB`) contains browser/timestamp strings and duplicate `sub_id` entries with conflicting ages/sexes for `S35` and `S40`, so no per-subject questionnaire rows were merged into `participants.tsv`. Also omitted are `90` `.npz` behavioral trajectory files and `README.txt` (`738 B`).

## Acquisition and anonymization

Signals were recorded at `1000.0 Hz` (`50 Hz` mains, online reference `FCz`) with a `Brain Products actiCHamp` Ag/AgCl cap (`59` scalp EEG + `4` EOG channels `LO1`, `LO2`, `SO2`, `IO2`). `.eeg` sample streams are byte-identical to upstream; workstation paths and `[Comment]` impedance tables were cleared in `.vhdr`, while in each `.vmrk` file the initial `New Segment` timestamp (`17` of `225` total `New Segment` markers) was set to `19000101000000000000` (`1900-01-01 00:00:00`) and the remaining `208` `New Segment` markers preserve their elapsed offsets on `1900-01-01`.

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data. The current report was generated on 2026-12-27 from all 17 recordings.

## Licence and ethics approvals

- Licence: `CC0-1.0` (matching Harvard Dataverse `10.7910/DVN/WJZ0CV` v1.0).
- Ethics approval (from Wilken et al., 2024, https://doi.org/10.1016/j.bbr.2024.115063, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "The study was conducted in accordance with the Declaration of Helsinki and was approved by the ethics committee of the German Sport University Cologne (proposal number 128/2019) and was also approved by the ethics committee of the University of Hagen."


## Channel counts

Recordings contain 63 channels per recording (see each recording's `*_channels.tsv`).
