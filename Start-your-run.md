Make sure a rocoto module is loaded:
`
module load rocoto
`

If needed check for available rocoto modules on machine:
`
module avail rocoto
`
or
`
module spider rocoto
`

## Start your run from within your EXPDIR

```
rocotorun -d $PSLOT.db -w $PSLOT.xml
```

The first jobs of your run should now be queued or already running (depending on machine traffic). How exciting!

You'll now have a "logs" folder in both your COMROT and EXPDIR. The EXPDIR log folder contains workflow log files (e.g. rocoto command results) and the COMROT log folder will contain logs for each job (previously known as dayfiles).

## Set up your experiment cron

### HPCs with access to directly edit your crontab files (WCOSS-Cray, Hera, Jet, Orion)

Note: Orion currently only supports cron on Orion-login-1. Cron support for other login nodes is coming in the future.

`
crontab -e
`

or

`
crontab $PSLOT.crontab
`

_(WARNING: "crontab $PSLOT.crontab" command will overwrite existing crontab file on your login node. If running multiple crons recommend editing crontab file with "crontab -e" command._

Check your crontab setting:

`
crontab -l
`

Crontab uses following format:
```
*/5 * * * * /path/to/rocotorun -w /path/to/workflow/definition/file -d /path/to/workflow/database/file
```

### HPCs without access to directly edit your crontab files (WCOSS-Dell)

Go to home cron directory
```
cd ~/cron
```

Open admin provided mycrontab file:
```
vi mycrontab
```

See provided cron example in initial mycrontab file. It is recommended to set up a script to run your rocotorun commands. That script would be what the mycrontab file would run.

```
#20 * * * * test -f /gpfs/dell2/ptmp/User.Name/cron/mycronscript-2.ksh && /gpfs/dell2/ptmp/User.Name/cron/mycronscript-2.ksh 1>/gpfs/dell2/ptmp/User.Name/cron/mycronscript-2.log 2>&1
```

Edit, save, and exit file. New or updated crons will begin the next time the time condition is met.