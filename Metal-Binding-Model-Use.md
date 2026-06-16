# Metal Binding ML Use

## Prompt
```
PROJECT OBJECTIVE

I want to predict metal-ligand stability constants (logK) for Deep Eutectic Solvent (DES) ligands against:

* Cobalt (Co)
* Nickel (Ni)

I have already downloaded:

1. stabilityconstant-ml-models repository
2. Chemprop repository

I also have:

* DES melting point dataset
* Additional ligand datasets

The goal is to determine the most scientifically reliable workflow for generating logK predictions for DES ligands.

IMPORTANT:

Do not immediately run models.

First perform a complete project assessment.

---

TASK 1: Repository Assessment

Analyze the stabilityconstant-ml-models repository.

Determine:

* Purpose of each model
* Required inputs
* Expected outputs
* Training datasets
* Model checkpoints
* Python version requirements
* Chemprop version requirements
* Dependency requirements

Generate:

Repository_Assessment.md

Stop and report findings before continuing.

---

TASK 2: Chemprop Compatibility Assessment

Determine:

* Original Chemprop version used by the repository
* Current Chemprop version installed
* Compatibility status

Evaluate two approaches:

Approach A:
Legacy environment using original Chemprop version.

Approach B:
Modern environment using current Chemprop version and checkpoint conversion tools.

For each approach report:

* Advantages
* Risks
* Reproducibility
* Expected model fidelity
* Long-term maintainability

Recommend the approach most likely to produce scientifically reliable results.

Generate:

Chemprop_Compatibility_Report.md

Stop and report findings before continuing.

---

TASK 3: Dataset Assessment

Identify all available datasets.

Include:

* Repository datasets
* Melting_temperature_appended.csv
* GSK_dataset.csv

Determine:

* Number of entries
* Relevant columns
* SMILES availability
* Metal identifiers
* Missing data
* Suitability for logK prediction

Generate:

Dataset_Assessment.md

Stop and report findings before continuing.

---

TASK 4: DES Ligand Prediction Strategy

Determine how DES ligands can be converted into valid model inputs.

Evaluate:

* HBA representation
* HBD representation
* Combined DES representation
* Metal-specific predictions

Recommend the best methodology for predicting:

* Co logK
* Ni logK

Generate:

Prediction_Strategy.md

Stop and report findings before continuing.

---

TASK 5: Model Execution

Only after completing Tasks 1-4:

Run the most scientifically appropriate workflow.

Use:

* Recommended Chemprop environment
* Recommended model(s)
* Recommended preprocessing

Generate logK predictions for:

* Cobalt
* Nickel

Save outputs separately.

Generate:

Co_LogK_Predictions.csv
Ni_LogK_Predictions.csv

Generate a final report describing:

* Models used
* Inputs used
* Assumptions
* Limitations
* Confidence in predictions

Save as:

Final_LogK_Prediction_Report.md

```
# Repository Assessment — `stabilityconstant-ml-models`

**Repo path:** `C:\dev\stabilityconstant-ml-models-main\stabilityconstant-ml-models-main`

## 1. Overview

This is a **results/distribution repository**, not a training pipeline. It packages four pre-trained
Chemprop D-MPNN ensembles for predicting **stability constants (log K1)** and **protonation constants
(log Kp)** of metal–ligand complexes, trained on data extracted from the **IUPAC Stability Constant
Database** (internally referred to as "v53"). It ships the exact train/val/test splits used and two
helper notebooks for converting SMILES/peptide sequences into model-ready inputs.

## 2. The four models

| Model | Target | Variants shipped | Folds | Extra features required? |
|---|---|---|---|---|
| **M1** — `stability_constant_model_M1` | log K1, stability constant across multiple temperatures | `SMILES_only_model`, `best_model` | 5 (fold_0–4) each | `best_model` needs `Temp / 0C, Ionic strength /M` |
| **M2** — `stability_constant_25C_model_M2` | log K1, stability constant **at 25 °C only** | `SMILES_only_model` only | 5 | None — single SMILES column |
| **M3** — `protonation constant_model_M3` | log Kp, protonation constant | `SMILES_only_model`, `best_model` | 5 each | `best_model` needs experimental conditions + 40 RDKit descriptors (selected via f_regression) |
| **M4** — `stability_constan_protonation_constant_model_M4` | combined log K1 + log Kp | `SMILES_only_model`, `best_model` | 5 each | `best_model` needs 8 metal-property features + `Temp, Concentration of Medium, Exact MW of solvent, Density of solvent` |

