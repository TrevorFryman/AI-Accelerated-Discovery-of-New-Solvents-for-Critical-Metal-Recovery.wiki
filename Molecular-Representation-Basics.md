# Molecular Descriptors and Graph-Based Molecular Representations

Source review paper: <https://www.sciencedirect.com/science/article/pii/S2590123026002823#sec0002>

## Abstract

- The core of machine-learning-driven materials and drug discovery is molecular property prediction. It is important to effectively navigate the ML workflow in order to select the correct or intended molecular representations, input preparation strategies, and model architecture.
- The review provides an intuitive understanding of information processing and input construction in different ML models, offering guidance on different ML approaches that align with various prediction tasks and molecular representations.
- The review includes information on descriptor-based, string-based, and graph-based models, with the most emphasis on graph-based approaches due to their superior ability to capture molecular structure and spatial geometry.
- The string-based category is gaining attention due to the success of natural language processing (NLP), which is based on transformers and large language models (LLMs).
- Graph-based models are an emerging class of geometric graph neural networks (geometric GNNs).

## Introduction

- Development of new materials and drugs involves rigorous trial-and-error laboratory experiments that are costly and time-consuming. This can be bypassed with computational modeling by predicting potential candidates through virtual simulations of molecular or atomic systems. One such method is Density Functional Theory (DFT) simulation. However, this simulation requires large amounts of computing power. Therefore, ML models are used to get around this by using historical data without relying on the complex physics of atomic systems.
- Molecular property prediction is at the core of AI-driven materials discovery. Since it is a data-driven approach, input and output data from existing information relating to molecules and their properties is required. The models function as approximators between these inputs and outputs. The inputs must be machine-readable molecular representations so that the AI model is able to interpret and use them. The selection of suitable representations and models is a multifaceted problem that requires consideration of the target application, available data, and computational resources.
- Navigating the ML workflow can be challenging in chemistry-related fields even when the prediction objective and target properties are well defined. The problem lies in selecting appropriate molecular representations, choosing suitable models, and preparing the required input data. It requires careful consideration at every level of development.
- Many ML-based molecular/material modeling domains follow a common structure: identifying key challenges within specific application areas, outlining relevant feature extraction and modeling approaches, and presenting comprehensive surveys that link these methods to practical implementations.
- The study provides:

> **Comment:** Comprehensive review unifying classical-, language-based, and advanced graph neural network models.
>
> Explanations focused on information processing and its correlation with molecular input representations.
>
> Information processing in advanced models is illustrated through simplified graphical representations, with vector- and tensor-level information pathways for clarifying how molecular information is propagated.

## Molecular Representations

- The first step in applying ML for molecules is to convert the molecule into a format that is recognizable by the ML model. In chemistry, molecules are commonly represented using their molecular formula, IUPAC name, or visually through structural diagrams such as Lewis structures or ball-and-stick models. However, for this to be applied for ML, a more expressive representation is needed that will eventually be converted into numbers carrying information about the molecule. There are several approaches for this, but the three most common approaches are descriptor-based, string-based, and graph-based representations.
- Descriptor-based representations are unique vectors or matrices that describe the molecule based on its qualitative and quantitative characteristics. The representation can be hand-crafted or constructed by standardized methods based on 2D molecular structure or 3D geometry. The choice of descriptor representation depends on the property to be predicted. Depending on the application, descriptor-based representations may also require additional property-based information, which is often not available in large datasets. The descriptor-based approach is still used in molecular ML for different areas, but research is shifting toward more expressive, freely available, and purely structure-dependent molecular representations. Graphs and string-based representations satisfy this requirement and are extensively used for developing generalized ML models.

> **Comment:** For example, for quantum mechanical (QM) properties such as potential energy, descriptors based on 3D geometry are preferred since QM properties depend on 3D atomic positions.

