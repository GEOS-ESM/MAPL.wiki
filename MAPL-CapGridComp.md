# Introduction

# CAP.rc File

# cap_restart file
The cap_restart file controls the start time of the model. If this file is not provided, the BEG_DATE from the CAP.rc file is used. The file consists of a single line with two integers that have been packed with the date as follows:

YYYYMMDD HHMMSS

for example to start on November 6th, 2020 at 21Z you would set the cap_restart to:
```
20001106 210000
```