Each model directory's `info.txt` confirms the SMILES-only vs. best-model distinction. Every variant is
a **5-fold ensemble** — Chemprop's `--checkpoint_dir` walks the directory and automatically averages
all `fold_*/model_0/model.pt` files it finds.

## 3. Required inputs / expected outputs

### Input format (all models)
A single CSV with a `SMILES` column containing a **multi-fragment SMILES string**: the ligand SMILES,
a literal `.`, then the metal ion as a bracketed charged species, e.g.:

```
SMILES,Experimental LgK1
O=C(NO)c1ccccc1.[Fe+3],11.08
NC(CCC(=O)O)C(=O)O.[Co+2],4.67
```

Additional counter-ions (e.g. nitrate) can be appended as further `.`-separated fragments — seen in
`data/applications/applications_DFT_vs_ML_predictions.csv`.

For `best_model` variants, a **parallel `*_features.csv`** (same row order as the input CSV, no header
overlap with SMILES) supplies the extra numeric descriptors listed in the table above, passed via
`--features_path`.

### Output
`chemprop_predict --preds_path <out.csv>` writes a CSV with the input SMILES plus a predicted target
column (named after the training target, e.g. `Experimental LgK1`/`Experimental Lg K1`).

## 4. Training datasets (shipped under `data/`)

| Dataset dir | Train | Val | Test | Notes |
|---|---|---|---|---|
| `stability_constan_model_M1` | 28,899 | 348 | 3,212 | `train_features.csv` etc. parallel feature files (Temp, Ionic strength) |
| `stability_constant_25C_model_M2` | 20,958 | 253 (`v53_validation_set_input.csv`) | 2,329 | SMILES-only, no parallel features |
| `protonation_constant_model_M3` | 10,323 | 50 | 1,148 | parallel features = 46 columns (experimental conditions + RDKit descriptors) |
| `stability_constant_protonation_constant_model_M4` | 39,050 | 398 | 4,338 | parallel features = 16 columns (metal properties + experimental conditions) |

Supporting reference data: `data/atomic_features.xlsx`, `data/metal_features/ionization_energies_IE.xlsx`
(used to build metal-property feature columns for M4), and `data/applications/*` (worked examples from
the source paper — biomolecules, peptides/proteins, DFT-vs-ML comparison).

## 5. Model checkpoints

All checkpoints are **Chemprop v1-format `.pt` files** (PyTorch `state_dict` + v1 `TrainArgs`), located
at `models/<model>/<variant>/fold_{0..4}/model_0/model.pt`. M1 also has a `best_model/info.txt`
summarizing the best-performing variant. `models/stability_constant_25C_model_M2/SMILES_only_model/args.json`
contains the full v1 `TrainArgs` dump, including the original training command:

```
python train.py --data_path iupac_v53_input/v53_train_input.csv \
  --config_path iupac_v53_hyp_par_opt/v53_opt_par.json \
  --dataset_type regression --separate_test_path iupac_v53_input/v53_test_input.csv \
  --num_folds 5 --save_dir iupac_v53_output/no_features --metric rmse --extra_metrics mae mse r2
```

Key architecture hyperparameters for M2 (from `args.json`): `depth=6`, `hidden_size=2200`,
`ffn_hidden_size=2200`, `ffn_num_layers=3`, `aggregation=mean`, `number_of_molecules=1`,
`dataset_type=regression`, trained for 30 epochs.

## 6. Python / Chemprop / dependency requirements

- **Chemprop version used for training:** v1.5.2 (per README and `args.json` reproducibility block).
  The README claims a copy of v1.5.2 is bundled in a "Chemprop directory of this repository" —
  **this is not present** in the extracted repo; no v1 source or `environment.yml` ships with it.
- **Chemprop v1.5.2's target Python:** ~3.7–3.9, with older pinned `torch`/`numpy`.
- **Currently installed Python:** 3.14.3 — compatible with Chemprop v2.x but **too new for v1.5.2**.
- **Currently extracted `chemprop-main`:** v2.2.3 (current `main` branch), a full PyTorch-Lightning
  rewrite, architecturally incompatible with v1 checkpoints without conversion (see
  `Chemprop_Compatibility_Report.md`).
