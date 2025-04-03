# Introduction
Start at version `x.y.z` of MAPL ExtData will support vertical regridding of inputs in very specific cases. The details of this will be described in detail in this wiki page. Note that I will make several references to the CF conventions. Here are the relevant links:

[Vertical Coordinates](https://cfconventions.org/Data/cf-conventions/cf-conventions-1.12/cf-conventions.html#vertical-coordinate)

[Hybrid Sigma Levels](https://cfconventions.org/Data/cf-conventions/cf-conventions-1.12/cf-conventions.html#_atmosphere_hybrid_sigma_pressure_coordinate)

[Cell Boundaries for Hybrid Sigma Levels](https://cfconventions.org/Data/cf-conventions/cf-conventions-1.12/cf-conventions.html#boundaries-and-formula-terms)
# Supported Use Cases
The first implementation supports regridding from one set of GEOS hybrid sigma levels (as defined in the input files) to another set of hybrid sigma levels (as defined by the model). 

In addition this is only supported for quantities in the following units `mol mol-1`, `kg kg-1`, and `kg m-2`. In addition all these can be be per second, I.E. `kg m-2 s-1` or `mol mol-1 s-1`. Note that the input files and the units in the GEOS fields being delivered to ExtData must agree.

# Prerequisites
In order to enable vertical regridding, several conditions must be true.

## ExtData Must Import PLE and Q
To regrid in the vertical ExtData needs the 3D edge pressures imported from dynamics. In addition volume mixing regridding requires the specific humidity from the moist component. To do this add the following to the `CAP.rc`, **NOTE, NO SPACES BEFORE OR AFTER THE COMMA**:
```
EXTDATA_IMPORTS:
PLE,DYN
QV,MOIST
::
```

## Enable Vertical Regridding
Next for each rule that you want to enable vertical regridding in you must add this to the rule:
```
enable_vertical_regrid: true
```

## Files Must Have Proper Format
This is just that. The files must follow the conventions that will be laid out in the next section

# File Format for Vertical Regridding
Note this is my best attempt to interpret the CF conventions. If this is too cumbersome it is not too late to change. Here is an example file.

## Where can I find AK and BK?
Unfortunately these are hard coded in source code although I am working on a script to extract them from the source code and put them in a yaml file. The hard coded AK and BK's are in this [file](https://github.com/GEOS-ESM/GMAO_Shared/blob/v2.0.0/GMAO_hermes/m_set_eta.F90).

I also have extract a few sets here on Discover that are in a yaml file that is here: `/discover/nobackup/bmauer/akbk_file`.


