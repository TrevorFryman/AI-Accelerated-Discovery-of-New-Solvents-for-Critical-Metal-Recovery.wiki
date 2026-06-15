# Metal-Ligand Coordination, Stability Constants, and Selectivity

Source paper: <https://pubs.acs.org/doi/10.1021/acs.jcim.5c01546>

## Task

Read the paper below and understand the chemistry behind metal-ligand coordination, stability constants, and how selectivity can be inferred.

## Abstract

- An ML model that predicts metal-ligand binding constants was developed using the open-source Chemprop software.
- The model was trained on over 30,000 experimental `log K1` values.
- The dataset included both protonation and metal-ligand stability constants, comprising over 3,500 ligands and 102 metal ions from 73 total elements.
- The best-performing model included a combination of SMILES-based molecular representations along with descriptors for the metal ion and experimental conditions.
- A simpler "SMILES-only" version, which also produced accurate predictions and preserved the binding trends, is also available for users without computational expertise.

## Introduction

- Metal-ligand affinity constants, also known as stability constants, quantify the strength of interactions or binding between metal ions and a ligand in a complex formed through coordination bonding. They provide insight into the thermodynamics of complex formation.
- A stability constant is the equilibrium constant for the formation of a metal-ligand complex in solution. It is expressed as the quotient of the complex concentration `[MLig]` and the product of the metal and ligand concentrations, `[M]` and `[Lig]`, respectively.
- Proton association constants describe the equilibrium between a ligand and a proton.
- Proton association constants give insight into predicting the degree to which a ligand donates a proton in solvent extraction and complex formation.
- These interactions are governed by the interaction between electron-rich donors in the ligand and electron-deficient metal ions or proton acceptors.
- Stability constants play a crucial role in understanding and predicting the behavior of metal-ligand complexes in various contexts, including:
  - Drug design
  - Drug stability
  - MRI imaging
  - Metal ion quantification
  - Metal ion extraction and purification
- Researchers are seeking novel ligands that are cost-effective and environmentally friendly.
- Experimental methods consist of spectrophotometry, potentiometry, and calorimetry. These are labor intensive and subject to interpretation.
- Other approaches exist that provide high accuracy, but they can prevent or restrict transferability and broad application. Thus, ML models have been introduced to capture complex nonlinear relationships between chemical properties of ligands, metals, and their binding affinities.
- The paper developed a generalized ML model capable of predicting both protonation constants and metal-ligand stability constants. This model is substantially broader in chemical space coverage, which enhances the model's generalizability.
- Construction of the ML framework was done with experimental data obtained from the IUPAC Stability Constants Database.
- Models were built to predict both metal-ligand binding constants (`log K1`) and ligand protonation constants using a directed message-passing neural network architecture implemented in the Chemprop software.

## Results

### Data Set Analysis

- Experimental data were taken from the IUPAC Stability Constants Database, which comprises metal-ligand stability constants, protonation constants, and related experimental data published from 1950 to 2013.
- The database features a diverse group of metals, including alkali, alkaline-earth, transition, post-transition, lanthanide, and actinide metals.
- Transition metals, about 60%, and lanthanides, about 20%, account for a significant portion of the dataset.
- The ligands belong to a wide range of chemical classes, including:
  - N-donors
  - N-O donors
  - S-donors
  - Indicators
  - Inorganic oxyacids
  - Halides
  - Pseudohalides
  - Phosphines
- The experimental `log K1` values of metal-ligand stability constants span from `-3.8` to `52`.
- The molecular weights of the ligands in this dataset range from `17` to `1537 Da`, with an average of `203 Da` and a standard deviation of `126 Da`.

### Chemprop Workflow and Model Architecture

- Chemprop software was employed to develop a predictive model for `log K1`.
- Chemprop is a graph neural network model belonging to the message passing neural network (MPNN) family.
- Chemprop uses a directed message-passing neural network (D-MPNN) architecture that converts molecular SMILES strings into graph representations.

### Model Training with Different Subsets of the Data Set

- A dataset of 32,459 metal-ligand stability constants and 11,521 protonation constants from the IUPAC database was used.
- The metal-ligand dataset includes 3,585 ligands, while the protonation dataset includes 3,864 chemically diverse organic and inorganic ligands.
- Model performance evaluation was done under varying conditions.
- Separate models were trained on multiple data subsets, including:
  - Stability constants at 25 degrees Celsius
  - Stability constants at various temperatures
  - Protonation constants at various temperatures
  - A combined dataset of metal-ligand and protonation data at various temperatures

### Molecular Representation Using SMILES

- SMILES were used as input data for model training, with experimental `log K1` as the target variable.
- When constructing the molecular graph, atoms are treated as nodes and only explicit covalent bonds are encoded as edges. This leaves the metal ion as an isolated node without coordination edges to donor atoms.
- This reflects a current limitation of the representation for coordination complexes.

### Feature Selection and Model Evaluation

- The D-MPNN model performs well using only SMILES strings. However, the authors also evaluated whether incorporating additional features could improve accuracy.

