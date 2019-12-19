# Clone and build global-workflow

This section will provide details on cloning, building, linking, setting up, and running the FV3GFS with the ROCOTO workflow manager.

## Quick instructions

Quick clone/build/link instructions (more detailed instructions below):

```
> git clone https://github.com/NOAA-EMC/global-workflow.git
> cd global-workflow/sorc
> sh checkout.sh
> sh build_all.sh
> sh link_fv3gfs.sh emc [dell][cray][hera]
```

## 1) Clone workflow and component repositories

### Workflow:

https method:

`git clone https://github.com/NOAA-EMC/global-workflow.git`

ssh method (using a password protected SSH key):

`git clone git@github.com:NOAA-EMC/global-workflow.git`

Check what you just cloned (by default you will have only the develop branch):

```
> cd global-workflow
> git branch
* develop
```

You now have a cloned copy of the global-workflow git repository. To checkout a branch or tag in your clone:

`git checkout BRANCH_NAME`

Note: Branch must already exist here ^. If it does not you need to make a new branch using the “-b” flag:

`git checkout -b BRANCH_NAME`

The “checkout” command will checkout BRANCH_NAME and switch your clone to that branch. Example:

```
> git checkout my_branch          ← checkout the ‘my_branch’ branch into clone
> git branch
* my_branch                       ← now your clone is the ‘my_branch’ branch
  develop
```

### Components:

Once you have cloned the workflow repository it's time to checkout/clone its components. The components will be checked out under the /sorc folder via a script called checkout.sh. Run the script with no arguments:

```
> cd sorc
> sh checkout.sh
```

Each component cloned via checkout.sh will have a log (checkout-COMPONENT.log). Check the screen output and logs for clone errors.

## 2) Build components

Under the /sorc folder is a script to build all components called build_all.sh. After running checkout.sh run this script to build all components codes:

`sh build_all.sh`

A partial build option is also available via two methods:

a) modify fv3gfs_build.cfg config file to disable/enable particular builds and then rerun build_all.sh

b) run individual build scripts also available in /sorc folder for each component or group of codes

## 3) Link components

At runtime the FV3GFS needs all pieces in place within the main superstructure. To establish this a link script is run to create symlinks from the top level folders down to component files checked out in /sorc folders.

After running the checkout and build scripts run the link script:

`sh link_fv3gfs.sh $RUN_ENVIR $MACHINE`

...where:

* RUN_ENVIR is either "emc" or "nco". The "nco" option is only used by NCO during installation into production. Users should use the "emc" option otherwise.
* MACHINE is the HPC/platform/machine you're on. Options are: dell, cray, hera

Example:

`> sh link_fv3gfs.sh emc hera`

# Prepare initial conditions

There are two types of initial conditions for the FV3GFS:
1. Warm start: these ICs are taken directly from either the FV3GFS in production or an experiment "warmed" up (at least one cycle in).
2. Cold start: any ICs converted to a new resolution or grid (e.g. GSM-GFS -> FV3GFS). These ICs are often prepared by global_chgres (change resolution).

Most users will initiate their experiments with cold start ICs unless running high resolution (C768 deterministic with C384 EnKF) for a date with warm starts available. It is _not recommended_ to run high resolution unless required or as part of final testing.

## Cold starts

If you need to prepare ICs for cycling or free-forecasts, then you can run the following script which will pull GFS-GSM output off HPSS to convert to FV3 ICs (Note: this script is currently only one-way, GFS->FV3, and does not do FV3<->FV3 resolution change conversions). FV3<->FV3 conversion can be done with new global_chgres code (chgres_cube) soon to be available from UFS_UTILS.

`sorc/ufs_utils.fd/ush/fv3gfs_chgres.sh`

This script lives within the UFS_utils repo and is checkout out/linked from sorc/ufs_utils.fd/ush. Use/run from the ufs_utils.fd/ush folder.

#### 1) Open script and change the following settings for your needs:

* jobcard, ACCOUNT and machine (Find the jobcard and machine variable at the top of the script that corresponds to where you wish to run and remove the extra "#"s if needed. Change the ACCOUNT setting to the account you have access to. Make sure the other machine jobcard info is double commented out "##".)
* PSLOT (your experiment name)
* CDATE (your experiment start date)
* CDUMP (gdas = cycled with EnKF, gfs = free-forecast only)
* CASE_HIGH (deterministic resolution)
* CASE_ENKF (EnKF ensemble resolution)
* PTMP (where your ICs will end up)

#### 2) Run the script:

Hera (SLURM):

`> sbatch fv3gfs_chgres.sh`

WCOSS-Dell & WCOSS-Cray:

`> cat fv3gfs_chgres.sh | bsub`

You will end up with ICs in $PTMP/$PSLOT in the structure expected for your COMROT, so recommend setting $PTMP/$PSLOT to what you will use for your experiment so you’re ready to go when it’s done and your EXPDIR is set up.

## Warm starts (from production)

The FV3GFS v15 was implemented into production on June 12th, 2019 at 12z. The FV3GFS was spun up ahead of that cycle and thus production output for the system is available from the 00z cycle (2019061200) and later. Production output tarballs from the prior GFS v14 system are located in the same location on HPSS but have "hps" in the name to represent that it was run on the Cray, where as the FV3GFS now runs in production on the Dell and has "dell1" in the tarball name.

See production output in the following location on HPSS:

`/NCEPPROD/hpssprod/runhistory/rhYYYY/YYYYMM/YYYYMMDD`

Example location:

`/NCEPPROD/hpssprod/runhistory/rh2019/201907/20190704`

Example listing for 2019070400 production tarballs:

```
[Kate.Friedman@m72a2 ~]$ hpsstar dir /NCEPPROD/hpssprod/runhistory/rh2019/201907/20190704 | grep gfs | grep 20190704_00
[connecting to hpsscore1.fairmont.rdhpcs.noaa.gov/1217]
******************************************************************
*   Welcome to the NESCC High Performance Storage System         *
*                                                                *
*   Current HPSS version: 7.4.3 Patch 2                          *
*                                                                *
*                                                                *
*           Please Submit Helpdesk Request to                    *
*              rdhpcs.hpss.help@noaa.gov                         *
*                                                                *
*  Announcements:                                                *
******************************************************************
Username: Kate.Friedman  UID: 2391  Acct: 2391(2391) Copies: 1 Firewall: off [hsi.5.0.2.p5 Thu Apr 26 13:19:38 UTC 2018]
/NCEPPROD/hpssprod/runhistory/rh2019/201907:
drwxr-xr-x    2 nwprod    prod           12800 Jul 10 07:39 20190704
[connecting to hpsscore1.fairmont.rdhpcs.noaa.gov/1217]
-rw-r-----    1 nwprod    rstprod  24201632768 Jul  6 10:39 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas.tar
-rw-r--r--    1 nwprod    prod           11040 Jul  6 10:39 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas.tar.idx
-rw-r-----    1 nwprod    rstprod  104316883456 Jul  6 15:20 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp1.tar
-rw-r--r--    1 nwprod    prod          246560 Jul  6 15:20 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp1.tar.idx
-rw-r-----    1 nwprod    rstprod  104316883456 Jul  6 15:39 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp2.tar
-rw-r--r--    1 nwprod    prod          246560 Jul  6 15:39 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp2.tar.idx
-rw-r-----    1 nwprod    rstprod  104316883456 Jul  6 15:57 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp3.tar
-rw-r--r--    1 nwprod    prod          246560 Jul  6 15:57 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp3.tar.idx
-rw-r-----    1 nwprod    rstprod  104316883456 Jul  6 16:17 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp4.tar
-rw-r--r--    1 nwprod    prod          246560 Jul  6 16:17 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp4.tar.idx
-rw-r-----    1 nwprod    rstprod  104316883456 Jul  6 16:38 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp5.tar
-rw-r--r--    1 nwprod    prod          246560 Jul  6 16:38 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp5.tar.idx
-rw-r-----    1 nwprod    rstprod  104316883456 Jul  6 16:58 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp6.tar
-rw-r--r--    1 nwprod    prod          246560 Jul  6 16:58 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp6.tar.idx
-rw-r-----    1 nwprod    rstprod  104316883456 Jul  6 17:17 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp7.tar
-rw-r--r--    1 nwprod    prod          246560 Jul  6 17:17 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp7.tar.idx
-rw-r-----    1 nwprod    rstprod  104316883456 Jul  6 17:36 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp8.tar
-rw-r--r--    1 nwprod    prod          246560 Jul  6 17:36 gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.20190704_00.enkfgdas_restart_grp8.tar.idx
-rw-r-----    1 nwprod    rstprod   8213389824 Jul  6 04:57 gpfs_dell1_nco_ops_com_gfs_prod_gdas.20190704_00.gdas.tar
-rw-r--r--    1 nwprod    prod          305440 Jul  6 04:57 gpfs_dell1_nco_ops_com_gfs_prod_gdas.20190704_00.gdas.tar.idx
-rw-r--r--    1 nwprod    prod       760274432 Jul  6 04:57 gpfs_dell1_nco_ops_com_gfs_prod_gdas.20190704_00.gdas_flux.tar
-rw-r--r--    1 nwprod    prod            4896 Jul  6 04:57 gpfs_dell1_nco_ops_com_gfs_prod_gdas.20190704_00.gdas_flux.tar.idx
-rw-r--r--    1 nwprod    prod     95334748160 Jul  6 05:22 gpfs_dell1_nco_ops_com_gfs_prod_gdas.20190704_00.gdas_nemsio.tar
-rw-r--r--    1 nwprod    prod            8480 Jul  6 05:22 gpfs_dell1_nco_ops_com_gfs_prod_gdas.20190704_00.gdas_nemsio.tar.idx
-rw-r--r--    1 nwprod    prod      3623646720 Jul  6 04:57 gpfs_dell1_nco_ops_com_gfs_prod_gdas.20190704_00.gdas_pgrb2.tar
-rw-r--r--    1 nwprod    prod           31520 Jul  6 04:57 gpfs_dell1_nco_ops_com_gfs_prod_gdas.20190704_00.gdas_pgrb2.tar.idx
-rw-r-----    1 nwprod    rstprod  40406691840 Jul  6 05:04 gpfs_dell1_nco_ops_com_gfs_prod_gdas.20190704_00.gdas_restart.tar
-rw-r--r--    1 nwprod    prod           26400 Jul  6 05:04 gpfs_dell1_nco_ops_com_gfs_prod_gdas.20190704_00.gdas_restart.tar.idx
-rw-r-----    1 nwprod    rstprod  21489377280 Jul  6 05:26 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs.tar
-rw-r--r--    1 nwprod    prod         2031392 Jul  6 05:26 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs.tar.idx
-rw-r--r--    1 nwprod    prod     46592740864 Jul  6 05:34 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_flux.tar
-rw-r--r--    1 nwprod    prod          214816 Jul  6 05:34 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_flux.tar.idx
-rw-r--r--    1 nwprod    prod     294403269120 Jul  6 07:01 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_nemsioa.tar
-rw-r--r--    1 nwprod    prod           23328 Jul  6 07:01 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_nemsioa.tar.idx
-rw-r--r--    1 nwprod    prod     336908471296 Jul  6 08:05 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_nemsiob.tar
-rw-r--r--    1 nwprod    prod           26912 Jul  6 08:05 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_nemsiob.tar.idx
-rw-r--r--    1 nwprod    prod     63337960960 Jul  6 05:44 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_pgrb2.tar
-rw-r--r--    1 nwprod    prod          400672 Jul  6 05:44 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_pgrb2.tar.idx
-rw-r--r--    1 nwprod    prod     43709473792 Jul  6 05:52 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_pgrb2b.tar
-rw-r--r--    1 nwprod    prod          400160 Jul  6 05:52 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_pgrb2b.tar.idx
-rw-r--r--    1 nwprod    prod     12637940736 Jul  6 05:55 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_restart.tar
-rw-r--r--    1 nwprod    prod            5408 Jul  6 05:55 gpfs_dell1_nco_ops_com_gfs_prod_gfs.20190704_00.gfs_restart.tar.idx
```