- String-based representations of molecules rely on a standardized chemical "language" in which each substructure is encoded as a sequence of characters or strings that collectively represent the overall molecular structure. This approach is compact and widely available in large datasets. They enable application of advanced natural language processing (NLP) models such as transformers and pretrained large language models for property prediction. String-based representations are based on 2D molecular structure. However, the connectivity information between the atoms is not encoded explicitly, but rather indirectly in the string sequence.
- Molecular graphs address the limitation of string-based representation by being based on the graph structure of the molecule with separate connectivity information. In addition, specific characteristics of the atoms and bonds can be represented using node and edge feature vectors, respectively. A unique characteristic of this representation is that 3D spatial information of atoms can be incorporated into the graphs, which is crucial for quantum-mechanical property prediction and molecular dynamics.

> **Comment:** Atoms are represented as nodes and bonds as edges.

- Several alternative molecular representations, such as surface-charge meshes, 2D images, or 3D voxel-based shapes, have also been explored in other literature. The formats are typically processed using deep learning architectures that include geodesic convolutional neural networks (geodesic CNNs), 3D CNNs, and 3D CNNs.

> **Comment:** Review only focuses on the three most common representations: descriptors, strings, and graphs.

## Descriptor-Based Machine Learning

- A molecular descriptor is any feature that can be used to characterize the molecule. Descriptors can be based on a property, structure, or 3D geometry. Using the structure and properties of a molecule, a unique vector is constructed that serves as the descriptor-based representation of the molecule. Outside of manually selecting the features to form vectors, standardized methods can be used to generate unique representations known as molecular fingerprints.
- Molecular fingerprints are unique vectors based on 2D structure, consisting of binary digits, in which each digit represents the presence or absence of a substructure. Several standardized methods exist for creating fingerprints: extended connectivity circular fingerprints (ECFP), molecular access system keys (MACCS), topological-torsion fingerprints, Morgan fingerprints, and atom-pair fingerprints.

> **Comment:** The presence or absence of a specific substructure is a structural descriptor that can be represented as a binary value: 1 if present, 0 if absent. Example: `-OH`.
>
> **Comment:** Example: molecular weight is a property-based descriptor represented by a numerical value such as 44 for CO2.

- Compared to vector representations, descriptors such as Coulomb matrix (CM) and bag of bonds (BoB) are matrices based on interatomic distance in 3D space. The representations based on 3D geometry are particularly used for QM property prediction.
- There are also continuous descriptors based on 3D geometry that are high-dimensional and suitable for encoding more fine-grained information compared to the discrete descriptors mentioned above. They encode the local environment of atoms in 3D space based on interatomic distances, angular properties, and quantum mechanical interactions. These continuous descriptors are mainly used to describe 3D atomic systems such as bulk crystals, while the discrete descriptors are commonly used for representing individual molecules.
- Neural descriptors and fingerprints also exist. These are vector representations learned by ML models during training.

> **Comment:** Neural descriptors and fingerprints exist alongside and separate from explicit molecular properties.
>
> **Comment:** The study uses descriptors and fingerprints to exclusively refer to features directly extracted from the molecule, not learned neural embeddings.

### Input Preparation

- For manually selected features, inputs must include the types of descriptors to be included in the input vector by first defining them. The selection of proper descriptors is extremely important since there are thousands of different descriptors to choose from. Selection can be guided by domain knowledge.

> **Comment:** Relevant descriptors are manually chosen based on their significance to the target property. However, many cases see that the right set of descriptors is chosen based on the trial-and-error approach, where the descriptor vector is adjusted based on the prediction accuracy of the model.

- Alternatively, standardized fingerprints can be employed to systematically encode molecular features based on structure. These fingerprints can be easily constructed using the RDKit library in Python.
- Many datasets represent the molecular input as SMILES (Simplified Molecular Input Line Entry System). It must first be converted from SMILES to an RDKit mol object to use RDKit fingerprinting functions. From there, the prepared fingerprint vectors can be used as input for basic ML models and feedforward neural networks. If matrix representations such as BoB or CM are used, the matrix needs to be flattened into a 1D vector before using it as input to an ML model.
- The methods described above may produce high-dimensional input vectors containing hundreds of feature descriptors. However, in practice, only a subset of these descriptors may have the necessary information for building a reliable model. It is possible to build the model with all available descriptors, but removing redundant descriptors can improve model accuracy, increase speed, reduce overfitting, and enhance interpretability.
- Descriptor selection methods are commonly classified as filter-based, wrapper-based, and embedded methods.

