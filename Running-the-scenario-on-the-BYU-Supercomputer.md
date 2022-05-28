Preparation
============

>**N.B.:** This guide requires running several scripts. You may run into a
"permission denied" error with some of them, as some of the scripts run other
scripts internally. If that is the case, you can fix it by running in a terminal
`chmod +777 /path/to/file/with/errors` and that should fix it. Note that the
file giving you an error is probably not the one you're running directly, but
one called internally.

Fun fact time: when logging in to the BYU supercomputer, whether via ssh or
[viz.rc.byu.edu](https://viz.rc.byu.edu), the shell that is used is a login
shell. This means that `~/.bashrc` will not be sourced, but `~/.bash_profile`
will. It's not uncommon to have a line similar to `[[ -f ~/.bashrc ]] && source
~/.bashrc` (which checks for a `.bashrc` file in `~` and sources it if found) in
your `~/.bash_profile` (or vice-versa), and that may be beneficial here. In any
case keep track of what is being put where; (especially in the case of `conda
init` below) you may need to move/copy code from one to the other to get
everything to work right.

On compute nodes (e.g. when running SBATCH scripts), the shell is run
non-interactively, so neither `~/.bashrc` nor `~/.bash_profile` are sourced. The
shell can be forced to run as a login (and hence interactive) shell (via
`#!/bin/bash -l`), or the non-interactive shell can be told to source a file by
setting `BASH_ENV` to point to said file. The first way is currently implemented
in the example script, but (**TODO**) the second approach may ultimately be
better.

Getting the code
------------
Clone the [byu-transpolab/activitysim
repository](https://github.com/byu-transpolab/activitysim) `git clone
--recurse-submodules https://github.com/byu-transpolab/activitysim` onto the
login node on the supercomputer, wherever is convenient.

Setting up conda
------------
We have set up populationsim and activitysim to use [conda](https://conda.io).
There is a `sh/conda_setup.sh` script that _should_ set everything up properly,
but it may not always work. Essentially this script runs `conda init bash`,
which initializes conda in bash, and creates the required conda environments:
`ASIM_DEV` and `popsim`. Note where conda puts its initialization code! It may
end up in either `~/.bashrc` or `~/.bash_profile`. It should be moved/copied as
needed to `~/.bash_profile`, since this is what is sourced by both the login and
compute nodes (as explained above).

If the script is not setting things up correctly, running the commands manually
should do the trick.


Running the code
============

Populationsim
------------
Populationsim needs to be run before activitysim. The
`targets` pipeline should be set up to run the prep code for popsim, then source
a bash script to run popsim. The pipeline also should source a script to build
the skims. 

Activitysim
------------
The last step in the `targets` pipeline is to run activitysim. For the
wfrc_asim_scenario, this will require somewhat significant compute resources, so
it is best to run activitysim on a compute node via SBATCH. If only a small
sample size is desired, this may work directly on a login node, though YMMV.

**TODO:** update the `targets`
pipeline to not directly run activitysim, but maybe write the sbatch script.

There is an `activitysim_example.sh` script that provides a template for running
activitysim on a compute node via SBATCH. It contains the default directories
that popsim outputs to and activitysim should read from. This script also presents the
suggested amount of resourses to request. However, this script may be modified
locally as needed.

**BEFORE RUNNING ACTIVITYSIM**, make sure to check that
`wfrc_asim_scenario/configs/settings.yaml` has all the parameters correct, in
particular the household sample size. Also make sure that the number of cores
specified in this file matches the number of cores requested in the sbatch
script.

One thing to note is that in order for conda to work on a compute node, it might
need to be told to run a login shell (which will force `~/.bash_profile) to be
sourced. This can be done in the shebang at the beginning of the sbatch script
(e.g. `#!/bin/bash -l`).  This is provided in the example script.

The outputs of activitysim will be in the `output_activitysim` folder.


Using BEAM
=============
The output files from activitysim need a bit of
massaging to get them in a format BEAM will like. The
`sh/activitysim_to_beam.sh` script should do the trick. Source this in a
terminal and everything should be good to go (this can be run on a login node).
The new files will be in the `data_beam` directory. Additionally, this script
outputs a few items to the console as a sanity check: number/percent of hov vs
hov_teleport, and a list of modes and auto_work_ratios. The hov percents should
be about 50% and 33%, and the lists shouldn't contain "we messed up" (the mode
list contains `NA`, but that's fine).

Note there is an R script that can sample these outputs if needed. Run
`./R/beam_hh_sampler.R ##` from a terminal, where `##` is the fraction (between
0 and 1) of households to sample. The remaining files are sampled accordingly,
and these outputs are placed in a folder named `sample_beam_##`.

The [BEAM scenarios
repository](https://github.com/byu-transpolab/beam_scenarios) contains
config files and scripts to run on the BYU supercomputer. The outputs of
the `activitysim_to_beam.sh` script (in `data_beam`) need to be placed in
the appropriate folder in this repository (`data/<subfolders as needed>`).
Additionally, there is a `BEAM.jar` file that is not included in any
repository. This contains all of the code for BEAM, and needs to be placed
in the root of the `beam_scenarios` folder. Currently this file is not
hosted anywhere, but can be created (locally) from the [T-score beam
repository](https://github.com/tscore-utc/beam) by running `gradle
shadowjar` in the root of that repository. The jar file will be in
`build/libs`. 

**NOTE:** In the sbatch scripts for the supercomputer, make sure to also
specify the maximum heap space (`-Xmx320G` as an example) to be about 70%
of the total memory allocated in the sbatch script.
