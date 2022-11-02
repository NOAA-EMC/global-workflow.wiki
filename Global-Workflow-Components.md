# Component relationships

The global-workflow is a combination of several modeling components working together to prepare, analyze, produce, and post-process forecast data.

The major components of the system are:

* Workflow
* Pre-processing
* Analysis
* Forecast
* Post-processing

The Global Workflow repository (‘global-workflow’) contains the workflow layer and, after running the checkout script, the code and scripts for the analysis, forecast, and post-processing components. Any non-workflow component is known as a sub-module. All of the sub-modules of the system reside in their respective repositories on either NWS Virtual Lab server or GitHub. The global-workflow sub-modules are obtained by running the checkout script found under the /sorc folder. Additional utilities, codes, and scripts used by the system also reside in the workflow repo.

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
* UFS_UTILS: https://github.com/ufs-community/UFS_UTILS
* Verif-global: https://github.com/NOAA-EMC/EMC_verif-global
* GFS WAFS: https://github.com/NOAA-EMC/EMC_gfs_wafs

# External dependencies

## Libraries

All NCEP codes are built using NCEP libraries known as "NCEPLIBS", which are available via HPC-STACK on supported NOAA HPC platforms. Find information on official installations of HPC-STACK here:

https://github.com/NOAA-EMC/hpc-stack/wiki/Official-Installations

## Observation data (OBSPROC/prep)

### Data

Observation data, also known as dump data, is prepared in production and then archived in a global dump archive (GDA) for use by users when running cycled experiment. The GDA ($DMPDIR) is available on supported platforms and the workflow system knows where to find the data.

* Hera: /scratch1/NCEPDEV/global/glopara/dump
* Orion: /work/noaa/rstprod/dump
* WCOSS2: /lfs/h2/emc/global/noscrub/emc.global/dump
* S4: /data/prod/glopara/dump

#### Global Dump Archive Structure

The global dump archive (GDA) mimics the structure of its production source: `DMPDIR/CDUMP.PDY/[CC/atmos/]FILES`

The CDUMP is either gdas, gfs, or rtofs. All three contain production output for each day (PDY). The gdas and gfs folders are further broken into cycle (CC) and component (atmos).

The GDA also contains special versions of some datasets and experimental data that is being evaluated ahead of implementation into production. The following subfolder suffixes exist:

| Suffix | What |
| ---------|-----|
| nr | Non-restricted versions of restricted files in production. |
| ur | Un-restricted versions of restricted files in production. Produced and archived on a 48hrs delay. |
| x | Experimental global datasets being evaluated for production. Dates and types vary depending on upcoming global upgrades. |
| y | Similar to "x" but only used when there is a duplicate experimental file that is in the x subfolder with the same name. These files will be different from both the production versions (if that exists already) and the x versions. This suffix is rarely used. |
| p | Pre-production copy of full dump dataset, as produced by NCO during final 30-day parallel ahead of implementation. Not always archived. |

### Data processing

Upstream of the global-workflow is the collection, quality control, and packaging of observed weather. The handling of that data is done by the OBSPROC group codes and scripts. The global-workflow uses two packages from OBSPROC to run its prep step to prepare observation data for use by the analysis system:

1. https://github.com/NOAA-EMC/obsproc
2. https://github.com/NOAA-EMC/prepobs

Both package versions and locations on support platforms are set in the global-workflow system configs.