- **Other installed packages (current env):** `torch 2.12.0+cpu`, `rdkit 2026.03.2`, `pandas 3.0.0`,
  `scikit-learn 1.9.0`; `chemprop` and `lightning` are **not installed**.

## 7. Implications for the project goal (Co/Ni vs. DES ligands)

- **M2 `SMILES_only_model`** is the best-suited model for the stated goal:
  - Single SMILES column input (`ligand_SMILES.[Co+2]` / `ligand_SMILES.[Ni+2]`), no auxiliary feature
    files needed.
  - Largest single-target stability-constant training set at a fixed, well-defined condition (25 °C).
  - M2's training data already contains substantial Co (1,355 rows) and Ni (2,080 rows) examples,
    giving reasonable metal-specific coverage.
- M1/M3/M4 `best_model` variants require feature files that would need to be regenerated for new DES
  ligands (temperature/ionic strength assumptions, RDKit descriptors, metal-property lookups) — adds
  complexity and assumption risk without a clear accuracy benefit for this use case.
- No model checkpoint can currently be loaded — `chemprop` is not installed in any environment, and
  the checkpoint format (v1) does not match the only Chemprop source available locally (v2.2.3).

---

# Chemprop Compatibility Report

## 1. Version summary

| | Version | Source |
|---|---|---|
| **Chemprop used to train the shipped models** | **v1.5.2** | `stabilityconstant-ml-models` README + `args.json` "reproducibility" block (`time: Tue Jan 16 08:19:38 2024`) |
| **Chemprop available locally (`C:\dev\chemprop-main\chemprop-main`)** | **v2.2.3** | `chemprop/__init__.py`, `pyproject.toml` |
| **Chemprop importable in current Python env** | not installed | `pip show chemprop` → not found |
| **`lightning` (required by v2.x)** | not installed | `import lightning` fails |
| Current Python | 3.14.3 | too new for v1.5.2 (~3.7–3.9), compatible with v2.2.3 (`requires-python >=3.11,<3.15`) |
| `torch` | 2.12.0+cpu | satisfies v2.2.3's `torch>=2.1` |
| `rdkit` | 2026.03.2 | OK |
| `pandas` | 3.0.0 | OK |

**Compatibility status: INCOMPATIBLE without conversion.** Chemprop v1 and v2 are different codebases
(argparse + custom training loop vs. PyTorch Lightning). The shipped `model.pt` files are v1
`state_dict` + `TrainArgs` objects; v2's `MPNN.load_from_checkpoint` cannot read them directly.

Note: the README's claim that a copy of v1.5.2 "is located in the Chemprop directory of this
repository" is **not true of the extracted archive** — no v1 source, `environment.yml`, or pinned
requirements file is present anywhere under `stabilityconstant-ml-models-main`.

## 2. The conversion tool

`chemprop-main` ships `chemprop convert -c v1_to_v2 -i <model_v1.pt> -o <model_v2.pt>`
(`chemprop/cli/convert.py` → `chemprop/utils/v1_to_v2.py`).

Inspecting `convert_state_dict_v1_to_v2` / `convert_hyper_parameters_v1_to_v2`:

- For **single-molecule models** (`number_of_molecules == 1`, no `reaction_solvent`) — the **"else"
  branch**, taken cleanly with **no warning**. **This is exactly M2's `SMILES_only_model` case**
  (confirmed `"number_of_molecules": 1` in `args.json`).
- For **multi-molecule models** (M1/M3/M4 `best_model` variants, which use a second "solvent" encoder
  for auxiliary features) — the converter explicitly logs `"This conversion is untested - please
  validate your model predictions are consistent after conversion!"`.
- In all cases the converter logs a reminder: *"The default v1 atom featurizer is
  `MultiHotAtomFeaturizer.v1()` and can be specified from the command line with
  `--multi-hot-atom-featurizer-mode v1`."* — **this flag is mandatory** at predict time for converted
  checkpoints; omitting it silently changes the atom featurization and will produce wrong predictions.

