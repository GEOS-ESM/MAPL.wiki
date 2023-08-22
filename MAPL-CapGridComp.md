# Introduction
The MAPL CapGridComp is a special component in a MAPL hierarchy provided for the convenience of users. It provides two main functions.
- Provide a place "hang" the root component of the MAPL hierarchy off of, as well as drive two service components, MAPL_HISTORY and MAPL_EXTDATA
- Control overall time stepping and clock for the MAPL hierachy.
# CAP.rc File
The CapGridComp is driven by a file named `CAP.rc`. Here is an example showing the options:
```
ROOT_NAME: GCM
ROOT_CF: AGCM.rc
HIST_CF: HISTORY.rc

BEG_DATE:     18910301 000000
END_DATE:     29990302 210000
JOB_SGMT:     00000000 010000
NUM_SGMT:     1
HEARTBEAT_DT:       450

USE_SHMEM: 0
USE_EXTDATA2G: .TRUE.

MAPL_ENABLE_TIMERS: YES
MAPL_ENABLE_MEMUTILS: NO
PRINTSPEC: 0  # (0: OFF, 1: IMPORT & EXPORT, 2: IMPORT, 3: EXPORT)
```


# cap_restart file
The cap_restart file controls the start time of the model. If this file is not provided, the BEG_DATE from the CAP.rc file is used. The file consists of a single line with two integers that have been packed with the date as follows:

YYYYMMDD HHMMSS

for example to start on November 6th, 2020 at 21Z you would set the cap_restart to:
```
20001106 210000
```