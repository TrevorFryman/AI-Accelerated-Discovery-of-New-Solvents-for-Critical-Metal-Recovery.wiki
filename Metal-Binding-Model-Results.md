# Dataset Assessment

## 1. Repository datasets (`stabilityconstant-ml-models-main/data/`)

All four model datasets use the format `SMILES,<target>` where `SMILES` = `<ligand>.<[Metal+n]>`
(plus optional extra counter-ion fragments). No missing SMILES or target values found in M2's
train/test/validation files (spot-checked).

| Dataset | Rows (train/val/test) | Columns | SMILES | Metal identifiers | Co rows | Ni rows |
|---|---|---|---|---|---|---|
| **M1** (`stability_constan_model_M1`) | 28,899 / 348 / 3,212 | `SMILES, Experimental Lg K1` + parallel `*_features.csv` (Temp, Ionic strength) | combined ligand+metal SMILES | bracketed ions, e.g. `[Cd+2]`, `[Co+2]`, `[Ni+2]` | 1,926 (train) | 2,776 (train) |
| **M2** (`stability_constant_25C_model_M2`) | 20,958 / 253 / 2,329 | `SMILES, Experimental LgK1` (no extra features) | combined ligand+metal SMILES | same scheme | 1,355 (train), 149 (test), 21 (val) | 2,080 (train), 210 (test), 23 (val) |
| **M3** (`protonation_constant_model_M3`) | 10,323 / 50 / 1,148 | `SMILES, Experimental LgK1` + 46-column `*_features.csv` (charges, experimental conditions, 40 RDKit descriptors) | combined ligand+`[H+]` (protonation, not metal) | mostly `[H+]` | n/a (protonation data) | n/a |
| **M4** (`stability_constant_protonation_constant_model_M4`) | 39,050 / 398 / 4,338 | `cmplx_smiles_neutral_std, Exp LgK1` + 16-column `*_features.csv` (metal physicochemical properties + experimental conditions) | combined ligand+metal/`[H+]` | mix of metal ions and `[H+]` | not separately counted | not separately counted |

**M2 metal ion distribution (top entries, train set, 20,958 rows):**

| Metal | Train | Test | Val (v53) |
|---|---|---|---|
| Cu²⁺ | 3,478 | 407 | 29 |
| **Ni²⁺** | **2,080** | **210** | **23** |
| Zn²⁺ | 1,826 | 191 | 20 |
| **Co²⁺** | **1,355** | **149** | **21** |
| Cd²⁺ | 1,330 | 137 | 11 |
| Pb²⁺ | 711 | 79 | — |
| Ca²⁺ | 673 | 68 | 12 |
| Mn²⁺ | 547 | 59 | 10 |
| Mg²⁺ | 502 | 60 | 13 |
| Ag⁺ | 478 | 61 | — |

**Suitability for logK prediction:** M2's `SMILES_only_model` is directly suited — it was trained on
this exact task (ligand+metal SMILES → log K1 at 25 °C), with **good representation of both Co²⁺
(~1,500 total examples) and Ni²⁺ (~2,300 total examples)** across a wide range of ligand chemistries
(amines, carboxylic acids, alcohols, amides, phosphonates, etc., per `data/applications/*`).

## 2. `Melting_temperature_appended_35il_03082026.csv` (DES dataset)

- **Location:** `PersonalPrediction/Simple ML Models/data/Melting_temperature_appended_35il_03082026.csv`
  (most recent version; earlier copies `Melting_temperature_appended.csv` (2,254 rows) and
  `Melting_temperature_appended_35il.csv` (2,107 rows) exist under `mp_prediction-main/` but are
  superseded by this dated file).
- **Rows:** 2,006 (excluding header)
- **Columns:** `Number of components, Type of DES, Component#1, Component#2, X#1 (molar fraction),
  X#2 (molar fraction), Tmelt K, Phase diagram (Yes/No), Reference (DOI), Smiles#1, T#1, Smiles#2, T#2`