## 3. Approach A — Modern environment (Chemprop v2.2.3 + conversion)

**Setup:** `pip install -e .` in `chemprop-main` (+ `lightning`), convert each of the 5 M2
`SMILES_only_model` fold checkpoints with `chemprop convert -c v1_to_v2`, then run
`chemprop predict --multi-hot-atom-featurizer-mode v1`.

| | Assessment |
|---|---|
| **Advantages** | Uses what's already downloaded; current Python (3.14) and torch (2.12) work; v2 is actively maintained, so the environment itself is reproducible/installable long-term; conversion path for M2's single-molecule case is the well-tested branch (no warning emitted). |
| **Risks** | Conversion is a re-implementation of the v1 forward pass in v2's module structure — even the "well-tested" path is a translation, not a guarantee of bit-identical numerics. Floating-point differences (op ordering, default precision, BatchNorm/dropout handling at inference, the `UnscaleTransform` vs. v1's manual unscaling) could shift predictions slightly. The `--multi-hot-atom-featurizer-mode v1` flag is easy to forget and the failure mode (wrong predictions, not an error) is silent. |
| **Reproducibility** | Reproducible going forward (current package versions, single environment for the whole project), but the *numerical match to the original paper's reported metrics* must be empirically verified, not assumed. |
| **Expected fidelity** | High for M2 SMILES-only (single-molecule, no extra encoders) — this is the case the Chemprop maintainers explicitly support. Lower/unknown for M1/M3/M4 `best_model` (untested multi-molecule conversion). |
| **Long-term maintainability** | Good — v2 is the actively developed line; one environment serves this and future Chemprop work. |

## 4. Approach B — Legacy environment (Chemprop v1.5.2)

**Setup:** New conda env with Python ~3.8–3.9, `pip install chemprop==1.5.2` (PyPI has this release),
run the README's exact `chemprop_predict --checkpoint_dir .../SMILES_only_model --preds_path ...`
command — no conversion, ensembles all 5 folds automatically.

| | Assessment |
|---|---|
| **Advantages** | Exactly matches the README's documented usage; zero conversion risk — checkpoints load with the same code/version that produced them; numerics should match the original paper's reported test-set metrics, giving a trustworthy sanity-check baseline. |
| **Risks** | Requires a second, separate Python environment (older Python + older torch/numpy pins from 2024) — more setup friction, and v1.5.2's dependency pins may themselves be hard to satisfy on a brand-new Windows machine (older `torch` wheel availability for Python 3.8/3.9 on Windows should be checked). |
| **Reproducibility** | Highest — this is literally "run the paper's code with the paper's models." |
| **Expected fidelity** | Highest — no translation layer between checkpoint and inference code. |
| **Long-term maintainability** | Lower — v1.5.2 and its pinned deps are unmaintained/frozen; a second isolated environment must be kept around alongside the main (v2) environment used for everything else. |

## 5. Recommendation

**Two-stage approach, both environments used for what they're best at:**

1. **Primary/scientific-reference run — Approach B (legacy v1.5.2 env).** Build a small, isolated
   Python 3.9 environment with `chemprop==1.5.2` and run the README's exact `chemprop_predict`
   command against M2's `SMILES_only_model`. Use this both for the actual DES-ligand predictions
   *and* as the ground truth to validate Approach A.
2. **Validation/cross-check — Approach A (v2.2.3 + conversion)**, restricted to M2's
   `SMILES_only_model` (the single-molecule, well-tested conversion case, with
   `--multi-hot-atom-featurizer-mode v1`). Run the repo's own `data/stability_constant_25C_model_M2/test_input.csv`
   (which has known experimental log K1 values) through both environments and confirm the predictions
   agree within a small tolerance before trusting either on new DES ligands.

If only one environment can be built, **Approach B is the more scientifically defensible default**
(no translation layer, matches the README verbatim, fidelity to the source paper is the priority for
"scientifically reliable" predictions). Approach A is acceptable as a fallback *only* for M2
`SMILES_only_model`, given its low-risk conversion path — it should **not** be used for the M1/M3/M4
`best_model` variants without explicit numerical validation against known test-set values, due to the
"untested" multi-molecule conversion warning.

