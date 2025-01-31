# Introduction:

# Getting Before/After Restarts
Add the following flags to the `AGCM.rc` that says capture the before and after state of a component at this time.
```
COMPONENT_TO_RECORD: GWD
TEST_FRAMEWORK: .true.
TARGET_TIME: '2000-04-14 21:30:00'
MAPL_GridCapture: .true.
```
This will produce a set of files that look like this whose names should be obvious:
```
GWD_import_before_runPhase1
GWD_export_before_runPhase1
GWD_internal_before_runPhase1
GWD_import_after_runPhase1
GWD_export_after_runPhase1
GWD_internal_after_runPhase1
```
# Running the Component Standalone with Driver
We have an executable in MAPL, `Comp_Testing_Driver.x` that is meant to run a single component for a single step. You can use the checkpoints from the previous step, and get the before/after from the driver. One prerequisite is that the component must be a shared object library. To turn a component into a shared object library append the `esma_add_library` line in the `CMakeLists.txt` file like with the `TYPE SHARED` if not there. Here is an example for GWD:
```
esma_add_library (${this} SRCS ${srcs} DEPENDENCIES GEOS_Shared MAPL ESMF::ESMF NetCDF::NetCDF_Fortran TYPE SHARED)
```