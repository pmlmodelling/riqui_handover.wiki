# Project description
This project started in 2022 as a collaboration between PML and the Great Lakes Environmental Research Laboratory (GLERL) of NOAA in the US. The aim is to support NOAA in the implementation of an operational HAB forecast biogeochemical model for Lake Erie. It has been running on one year contracts since then. We are currently in the delivery part of phase **III** and are working on the definition of [phase **IV**](). 

As part of the project we implemented ERSEM in the FVCOM setup for Lake Erie (phase **I**) and developed a **DRAMA** based model of Mycrocystis (phase **II**). In phase **III** we are adding a new DRAMA diatom and DRAMA predator to ERSEM in addition to extending the simulations for lake Erie to include 2017-2020. We will setup ERSEM (divERSEM) in lake Erie with 3 Microcystis strains, 1 diatom and 1 predator. Presently, Helen, Kevin, Molly and myself are involved in the project. 

## Code
For this project we maintain two versions of ERSEM in GitHUB. One version contains the final [__delivered__](https://github.com/pmlmodelling/ersem_lake_erie) code to GLERL. It is a private repository we share with NOAA's team and includes the ERSEM code, setup files for PyFABM, 1D GOTM-ERSEM, FVCOM and ERSEM. It also includes analysis/plotting scripts that were used for generating the final report. 

The development ERSEM code is shared with the [divERSEM](divERSEM) project as both are co-funding the implementation of DRAMA concepts into the new **ERSEM**. The code can be found [here](https://github.com/pmlmodelling/ersem-dev/tree/lake_erie).

I have written the final report in latex for phase I-II. The files can be found in ` /data/proteus1/backup/rito/research/Projects/2021-LakeErie/` and `2023-LakeErie`. 

## Deliverables
The deliverables are written into the project proposal which can be found in my [OneDrive](https://pmlacuk-my.sharepoint.com/:w:/r/personal/rito_pml_ac_uk/Documents/Proposals/2021-LakeErie/2024/Lake%20145025-24-0079%20%20u%20drive%20SCOPE%20To%20PML%20.docx?d=wc2845dd5714b72a79e274746d4e04039&csf=1&web=1&e=4gufeZ)

We aim to update Mark Rowe every 3 months and organise online meetings as required. The final deliverables are a presentation of the work done within the project and a report. Additionally we provide all the setup files used in the simulations, including those that they provided us with, analysis and plotting scripts. We also support them in setting up FVCOM-ERSEM in their own HPC in order to replicate our simulations and results as described in the final report. The first [Lake Erie report](https://pmlacuk-my.sharepoint.com/:b:/r/personal/rito_pml_ac_uk/Documents/Projects/2021-LakeErie/lake_erie_report.pdf?csf=1&web=1&e=TnXUiH) from phase I gives a step-by-step description of downloading and installing FVCOM-FABM-ERSEM. 

While we have yet to produce a scientific publication from the work, I am hoping phase IV report will mostly be written as a scientific publication. 