> **Comment:** Relying on statistical analysis is a simpler and faster feature-selection approach. However, it is less accurate compared to other techniques.
>
> **Comment:** Filter-based methods utilize statistical metrics such as correlation, variance, and mutual information without involving any predictive model. Common techniques include correlation analysis, analysis of variance (ANOVA), F-value, chi-square test, Pearson correlation, and mutual information.
>
> **Comment:** Wrapper-based algorithms depend on the ML model. A feature is considered relevant when its inclusion leads to better performance of the model. The feature subset resulting in the best model performance is selected. Common methods include forward selection, backward elimination, genetic algorithm (GA), recursive feature elimination (RFE), and simulated annealing (SA). Wrapper methods provide strong predictive performance, but they are computationally expensive and can overfit due to repeated model training.
>
> **Comment:** Embedded methods are used to address the limitations of the other two by performing feature selection as part of the model-building procedure, rather than as a separate optimization step. For example, LASSO regression inherently drives the coefficients of irrelevant features to zero, so only features with non-zero coefficients are considered important. In tree-based regression models, feature importance can be inferred from how frequently and effectively features are used to split the feature space. Similarly to traditional feedforward neural networks, the magnitude of learned weights or activation patterns can be analyzed to estimate the contribution of each feature to the model's predictions. This approach offers a balance between computational cost and risk of overfitting. It is generally more accurate than filter-based methods while being less computationally expensive than wrapper-based approaches. Techniques such as principal component analysis (PCA) and linear discriminant analysis (LDA) are widely used as dimensionality-reduction tools for efficient machine learning.

### Descriptor-Based Models

- Descriptor-based inputs are typically encoded as 1D vectors. The values in the vector are often treated as independent, meaning the sequence in which the values are arranged does not usually provide additional information. For vector inputs where sequential information is not important, classical machine learning models are well suited.
- Commonly used models include gaussian process regression (GPR), decision tree (DT), random forest (RF), gradient boosted trees (LightGBM), extreme gradient boosting (XGBoost), lasso regression, partial least squares (PLS), support vector machines (SVM), and multi-layer perceptron (MLP). As a best practice, several models need to be evaluated to determine the best-suited model for the dataset.
- The selection of models follows the standard workflow of training, hyperparameter optimization, and testing. For the descriptor-based category, the simplest model is the linear regression model. This model captures linear relationships between the inputs and outputs, but it is not suitable for non-linear data.
- Lasso regression is a linear model with regularization. It adds the coefficient beta as a loss function as a penalty term to reduce unwanted coefficients to zero.
- Among non-linear models, DT models are widely used for molecular ML. They split the feature space into regions that group samples with similar target values. DT makes predictions using a piecewise-constant function of form: `[equation]`.

> **Comment:** `Rm` corresponds to a leaf node and `cm` is the prediction assigned to that region.

- DTs are highly effective when combined in ensemble frameworks, either in parallel as in random forests or sequentially as in boosted methods such as XGBoost and LightGBM. They perform well with small datasets but are inherently poor at extrapolation.
- SVM and GPR are kernel-based models that operate based on measuring similarity between data points through kernel functions. They excel at capturing non-linear relationships by implicitly mapping the data into a high-dimensional space. Kernel-based models are generally defined by: `[equation]`.

> **Comment:** `K(xi, x)` is the kernel function that measures similarity between training point `xi` and a new input `x`. `ai` and `b` are learned model parameters.

- The above-mentioned models can be classified as non-neural ML models.
- The most basic neural network is the simple feedforward neural network or multi-layer perceptron (MLP). A three-layer neural network can be defined as: `[equation]`. Generally, for descriptor-based models, classical non-neural ML models perform better in terms of speed and accuracy for medium-sized data, about 10,000 samples, compared to MLP networks.

> **Comment:** `W` and `b` represent the linear transformation matrix and the bias term. Sigma represents the non-linear activation.

