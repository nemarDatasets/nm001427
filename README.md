[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001427-blue)](https://doi.org/10.82901/nemar.nm001427)

# Data for: An accurate and rapidly calibrating speech neuroprosthesis

## Overview

Processed derivative intracortical electrophysiological (`ieeg`) BIDS conversion of 20 ms binned spike-band power (`50 Hz`) recordings from human BrainGate2 clinical trial participant `sub-T15` (4 x 64-channel Utah microelectrode arrays, 256 channels in left ventral precentral gyrus `vPCG`), converted from Dryad (`doi:10.5061/dryad.dncjsxm85`, version `5`, `CC0-1.0`) and Card et al. (2024, *New England Journal of Medicine*, `doi:10.1056/NEJMoa2314132`).

Upstream `t15_copyTask_neuralData.zip` releases 11,000+ Copy Task trials across 45 recording sessions (`train`, `val`, and `test` splits) as per-trial `(T, 512)` z-scored features (`threshold_crossings` and `spike_band_power` at 20 ms / `50 Hz`). This NEMAR conversion packages the 256 continuous `spike_band_power` channels across all 127 HDF5 session/split files (53.9205 header-measured hours) as discontinuous BrainVision BIDS-iEEG runs.

## Scope: Converted vs Omitted

- **Converted**: All 127 Copy Task HDF5 files in `t15_copyTask_neuralData.zip` (`acq-train`: 45, `acq-val`: 41, `acq-test`: 41; `53.9205` h at `50 Hz` across 256 Utah-array channels `UTAH001`-`UTAH256`) with per-trial sentence `transcription` in `*_events.tsv`.
- **Omitted**: Secondary threshold-crossing columns (`input_features[:, 0:256]`), evaluation summary pickles (`t15_copyTask.pkl`, `t15_personalUse.pkl`), and pretrained RNN decoder weights (`t15_pretrained_rnn_baseline.zip`) remain at Dryad (`doi:10.5061/dryad.dncjsxm85`); no audio or video files exist in the release.

## Ethics

> This pilot clinical trial was approved under an investigational device exemption by the US Food and Drug Administration (Investigational Device Exemption #G090003). Permission was also granted by the Institutional Review Boards at Mass General Brigham (#2009P000505) and the University of California, Davis (protocol #1843264).

Source: Card et al. (`doi:10.1101/2023.12.26.23300110` / `doi:10.1056/NEJMoa2314132`).

## Limitations

- Signals are z-scored 20 ms binned `spike_band_power` (`50 Hz`, `units = n/a`), concatenated across trials per `(session, split)` with `RecordingType = discontinuous`. 3D stereotactic coordinates are not released (`x/y/z = n/a`).

## At a glance

- 1 participant (`sub-T15`); 45 sessions; 127 discontinuous BrainVision iEEG recordings; 256 channels at 50 Hz; 53.9205 h total.
