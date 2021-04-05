**Sections:**

* [Obtain restricted data access](https://github.com/NOAA-EMC/global-workflow/wiki/HPC-Settings-&-Help#restricted-data-access)
* [Clone and build global-workflow](https://github.com/NOAA-EMC/global-workflow/wiki/Clone-and-build-global-workflow)
  * [Quick instructions](https://github.com/NOAA-EMC/global-workflow/wiki/Clone-and-build-global-workflow#quick-instructions)
  * [1) Clone workflow and component repositories](https://github.com/NOAA-EMC/global-workflow/wiki/Clone-and-build-global-workflow#1-clone-workflow-and-component-repositories)
  * [2) Build components](https://github.com/NOAA-EMC/global-workflow/wiki/Clone-and-build-global-workflow#2-build-components)
  * [3) Link components](https://github.com/NOAA-EMC/global-workflow/wiki/Clone-and-build-global-workflow#3-link-components)
* [Prepare initial conditions](https://github.com/NOAA-EMC/global-workflow/wiki/Prepare-initial-conditions)
  * [Cold starts](https://github.com/NOAA-EMC/global-workflow/wiki/Prepare-initial-conditions#cold-starts)
  * [Warm starts (from production)](https://github.com/NOAA-EMC/global-workflow/wiki/Prepare-initial-conditions#warm-starts-from-production)
  * [Warm starts (from pre-production parallels)](https://github.com/NOAA-EMC/global-workflow/wiki/Prepare-initial-conditions#warm-starts-from-pre-production-parallels)
* [Run setup scripts to generate experiment](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment)
  * [Free-forecast experiment](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment#free-forecast-experiment)
    * [1) Run experiment generator script (creates EXPDIR and COMROT)](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment#1-run-experiment-generator-script-creates-expdir-and-comrot)
    * [2) Set user and experiment settings](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment#2-set-user-and-experiment-settings)
    * [3) Run workflow generator script (creates ROCOTO xml in EXPDIR)](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment#3-run-workflow-generator-script-creates-rocoto-xml-in-expdir)
    * [4) Resulting files from setup scripts](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment#4-resulting-files-from-setup-scripts)
  * [Cycled experiment](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment#cycled-experiment)
    * [1) Run experiment generator script (creates EXPDIR and COMROT)](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment#1-run-experiment-generator-script-creates-expdir-and-comrot-1)
    * [2) Set user and experiment settings](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment#2-set-user-and-experiment-settings-1)
    * [3) Run workflow generator script (creates ROCOTO xml in EXPDIR)](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment#3-run-workflow-generator-script-creates-rocoto-xml-in-expdir-1)
    * [4) Resulting files from setup scripts](https://github.com/NOAA-EMC/global-workflow/wiki/Run-setup-scripts-to-generate-experiment#4-resulting-files-from-setup-scripts-1)
* [Configure your run further](https://github.com/NOAA-EMC/global-workflow/wiki/Configure-your-run)
* [Start the run](https://github.com/NOAA-EMC/global-workflow/wiki/Start-your-run)
  * [Start your run from within your EXPDIR](https://github.com/NOAA-EMC/global-workflow/wiki/Start-your-run#start-your-run-from-within-your-expdir)
  * [Set up your experiment cron](https://github.com/NOAA-EMC/global-workflow/wiki/Start-your-run#set-up-your-experiment-cron)
* [Monitor your rocoto-based run](https://github.com/NOAA-EMC/global-workflow/wiki/Monitor-your-rocoto-based-run)
  * [Use rocoto commands on the command line](https://github.com/NOAA-EMC/global-workflow/wiki/Monitor-your-rocoto-based-run#use-rocoto-commands-on-the-command-line)
  * [Use the rocoto viewer](https://github.com/NOAA-EMC/global-workflow/wiki/Monitor-your-rocoto-based-run#use-rocoto-viewer)
* [View experiment output](https://github.com/NOAA-EMC/global-workflow/wiki/View-your-experiment-output)
  * [free-forecast](https://github.com/NOAA-EMC/global-workflow/wiki/View-your-experiment-output#free-forecast-1)
  * [cycled](https://github.com/NOAA-EMC/global-workflow/wiki/View-your-experiment-output#cycled-1)
* [Common errors, known issues, and their solutions](https://github.com/NOAA-EMC/global-workflow/wiki/Common-errors,-known-issues,-and-their-solutions)

***

# Clone and build global-workflow

This section will provide details on cloning, building, linking, setting up, and running the global-workflow with the ROCOTO workflow manager.

## Quick instructions

Quick clone/build/link instructions (more detailed instructions below):

```
> git clone https://github.com/NOAA-EMC/global-workflow.git
> cd global-workflow/sorc
> sh checkout.sh
> sh build_all.sh
> sh link_fv3gfs.sh emc [dell][cray][hera]
```