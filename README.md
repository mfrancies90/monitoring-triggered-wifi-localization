# monitoring-triggered-wifi-localization
# Monitoring-Triggered Radio Map Updating for Long-Term Wi-Fi Fingerprinting Localization

Code for the paper *"Monitoring-Triggered Radio Map Updating for Long-Term Wi-Fi Fingerprinting Localization"* (submitted to IEEE Journal of Indoor and Seamless Positioning and Navigation, J-ISPIN).

A deployed Wi-Fi fingerprinting model loses accuracy as access points are replaced or removed. This repository decides **when** to update the model, using unlabelled scans from a few fixed monitoring devices instead of a fixed survey calendar. Updates use a small replay memory to avoid forgetting, and every position estimate comes with a split conformal radius that flags unreliable outputs.

## Main results (University of Minho long-term dataset, 10% label budget)

| Policy (MLP + replay) | Mean error (m) | Labels used | Updates |
|---|---|---|---|
| Never update | 5.51 | 0 | 0 |
| Fixed schedule (every 2nd survey) | 3.42 | 195 | 4 |
| **Monitoring-triggered (proposed)** | **2.40** | **291** | **6** |
| Update at every survey | 2.13 | 438 | 9 |

- Monitoring drift (disappeared access points) predicts model degradation with Spearman ρ = 0.93.
- The trigger uses 34% fewer labels than updating at every survey and matches an always-updating 5G-DIL-style exemplar baseline.
- Replay keeps forgetting (backward transfer) within 0.1 m.
- Conformal coverage stays at 0.885 (target 0.90), against 0.414 for a never-updated model.

## Repository structure

```
.
├── JISPIN_Minho_17_steps_v2.ipynb   # full pipeline (17 steps + extra cells A to E)
├── requirements.txt
├── results/
│   ├── tables/                      # CSV and LaTeX tables reported in the paper
│   └── figures/                     # PDF and PNG figures
├── CITATION.cff
├── LICENSE
└── README.md
```

## Dataset

The experiments use the **lite** version of the Continuous Long-Term Wi-Fi Fingerprinting Dataset (University of Minho), which is not redistributed here.

- Lite version (used): https://doi.org/10.5281/zenodo.6646008
- Full version: https://doi.org/10.5281/zenodo.6928554
- Dataset paper: I. Silva, C. Pendão, A. Moreira, *Sensors*, 22(22), 8585, 2022. https://doi.org/10.3390/s22228585

The notebook downloads the lite zip automatically on first run.

## How to run

1. Open `JISPIN_Minho_17_steps_v2.ipynb` in Google Colab.
2. Select **Runtime → Change runtime type → GPU**.
3. Select **Runtime → Run all** and allow access to Google Drive.

All outputs (parsed data, base models, one JSON file per experiment run, tables and figures) are saved to `MyDrive/JISPIN_Minho/`. If the session disconnects, run all cells again: finished work is loaded from Drive and only missing runs are computed. The full run takes about 1 to 2 hours on a T4 GPU.

To run outside Colab, set the output folder with the environment variable `JISPIN_OUT` and install the packages in `requirements.txt`.

## Pipeline overview

| Steps | Content |
|---|---|
| 1 to 3 | Download, parse (`id:rssi` format, 544 APs, 7 monitoring devices), normalise, fixed splits |
| 4 to 5 | Static baselines (WKNN, random forest, MLP) and chronological degradation |
| 6 to 8 | Drift features (MMD, Wasserstein, disappeared/appeared APs), correlation with degradation, threshold calibration |
| 9 to 11 | Update methods (fine-tuning, EWC, replay, EWC + replay, retraining) under never, fixed, always and triggered policies; forgetting |
| 12 | Graph backbone with drift-localized selective updates |
| 13 | Split conformal prediction and abstention |
| 14 to 16 | Ablation, Wilcoxon tests with Holm correction, computational cost |
| 17 | Export of all tables and figures |
| A to E | Threshold sweep, WKNN and 5G-DIL-style baselines, paper figures, dataset description |

Main settings (editable in Step 0): label budgets 5/10/20/50%, five seeds, trigger feature = disappeared APs, threshold τ = μ + 2σ over a 21-day calibration period, replay memory of 5 samples per reference point, conformal α = 0.1, abstention radius 5 m.

## Reproducibility notes

- Seeds 0 to 4 are used for every configuration; the pool/test split is fixed (seed 123).
- Non-deterministic GPU operations can change repeated runs of the same configuration by up to about 0.08 m.
- Survey dates follow the timestamps in the released files (the survey stored as 2020-02-19 is listed as 2021 in the dataset paper).

## Citation

If you use this code, please cite the paper (citation will be updated after publication):

```bibtex
@article{francies2027monitoring,
  title   = {Monitoring-Triggered Radio Map Updating for Long-Term Wi-Fi Fingerprinting Localization},
  author  = {Francies, Mariam Labib},
  journal = {IEEE Journal of Indoor and Seamless Positioning and Navigation},
  year    = {2027},
  note    = {Under review}
}
```

Please also cite the dataset paper listed above.

## License

Code released under the MIT License. The dataset is subject to the license of its original Zenodo record.

## Contact

Mariam Labib Francies, Department of Computer Engineering Technology, Faculty of Engineering Technology, Elsewedy University of Technology, Cairo, Egypt.
