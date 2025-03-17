# Project description
ARF 2024-2025 PML funded project to implement DRAMA descriptions of Metazoa, mixoplankton and diatoms into ERSEM.  The project finishes in October 2025. There are four people from the modelling group involved: Molly, Helen, Kevin and myself. 

# Deliverables
Repository with divERSEM code and implementation at L4. One presentation to the board of trustees (scheduled for end of March) and one draft manuscript with 1D GOTM-divERSEM by end of 2025.

# Code 
ERSEM code is in [GITHUB](https://github.com/pmlmodelling/ersem-dev/tree/divERSEM) (or will be!). At present most of the development is shared with Lake Erie project and it is included in its GitHUB [repository](https://github.com/pmlmodelling/ersem-dev/tree/lake_erie).
PyFABM implementation to check parameters and simulation flask or L4 surface only setup is in [PML GITHUB](https://github.com/pmlmodelling/PyFABM)

## Progress

We have finished implementing the primary producer and zooplankton DRAMA concepts into ERSEM. We are still missing a full description of mixoplankton, although most of the necessary code is there in the primary producer and zooplankton code. The code compiles and has been tested in both GOTM and pyFABM for both mass conservation and FABM `repairs`. Note that the zooplankton code is not mass conserving because although it is coded as _fixed stoichiometry_ the C/P ratio is temperature dependent (see the code for details or ask Kevin!). 

We have only just started on searching for the parameterisation of the main functional groups to be included in an L4 implementation. We held a meeting with WCO plankton experts (Clair, Angus and Elaine) and have narrowed down the ecosystem description to 10 potential functional groups. A preliminary list of required parameters has been shared with them as an excel file. 