In both cases, **M1/M3/M4 `best_model` variants are out of scope** for this project unless a
validated conversion (or a v1.5.2 run) reproduces their published test-set metrics first.

---

# DES Ligand → Co/Ni LogK Prediction Strategy

## 1. Constraints set by the model (M2 `SMILES_only_model`)

The only model identified as scientifically usable (see `Repository_Assessment.md` and
`Chemprop_Compatibility_Report.md`) takes a **single SMILES string per row**, representing **one
ligand fragment + one metal-ion fragment** (and, in the training data, occasionally extra
counter-ion fragments — e.g. `[Cl-].[Co+2]`, `40` extra-fragment rows seen in M2 data). It predicts a
single scalar: log K1 (25 °C, first stepwise stability constant) for that ligand/metal pair. **It does
not model ternary systems (DES mixture + metal) and was not trained on multi-component DES
"solvent" molecules** — every prediction is for one discrete chemical species (or species + simple
counter-ion) binding one metal ion.

This shapes everything below: the task is **decomposition** — turn each DES into its constituent
chemical species, identify which of those species are plausible metal-binding ligands, and score each
one individually against `[Co+2]` and `[Ni+2]`.

## 2. DES composition (from `Melting_temperature_appended_35il_03082026.csv`)

- 83 unique **Component#1** SMILES (conventionally the HBA), 134 unique **Component#2** SMILES
  (conventionally the HBD); 36 SMILES appear in both roles.
- **36/83 HBA SMILES are salts** (two `.`-separated fragments): a quaternary ammonium/phosphonium
  cation + a halide or pseudo-halide anion (`[Cl-]`, `[Br-]`, `[SCN-]`-type, etc.), e.g.
  `CCCC[P+](c1ccccc1)(c1ccccc1)c1ccccc1.[Br-]`.
- **17/134 HBD SMILES are also salts** (e.g. `N#C[S-].[NH4+]`).
- The remaining HBA/HBD SMILES are neutral organic molecules (glycols, sugars, amides, acids, phenols,
  amines, etc.).

## 3. HBA representation

Split each HBA SMILES on `.` into its constituent ions/molecules and evaluate each independently:

- **Quaternary onium cations** (`[N+]`/`[P+]` with four C-substituents, e.g. tetrabutylammonium,
  tetraphenylphosphonium): **exclude as ligands**. They have no lone-pair donor atoms accessible for
  metal coordination (fully substituted, permanently cationic centers) and are not chemically
  plausible Co²⁺/Ni²⁺ binders. Predicting logK for these would be extrapolating the model far outside
  its chemical domain and is not scientifically meaningful.
- **Exception — onium cations bearing an extra donor group** (e.g. choline, `C[N+](C)(C)CCO.[Cl-]`,
  which carries a free –OH): include the **whole cation fragment** (`C[N+](C)(C)CCO`) as a candidate
  ligand — it has a real coordinating oxygen.
- **Halide / pseudo-halide anions** (`[Cl-]`, `[Br-]`, `[I-]`, thiocyanate, etc.): **include as
  ligands**. M2's training data contains 417 rows of exactly this form (`[Cl-].[Pb+2]`,
  `[Cl-].[Cu+2]`, etc.), so the model has direct experience with halide-metal log K1 — these are
  legitimate, well-supported predictions.
- General rule for any HBA fragment: include it as a candidate ligand if it contains at least one
  N/O/S/P atom that is **not** part of a permanently quaternized, fully-substituted onium center
  (simple heuristic: RDKit formal-charge + valence check, or a curated allow/deny list given only 83
  HBAs).

## 4. HBD representation

HBD components (alcohols, glycols, carboxylic acids, amides, amines, sugars, phenols) are
**overwhelmingly neutral, donor-atom-rich organic molecules** — exactly the chemical space M2 was
trained on (its training set is dominated by small organic acids/amines/alcohols complexing
transition metals). For the 17/134 that are salts (e.g. `N#C[S-].[NH4+]`), split fragments the same
way as HBAs: keep the anion/molecule with donor atoms (`[S-]`/thiocyanate here), drop ammonium
(`[NH4+]` has no extra donor beyond the coordinating N already counted via thiocyanate — and `[NH4+]`
itself is rarely a ligand).

