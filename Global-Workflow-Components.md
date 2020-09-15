# Component relationships

The global-workflow is a combination of several modeling components working together to prepare, analyze, produce, and post-process forecast data.

The major components of the system are:

* Workflow
* Pre-processing
* Analysis
* Forecast
* Post-processing

The Global Workflow repository (‘global-workflow’) contains the workflow layer and, after running the checkout script, the code and scripts for the analysis, forecast, and post-processing components. Any non-workflow component is known as a sub-module. All of the sub-modules of the system reside in their respective repositories on either NWS Virtual Lab server or GitHub.

The diagram below provides a depiction of how the various components of the system connect to work together via their respective repositories. The global-workflow sub-modules are obtained by running the checkout script found under the /sorc folder.

Additional utilities, codes, and scripts used by the system also reside in the workflow repo.

# Component repositories

Components checked out via sorc/checkout.sh:

* UFS-Weather-Model: https://github.com/ufs-community/ufs-weather-model
  * FV3: https://github.com/NOAA-EMC/fv3atm
  * NEMS: https://github.com/NOAA-EMC/NEMS
  * FMS: https://github.com/NOAA-GFDL/FMS
  * WW3: https://github.com/NOAA-EMC/WW3
  * stochastic_physics: https://github.com/noaa-psd/stochastic_physics
* GSI: https://github.com/NOAA-EMC/GSI
* GLDAS: https://github.com/NOAA-EMC/GLDAS
* UPP: https://github.com/NOAA-EMC/EMC_post
* UFS_UTILS: https://github.com/NOAA-EMC/UFS_UTILS
* Verif-global: https://github.com/NOAA-EMC/EMC_verif-global
* GFS WAFS: https://github.com/NOAA-EMC/EMC_gfs_wafs

# External dependencies

## Libraries

All NCEP codes are built using NCEP libraries known as "NCEPLIBS". These libraries are available on supported platforms in the following locations:

* Tide/Gyre: /nceplibs/NCEPLIBS/modulefiles
* Luna/Surge: /gpfs/hps/usrx/local/nceplibs/NCEPLIBS/modulefiles
* Mars/Venus: /usrx/local/nceplibs/dev/NCEPLIBS/modulefiles
* Hera: /scratch2/NCEPDEV/nwprod/NCEPLIBS/modulefiles

## Observation data (OBSPROC/prep)

### Data

Observation data, also known as dump data, is prepared in production and then archived in a global dump archive (GDA) for use by users when running cycled experiment. The GDA ($DMPDIR) is available on supported platforms and the workflow system knows where to find the data.

* WCOSS (all partitions): /gpfs/dell3/emc/global/dump
* Hera: /scratch1/NCEPDEV/global/glopara/dump

### Data processing

Upstream of the global-workflow is the collection, quality control, and packaging of observed weather. The handling of that data is done by the OBSPROC group codes and scripts. The global-workflow uses two code/script packages from OBSPROC to run it's prep step to prepare observation data for use by the analysis system:

1) obsproc_prep
2) obsproc_global

Both package versions and locations on support platforms are set in the global-workflow system configs.