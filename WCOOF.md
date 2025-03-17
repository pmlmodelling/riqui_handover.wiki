# Project description
WCOOF is the West Channel Operational Ocean Forecasting system that was developed within EU project [MyCoast](https://plymouthmarineforecasts.org/). Pierre was originally involved in the project and he wrote some info on [it](https://gitlab.rsg.pml.ac.uk/fvcom/pierre-things/-/wikis/projects#mycoast). The system has contributed to other projects (IMMERSE, TyreLoss) but is currently contributing to active projects [Babcock](Babcock) and [AgZero](AgZero). The data were used by the UKHO for their S100s trails in Plymouth harbour (S-104 and S-111). The forecast of currents and surface elevation was used by the SUV Mayflower. Email evidence of the support are in my archives. I liaised with Michael Davies, James Cooke, Christopher Jones and Mark Casey in the UKHO.  

# Code location
The main code related to this are the [ROSE suites](https://github.com/pmlmodelling/rose_suites). These are being re-written to work in Scylla. The new version of the suites will be [here](https://github.com/pmlmodelling/wcoof_cylc_rosesuite).

# People involved
Yaru, Emmanuel (DIMA/PML Applications), Riqui. Yaru has the best overview of the system, the Rose suites and the location of the simulations. 

# Deliverables

The system is run under user modop. Up until now, the operational system has been run in phorcys and HPC ceto. The results are stored locally in the network but not backed up. They are currently located in /data/sthenno1/scratch/modop/Model/ but will probably change soon. 

A graphical summary if published daily as a [webpage](https://plymouthmarineforecasts.org/). The  results are also made available through PML's thredds [server](https://data.ecosystem-modelling.pml.ac.uk/thredds/catalog/mycoast-all-files/Model/catalog.html).