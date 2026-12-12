# TEM-1 β-lactamase (BLAT_ECOLX) deep mutational scanning: ESM-2 + PCA + LightGBM

Predicts single-mutant fitness effects from two deep mutational scans of TEM-1 β-lactamase (Firnberg et al. 2014; Stiffler et al. 2015), using zero-shot ESM-2 log-odds and mean-pooled ESM-2 embeddings, with PCA and LightGBM inside cross-validation folds.

## Contents
- `mutation_project2.ipynb`: analysis notebook (cell outputs included).
- `results_final_OFFICIAL.json`: final results used in the manuscript (do not edit).
- `versions.txt`: package and hardware versions of the reference run.

## Results (from `results_final_OFFICIAL.json`)
| Setting | Own test set (Spearman, mean ± SD over 5 seeds) |
|---|---|
| Baseline | 0.6928 ± 0.0298 |
| Combined (Firnberg + Stiffler) with embedding | 0.7559 ± 0.0185 |
| Firnberg only with embedding | 0.7457 ± 0.0276 |
| Stiffler only with embedding | 0.7605 ± 0.0217 |

Zero-shot ESM-2 Spearman: 0.7371 (Firnberg), 0.7315 (Stiffler).

The inter-study agreement (Spearman between Firnberg and Stiffler on 4,782 shared substitutions) is 0.9373 (95% CI 0.9328–0.9412). In the JSON file this value is stored under the key `"ceiling"`; in the notebook it is named `inter_study_agreement`.

The gain over the zero-shot baseline is not claimed to be statistically significant: its confidence interval overlaps with the zero-shot interval.

## Data
Precomputed mean-pooled ESM-2 embeddings (`esm2_t33_650M_UR50D`) are included in `data/`:
- `data/esm_embeddings_firn.npy` (Firnberg 2014)
- `data/esm_embeddings_sti.npy` (Stiffler 2015)
- `data/esm_embeddings_combined.npy` (combined set)

The raw DMS files (`BLAT_ECOLX_Firnberg_2014.csv`, `BLAT_ECOLX_Stiffler_2015.csv`) are **not included**. Obtain them from ProteinGym (BLAT_ECOLX). The notebook expects the files in `data_v2/`; adjust the paths to `data/` for the embeddings, or regenerate them by following the notebook. Data-redistribution terms for the raw DMS data: UNKNOWN until confirmed by the authors.

## Reproducing
- Local (CPU) and Google Colab (Tesla T4) environments are described in `versions.txt`.
- Run the notebook top to bottom. Random seeds: 42 for LightGBM; split seeds 0–4.
- Notebook was revised (labels and markdown numbers only). It has not been re-executed after the revision; re-run to confirm outputs match the JSON file.

## Method summary
- Features: 1 zero-shot log-odds + 1,280 mean-pooled ESM-2 (`esm2_t33_650M_UR50D`, layer 33) embedding values, unscaled.
- PCA fitted inside each training fold (up to 100 components).
- Optuna TPE, 40 trials per split; GroupKFold (5 folds) by position; 20% of positions held out per split.
- Bootstrap: 10,000 resamples.
- Standard deviations use ddof = 0.

## Citation
UNKNOWN (to be added after the manuscript is accepted or a DOI is issued).

## License
The code and notebook are released under the MIT License (see `LICENSE`).

The BLAT_ECOLX datasets (Firnberg 2014, Stiffler 2015) are **not** included in this repository. Their reuse terms are not covered by the MIT License here and are still to be confirmed.

## Known note
The notebook writes its output to `results_final.json`, while the official file in this repository is `results_final_OFFICIAL.json`. The two are not guaranteed to be identical after a re-run; compare them before reporting numbers.

## License

- Code: MIT (see `LICENSE`).
- Embeddings: CC BY 4.0, generated with ESM2 (MIT).
- Raw fitness data (Firnberg 2014, Stiffler 2015, via ProteinGym/MaveDB) is NOT covered by this repository's license. It remains under its original terms. Please cite the original papers.
