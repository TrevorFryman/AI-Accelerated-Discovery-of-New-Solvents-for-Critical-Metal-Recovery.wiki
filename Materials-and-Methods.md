# Materials and Methods

The project is divided into three stages: machine-learning (ML) models, solvent screening, and experimental validation. The materials and methods for each stage are provided below.

## 1. Materials — Machine-Learning Model Development

### 1.1 Datasets

Multiple datasets were used, selected according to the purpose of each ML model. Major datasets include:

- `Melting_temperature_appended.csv` — Graduate student Kailong's personal dataset for the melting-point ML model.
- GSK Solvent Dataset — GlaxoSmithKline Solvent Sustainability Guide.
- [Stability Constant ML Models](https://github.com/Critical-Materials-Institute/stabilityconstant-ml-models) — GitHub repository containing metal-binding-property data and prediction ML models.

### 1.2 Software

Python was the primary programming language used to develop the ML models. The following Python libraries were used:

| Library | Library |
| --- | --- |
| `pandas` | `sentencepiece` |
| `numpy` | `tqdm` |
| `scikit-learn` | `joblib` |
| `xgboost` | `chemprop==1.5.2` |
| `transformers` | `lightning` |
| `pytorch` | `hyperopt` |
| `torch` | `tensorboardX` |
| `shap` | `tap` |
| `matplotlib` | `jupyter` |
| `scipy` | `rdkit` |
| `seaborn` | |

### 1.3 Development Environments

Multiple development environments were used to produce and run code:

- Visual Studio Code (VS Code)
- Antigravity IDE
- Codex
- GitHub

### 1.4 Artificial Intelligence Agents

- Claude Sonnet 4.6
- Gemini 3.5 Flash
- GPT-5 mini
- Raptor mini

## 2. Methods — Machine-Learning Model Development

### 2.1 Data Preprocessing

Datasets gathered from GitHub repositories did not require additional processing because preprocessing had already been performed by the original researchers. Other datasets, such as Kailong's `Melting_Temperature_appended.csv`, were cleaned by removing duplicates, filling missing values, and validating compound SMILES strings.

### 2.2 Exploratory Data Analysis

Datasets were explored by an AI agent, and its findings were presented on a Markdown page. The data were evaluated for dataset size, missing values, and duplicates. The AI agent then conducted target analysis based on the property being predicted. Key findings, including distributions and correlations, were presented as figures such as histograms, box plots, and correlation matrices.

### 2.3 Hyperparameter Optimization

Hyperparameter optimization was primarily performed through AI-assisted "vibe coding." AI agents were given desirable performance metrics—root mean square error (RMSE), mean absolute error (MAE), and coefficient of determination (R²)—to target. After optimization attempts, the agents reported a summary of completed work, observed trends, recommendations, and key considerations such as potential overfitting.

### 2.4 Model Evaluation

Simple ML models were initially developed to establish a basic understanding of ML model behavior and evaluation criteria. During this stage, multiple algorithms were tested to select a starting point for future comparisons.

The primary algorithm used was XGBoost Regressor. Models were evaluated based on their ability to learn from the data and predict correct outcomes, using RMSE, MAE, and R². Results for each model were validated using five-fold cross-validation, out-of-fold predictions, and learning curves. Model results were compared to select the best version for further development.

XGBoost was selected during the first part of the project while developing simple ML models to predict solvent melting points. During model optimization, the algorithm may be changed to obtain the best results. For example, Gaussian Process Regression (GPR) was selected for the Greenness Model because it outperformed XGBoost. For the Metal–Ligand ML Model, an already developed and optimized model was used.

## 3. Materials and Methods — Solvent Screening

### 3.1 Individual Candidate Generation

Using the Claude Code AI agent in VS Code, generate the top 25 deep eutectic solvent (DES) candidates for each ML model: melting point, greenness, and metal–ligand binding. Four lists are generated:

- Two melting-point lists: one for room-temperature candidates (~293–298 K) and one for warmer-temperature candidates (~298–343 K).
- One greenness list.
- One metal–ligand-binding list.

These lists are manually compared to identify recurring DES combinations.

### 3.2 Repository Candidate Screening

The AI agent conducts a repository-wide search using Kailong's dataset of 2,006 DESs. All three ML models are run on the dataset, and candidates that recur most frequently throughout the predictions are selected. The top predictions are used to create an overall top-25 list of possible DESs.

### 3.3 Final Candidate Suggestion

The overall list is compared against the individual top-25 lists using the following relative weights:

| List | Relative weight |
| --- | ---: |
| Room-temperature melting point | 2.5× |
| Warm-temperature melting point | 1× |
| Greenness | 2× |
| Metal binding | 4.5× |

A final top-10 list is generated. From this list, two to three solvents are handpicked from the five generated lists for experimental validation.

## 4. Materials and Methods — Experimental Validation

### 4.1 Gathering Metal Components

Metal components were gathered from discarded PCB boards in the laboratory by manually removing parts using the following materials:

- PCB boards
- Metal snips
- Flathead screwdriver
- Side cutters
- Needle-nose pliers
- Pyrex glass Griffin beaker

### 4.2 Absorption Experiment

A stock solution containing common and rare-earth metals is prepared alongside six distinct predicted DESs. The stock solution will also be used in a separate spent-grain extraction experiment. The solvents are prepared to test their ability to form DESs. DESs that form will be used in a later metal-separation experiment.

#### 4.2.1 Stock Solution Materials

- Iron(III) chloride hexahydrate
- Zinc chloride
- Nickel(II) chloride hexahydrate
- Cobalt(II) chloride hexahydrate
- Praseodymium chloride hexahydrate
- Neodymium chloride hexahydrate
- Dysprosium(III) chloride hexahydrate
- Deionized water
- Spent grain sample A
- Spent grain sample B
- 50 mL centrifuge tubes

#### 4.2.2 DES Materials

- Thymol
- N,N-Dimethylcapramide
- Benzanilide
- Fmoc-Val-OH
- Boc-Ala-OH
- Phenyl salicylate
- 1,10-Phenanthroline
- 15 mL centrifuge tubes

#### 4.2.3 Absorption Experiment Methods

Prepare the stock solution by weighing 0.338 g iron(III) chloride hexahydrate, 0.170 g zinc chloride, 0.296 g nickel(II) chloride hexahydrate, 0.297 g cobalt(II) chloride hexahydrate, 0.444 g praseodymium chloride hexahydrate, 0.448 g neodymium chloride hexahydrate, and 0.471 g dysprosium(III) chloride hexahydrate into a 50 mL centrifuge tube. Dissolve the chemicals in deionized water and adjust to a final volume of 50 mL.

Prepare three aqueous solutions by transferring 5 mL of the stock solution and diluting each with 40 mL deionized water. Adjust the pH of the three solutions to pH 2, pH 3, and pH 4, respectively. Bring each solution to a final volume of 50 mL with deionized water. Store the prepared pH-adjusted solutions for future use.

#### 4.2.4 DES Preparation Methods

Prepare samples in 15 mL centrifuge tubes at a 1:1 molar ratio and a final mass of 3.0 g, excluding tube mass:

- 1.289 g thymol + 1.711 g N,N-dimethylcapramide
- 1.297 g thymol + 1.703 g benzanilide
- 0.920 g thymol + 2.080 g Fmoc-Val-OH
- 1.328 g thymol + 1.672 g Boc-Ala-OH
- 1.237 g thymol + 1.763 g phenyl salicylate
- 1.364 g thymol + 1.636 g 1,10-phenanthroline

Place the samples in an oven at 60 °C for 2–4 hours. Remove them and store at room temperature for 24 hours.

### 4.3 Extraction Experiment Using Spent Grain

Using the previously prepared pH-adjusted solutions, prepare duplicate samples for each spent-grain type and pH condition, for a total of 12 extraction samples:

`2 spent-grain types × 3 pH conditions × 2 replicates = 12 samples`

Weigh approximately 0.10 g of the appropriate spent-grain sample into each tube. Add 10 mL of the corresponding aqueous solution to each labeled centrifuge tube.

Place the tubes on a rotator and rotate the mixtures at room temperature for approximately 24 hours. Remove the tubes and centrifuge the samples at 4,500 rpm for 10 minutes.

Collect 5 mL of supernatant from each tube and transfer it to a new centrifuge tube. Transfer these samples for ICP analysis.

### 4.4 Metal Separation Experiment

Using two- and three-component DESs, perform a metal-extraction experiment and analyze results using ICP.

#### 4.4.1 Metal Separation Materials

- Thymol
- N,N-Dimethylcapramide
- Menthol
- Boc-Ala-OH
- Phenyl salicylate
- 2 mL centrifuge tubes
- 15 mL centrifuge tubes

#### 4.4.2 Metal Separation Methods

Prepare aqueous rare-earth-element (REE) solutions at 2.5 mmol/L and pH 3.0, 4.0, and 5.5. Prepare the following DESs:

- 2.578 g thymol + 3.422 g N,N-dimethylcapramide
- 1.818 g thymol + 1.892 g menthol + 2.290 g Boc-Ala-OH
- 2.474 g thymol + 3.526 g phenyl salicylate

Label each 2 mL centrifuge tube with the aqueous-phase pH, DES type, and replicate number (for example, `pH3-TD-1`). Prepare two replicates of each sample. Add approximately 0.80 mL of DES to each labeled tube, then add 0.80 mL of the corresponding REE solution.

Transfer the samples to a rotator and rotate at 25 rpm at room temperature for 24 hours. Then centrifuge at 10,000 rpm for 5 minutes to separate the aqueous and DES phases.

Prepare a 100-fold dilution by pipetting 0.10 mL of separated aqueous phase into 9.90 mL of 3% HNO₃ solution. Mix thoroughly and transfer the samples for ICP analysis.