The warm starts and other output from production are at C768 deterministic and C384 EnKF. The warm start files must be converted to your desired resolution(s) using global_chgres if you wish to run a different resolution. If you are running a C768/C384 experiment you can use them as is.

#### What files should you pull for starting a new experiment with warm starts from production?

That depends on what mode you want to run...free-forecast or cycled. Whichever mode navigate to the top of your COMROT and pull the entirety of the tarball(s) listed below for your mode. The files within the tarball are already in the $CDUMP.$PDY/$CYC folder format expected by the system.

#### free-forecast

Two tarballs to pull:

File #1 (for starting cycle SDATE):
```
/NCEPPROD/hpssprod/runhistory/rhYYYY/YYYYMM/YYYYMMDD/gpfs_dell1_nco_ops_com_gfs_prod_gfs.YYYYMMDD_CC.gfs_restart.tar
```

File #2 (for prior cycle GDATE=SDATE-06):

```
/NCEPPROD/hpssprod/runhistory/rhYYYY/YYYYMM/YYYYMMDD/gpfs_dell1_nco_ops_com_gfs_prod_gdas.YYYYMMDD_CC.gdas_restart.tar
```

#### cycled

Nine tarballs to pull (all for SDATE):

HPSS path: NCEPPROD/hpssprod/runhistory/rhYYYY/YYYYMM/YYYYMMDD/

Tarballs:

```
gpfs_dell1_nco_ops_com_gfs_prod_gdas.YYYYMMDD_CC.gdas_restart.tar
gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.YYYYMMDD_CC.enkfgdas_restart_grp1.tar
gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.YYYYMMDD_CC.enkfgdas_restart_grp2.tar
gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.YYYYMMDD_CC.enkfgdas_restart_grp3.tar
gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.YYYYMMDD_CC.enkfgdas_restart_grp4.tar
gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.YYYYMMDD_CC.enkfgdas_restart_grp5.tar
gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.YYYYMMDD_CC.enkfgdas_restart_grp6.tar
gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.YYYYMMDD_CC.enkfgdas_restart_grp7.tar
gpfs_dell1_nco_ops_com_gfs_prod_enkfgdas.YYYYMMDD_CC.enkfgdas_restart_grp8.tar
```

## Warm starts (from pre-production parallels)

Recent pre-implementation parallel series was for GFS v15 (Q2FY19):

* **What resolution are warm-starts available for?** Warm-start ICs are saved at the resolution the model was run at (C768/C384) and can only be used to run at the same resolution combination. If you need to run a different resolution you will need to make your own cold-start ICs. See cold start section above.
* **What dates have warm-start files saved?** Unfortunately the frequency changed enough during the runs that it’s not easy to provide a definitive list easily.
* **What files?** All warm-starts are saved in separate tarballs which include “restart” in the name. You need to pull the entirety of each tarball, all files included in the restart tarballs are needed.
* **Where are these tarballs?** See below for the location on HPSS for each Q2FY19 pre-implementation parallel.
* **What tarballs do I need to grab for my experiment?** Tarballs from two cycles are required. The tarballs are listed below, where $CDATE is your starting cycle and $GDATE is one cycle prior.
  * Free-forecast:
    * ../$CDATE/gfs_restarta.tar
    * ../$GDATE/gdas_restartb.tar
  * Cycled w/EnKF:
    * ../$CDATE/gdas_restarta.tar
    * ../$CDATE/enkf.gdas_restarta_grp##.tar (where ## is 01 through 08)
    * ../$GDATE/gdas_restartb.tar
    * ../$GDATE/enkf.gdas_restartb_grp##.tar (where ## is 01 through 08)
* **Where do I put the warm-start initial conditions?** Extraction should occur right inside your COMROT. You may need to rename the enkf folder (enkf.gdas.$PDY -> enkfgdas.$PDY).

| Time Period | Parallel Name | Archive Location on HPSS |
| ------------|:--------------|-------------------------:|
| Real-time (05/25/2018 ~ 06/12/2019) | prfv3rt1 | /NCEPDEV/emc-global/5year/emc.glopara/WCOSS_C/Q2FY19/prfv3rt1 |
| 2017/2018 Winter/Spring (11/25/2017 ~ 05/31/2018) | fv3q2fy19retro1 | /NCEPDEV/emc-global/5year/Fanglin.Yang/WCOSS_DELL_P3/Q2FY19/fv3q2fy19retro1 |
| 2017 Summer/Fall Part 1 (05/25//2017 ~ 08/31/2017) | fv3q2fy19retro2 | /NCEPDEV/emc-global/5year/emc.glopara/WCOSS_C/Q2FY19/fv3q2fy19retro2 |
| 2017 Summer/Fall Part 2 (08/02//2017 ~ 11/30/2017) | fv3q2fy19retro2 | /NCEPDEV/emc-global/5year/Fanglin.Yang/WCOSS_DELL_P3/Q2FY19/fv3q2fy19retro2 |
| 2016/2017 Winter/Spring (11/25/2016 ~ 05/31/2017) | fv3q2fy19retro3 | /NCEPDEV/emc-global/5year/Fanglin.Yang/WCOSS_DELL_P3/Q2FY19/fv3q2fy19retro3 |
| 2016 Summer/Fall Part 1 (5/22/2016 ~ 08/25/2016) | fv3q2fy19retro4 | /NCEPDEV/emc-global/5year/emc.glopara/WCOSS_C/Q2FY19/fv3q2fy19retro4 |
| 2016 Summer/Fall Part 2 (08/17//2016 ~ 11/30/2016) | fv3q2fy19retro4 | /NCEPDEV/emc-global/5year/emc.glopara/WCOSS_DELL_P3/Q2FY19/fv3q2fy19retro4 |
| 2015/2016 Winter/Spring (11/25/2015 ~ 05/31/2016) | fv3q2fy19retro5 | /NCEPDEV/emc-global/5year/emc.glopara/WCOSS_DELL_P3/Q2FY19/fv3q2fy19retro5 |
| 2015 Summer/Fall (5/03/2015 ~ 11/30/2015) | fv3q2fy19retro6 | /NCEPDEV/emc-global/5year/emc.glopara/WCOSS_DELL_P3/Q2FY19/fv3q2fy19retro6|