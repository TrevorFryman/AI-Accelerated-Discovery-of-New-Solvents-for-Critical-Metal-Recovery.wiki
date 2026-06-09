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