

All files related to the FVCOM projects we have (and have had) are stored in the [FVCOM projects git repository](https://gitlab.rsg.pml.ac.uk/fvcom/fvcom-projects). This snapshot dates from 2 years ago. My personal copy of [FVCOM projects](https://gitlab.rsg.pml.ac.uk/rito/fvcom-projects) contains my up-to-date versions. At the moment this is a monolithic repository with all the projects in it. I think over time this will become unmanageable and so it's probably best to use [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) to hold each member's active projects (which is what we've set up for the [rose suites](https://github.com/pmlmodelling/rose_suites)).

At the root of the directory structure there are a couple of directories with examples of 'useful' scripts:
- `generic_scripts` - here you find example scripts to generating nesting, river, etc... 
- `plotting` - scripts for making different plots from FVCOM outputs, from timeseries to transects or surface animations.

Broadly, each project is organised as follows:

- `figures` - plots from various scripts
    - `anim` - for the animation scripts (usually `anim_<something>.py` or `animate.py`), each frame is stored separately and combined with `ffmpeg`. This is where those frame files live.
- `gis` - GIS-related data
- `grids` - the SMS (and FVCOM) files for generating the model grids
- `particles` - PyLag model runs
- `python` - python scripts
    - `postprocessing` - postprocessing python
    - `preprocessing` - preprocessing python
- `run` - files related to running FVCOM
    - `bin` - home of the FVCOM binaries
    - `input` - input files
    - `launch` - SLURM/PBS scripts
    - `logs` - log files
    - `models` - FVCOM namelists
    - `output` - output files
    - `underway` - currently running models
- `src` - mainly `make.inc` files for compiling FVCOM for a given project.
- `data` - where data was used in delivering the project (e.g. model validation or CSO flows) you will find them here. The files are not included in the repository so you need to search in my personal area for them. 
- `doc` - If a report or narrative of the work was written, you will find them here.

Long-term storage of model outputs are spread between  `/data/proteus1/scratch/rito/fvcom_outputs/`, '/data/sthenno1/backup/rito/fvcom_outputs/', '/data/sthenno1/scratch/mbe/Models_scratch/FVCOM/'
