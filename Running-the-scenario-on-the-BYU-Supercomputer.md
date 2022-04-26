Preparation
============

**N.B.:** This guide requires running several scripts. You may run into a "permission denied" error with some of them, as some of the scripts run other scripts internally. If that is the case, you can fix it by running in a terminal `chmod +777 /path/to/file/with/errors` and that should fix it. Note that the file giving you an error is probably not the one you're running directly, but one called internally.

Getting the code
------------
Clone the [byu-transpolab/activitysim repository](https://github.com/byu-transpolab/activitysim) onto the login node on the supercomputer, wherever is convenient. Then, *inside* that new local directory, clone the [wfrc_asim_scenario repository](https://github.com/byu-transpolab/wfrc_asim_scenario). The `wfrc_asim_scenario` directory is in the `.gitignore` of the activitysim repository, so there shouldn't be any issues with further commits if needed.

Setting up conda
------------
We have set up populationsim and activitysim to use [conda](https://conda.io). Because of some oddities with how the supercomputer works, a few steps are needed to set everything up right. There is a script in `wfrc_asim_scenario` called `conda_setup.sh`. Source that from the terminal (`source conda_setup.sh`), and it should set everything up correctly. This updates `.bashrc` and `.bash_profile` as well as creating the two needed conda environments: `popsim` and `ASIM_DEV`.

Running the code
============

Populationsim
------------
In the newly-cloned `wfrc_asim_scenario` directory, there is a `populationSim.sh` script. Source this in a terminal (you can do this on a login node), and everything should work. This script runs `tar_make()`, runs popsim, builds the skims, and creates an output directory for activitysim. If it doesn't work, you can try running the commands in `populationSim.sh` (and `tar_make()`) manually, sometimes that works better.

Activitysim
------------
There is also an `activitysim_example.sh` script. This can be modified of course, but should be set up to use the outputs of populationsim already. This should be run on a compute node (`sbatch activitysim_example.sh`) due to resource requirements, but small samples might work on a login node (no guarantees though).

**BEFORE RUNNING ACTIVITYSIM**, make sure to check that `wfrc_asim_scenario/configs/settings.yaml` has all the parameters correct, in particular the household sample size. Also make sure that the number of cores specified in this file matches the number of cores requested in the sbatch script.

One thing to note is that in order for conda to work on a compute node, it might need to be told to run a login shell. This can be done in the shebang at the beginning of the sbatch script (e.g. `#!/bin/bash -l`). This is provided in the example script.

The outputs of activitysim will be in the `output_activitysim` folder.

Using BEAM
=============
The output files from activitysim need a bit of massaging to get them in a format BEAM will like. The `sh/activitysim_to_beam.sh` script should do the trick. Source this in a terminal and everything should be good to go (this can be run on a login node). The new files will be in the `data_beam` directory. Additionally, this script outputs a few items to the console as a sanity check: number/percent of hov vs hov_teleport, and a list of modes and auto_work_ratios. The hov percents should be about 50% and 33%, and the lists shouldn't contain "we messed up" (the mode list contains `NA`, but that's fine).

Note there is an R script that can sample these outputs if needed. Run `./R/beam_hh_sampler.R ##` from a terminal, where `##` is the fraction (between 0 and 1) of households to sample. The remaining files are sampled accordingly, and these outputs are placed in a folder named `sample_beam_##`.

The [BEAM scenarios repository](https://github.com/byu-transpolab/beam_scenarios) contains config files and scripts to run on the BYU supercomputer. The outputs of the `activitysim_to_beam.sh` script (in `data_beam`) need to be placed in the appropriate folder in this repository (`data/<subfolders as needed>`). Additionally, there is a `BEAM.jar` file that is not included in any repository. This contains all of the code for BEAM, and needs to be placed in the root of the `beam_scenarios` folder. Currently this file is not hosted anywhere, but can be created (locally) from the [T-score beam repository](https://github.com/tscore-utc/beam) by running `gradle shadowjar` in the root of that repository. The jar file will be in `build/libs`. 

**NOTE:** In the sbatch scripts for the supercomputer, make sure to also specify the maximum heap space (`-Xmx320G` as an example) to be about 70% of the total memory allocated in the sbatch script.