- **`Type of DES` distribution:** `3` → 1,142 rows, `5` → 673 rows, `IL` (ionic liquid) → 191 rows
- **SMILES availability:** `Smiles#1` and `Smiles#2` both **0 missing** (100% coverage)
- **Unique ligand SMILES:** 83 unique `Smiles#1` (typically HBA — quaternary ammonium/phosphonium
  salts, often with counter-ions like `[Br-]`), 134 unique `Smiles#2` (typically HBD — alcohols,
  acids, amides, amines, sugars)
- **Metal identifiers:** **none** — this dataset describes binary DES mixtures and their melting
  points (`Tmelt, K`, 0 missing), with no metal-ion or stability-constant information.
- **Missing data:** none in the columns inspected (SMILES, Tmelt).
- **A pre-computed RDKit descriptor file exists**: `data/RDKitDescriptorGeneration/DES_RDKit_Features.csv`
  — same rows plus 14 per-component RDKit descriptors (`C1_MolWt, C1_LogP, C1_TPSA, C1_HBD, C1_HBA,
  C1_RotBonds, C1_RingCount` and `C2_*` equivalents). Useful for characterizing HBA/HBD chemistry but
  not for logK directly.
- **Suitability for logK prediction:** **Not directly usable as training/labeled data** for logK (no
  metal, no stability constant). Its role is as the **source of candidate ligand structures** (the 83
  + 134 unique HBA/HBD SMILES) to be fed into the M2 logK model after appending `[Co+2]`/`[Ni+2]`.

## 3. `GSK_dataset.csv`

- **Locations:** multiple copies — `PersonalPrediction/Greenness ML Models/GSK_dataset.csv`,
  `.../Final Model/data/GSK_dataset.csv`, `.../Track 1/data/GSK_dataset.csv`, and
  `green_solvents-main/GSK_dataset.csv` (all appear to be the same 154-row file).
- **Rows:** 154
- **Columns:** `Unnamed: 0 (index), Classification, solvent_common_name, IPUAC name, solvent_SMILES,
  CAS Number, G-score`
- **SMILES availability:** `solvent_SMILES` — 0 missing (100% coverage)
- **Metal identifiers:** none
- **Missing data:** none in `solvent_SMILES` or `G-score` (spot-checked)
- **Suitability for logK prediction:** This is the **GSK solvent-selection-guide "greenness" dataset**
  (used elsewhere in `PersonalPrediction/Greenness ML Models/` for green-solvent scoring, an unrelated
  project track). It contains general solvent SMILES and a greenness score (`G-score`), **not
  stability constants, and not specifically DES components**. It is **not relevant to Co/Ni logK
  prediction** except as a possible (optional, low-priority) source of additional generic ligand
  SMILES if broader coverage were ever desired — not recommended for the current DES-focused goal.

## 4. Summary table

