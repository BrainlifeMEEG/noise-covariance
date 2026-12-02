<h1 align="center">Compute Noise Covariance</h1>

<p align="center">
  Estimates the MEG/EEG noise covariance matrix with MNE-Python from an empty-room recording or the pre-stimulus baseline of epochs (or an ad hoc diagonal covariance from evoked data), with diagnostic plots and a report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.891"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.891-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Estimates the MEG/EEG noise covariance matrix with MNE-Python from an empty-room recording or the pre-stimulus baseline of epochs (or an ad hoc diagonal covariance from evoked data), with diagnostic plots and a report.**

Uses the first available input in priority order: an empty-room recording (`empty_room`, `mne.compute_raw_covariance`), evoked data (`evoked`: a diagonal ad hoc covariance from `mne.make_ad_hoc_cov`, only if `ad_hoc_fallback` is true, otherwise an error), epochs (`epochs`, `mne.compute_covariance` on the `tmin`-`tmax` window) or, as a last resort, continuous `raw` data that is epoched from its events. Optionally flags and interpolates channels with outlying baseline variance first (epochs only). Writes `cov.fif` to `out_dir`, diagnostic plots to `out_figs`, `out_report/report.html` and a `product.json` with rank, conditioning and samples-per-channel messages. Use it before building an inverse operator; prefer an empty-room recording or a pre-stimulus baseline over the ad hoc fallback. The registration also lists an optional `ica` input, which `main.py` does not read.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` · `neuro/meeg/mne/evoked` · `neuro/meeg/mne/epochs` |
| **Outputs** | `neuro/meeg/mne/covariance` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 32 GB memory · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.891](https://doi.org/10.25663/brainlife.app.891) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `empty_room` | `neuro/meeg/mne/raw` | no | Empty-room recording. If present it takes priority over every other input and the covariance is computed directly from it. Should be preprocessed (e.g. Maxwell filtered, band-passed) to match the experimental data. |
| `evoked` | `neuro/meeg/mne/evoked` | no | Evoked data, tried after `empty_room` and before `epochs`. Used only to build a diagonal ad hoc covariance, and only when `ad_hoc_fallback` is true; otherwise the app exits with an error. Provide it only when neither epochs nor an empty-room recording is available. |
| `epochs` | `neuro/meeg/mne/epochs` | no | Epoched data; the `tmin`-`tmax` window (typically the pre-stimulus baseline) is used to estimate the covariance. Recommended input. A path ending in `.bdf` is also accepted (see Technical Details). |
| `raw` | `neuro/meeg/mne/raw` | no | Continuous recording with events, used when none of the above is given (also accepted under the legacy key `mne`). Epochs are created from its events (`tmin`/`tmax`, defaulting to -0.2 s and 0.5 s) before the covariance is computed as for `epochs`. Not registered as an input on brainlife.io; set it through the config. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/covariance` | Noise covariance matrix (`cov.fif`). |
| `out_figs` | `generic/image/png` | Diagnostic plots: `noise_covariance.png`, `noise_spectra.png`, and for epochs input `whitened_evoked.png`, `covariance_topomaps.png` and, with `auto_bad_channels`, `channel_variance.png`. |
| `out_report` | `report/html` | HTML QC report (`report.html`). |