> **Comment:** Additional features include metal ion descriptors, ligand-based properties, and experimental conditions.

- The effects of features were not uniform across datasets. Most subdatasets yielded modest but measurable gains.
- RDKit-derived ligand features or Morgan fingerprints alone did not improve performance. However, in the protonation constant dataset, RDKit features contributed modestly when combined with other feature types.
- Results suggest that the benefit of additional features is dataset dependent.

### Model Performance with Different Subsets of the Data Set

- **Best Stability Model (M1):** Uses inputs of SMILES and experimental conditions. Performance: `MAE = 0.889`, `R2 = 0.945`.
- **Best 25 degrees Celsius Stability Model (M2):** Uses only SMILES as an input. Performance: `MAE = 0.979`, `R2 = 0.935`.
- **Best Protonation Model (M3):** Uses inputs of SMILES, metal features, experimental conditions, charge information, and RDKit descriptors. Performance: `MAE = 0.614`, `R2 = 0.825`.
- **Best Combined Model (M4):** Uses inputs of SMILES, metal features, experimental conditions, and charge information. Performance: `MAE = 0.834`, `RMSE = 1.285`, `R2 = 0.942`.
- Major finding: combining protonation and stability datasets improved overall prediction accuracy and model generalization.

### Metal Ion Selectivity

- Metal ion selectivity was evaluated by comparing experimental and predicted `log K1` values across multiple metals for individual ligands.
- The predicted trends closely matched experimental observations.
- The model successfully captures relative metal selectivity.
- Some deviations remain in absolute values.

### Model Performance by Metal Ion Characteristics and Ligand Type

- Oxidation state performance:
  - Strong performance was demonstrated for `+1`, `+2`, and `+3` metal ions.
  - Reduced performance was observed for `+4` and `+5` metal ions.
  - There was insufficient data for `+6` metal ions.
- Ligand class performance:
  - Ligands were categorized as aliphatic, aromatic, macrocyclic, macromolecular, and other.
  - The key observation was that macrocycles showed the largest prediction errors, which suggests limitations of 2D SMILES representations rather than data scarcity.

### D-MPNN vs Traditional Machine Learning Algorithms

- The algorithms compared consisted of:
  - Linear regression
  - Random forest
  - K-nearest neighbors
  - Lasso regression
  - Gradient boosting
- Random forest performed the best among the traditional models.
- D-MPNN outperformed all traditional ML approaches.
- The graph-based learning captured chemical information most effectively.

### D-MPNN vs Other Deep Learning Models

- D-MPNN was compared to ChemBERTa and MolBERT.
- D-MPNN achieved superior accuracy, with lower prediction errors and higher `R2` values.
- The authors concluded that molecular graph representations outperformed transformer-based SMILES embeddings for the required task.

## Discussion

### Biological Applications

- **Lanmodulin (LanM):** The model accurately predicted lanthanide binding affinities, correctly identified strongest and weakest binding sites, and captured sequence-dependent effects.
- **Lanthanide Binding Tag (LBT3):** Predicted values closely matched experimental measurements.
- **IRT1 peptide:** Correctly predicted strongest affinity toward `Fe3+`.

### Applications to Biologically Relevant Molecules

- **MRI contrast agents:** Successfully predicted `Gd3+` and `Mn2+` complexes.
- **Environmental remediation:** Predicted binding for `Pb2+`, `Cd2+`, `Sn2+`, and `Sn4+`.
- **Pharmaceuticals:** Accurately modeled ibandronate-metal complexes.
- **Sensors:** Successfully predicted mag-fura-2 metal binding.

### DFT vs Machine Learning Predictions

- DFT characteristics:
  - Highly accurate
  - Provides mechanistic insight
  - Computationally expensive
- ML characteristics:
  - Predictions generated in less than 1 second
  - Comparable trend prediction
  - Suitable for large-scale screening
- Comparison:
  - DFT takes 24-48 hours per complex.
  - D-MPNN takes milliseconds to seconds per complex, depending on computing power.
  - In conclusion, ML offers substantial computational savings while maintaining useful predictive accuracy.

### Oversampling to Address Class Imbalance

- SMILES randomization was applied to underrepresented oxidation states.
- As a result, there was increased representation of `+4` ions, which had minimal overall improvement.
- Additional high-quality data is more important than oversampling alone.

### Novel Ligand Design

- Future applications can be pursued by using generative AI to:
  - Create new ligand candidates
  - Screen candidates using D-MPNN
  - Optimize selectivity, stability, and synthetic accessibility
- Potential impact:
  - Accelerated ligand discovery
  - Improved metal extraction technologies

### Limitations and Future Work

- Data limitations:
  - Few `+4` and higher oxidation-state metals
  - Limited representation of large biomolecules
- Representation limitations:
  - The SMILES approach lacks 3D geometry, coordination information, and conformational effects.
- Environmental factors missing:
  - Solvent effects
  - pH
  - Ionic strength
  - Matrix effects
