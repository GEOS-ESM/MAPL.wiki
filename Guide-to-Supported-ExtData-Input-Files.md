# Introduction
This will be a guide on what ExtData expects to have in its files for inputs. Note that since the History component uses the same IO layer, this is also describes what sort of files you will get from History.

# Horizontal Dimensions and Metadata
The the horizontal dimensions and any associated metadata variable depend on the grid type. There are generally 3 grid types we currently support.
## Lat-lon
The file must have 2 dimensions, name lon and lat and two coordinate variables of the same name.
```
dimensions:
        lon = 180 ;
        lat = 91 ;
variables:
        double lon(lon) ;
                lon:long_name = "longitude" ;
                lon:units = "degrees_east" ;
        double lat(lat) ;
                lat:long_name = "latitude" ;
                lat:units = "degrees_north" ;
```

## Cubed-sphere

## Tripolar

# Vertical Dimension

# Time Dimension

# Rules for Variables
Each variable, that is something that is not part of the horizontal grid or vertical level metadata and variables specific for those must conform to the following
- Every variable must depend on the dimensions in this order: horizontal dimensions, vertical dimension (optional), time
- Note that only the vertical dimension is optional. All variables must depend on any dimensions associated with the horizontal and time. Time is not optional, if your dataset doesn't depend on time, just add it anyway. If not, ExtData is not reading it.
- Each variable must have a units attribute and a long_name attribute.