- Descriptor-based vectors can also be incorporated into graph neural networks (GNNs) as node features, and continuous descriptors such as atom-centered symmetric functions are used to encode 3D spatial information in geometric GNNs.

### Key Insights and Limitations

- A key advantage of descriptor-based models is their ability to provide relatively accurate results with a limited amount of data.
- A key disadvantage of descriptor-based models is that large publicly available datasets can come with simple molecular representations and may lack specific information on experimental conditions necessary for accurately predicting the given task.
- Classical ML models shine if the goal can be achieved with smaller datasets. Researchers prefer this approach when using small experimental data obtained under controlled environments rather than large datasets of unknown origin. Classical ML models can outperform deep neural networks such as RF and XGBoost when given sufficient descriptors from a large dataset.
- The first challenge lies in the selection of descriptors. Selection is subjective and usually obtained through a trial-and-error approach. If key descriptors are missing, the model may fail to provide accurate results. Another major challenge is the generalizability of the models, or how the model performs given unseen data. Most models are interpolative and performance is expected to be suboptimal for out-of-distribution data.

## String-Based Machine Learning

- "Strings" refer to the sequence of characters used to represent text-based data. A string can include numbers, letters, symbols, or blank spaces.

### String Representation

- Molecules are represented as a sequence of strings in which the string corresponds to a substructure of the molecule. SMILES is the most widely used string-based representation of molecules. It provides a simple encoding method that can capture essential molecular structure and is extensively used in molecular property prediction.
- Self-Referencing Embedded Strings (SELFIES) was introduced as a promising alternative to SMILES. SMILES is compact and efficient for ML, while SELFIES employs a more comprehensive encoding approach. SMILES has limitations, such as the possibility that a single SMILES string may correspond to multiple molecular structures. SELFIES was designed to eliminate this by providing a unique representation for each molecule. Operations such as shuffling, inserting, or deleting substructure tokens always produce syntactically valid molecules in SELFIES. However, similar manipulations in SMILES lead to invalid molecules.
- Other string-based representations include InChI, DeepSMILES, SMARTS, and BigSMILES.

### Input Preparation

- Input preparation for natural language processing (NLP) models is an integral part of the ML workflow and significantly affects model performance.
- A typical dataset with SMILES encoding is used as input to NLP models.

> **Comment:** Input preparation can include:
>
> 1. Tokenization of the input SMILES.
> 2. Construction of a vocabulary of all unique tokens appearing in the dataset, with each token assigned a unique numerical value or token ID. Certain special tokens can also be added depending on the application.
> 3. Tokenization of the SMILES inputs for each molecule in the dataset.

### String-Based Models

- The primary feature of string-based representations is their sequential nature. Connectivity information of the molecule is encoded based on the sequence, and any change in that sequence may result in a different molecule. To decode information, models are needed that detect sequential patterns in the input. This type of AI is called sequence modeling. Vanilla RNN, LSTM, GRU, and transformers are commonly used sequence models. These models are primarily applicable in the NLP domain.
- Recurrent neural networks (RNN) are used to detect patterns in sequential data. LSTM and GRU are specialized versions of RNN modified with additional memory channels for enhanced pattern detection in long sequences.
- A transformer is a natural language processing model based on the attention mechanism. The original transformer is a sequence-to-sequence model that consists of an encoder and decoder. The encoder extracts information from the input sequence, and the decoder converts the encoded information to the output sequence.
- Large language models (LLMs) are transformer-based architectures pretrained with large amounts of text data. They generally follow a pretraining and fine-tuning pipeline before being deployed for application. LLMs for chemical applications are pretrained using string-based molecular representations such as SMILES or SELFIES. Once trained, they can be fine-tuned for different applications such as molecular property prediction.
- Encoder-only models are typically used for molecular property prediction tasks such as regression and classification. The pretraining for encoder-only models can be done using labeled supervised data or unlabeled unsupervised data. LLM-based architectures for molecular property prediction often use variants of the original transformer model. The variants differ in terms of pretraining methods, pretraining data, model configuration, or the part of the transformer used. BERT, RoBERTa, and DeBERTa are encoder-only models.

