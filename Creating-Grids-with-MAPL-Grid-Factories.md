# From an ESMF config file
An ESMF config object can be passed into the a grid factory to create a factory for an ESFM grid. Currently a Lat-Lon, Tripolar, and Cubed-Sphere grids are supported. The general format in the file is as follows:
```
grid_identifier.option1
grid_identifier.option2
.
.
.
```