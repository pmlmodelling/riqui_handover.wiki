Operational forecast of wave overtopping in collaboration with [CMAR](https://www.plymouth.ac.uk/research/cmar) for the HAMOAZE basin in the Tamar estuary.

# Project description
This project is being delivered by PML Applications (Ben Calton) and has involved myself, Yaru and Emmanuel. Our main role in the project has been to support the implementation by CMAR of a SWAN model  with the same grid as [WCOOF](WCOOF) and to provide operational 2 day forecasts of surface elevation within the domain to CMAR. CMAR runs the SWAN model and produces a graphical output of the risk of wave overtopping at 5-6 places within the MOD devonport facilities. The days within the project were meant to support the transition of the operational model to Scylla and the general up-keep of the operational suite. 

# Deliverables
Report on the model validation is due Probably in September. We are likely to require to attend a final presentation and contribute some analysis of the performance of the operational system. Yaru has done some model comparison with CMAR ADCPs that should be included in the report. I have done an extensive validation of the model surface elevation against the Devonport tidal gauge. This can be found in /users/modellers/rito/Research/Projects/2023-babcock-waves/data

# Code 
The code for the operational model is described within the [new ROSE suites](https://github.com/pmlmodelling/wcoof_cylc_rosesuite) and [old ROSE suites](https://github.com/pmlmodelling/rose_suites).
Validation code is in /users/modellers/rito/Research/Projects/2023-babcock-waves/

# CMAR contacts
Tim Poate is looking after the project and he is the main contact with Babcock. The representatives from Babcock are David Jones and Adam Higson.

# Other information
This contract was supposed to run concurrently to a different project that aimed to forecast the temperature in the HAMOAZE basin over this century. We did a lot of work gathering the data and had an MSc student do ML tests for forecasting the temperature in the estuary. All this can be found in ~/Research/Projects/2023-babcock-tamar/victoria. I collated all the temperature records in the area (from Southampton field trips, EA, LOCATE, PML historical) and operational model output. 