**Recommendation:** treat essentially all HBD fragments (after stripping non-donor counter-cations
like `[NH4+]`, `[Na+]`, `[K+]`) as candidate ligands — this is the model's core competency.

## 5. Combined DES representation

A true "DES + metal" ternary prediction (capturing how HBA and HBD jointly modulate metal binding in
the eutectic mixture) is **not supported by any available model** — it would require a dataset and
model trained on DES-metal systems specifically, which does not exist here. Two fallback framings,
both **per-component, not combined**:

1. **Component-wise screening (recommended):** predict log K1 for each candidate ligand fragment
   (from HBA and HBD, deduplicated) independently against Co²⁺ and Ni²⁺. This tells you, for a given
   DES, which of its constituent species are the stronger/weaker metal binders — directly useful for
   reasoning about metal extraction/leaching behavior of the DES as a whole, without claiming to
   predict the mixture's emergent behavior.
2. **DES-level rollup (optional, post-hoc):** after per-component predictions exist, a DES record in
   the melting-point table can be annotated with the logK of its Component#1 and Component#2
   ligand(s) for Co/Ni — letting downstream analysis correlate DES composition with predicted
   metal-binding strength. This is an aggregation step on top of (1), not a new model.

**Do not** attempt to encode the full DES SMILES (HBA·HBD as one multi-fragment string with a metal
appended, e.g. `<HBA>.<HBD>.[Co+2]`) as a single M2 input — this is a 3+ fragment "molecule" the model
has essentially no training examples like, and the resulting number is not interpretable as a
stability constant.

## 6. Deduplication and final candidate list

1. Collect all unique fragments from `Smiles#1` and `Smiles#2` (split on `.`).
2. Deduplicate across the combined HBA+HBD set (36 SMILES overlap already).
3. Apply the donor-atom filter from §3/§4 (drop fully-quaternized onium cations without extra donors;
   keep everything else: neutral organics, halides/pseudohalides, donor-bearing onium cations).
4. For each surviving unique ligand fragment, generate two input rows:
   `<ligand_SMILES>.[Co+2]` and `<ligand_SMILES>.[Ni+2]`.
5. Run both lists through the M2 `SMILES_only_model` 5-fold ensemble (per
   `Chemprop_Compatibility_Report.md` recommendation).

## 7. Metal-specific considerations

- M2's training data has good coverage of both metals (Co²⁺: 1,355 train / 149 test / 21 val; Ni²⁺:
  2,080 train / 210 test / 23 val) — both are well-represented relative to most other metals in the
  dataset (only Cu²⁺ and Zn²⁺ have more examples), supporting reasonable confidence for both `[Co+2]`
  and `[Ni+2]` predictions without metal-specific caveats beyond the usual ligand-domain caveats.
- Both metals are divalent first-row transition-metal ions with broadly similar (though not
  identical) coordination chemistry — predictions for the same ligand against Co vs. Ni are expected
  to be correlated but not identical; report both independently rather than averaging.
- Co/Ni-specific subsets of the M2 test set (`test_input.csv`, 149/210 rows respectively) should be
  used as a **sanity-check baseline**: run the chosen environment on these known-answer rows first to
  confirm predicted vs. experimental log K1 are reasonably close before trusting predictions on novel
  DES ligands.

## 8. Recommended end-to-end methodology (summary)

1. Build the legacy Chemprop v1.5.2 environment (Approach B), validated against Approach A for M2
   `SMILES_only_model` per `Chemprop_Compatibility_Report.md`.
2. Sanity-check: run M2 ensemble on `data/stability_constant_25C_model_M2/test_input.csv` rows where
   the metal is `[Co+2]` or `[Ni+2]`; compare to `Experimental LgK1`.
3. From `Melting_temperature_appended_35il_03082026.csv`, extract and deduplicate HBA/HBD fragments,
   apply the donor-atom filter (§3/§4), producing a final candidate ligand SMILES list.
4. Build `<ligand>.[Co+2]` and `<ligand>.[Ni+2]` input CSVs.
5. Run the M2 ensemble on both → `Co_LogK_Predictions.csv`, `Ni_LogK_Predictions.csv`.
6. Document assumptions/exclusions (which HBA cations were dropped and why) and ensemble
   spread (fold-to-fold std dev) as a per-prediction confidence indicator in the final report.

---