### Key Insights and Limitations

- String-based models can harness the power of advanced sequence models for molecular property prediction. Most common architectures and tokenization schemes can be readily implemented using libraries such as Hugging Face in Python.
- Custom tokenization schemes and data augmentation techniques may be required depending on the specific application.
- A key advantage of transformers is their ability to capture global relationships in input data. This allows the model to have low inductive bias toward local chemical structure such as neighborhood patterns. This makes them effective for modeling molecular-level properties that are less sensitive to small variations in local structure.
- A major limitation in transformer-based models is that they require massive datasets and advanced computing resources for effective training from scratch. Pretraining the model can take several days or weeks, even with relatively advanced graphics processing units (GPUs).
- Performances were not always significantly higher than those of simple descriptor-based models. They do not explicitly express the full connectivity between atoms. Instead, the connectivity is embedded implicitly in the syntax and order of the tokens.
- Sequence models can learn patterns from the sequences and infer structural information to an extent. However, they are not inherently designed to prioritize or directly learn from explicit connectivity information. This may limit effectiveness in fully capturing the relational topology of molecular graphs.

## Graph Machine Learning

- Graphs are mathematical structures composed of nodes connected with edges, used to model pairwise relations between objects. Graph representation of molecules, input preparation, and graph-based ML models are discussed here.

### 2D Graph Representation

- Molecules are represented as graphs where atoms are treated as nodes and bonds between them as edges. In 2D space, graphs are mathematically defined as a tuple `G = (V, E)`, where `V` is the set of vertices or nodes and `E` is the set of edges. Connectivity information is stored in an adjacency matrix `A` of size `N x N`.
- Specific characteristics of atoms, bonds, and the molecule itself can be represented using node, edge, and graph-level feature vectors, respectively.

### Input Preparation

- A molecular graph is represented using node features, connectivity information, and optionally edge features. Node features can include the type of atom and other important features depending on the atom's position in the graph.
- Typically, the type of atom is represented by one-hot encoding to form the node feature vector.
- Node features are important in graph-based molecular property prediction as they serve as the initial point of the iterative update sequence. Connectivity information can be encoded in several ways. Two commonly used methods are adjacency matrix and edge list.

### Graph-Based Models

- Graph neural networks (GNNs) are used in ML for predicting the properties of graph data. The types of regression or classification tasks that can be done by GNNs are typically categorized into node-level, edge-level, and graph-level property prediction. For chemistry applications, molecular property prediction usually falls under node-level or graph-level tasks. Graph-level prediction focuses on properties of the entire molecule, while node-level prediction targets atom-specific quantities such as per-atom energies.
- There are three general "flavors" of GNN layers: convolutional, attentional, and message passing. Both convolutional and attentional GNNs, along with most GNN variants, can be unified under the framework of message passing neural networks (MPNNs).
- Message passing neural networks (MPNNs) operate by updating node features based on information from their neighboring nodes in the graph. Each layer of the MPNN has node features that are iteratively updated and passed to the final node representations, which are used for property prediction. Mathematically, MPNNs consist of two main components: a message function and an update function.
- Graph convolution network (GCN) is a form of MPNN used for molecular property prediction tasks. It mainly involves two steps: aggregation and transformation.
- Graph attention network (GAT) uses an attention mechanism in the aggregation and transformation function for updating node features. The GAT builds on the traditional GCN model by incorporating attention-based message passing that allows the model to provide more or less importance to certain neighboring nodes over others during aggregation.

> **Comment:** GAT can be viewed as a special case of attentional GNNs.
>
> **Comment:** GCN reduces to fixed or uniform weights.

- GraphSAGE is a model with a custom GNN framework that uses three different aggregation functions: mean, max, and LSTM.
- Edge-aware GNN only uses node features and connectivity information. In practice, edge features added to the message passing function are crucial for accurate property prediction. A simple example of incorporating edge features can be taken from the TransformerConv model in PyTorch Geometric.

## Geometric Graph Neural Networks

### Model Requirements for Energy and Force Prediction