| Dataset | Entries | SMILES coverage | Metal info | logK labels | Role in this project |
|---|---|---|---|---|---|
| M2 train/test/val (IUPAC, 25 °C) | 20,958 / 2,329 / 253 | 100% | Yes (incl. Co²⁺, Ni²⁺) | Yes | **Model training data — already used to produce the M2 checkpoints; basis for inference** |
| M1, M3, M4 datasets | 28.9k–39k each | 100% | Yes / `[H+]` | Yes | Out of scope (see Compatibility Report) |
| `Melting_temperature_appended_35il_03082026.csv` | 2,006 | 100% (Smiles#1 & #2) | None | None | **Source of candidate DES ligand SMILES (83 HBA + 134 HBD)** |
| `DES_RDKit_Features.csv` | 2,006 | 100% | None | None | Optional descriptor reference for ligand chemistry, not logK input |
| `GSK_dataset.csv` | 154 | 100% | None | None | Not relevant — different project track (green solvent scoring) |

---

# Final LogK Prediction Report — DES Ligands vs. Co²⁺ and Ni²⁺

## 1. Models used

- **Model:** `stability_constant_25C_model_M2`, `SMILES_only_model` (5-fold ensemble), from
  `stabilityconstant-ml-models-main`. Predicts log K1 (first stepwise stability constant, 25 °C) from
  a single SMILES string `<ligand>.[Metal+n]`.
- **Environment:** Legacy Chemprop **v1.5.2** in an isolated conda env (`chemprop152`, Python 3.9,
  `torch==2.5.1`, `rdkit==2025.9.2`) — run via the README's exact `chemprop_predict --checkpoint_dir`
  command, ensembling all 5 folds automatically.
- **Cross-validation (Approach A):** All 5 fold checkpoints were also converted to Chemprop **v2.2.3**
  format via `chemprop convert -c v1_to_v2`, and re-run with `--multi-hot-atom-featurizer-mode v1`.
  On the Co sanity-check set, v1 and v2 predictions agreed to **MAE ≈ 2.8×10⁻⁷** (effectively
  identical) — the conversion path is validated for this checkpoint.
- **Sanity check (known-answer validation):** Ran the model on the repo's own M2 test-set rows where
  the metal is Co²⁺ (149 rows) or Ni²⁺ (210 rows) and compared to `Experimental LgK1`:

  | Metal | n (rows after dedup) | MAE | RMSE | R² |
  |---|---|---|---|---|
  | Co²⁺ | 191 | 0.400 | 0.579 | 0.977 |
  | Ni²⁺ | 270 | 0.457 | 0.744 | 0.968 |

  These match the model's expected performance on its own held-out test data, confirming the
  environment and conversion are working correctly before scoring novel DES ligands.

## 2. Inputs used

- **Source:** `PersonalPrediction/Simple ML Models/data/Melting_temperature_appended_35il_03082026.csv`
  (2,006 DES rows, 83 unique HBA `Smiles#1` + 134 unique HBD `Smiles#2`).
- **Decomposition:** Each `Smiles#1`/`Smiles#2` entry was split on `.` into its constituent
  ions/molecules, yielding **181 unique fragments**.
- **Filtering (per `Prediction_Strategy.md`):** **17 fragments excluded** — fully-quaternized
  tetraalkyl/tetraaryl ammonium and phosphonium cations (all-carbon substituents, no extra donor
  heteroatoms), e.g. `CCCC[N+](CCCC)(CCCC)CCCC`, `C[P+](c1ccccc1)(c1ccccc1)c1ccccc1`. These have no
  chemically plausible coordination site for Co²⁺/Ni²⁺.
- **Retained:** **164 unique ligand fragments** — neutral HBD molecules (alcohols, acids, amides,
  amines, sugars, phenols), donor-bearing onium cations (e.g. choline, betaine, carnitine), and
  halide/pseudohalide anions (`[Cl-]`, `[Br-]`, etc., which the model has direct training experience
  with: 417 halide-metal rows in M2 training data).
- **Model input construction:** for each of the 164 ligands, built `<ligand>.[Co+2]` and
  `<ligand>.[Ni+2]`.

## 3. Outputs

- `Co_LogK_Predictions.csv` — 164 rows: `Ligand_SMILES, Metal, Model_Input_SMILES, LogK_mean,
  LogK_std, LgK1_model_0..4` (per-fold ensemble predictions + mean/std).
- `Ni_LogK_Predictions.csv` — same structure, 164 rows.
- `LogK_mean` = mean of the 5-fold ensemble prediction (the model's point estimate for log K1).
- `LogK_std` = standard deviation across the 5 folds — used as a per-prediction **confidence
  indicator** (smaller = folds agree = more reliable).

### Summary statistics

| | Co²⁺ | Ni²⁺ |
|---|---|---|
| Mean predicted log K1 | 1.72 | 1.93 |
| Std of predictions across ligands | 1.67 | 1.85 |
| Mean ensemble (fold) std | 0.41 | 0.43 |
| Range | −1.74 to 9.70 | −1.68 to 10.00 |
| Ligands with fold-std > 1.5 (low confidence) | 4 | 3 |

### Strongest predicted binders (both metals)

| Ligand SMILES | Co LogK | Ni LogK |
|---|---|---|
| `CN(C)[C@@H]1C(=O)C(C(N)=O)=C(O)[C@@]2(O)...` (tetracycline-like) | 9.70 | 10.00 |
| `O=C(O)/C=C/c1ccc(O)c(O)c1` (caffeic acid) | 8.33 (std 1.63, lower confidence) | 8.88 |
| `O=C(O)c1ccccc1O` (salicylic acid) | 7.07 | 7.50 |
| `c1cnc2c(c1)ccc1cccnc12` (phenanthroline-type) | 6.93 | 8.18 |
| `N[C@@H](CC(=O)O)C(=O)O` (aspartic acid) | 5.76 | 6.73 |

These rankings are chemically reasonable: catechol/phenol-carboxylate and aminodicarboxylic-acid
motifs (classic O/N chelators) and N,N-bidentate aromatic systems (phenanthroline-type) score highest
for both Co²⁺ and Ni²⁺, consistent with established coordination chemistry.

Full list of [CO LogK Predictions](https://github.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/blob/main/PersonalPrediction/Metal-Ligand%20ML%20Model/Co_LogK_Predictions.csv)

Full list of [Ni LogK Predictions](https://github.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/blob/main/PersonalPrediction/Metal-Ligand%20ML%20Model/Ni_LogK_Predictions.csv) 
## 4. Assumptions

1. M2 `SMILES_only_model` (25 °C, ligand:metal = 1:1, aqueous-solution IUPAC data) is treated as the
   relevant reference condition for DES ligand screening — predictions estimate **intrinsic
   ligand-metal binding affinity in dilute aqueous solution**, not behavior within the DES medium
   itself.
2. Each DES is decomposed into independent constituent fragments; logK is predicted **per fragment**,
   not for the DES mixture as a whole (no ternary HBA+HBD+metal model exists or was trained).
3. Fully-quaternized onium cations (17 fragments) are assumed to be non-coordinating and excluded;
   all other fragments (164) are assumed to be plausible 1:1 ligands for log K1.
4. Halide/pseudohalide counter-ions are scored as standalone ligands (`[Cl-].[Co+2]`, etc.), matching
   the model's own training data format.

## 5. Limitations

- **No DES-mixture-level prediction**: results do not capture cooperative/competitive effects between
  HBA and HBD components, or the effect of the DES medium (vs. water) on metal speciation.
- **Single stepwise constant only**: M2 predicts log K1 (first complex only), not higher-order
  stepwise constants (K2, K3...) or overall stability constants (β values) relevant to some
  extraction equilibria.
- **Extrapolation risk**: large/complex DES-relevant molecules (e.g. sugars, long-chain
  carboxylic acids) may lie outside the chemical space densely sampled by the IUPAC training set
  (dominated by smaller chelating ligands); fold-to-fold std is the best available per-prediction
  signal for this, but is not a substitute for experimental validation.
- **Donor-atom filter is a heuristic**: the exclusion of 17 quaternary onium cations is based on a
  simple structural rule (fully-substituted N+/P+, all-carbon, no extra heteroatoms); borderline
  cases were not individually reviewed by a domain chemist.
- **25 °C / aqueous reference condition**: not the actual DES operating temperature/medium in many of
  the source melting-point dataset's mixtures.

## 6. Confidence in predictions

- **Environment/method confidence: high.** Sanity check against the model's own held-out test data
  (R² = 0.977 for Co, 0.968 for Ni) confirms the legacy v1.5.2 setup reproduces the published model's
  performance, and the v2.2.3 conversion was independently validated to match v1 predictions to
  ~3×10⁻⁷.
- **Per-ligand confidence: variable**, indicated by `LogK_std` (5-fold spread) in the output CSVs.
  Most ligands (≥75%) have fold-std < 0.6, indicating good ensemble agreement; a handful (4 for Co, 3
  for Ni) exceed 1.5 and should be treated as low-confidence/exploratory only.
- **Chemical plausibility: high** for the top-ranked ligands — predicted rankings align with known
  Co²⁺/Ni²⁺ coordination chemistry (catecholate, aminocarboxylate, and N,N-chelate motifs ranking
  highest).
- **Overall**: results are suitable for **screening/ranking** which DES components are likely strong
  vs. weak Co/Ni binders, and as a starting point for prioritizing candidates for experimental
  follow-up — not as substitutes for measured stability constants.

---
*Generated files: `Co_LogK_Predictions.csv`, `Ni_LogK_Predictions.csv`, this report, and supporting
intermediate files under `predictions/` and `candidate_ligand_fragments_full.csv`.*