# Week 1

## Tasks: 
1. Understanding deep eutectic solvents and understanding solvent melting points.

**Deep Eutectic Solvent:**
* Eutectic mixtures of two substances, a hydrogen bond donor and a hydrogen bond acceptor, in a specific molar ratio. This combination offers characteristics such as low toxicity, biodegradability, and versatility. They are recognized as a sustainable alternative to ionic liquids in various scientific applications. The reduction of the melting point is due to a charge delocalization through hydrogen bonding between urea molecules and the chloride ion.
* DESs consist of a mixture of organic compounds (hydrogen-bond acceptor (HBA) and a hydrogen-bond donor (HBD)). It has a significantly lower melting point than individual components.
* Shares similarities with ionic liquids: non-flammability, high chemical and thermal stability, low volatility, recyclability, and high solubilization capacity. They are better than IL because they are cheaper to produce and have a lower ecological footprint.
* DESs differ from ILs by behavior: hydrogen bonding compared to ionic interaction.
* DESs are highly tunable by altering their components compositions and their molar ratios.

**Solvent Melting Point:**
* The exact temperature at which a solvent transfers from a solid to a liquid.
* Determined by solvents molecular structure and strength of intermolecular forces.
* Freezing point depression: when you dissolve a solute in a solvent, the melting/freezing point of the resulting solution decreases. The amount it drops by is dependent on the concentration of the solute and the specific solvent’s cryoscopic constant.
* Melting point range is a primary indicator of its purity. Pure solvents melt over a very narrow temperature range. The more impurities the broader the melting range and lower the melting point.

2. Get started with vibe coding tools (Antigravity IDE, ChatGPT, VS Code, Codex); learn basic Python environment setup, package management, and how to run .py files.

**Antigravity IDE:** an agent-first development platform designed to shift AI coding from simple autocomplete suggestions to fully autonomous, task-oriented workflows. Key features include a “mission control” for multiple autonomous AI agents to work on complex, multi-step tasks in parallel, cross-surface operation to allow agents to read files, write code, run terminal commands, and open integrated browsers to test their own web applications

**ChatGPT:** advanced artificial intelligence chatbot created by OpenAI. It uses natural language processing to understand prompts and generates human-like responses. GPT stands for generative pre-trained transforming and allows for a conversation like interface with back-and-forth dialogue. 

**VS Code:** A free, lightweight, and highly customizable code editor developed by Microsoft. Key features include cross-platform availability, IntelliSense, an extensions marketplace to allow you to install thousands of plugins, themes, and languages, as well as an integrated terminal to allow you to run scripts and commands without leaving the app.

**Codex:** Standalone desktop application (and IDE integration) that acts as an autonomous engineering partner. Can read your entire codebase instead of just snippets like a chatbot, work across multiple files, run tests, and spin up complete applications. It can also be used for general workplace tasks by automating workflows, consolidating spreadsheets, and building documents from scattered information.

3. Digest the ML code shared (from Kailong) and understand the overall framework.

ML code was put into VS Code. Created an environment with all required add-ons (thank you AI chatbot). Tried to use PowerShell but was difficult so I switched to Git Bash and the folder I was working on to my PC instead of OneDrive. 

What I ran to get some type of results in a new PowerShell:

a.cd c:\dev\mp_prediction-main\mp_prediction-main
b. python -m venv venv
c. .\venv\Scripts\Activate.ps1
> * Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
d. python -m pip install --upgrade pip setuptools wheel
e. pip install numpy pandas torch scikit-learn xgboost rdkit transformers matplotlib pyyaml shap
f. python test_imports.py
g. python pipeline.py --config config.yaml

**Results from program: In VS Code**
* Was run successfully. Generated a new folder called “runs_des” that saved multiple folders and files inside of it. There was also graphs and charts that were generated inside each folder
* Looking forward, a webpage or sometime similar to display all the gathered data in one place would be great for organization of the gathered data. That is unless there is a more convenient for viewing and analyzing the data.
* It would take a very long time to look through all the generated data individually so there has to be a way to automate it.

4. Use vibe coding to develop a prediction Model using the melting point dataset

[[AI Prompts Used]]

5. PCB board disassembly

## Notes

**6/1/2026**
* Finished reading five articles. Completed a summary for each and created a list of unfamiliar terms to gather a better understanding of information.
* Lab safety walk through with Yuxuan.
* Task 1, week 1: understanding deep eutectic solvent and solvent melting point.
* Began exploring Kailong’s GitHub to familiarize myself with it.
* Tast 2, week 1: get started with vibe coding tools
*Set up python environment in VS code. Used Git Bash instead of PowerShell. Set up, but did not run, the provided code from Kailong’s GitHub.

**6/2/2026**
* Continue to work on vibe coding and using the ML code from Kailong.
> * Was able to get it working on VS Code. Let it run in the background.
> * Code finished, need to figure out a way to easily analyze the data.
* Meeting with Kailong and Yuxuan in lab for weekly meeting 1.
* Researched basics of building an ML model. 
* Started planning personal ML model.

**6/3/2026**
* Meet with Kailong in lab to go over PCB board disassembly 
* PCB board disassembly for about 1.5 hours
* Developed prompt for AI to code with.
* Put prompt into Antigravity IDE to generate multiple ML models
* Generated ML models 
* Put everything into GitHub and did wiki page for simple models.

**6/4/2026**
* PCB board disassembly for about 2 hours
* Weekly meeting 2 with Kailong
* Worked more on GitHub page organization
* Start planning to use more types of molecular descriptors

**6/5/2026**
* Shared research plan with REU group
* Notes on types of DESs and molecular descriptors

# Week 2

## Tasks

1. Read the review paper, develop an understanding of molecular descriptors and graph-based molecular representations

See [[Molecular Representation Basics]] for detailed notes.

2. Build your own machine learning model to predict solvent greenness. Follow the method in this paper and reproduce their strategy.

See [[Predicting Solvent Greenness]] for detailed notes.

3. PCB disassembly

**6/8/2026**
* PCB Board disassembly
* Completed task 1 for the week
* Generated a markdown page for task one to put into GitHub Wiki

**6/9/2026**
* Complete task 2 for the week,
* Generated a markdown page for task w to put into GitHub Wiki
* Copied green_solvents repository into mine
* Weekly meeting 3 with Kailong
* Begin development of a solvent greenness prediction model 

**6/10/2026**

**6/11/2026**

**6/12/2026**