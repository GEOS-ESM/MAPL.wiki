# Introduction

# Dependencies

MAPL 2.0 has the following dependencies:

* MPI with Fortran interfaces
* ESMF
    * NetCDF
        * HDF
* NetCDF-Fortran
* gFTL         (support for generic programming)
* gFTL-shared  (common containers)

Testing 
* fArgParse    (command line processing for testing framework)
* pFUnit       (Unit testing framework)

Note - we are assuming that MPI is available in the desired computing environment and offer no instructions for building and installing MPI.

## Build and install pFUnit
pFUnit has several of the same dependencies as MAPL and will automatically install:  gFTL, gFTL-shared, and fArgParse.

0. Set environment so that cmake can automatically find compilers and MPI
   ```script
   $ export FC=...
   $ export CC=...
   $ export MPIF90=...
   $ export MPICC=...
   ```
1. Clone pFUnit
    ```script
     $  git@github.com:Goddard-Fortran-Ecosystem/pFUnit.git
    ```
2. Create a build directory
   ```script
      $ mkdir <build-dir>
      $ cd <build-dir>
   ```
3. Choose an install location and configure cmake:
   ```script
   $ cmake -DCMAKE_INSTALL_PREFIX=<install-dir> ../pFUnit
   ```
4. Build and install pFUnit
   ```script
   $ make -j install
   ```

You should now have the following subdirs in ```<install-dir>```:
* PFUNIT-4.0
* GFTL-1.1
* GFTL_SHARED-1.0
* FARGPARSE-0.9

(Note that the version numbers here may be out of date.)

## Build and install HDF
## Build and install netCDF
## Build and install netCDF-F  (Fortran interfaces)
## Build and install ESMF


# Building and testing MAPL

1. Clone MAPL
    ```script
    $ git clone git@github.com:GEOS-ESM/MAPL.git
    ```
2. Create a build directory
   ```script
   $ mkdir <build-dir>
   $ cd <build-dir>
   ```
3. Configure cmake
   ```script
   $ cmake -DCMAKE_PREFIX_PATH=<install-dir> -DESMF= -DNETCDF=
   ```
4. Build and run unit tests
   ```script
   $ make -j 
   $ make -j tests
   $ ctest -V


