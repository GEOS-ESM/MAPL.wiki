# Overview
MAPL has TWO distinct code paths to WRITE checkpoints. The first is the "classic" path that uses MPI and in theory allows parallelization using parallel NetCDF. The second uses the output server (the same used by History).

MAPL has ONE and only one mode to READ checkpoint files which uses parallel NetCDF. 

# Writing Checkpoints
The first decision when writing checkpoints is which of the two code paths to use. This is controlled by a keyword in the `AGCM.rc` which is `WRITE_RESTART_BY_OSERVER`:
```
# options are YES or NO (default NO)
WRITE_RESTART_BY_OSERVER: YES 
```
There are specify times when you would want to use the server or not which I will go over.
## OServer

## Classic Path
