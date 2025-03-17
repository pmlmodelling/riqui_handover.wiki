#  PML funded data project "Improved data management of the Western Channel Observatory Operational Forecast system (WCOOF)"

The project should contribute to the re-organisation of the operational model outputs and create a few jupyter noteboooks to download/extract the data from raw or gridded files and compare with WCO observations. 

It was originally approved 26/04/2024. All days were to be used in the 24-25 FY.

The project is `nominally` managed by Thomas Mansfield. Also involved are Yaru, Michael from MSM, and  Dan Clewly (maybe?), Benjamin O'Driscoll and Mohammad Khan from DIMA.

## Tasks

* reorganisation of the operational model output into monthly files to improve use of storage space
* addition of ROSE suite to routinely compare model output to WCO profiling buoy data and ADCP (currents)
* Enable visualisation of operational model output with PML data portal. This includes both WRF (atmospheric model) and FVCOM (hydrodynamics) models.

## Deliverables
 
Presentation to PML (as a single seminar or as part of other events such as ERC or last Season in the Observatory series) on the new model result organisation, showcasing how to access the data and how it integrates with the WCO data infrastructure. Jupyter notebook with examples for downloading, extracting and plotting data and compare with observations 

## Progress

L4 data hasn't properly made it into ERDDAP service, nor has the profiling buoy become operational. So those tasks have not happened. Scripts for organising WRF and FVCOM outputs have been written but are yet to be fully used. As far as I know they haven't been converted into ROSE suites. The FVCOM gridded model output has been tested in the data portal but final release is awaiting re-organisation of the model results. Similarly, WRF output ingestion into the data portal is awaiting consolidation. 