- Future directions:
  - Expand datasets
  - Develop 3D-aware graph neural networks
  - Include environmental conditions
  - Integrate generative AI workflows

## Conclusion

### Major Achievements

- Developed a generalized D-MPNN for metal-ligand binding prediction that was trained on the largest and most chemically diverse dataset yet reported.
- The model achieved `MAE = 0.834` and `R2 = 0.942`.

### Practical Advantages

- Uses simple SMILES inputs that do not require advanced computational expertise.
- Several magnitudes faster than DFT.

### Demonstrated Applications

- Protein binding prediction
- MRI contrast agent development
- Environmental remediation
- Drug discovery
- Chemical sensing

### Long-Term Impact

- Enables rapid virtual screening of ligands that supports the need for AI-driven ligand design.
- Accelerates discovery of selective metal-binding molecules for scientific and industrial applications.

## Methods

### Data Collection, Cleaning, and Curation

- Experimental data were obtained from the IUPAC Stability Constants Database (SC-Database).
- The database contains metal-ligand stability constants and protonation constants reported between 1950 and 2013.
- Removed entries included:
  - Non-metal complexes
  - Polymeric ligands
  - Ambiguous charge-state entries
  - Entries lacking `log K1` values
- Additional filtering was performed using:
  - Electrolyte medium information
  - Experimental temperature conditions
- Ligand structures were converted into SMILES representations using:
  - CAS Registry Numbers
  - IUPAC chemical names
- The objective was to create a high-quality, standardized dataset suitable for machine learning model development.

### Data Splitting and Dataset Construction

- Before training, an independent external test set was removed. This consisted of approximately 20-40 ligands, where all associated metal complexes for those ligands were removed.
- The external test set was never used during training.
- Remaining data were split into:
  - 90% training data
  - 10% test data
- 5-fold cross-validation was performed on the training data. Within each fold:
  - 80% was used for training
  - 20% was used for validation
- Cross-validation was used to:
  - Prevent overfitting
  - Evaluate generalization performance
  - Ensure robust model assessment
- Data subsets used for training four main datasets:
  - Metal-ligand stability constants at all temperatures
  - Metal-ligand stability constants at 25 degrees Celsius only
  - Protonation constants
  - Combined stability and protonation constants
- The goal was to determine how dataset composition affects model performance and investigate whether combining related chemical properties improves predictions.
- Molecular representation was done by SMILES-based representation, with each input consisting of:
  - Ligand SMILES
  - Metal ion SMILES

### Feature Engineering

- SMILES molecular structures served as the primary input.
- Metal-ion features, 10 descriptors, included:
  - Atomic number
  - Density
  - Dipole polarizability
  - Van der Waals radius
  - Atomic weight
  - Covalent radius
  - Electronegativity
  - Ionization energy
  - Charge
  - Number of valence electrons
- Ligand features were generated using RDKit:
  - Initially 208 molecular descriptors
  - Reduced to 181 descriptors after removing redundant and sparse features
- Additional molecular features included:
  - Morgan fingerprints
  - Ligand charge
  - Complex charge
- Experimental condition features included:
  - Temperature
  - Electrolyte concentration
  - Electrolyte molecular weight
  - Electrolyte density
- Total feature count was approximately 1,221 features per sample.

### D-MPNN Model Architecture

- Chemprop version: `1.5.2`
- Neural network type: directed message-passing neural network (D-MPNN)
- Learning process:
  - Converts molecular graphs into learned embeddings.
  - Uses iterative message passing between atoms and bonds.
  - Aggregates learned information into a molecular representation.
  - Predicts experimental `log K1` values.

### Hyperparameter Optimization

- Bayesian optimization was performed using Chemprop's Hyperopt package.
- Optimized parameters included:
  - Hidden layer size
  - Message-passing depth
  - Dropout rate
  - Number of feed-forward layers
- 10 optimization iterations were conducted, with the best-performing configuration selected for final model training.

### Model Training and Evaluation

- 5-fold cross-validation was used, with the best checkpoint selected based on the lowest validation loss.
- Prediction strategy:
  - Test-set results were averaged across folds.
  - External test-set predictions were generated using ensemble averaging from all folds.
- Performance metrics:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - Coefficient of Determination (`R2`)

## Data Availability

- The models in this study were trained using the open-source software Chemprop version `1.5.2`, available at <https://github.com/chemprop/chemprop/releases/tag/v1.5.2>.
- The datasets used for model training, along with the trained models, are available on GitHub at <https://github.com/Critical-MaterialsInstitute/stabilityconstant-ml-models>.

## Supporting Information

- The Supporting Information is available free of charge at <https://pubs.acs.org/doi/10.1021/acs.jcim.5c01546>.
- Additional technical details are included about:
  - The datasets
  - Data curation
  - Training parameters
  - Model application examples
  - Methods
  - Dataset analysis
  - Feature selection
  - Model evaluation
  - Effect of the charge of metal ion on model performance
  - Model performance on the external test set
  - Applications of the ML model
  - Oversampling to address class imbalance