<details>
<summary><b>Parameters</b> (7)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `method` | enum | `shrunk` | Covariance estimator: `shrunk`, `empirical`, `diagonal_fixed` or `auto` (`auto` lets MNE choose between `shrunk` and `empirical`). |
| `tmin` | string | `None` | Start (s) of the window used for the covariance. `None` or blank = start of the epochs / of the recording. |
| `tmax` | string | `None` | End (s) of the window used for the covariance. `None` or blank = end of the epochs / of the recording. |
| `rank` | string | `None` | Rank estimation: `info`, `full` or a JSON dict such as `{"mag": 90, "eeg": 45}`. `None` or blank = estimate from the data. |
| `auto_bad_channels` | boolean | `false` | Flag channels with outlying baseline variance and interpolate them before computing the covariance (epochs input only). |
| `bad_channel_threshold` | number | `5` | Variance threshold as a multiple of the per-type median; used only when `auto_bad_channels` is true. |
| `ad_hoc_fallback` | boolean | `false` | Allow a diagonal ad hoc covariance (evoked-only input, or a failed covariance computation) instead of an error. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App page: [doi.org/10.25663/brainlife.app.891](https://doi.org/10.25663/brainlife.app.891).
2. Select the input: `epochs` (recommended) or `empty_room` (an empty-room recording). Use `evoked` only for the ad hoc fallback.
3. Set the parameters as needed (`method`, `tmin`/`tmax`, `rank`, the bad-channel options, `ad_hoc_fallback`); the defaults are listed under Configuration Parameters.
4. Press **Execute**. The covariance (`out_dir`, `neuro/meeg/mne/covariance`) and the HTML report (`out_report`, `report/html`) are saved to the project.

### Locally

Requires Singularity/Apptainer, which pulls the image `brainlifemeeg/mne:1.12.1` named in `main`.

1. Clone the App with its submodules:
   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/noise-covariance.git
   cd noise-covariance
   ```
2. Create a `config.json` with the input and the parameters (blank values mean "not set"):
   ```json
   {
       "epochs": "/path/to/sub-01_task-example_epo.fif",
       "empty_room": "",
       "evoked": "",
       "raw": "",
       "method": "shrunk",
       "tmin": "",
       "tmax": "0.0",
       "rank": "",
       "auto_bad_channels": false,
       "bad_channel_threshold": 5,
       "ad_hoc_fallback": false
   }
   ```
3. Run it:
   ```bash
   ./main
   ```
   which executes `singularity --silent exec docker://brainlifemeeg/mne:1.12.1 python3 main.py`. Outputs are written to `out_dir/`, `out_figs/` and `out_report/`, plus `product.json`.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `method` | enum (`shrunk`, `empirical`, `diagonal_fixed`, `auto`) | `shrunk` | Covariance estimator passed to `mne.compute_covariance` / `mne.compute_raw_covariance`. `auto` passes `shrunk` and `empirical` together, and MNE keeps the one with the best cross-validated log-likelihood. The code also accepts `ledoit_wolf`, `oas`, `shrinkage`, `pca` and `factor_analysis`; any other value is a fatal error. |
| `tmin` | string | `None` | Start of the window (seconds) used for the covariance. `None` or blank = first sample of the epochs, or the recording start (MNE default 0) for `empty_room`. For `raw` input it also sets the epoch start (-0.2 s when unset). |
| `tmax` | string | `None` | End of the window (seconds) used for the covariance. `None` or blank = last sample of the epochs, or the end of the recording for `empty_room`. For `raw` input it also sets the epoch end (0.5 s when unset). |
| `rank` | string | `None` | Rank estimation. `None`/blank/`auto` = estimate from the data, `info` = from the measurement info (e.g. after Maxwell filtering), `full` = assume full rank, or a JSON dict such as `{"mag": 90, "eeg": 45}`. Unparseable values fall back to `None` (a warning is printed to the log). |
| `auto_bad_channels` | boolean | `false` | Per channel type (EEG, grad, mag), flag channels whose baseline variance exceeds `bad_channel_threshold` times the median, or is below median/100 (dead channels), and interpolate them before computing the covariance. Applies to epochs input only (including epochs built from `raw`). |
| `bad_channel_threshold` | number | `5` | Multiplier on the per-type median baseline variance above which a channel is flagged bad. Used only when `auto_bad_channels` is `true`. |
| `ad_hoc_fallback` | boolean | `false` | If `true`, allows a diagonal ad hoc covariance (`mne.make_ad_hoc_cov`) when only evoked data is given, and as a substitute when the covariance computation from `empty_room`/`epochs` fails (a warning is added to `product.json`). If `false`, both cases are fatal errors. |

### tmin / tmax Behavior

`tmin` and `tmax` are read as strings on brainlife.io: `None` or blank means Python `None` (MNE default), any number is a time in seconds.

| | Epochs (`compute_covariance`) | Raw / empty-room (`compute_raw_covariance`) |
|---|---|---|
| **tmin=None** | first sample of epoch | 0 (MNE default) |
| **tmax=None** | last sample of epoch | end of recording |
| **tmin/tmax=float** | that time in seconds | that time in seconds |

### Parameter Guidance

- **tmin/tmax**: For event-related designs on epochs, use `tmin=None, tmax=0` to use only the pre-stimulus baseline, or leave both blank to use the full epoch. For an `empty_room` recording leave `tmax` blank to use the whole recording: the value is passed to `mne.compute_raw_covariance` as an end time in seconds from the start of the recording, so the pre-stimulus setting `0` does not suit it.
- **rank**: Leave blank unless you know the data rank (e.g. after Maxwell filtering or ICA the rank is reduced); use `info` if Maxwell filtering was applied.
- **method**: The app warns when there are fewer than 5 samples per channel; `empirical` or `auto` can help when `shrunk` fails.

## Technical Details

The app reports, in `product.json`:
- **Effective rank**: How many independent dimensions the covariance captures
- **Condition number**: Ratio of largest to smallest eigenvalue (>1e12 is flagged as poorly conditioned)
- **Samples/channel ratio**: Whether there is enough data for reliable estimation (warns if <5)
- **Eigenvalue spectrum / covariance plots**: Visual check for rank and noise structure

For an ad hoc covariance, which is not estimated from data, samples, rank and condition number are reported as n/a.

### Legacy input forms

`main.py` keeps two input conventions from earlier versions:

- **Directory instead of a file** (`evoked`, `epochs`, `raw`, and the legacy key `mne` for `raw`; not `empty_room`): if the configured path is a directory, the app looks in it for a default filename (`evoked-ave.fif` or `meg-ave.fif` for `evoked`; `meg-epo.fif` or `epochs-epo.fif` for `epochs`; `raw.fif` for `raw`), otherwise uses the single `.fif` file in the directory. If there are several `.fif` files it warns and uses the first one listed; if there are none, the input counts as missing.
- **`.bdf` recording given as `epochs`**: a path ending in `.bdf` is read with `mne.io.read_raw_bdf`, epoched from its events (`mne.find_events`) with `tmin`/`tmax` defaulting to -0.2 s and 0.5 s, and then handled like any other epochs input.

## Pipeline Position

This app is step 2 of the source reconstruction pipeline:

```
[Forward Model] --> [Noise Covariance] --> [Inverse Operator] --> [Source Estimate]
```

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Compute Noise Covariance. brainlife.io App. [doi:10.25663/brainlife.app.891](https://doi.org/10.25663/brainlife.app.891)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Engemann DA, Gramfort A. Automated model selection in covariance estimation and spatial whitening of MEG and EEG signals. *NeuroImage* 108:328-342 (2015). [doi:10.1016/j.neuroimage.2014.12.040](https://doi.org/10.1016/j.neuroimage.2014.12.040)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)
- Anandapadmanabhan Unnikrishnan (https://github.com/obVdo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
