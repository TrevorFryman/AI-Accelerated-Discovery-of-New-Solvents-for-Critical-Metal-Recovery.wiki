# Week 1

## Tasks: 
1. Understanding deep eutectic solvents and understanding solvent melting points.

See [[Understanding Deep Eutectic Solvents]] for notes.

2. Get started with vibe coding tools (Antigravity IDE, ChatGPT, VS Code, Codex); learn basic Python environment setup, package management, and how to run .py files.

See [[Vibe Coding Tools]] for notes.

3. Digest the ML code shared (from Kailong) and understand the overall framework.

See [[Digest ML Code]] for notes.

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
* REU meeting - Methods and materials
* PCB board disassembly
* Began vibe coding of greenness ML models - Track 1

**6/11/2026**
* Fix errors experienced for coding track 1 models and updated GitHub
* Finished vibe coding for greenness ML models - Track 2
* Weekly meeting 4 with Kailong

**6/12/2026**
* Compared greenness models and choose one to fine-tune
* Fine-tuned RDKit model
* Compared new model to paper on predicting solvent greenness
* Changed XGBoost to GPR approach

# Week 3

## Tasks

1. Read the paper below and understand the behind chemistry: metal–ligand coordination, stability constants, and how selectivity can be inferred. [https://pubs.acs.org/doi/10.1021/acs.jcim.5c01546](https://nam04.safelinks.protection.outlook.com/?url=https%3A%2F%2Fpubs.acs.org%2Fdoi%2F10.1021%2Facs.jcim.5c01546&data=05%7C02%7CTrevor.Fryman%40uky.edu%7C2c61ddd9a9934fc5926508deca45eea8%7C2b30530b69b64457b818481cb53d42ae%7C0%7C0%7C639170598862698951%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=Xg0xK4evTYyQZAbGoftruY3okHwmtmA9j5HhCTfxXVA%3D&reserved=0)

See [Metal-Ligand Coordination](https://github.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/wiki/Metal%E2%80%90Ligand-Coordination) for notes.

2. Execute the model reported in the paper. Calculate the logK for the DES ligands in the melting point dataset with respect to cobalt and nickel.

See [Metal Binding Model Use](https://github.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/wiki/Metal-Binding-Model) for preparation to use the metal binding prediction model.

See [Metal Binding Model Results](https://github.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/wiki/Metal-Binding-Model-Results) for an assessment of the repositories and data used.

See [Metal Binding Model Figures](https://github.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/wiki/Metal-Binding-Model-Figures) for figures that illustrate the top predictions.

3. Prepare 2-3 DES solvents.

See [DES Preparation](https://github.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/wiki/DES-Preparation) for notes.

**6/15/2026:**
* Update notes/task page on GitHub.
* Read and take notes on metal binding paper. Uploaded to GitHub Wiki.
* Met with Dr. Shi.
* Begin exploring Metal-Binding ML Model.


**6/16/2026:**
* Materials and Methods paper of work done to submit for REU update.
* GitHub wiki – Metal binding use, results, and figures pages.
* Deliverable 1 notes – Understanding metal-ligand coordination and stability constants.
* Deliverable 2 notes – Predicting logK values for external datasets.
* Weekly meeting 5 with Kailong.

**6/17/2026:**
* REU Workshop - Results and Discussion 
* Optimize MP prediction model and generate 4 list consisting of top 25 candidates based on Kailongs dataset.
* Greenness prediction model generation of top 25 candidates.
* Set up a data exploration chart on excel for easy data interpretation.
* Generated top 25 binding candidates for Ni and CO.

	 
**6/18/2026:**
* REU Meeting, imposter syndrome
* Data Organization.

# Week 4

## Tasks

1. Begin poster preparation. Create a **draft** for the poster of the work that has been completed so far.

**6/22/2026:**
* Poster preparation slide show.
* Basic overview section and ML models basic info and figures.

**6/23/2026:**
* Poster layout mockup
* Pamphlet layout mockup
* Data analysis of all top 25 candidates from models.

**6/24/2026:**
* Data analysis

# Week 5

## Tasks
1. Learn DES preparation basics in lab
2. Learn experimental basics and perform a simple one.

**6/29/2026:**
* Prepared six DESs in lab.
* Add basics of top 5 choices (for screening) to slide show - candidates subject to change.
* Prepare stock solution for simple experiment

**6/30/2026:**
* REU - Roberson Forest Trip

**7/1/2026:**
* Simple experiment preparation: 
* pH manipulation of stock solution

**7/2/2026:**
* Finished pH manipulation of stock solution
* Chemical disposal in labs
* Weekly meeting 6 with Kailong
 
# Week 6
## Tasks
1. Put together poster draft mockup on PowerPoint.
2. Complete the simple extraction experiment with Yuxuan.

**7/6/2026:**
* Worked with Yuxuan to do the first 5 sets of the extraction experiment using spent Grain (basic experiment): waiting 24 for the rotator at 30 RPM.
* Final figure selection for half of the poster.
* Selected 2 DESs for poster presentation; need one more

**7/7/2026:**
* Put samples from rotator into centrifuge at 4500 rpm for 10 minutes.
* Created samples for ICP-OES testing.

**7/8/2026:**
* REU Meeting - Poster Preparation

**7/9/2026:**
* S1075 Conference - Poster presentations and James B. Beam Institute tour.

**7/10/2026:**
* REU Event - Industry tours; Center for Applied Energy Research and Alltech.

# Week 7
## Tasks
Focus on extraction experiments
* Monday: Prepare the DES solvent.
* Tuesday: Examine DES formation and discuss poster preparation.
* Wednesday: No lab activities. Kailong will be traveling to Indianapolis for a short conference.
* Thursday–Friday: Perform the metal extraction experiments and, if time allows, use ICP-OES to determine the metal concentrations.

**7/13/2026:**
* Begin work on the project's abstract.
* Prepare the DES solvent.
* Put prepared solvents into the oven for 4-5 hours.
* Continue poster preparation and organization.

**7/14/2026:**
* Finish the project's abstract.
* Prepare more DESs.

**7/15/2026:**
* REU meeting - High Impact Presentations
* Poster design

**7/16/2026:**
* Create diluted samples (100x) for biological extraction (simple experiment 1)
* Transfer three DESs into centrifuge tubes for extraction experiment 2
> * Three DESs: Thymol + N,N-Dimethylcapramide, Thymol + Menthol+Boc-Ala-OH, Thymol + Phenyl Salicylate
> * Three  pHs: 3, 4, 5.5
* Put on rotator for 24 hours: 24 RPM
* REU meeting: Mindfulness Training
* Poster Organization 

**7/17/2026:**
* Take experiment 2 samples off the rotator and place them into the centrifuge at 10,000 RPM for 5 minutes to separate aqueous and DES phases.
* Prepare diluted samples for experiment 2.
* Create control samples, diluted 100x, for both experiments. 
* Transfer all samples to ICP and gather results. 
* Poster organization.
* GitHub Wiki documentation update

# Week 8
## Tasks
**7/20/2026:**
* Poster Preparation
* Meeting with Kailong
* Experimental Validation—Materials and Methods
	
**7/21/2026:**
* REU trip: Mammoth Cave
	
**7/22/2026:**
* Poster Preparation
* Experimental data organization
* Sample photographing
	
**7/23/2026:**
* Meeting with Kailong
* Poster Finalization
* Graduate Students Panel

**7/24/2026:**
* Sampling meeting catch-up
* Poster submission

