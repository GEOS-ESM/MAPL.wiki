# Lat-Lon
```
imensions:
        lon = 180 ;
        lat = 91 ;
        lev = 72 ;
        time = UNLIMITED ; // (1 currently)
variables:
        double lon(lon) ;
                lon:long_name = "longitude" ;
                lon:units = "degrees_east" ;
        double lat(lat) ;
                lat:long_name = "latitude" ;
                lat:units = "degrees_north" ;
        double lev(lev) ;
                lev:long_name = "vertical level" ;
                lev:units = "layer" ;
                lev:positive = "down" ;
                lev:coordinate = "eta" ;
                lev:standard_name = "model_layers" ;
        int time(time) ;
                time:long_name = "time" ;
                time:units = "minutes since 2000-04-15 00:00:00" ;
                time:time_increment = 60000 ;
                time:begin_date = 20000415 ;
```

# Cubed-Sphere

# Tripolar

# Generic XY grid

# Level Metadata (common across all grid formats)

# Time Metadata (common across all grid formats)