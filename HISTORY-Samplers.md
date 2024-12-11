# Introduction

Typically, Numerical Weather Prediction (NWP) models generate outputs across a grid system, essentially providing weather information at specific points in space and time.
If we want to obtain data at locations of interest (for instance stations), 
we can use offline techniques such as the _Model Output Statistics (MOS)_ to statistically interpolate the model data to those locations.

`Sampler` is a HISTORY subcomponent that maps gridded model geophysical
variables onto observation locations, be it fixed ground stations, aircraft trajectories or satellite swath.

With `Sampler`, we have the ability to configure the entire HISTORY pipeline to directly generate for any GEOS desired quantity at any static or time dependent location (or group of locations) of interest (stations, moving object trajectory, satellite swath, etc.). 

The ESMF includes robust parallel and scalable functionality for interpolation and
regridding.

# Types of Samplers

## Station Sampler
Is used to produce geophysical variables at a set of time-independent
geospatial coordinates corresponding to fixed ground stations.

## Trajectory Sampler
Is used to produce any geophysical variables at time-dependent geospatial specific points along a defined path or trajectory through the atmosphere
(corresponding to tracks of aircraft, balloons, ships or nadir-viewing
spaceborne assets). 
The goal is to provide a snapshot of atmospheric conditions as an object would experience them while moving through that path.

This component can either be configured with an explicit list of
coordinates (!, ", t), or by specifying a Two-Line Element (TLE) file describing an
orbit, with orbital propagators such as the Simplified General Perturbations-4 (SGP4,
see Vallado et al., 2006) used online for generating a sequence of geospatial locations.


## Swath Sampler 

Are used to produce geophysical at time-dependent geospatial coordinates
corresponding to the two-dimensional swath of an orbiting instrument. Swaths are
typically represented by logically rectangular curvilinear grids that may have higher
or lower resolution than the NR. When the swath has lower resolution than the NR,
conservative regridding will be performed. However, in cases when the observing system
has a much higher resolution than the NR, it maybe more advantageous to use masked
samplers and perform any necessary interpolation offline. 

## Masked Sampler

Are used when the observing system has a much higher resolution than
the NR. In this case, gridded geophysical variables are masked in such a way that values
are preserved at those grid-points that have been visited by the satellite, 
with possibly the addition of a “halo” for aiding off-line interpolation, with all other grid-points receiving
a constant undefined value. These gridded fields can be efficiently output using internal
compression algorithms available with most modern formats (e.g., NetCDF-4, HDF-5),
or alternatively using a sparse storage scheme.