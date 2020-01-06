# Component relationships

The FV3GFS is a combination of several modeling components working together to prepare, analyze, produce, and post-process forecast data.

The major components of the system are:

* Workflow
* Pre-processing
* Analysis
* Forecast
* Post-processing

The FV3GFS workflow repository (‘global-workflow’) contains the workflow layer and, after running the checkout script, the code and scripts for the analysis, forecast, and post-processing components. Any non-workflow component is known as a sub-module. All of the sub-modules of the system reside in their respective repositories on either NWS Virtual Lab server or GitHub.

The diagram below provides a depiction of how the various components of the system connect to work together via their respective repositories. The FV3GFS sub-modules are obtained by running the checkout script found under the /sorc folder.

Additional utilities, codes, and scripts used by the system also reside in the workflow repo.

# Component repositories

Components checked out via sorc/checkout.sh:

* NEMSfv3gfs: https://vlab.ncep.noaa.gov/redmine/projects/nemsfv3gfs - Jun Wang (jun.wang@noaa.gov)
  * NEMS: https://github.com/NOAA-EMC/NEMS - Ratko Vasic (ratko.vasic@noaa.gov)
  * comfv3: https://vlab.ncep.noaa.gov/redmine/projects/comfv3 - Jun Wang (jun.wang@noaa.gov)
* ProdGSI: https://vlab.ncep.noaa.gov/redmine/projects/comgsi - Mark Potts (mark.potts@noaa.gov)
* UPP/EMC_post: https://vlab.ncep.noaa.gov/redmine/projects/emc-post - Wen Meng (wen.meng@noaa.gov) & Huiya Chuang (huiya.chuang@noaa.gov)
* UFS_utils: https://github.com/NOAA-EMC/UFS_UTILS - George Gayno (george.gayno@noaa.gov)
* GFS WAFS: https://vlab.ncep.noaa.gov/redmine/projects/emc-gfs-wafs - Yali Mao (yali.mao@noaa.gov)

Many components have moved to GitHub as part of EMC's transition to publicly facing repositories. As new tags are generated from the GitHub repositories the checkout pointers will pivot from VLab to GitHub. Here are the repositories now on GitHub:

* global-workflow: https://github.com/NOAA-EMC/global-workflow - Kate Friedman (kate.friedman@noaa.gov)
* fv3atm (formerly NEMSfv3gfs): https://github.com/NOAA-EMC/fv3atm - Jun Wang (jun.wang@noaa.gov)
  * NEMS: https://github.com/NOAA-EMC/NEMS - Ratko Vasic (ratko.vasic@noaa.gov)
  * atmos_cubed_sphere (formerly comfv3): https://github.com/NOAA-EMC/GFDL_atmos_cubed_sphere - Jun Wang (jun.wang@noaa.gov)
  * ccpp/framework: https://github.com/NCAR/ccpp-framework
  * ccpp/physics: https://github.com/NCAR/ccpp-physics
* UPP/EMC_post: https://github.com/NOAA-EMC/EMC_post - Wen Meng (wen.meng@noaa.gov) & Huiya Chuang (huiya.chuang@noaa.gov)
* UFS_utils: https://github.com/NOAA-EMC/UFS_UTILS - George Gayno (george.gayno@noaa.gov)

Gaining access to non-GitHub repositories:
* ProdGSI: contact Mark Potts (mark.potts@noaa.gov) or gsi-help@ucar.edu for access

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

Upstream of the FV3GFS is the collection, quality control, and packaging of observed weather. The handling of that data is done by the OBSPROC group codes and scripts. The FV3GFS uses two code/script packages from OBSPROC to run it's prep step to prepare observation data for use by the analysis system:

1) obsproc_prep
2) obsproc_global

Both package versions and locations on support platforms are set in the FV3GFS system configs.