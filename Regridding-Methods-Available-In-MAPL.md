# Introduction
MAPL has a regridding class with underlying ESMF regridding capabilities as a base but provides extensions on top of this that can be invoked in a Fortran procedure that uses MAPL. Note all regridding methods respect MAPL_UNDEF and will not include the contributions any source point that is MAPL_UNDEF when computing destination point. History and ExtData both uses these methods internally.

# Using MAPL Regridders in Code

# Specifying Regridding Methods in ExtData and History (in MAPL v2.22.0 and greater)
keyword values for regrid_method key in both a History collection and in an ExtData2G entry:
* `BILINEAR` - ESMF bilinear
* `CONSERVE` - ESMF 1st order conservative
* `VOTE` -  ESMF custom dynamic regridding options on 1st order conservative regridding to implement method that  provide for “voting” (majority of tiles on exchange grid wins). Useful for source data that represents a discrete value, like some sort of region mask.
* `FRACTION` - ESMF custom dynamic regridding options on 1st order conservative regridding to implement method that  provide for “fraction” (what fraction of tiles on exchange grid have a specific value)
* `CONSERVE_2ND` - ESMF 2nd order conservative
* `PATCH` - ESMF 2nd order bilinear
* `CONSERVE_HFLUX` - regrid horizontal fluxes in an exact manner for integral grid resolution ratios. Really should only be used when reading in mass fluxes in ExtData. 
* `BILINEAR_MONOTONIC` - ESMF bilinear + custom dynamic mask to ensure they any destination values that are greater than a source value are renormalized to maximum source value. This normally should not be the case but in the event that all source points are identical or very close numerically there is a chance due to the normal imprecision of floating point math that the destination points could be a few machine epsilon greater than the source points. Use this if such a result would is unacceptable.
* `CONSERVE_MONOTONIC` - ESMF 1st order conserve + the above details the same as the BILINEAR_MONOTONIC
