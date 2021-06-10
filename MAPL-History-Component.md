# Overview
The History component in the MAPL library is one of several specialized components provided by the library. History exists to write diagnostic data from the export state of a gridded component in a MAPL hierarchy. **Note, History does not handle the checkpointing of the component states for subsequent use as restarts. That is a separate code from History.**

# Input file specification
The History resource file uses the ESMF config format. The structure is built around the concept of a collection, where a collection is a set of fields that will be written to a common file stream and processed for output with the same options. The basic History resource file consists of three sections and some option keywords that apply to the output as a whole.

## Collection List
The collection list specifies which collections to write. Even if the collection is defined in the rc file, unless it is here, it will not be written. The collection list is specified as follows:
```
Collections: 'collection_a'
             'collection_b'
::
```
## Grid Labels
The grid label section provides a list of grid definitions that may be referred to in collections. These definitions define the output grid for the collection if user wants the output regridded to a different grid than the native grid the requested field is defined on. Currently this supports Lat-Lon and Cubed-Sphere grids. Each grid has the form of grid_name.option where the grid_name is what is referred to in the collection. Here is an example Lat-Lon definitions. The user specifies the longitudinal (IM_WORLD) size, the latitudinal (JM_WORLD) size, the pole (options PC or PE for pole edge and pole center), and the dateline options (DE or DC for dateline edge and dateline center).
```
PC96x49-DC.GRID_TYPE: LatLon
PC96x49-DC.IM_WORLD: 96
PC96x49-DC.JM_WORLD: 49
PC96x49-DC.POLE: PC
PC96x49-DC.DATELINE: DC
PC96x49-DC.LM: 72
```
Here is an example Cubed-Sphere grid:

## Collections
```
coll_name.template:
coll_name.archive:
coll_name.format:
coll_name.frequency:
coll_name.duration:
coll_name.grid_label:
coll_name.vscale:
coll_name.vunit:
coll_name.vvars:
coll_name.levels:
coll_name.ref_time:
coll_name.end_date:
coll_name.end_time:
coll_name.regrid_name:
coll_name.regrid_exch:
coll_name.fields:
```