- Models must follow basic laws of physics by directly incorporating physics into the model or through indirect learning.
- For this to work, more fine-grained variations in potential energy surfaces must be accurately captured.

### Input Preparation

- Inputs to geometric GNN models typically are a set of atomic numbers and coordinates. More hand-crafted node and edge information can be added as input features. Discrete features that cause discontinuity in the potential energy surface are typically avoided in machine learning interatomic potential (MLIP) models. Geometric graphs use a cut-off radius, and all nodes within the cut-off are defined to be connected.

### Embedding, Interaction, and Output Layers

- Typical geometric GNN architectures consist of an embedding layer, a series of interaction layers, and output layers.
- The embedding layer converts the atomic numbers for each node into learned embedding vectors of specified dimension, similar to NLP models.
- Interaction layers function by having the node features update based on the geometry of the molecule. The encoded geometric information is used to form message functions and update each node feature with the update function.
- Invariant GNNs update only scalar features, and equivariant GNNs can update both scalar and vector features based on geometric information.
- Once the feature is updated, a readout function is used to create a single embedding for graph-level prediction. The output layer then converts the graph-level embedding into the target prediction. Within the output layers, a series of MLPs are used for invariant property prediction, and learnable equivariance-preserving operations are used for equivariant property prediction.

### Geometric Invariant Models

- Geometric invariant models ensure that the output remains the same when the same input is rotated or translated. They use fixed parameters such as interatomic distance or angles that are not sensitive to rotation or translation of the molecule.
- Deep tensor neural network (DTNN) is an early work in geometric GNNs for energy and force prediction based on interatomic distances. Distances are expanded using gaussian radial basis functions.
- Crystal graph convolution neural networks (CGCNN) were designed for predicting properties of crystalline materials.
- Model examples for distance-based models include SchNet, PhysNet, and MegNet.
- Model examples for distance- and angle-based models include DimeNet, GemNet, SphereNet, and ComENet.

### Geometric Equivariant Models

- Equivariant graph neural networks (EGNNs) incorporate internal representations that transform consistently with the input.
- If the molecule is rotated, translated, or undergoes any Euclidean transformation, the atomic forces must transform accordingly. This can be incorporated into the model using relative displacement vectors instead of an absolute position vector.

### Key Insights and Limitations

- Geometric GNNs currently achieve some of the best performance for quantum-mechanical and atomistic property prediction because they directly model molecules as 3D structures rather than as simple descriptors or strings.
- These models represent atoms as points in 3D space, preserve physical relationships between atoms, and can serve as surrogates for expensive quantum chemistry calculations.
- Examples include DFT property prediction, molecular dynamics simulations, force-field development, and vibrational analysis.
- Major limitations include scalability and the need for 3D structures. However, they are extremely accurate and have a strong physics representation.

## Engineering Perspectives and Deployment Considerations

### Model Selection

- Classical ML is useful when you have small datasets, limited computational resources, and good descriptors available. Examples include Random Forest, XGBoost, Gradient Boosting, and Support Vector Regression. Classical ML remains highly effective.
- Sequence models are useful when SMILES strings and larger datasets are available. Examples include transformers, LSTMs, and ChemBERTa. This approach is best for global property prediction.
- Geometric GNNs are useful when the property depends strongly on molecular geometry and 3D coordinates are available. Examples include SchNet, PaiNN, and Equiformer.

## Conclusion

- Descriptor-based models remain extremely competitive. They perform well on small datasets and often outperform deep learning when data is limited.
- SMILES-based models are powerful tools and can act as a strong approach. However, they still do not fully capture molecular geometry.
- Graph-based models solve many limitations. GNNs can encode molecular connectivity, capture neighborhood effects, and improve physical realism, allowing these models to often outperform sequence models on chemistry tasks.
- Geometric GNNs are the state of the art for quantum chemistry and atomistic prediction. They achieve the best accuracy. However, they require a high computational cost and are increasingly complex.
- Model choice primarily depends on data availability. There is no universally best model, for the ideal model depends on dataset size, available representations, computational resources, and target property.