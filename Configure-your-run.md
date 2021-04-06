The global-workflow configs contain default settings that match operations. Users wishing to run with different settings should adjust their $EXPDIR configs and then rerun the setup_workflow[_fcstonly].py script. Some configuration settings/switches change the workflow/xml ("Adjusts XML" column value is "YES").

| Switch | What | Default | Adjusts XML | Details |
| ---------|-----|-------|-----|:-------:|
| RUN_CCPP | Run CCPP | NO | NO | [Click for further instructions on running CCPP](https://docs.google.com/document/d/13cyw96UJGcb6-grhBVaq8lONo6ARDGhS3BZQUbmuEmM/edit)|
| DO_BUFRSND | Run job to produce BUFR sounding products | NO | YES | downstream processing |
| DO_GEMPAK | Run job to produce GEMPAK products | NO | YES | downstream processing, ops only |
| DO_AWIPS | Run jobs to produce AWIPS products | NO | YES | downstream processing, ops only |
| WAFSF | Run jobs to produce WAFS products | NO | YES | downstream processing, ops only |