# Introduction

# Dependencies

MAPL 2.0 has the following dependencies:

* MPI with Fortran interfaces
* ESMF
    * NetCDF
        * HDF
* NetCDF-Fortran
    * NetCDF
      * HDF
* FLAP
* ESMA_cmake
* ecbuild
* gFTL         (support for generic programming)
* gFTL-shared  (common containers)




Testing 
* pFUnit       (Unit testing framework)
    * fArgParse    (command line processing for testing framework)
    * gFTL
    * gFTL-shared

Note 1:  The one dependency that could be eliminated here is FLAP.   It is only used in drivers for MAPL, and not in the unit tests.   We also expect to replace FLAP with fArgParse in the future, which adds no complexity as it is already being used by the testing framework.

Note 2:  We are assuming that MPI is available in the desired computing environment and offer no instructions for building and installing MPI.

## Baselibs All-in-One

To build a needed-libraries-only version of Baselibs, you can do the following:
```
git clone https://github.com/mathomp4/ESMA-Baselibs-MAPL.git Baselibs
cd Baselibs
mkdir build
cd build
cmake ..
make -jN install
```
This will build everything including ESMF (branch: `master`). The system will attempt to autodetect `ESMF_COMPILER` and `ESMF_COMM`, though you can pass them in. The system will also try and create an installation directory parallel to `build` with a name built from `ESMF_COMM` and `ESMF_COMPILER`, though this can be overridden with `-DCMAKE_INSTALL_PREFIX=<path>`.

**Note** The `cmake` step above must be done on a machine with internet access as it downloads/clones the needed libraries. 

## Separate Libraries

### Build and install pFUnit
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

### Build and install HDF
### Build and install netCDF
### Build and install netCDF-F  (Fortran interfaces)
### Build and install ESMF
### Build and install FLAP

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


