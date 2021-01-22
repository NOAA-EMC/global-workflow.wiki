This section discusses HPC environmental settings recommended for successful runs of the FV3GFS, as well as contact information in case you need assistance from a particular HPC helpdesk.

## HPC helpdesks

* WCOSS: wcoss-helpdesk@noaa.gov   (cc: George.Liu if you need your account unlocked)
* Hera: rdhpcs.hera.help@noaa.gov
* Orion:  rdhpcs.orion.help@noaa.gov
* HPSS: rdhpcs.hpss.help@noaa.gov
* Gaea: oar.gfdl.help@noaa.gov

## Restricted data access

The GFS system ingests dump data files that contain global observation data. A number of these dump files contain restricted data which means those files come with an extra level of permissions called restricted or ‘rstprod’. Users who wish to run cycled GFS experiments, which both utilizes restricted observation data and produces output containing restricted data, will need to gain rstprod group access.

To request rstprod access, do either a and/or b below:

a) If you need restricted data access on WCOSS, fill out form here:

https://www.nco.ncep.noaa.gov/sib/restricted_data/restricted_data_sib/

b) If you need restricted data access on RDHPCS systems: go to the AIM system, click on "Request new access to a project", select the rstprod project, provide justification for needed access, and submit the request:

https://aim.rdhpcs.noaa.gov/

## WCOSS-Cray Git settings

Git version: make sure to use Git v2.18.0:

`$ module load git/2.18.0`

For proper display of Git command output (e.g. git branch and git diff) type the following once on both machines:

`$ git config --global core.pager 'less -FRX'`

For the manage_externals utility functioning:

* Error: `fatal: ssh variant 'simple' does not support setting port`
* Fix: `$ git config --global ssh.variant ssh`

## Hera settings

Stacksize to avoid UPP/EMC_post hang

The UPP on Hera needs an unlimited stacksize. If your post jobs hang check the following setting is in your appropriate .*rc file:

csh:

`limit stacksize unlimited`

sh/bash/ksh:

`ulimit -S -s unlimited`

## Forecast hangs due to issue with ssh-keys

Did you generate your ssh-keys with a passphrase? If so, remake them without one. To test this try ssh-ing to a different login node; you should be able to without being prompted for your passphrase.

Is your public key in the authorized_keys file? If not, add it:

`cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`

See [page 2 of this document](https://docs.google.com/document/d/1zYCHRYoWnpYZoPatsz-uEce-_e8DoqsK9HIE3o7nvXE/edit?ts=5a00a62c)
 for more details (particularly step 5).