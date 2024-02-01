# Topics that needs a talk/yet to be pinned down syntactically
- field splitting, define behavior and syntax, (sidebar, do we allow crazy things like arithmetic on split fields etc. someone asked...)
- make a decision where to put the start/stop collection time
- duration, think we have an idea, see end of page
- vertical grid and vertical regridding specification
- do we need "monthly" keyword or does that go away, i.e. if the frequency is 1 month things just work...
- regex
- level selection, is that just a variant of "vertical" regridding? Does this belong elsewhere? Because you could do this on a dimension that has nothing to do with the special "vertical" ungridded dimension, it could be just subsetting ANY ungridded dimension
- tile regridding (currently supported in History but messy), maybe we just assume "ESMF" will make any sort of special handling this unnecessary...
- expand output limitations mixed/center edge, 4-D variables i.e. vertical + ungridded dimension

# Proposed Format
For reference, all keywords in old history collection can be found [here.](https://github.com/GEOS-ESM/MAPL/wiki/MAPL-History-Component#24-collections)

# Global Metadata
``` 
version: 2
allow_overwrite: false.
experiment:
  id: MAPL-v3
  source: GEOSgcm-v10.22.0
  description:  >
    long string across
    many lines"
```

# Turn collections on or off
- **Note the DAS needs the ability to turn off mid run**, see end datetime in time handling section, but maybe it should go here, i.e. whether a collection is active has the time constrains here? 
```
active_collections:
  - geosgcm_prog
  - geosgcm_surf
```

If the stop time or start time if you want it to turn on later in the run were embedded here, what would that even look like, like the values of the list could either be a scalar or a map?
```
active_collections:
  # this one has no constraints, on all the time
  - geosgcm_tend
  # as an time interval give 2 iso times, but what if we want this to be open ended?
  - geosgcm_prog: [2004-01-10T09:00:00, 2004-01-11T03:00:00]
  # as separate start/end, if one or the other is not provided assume open
  - geosgcm_surf: {end_time: 2004-01-10T09:00:00}
  - geosgcm_turb: {start_time: 20004-01-01T9:00:00}
```

# Horizontal and Vertical Grid Definitions
- What about things like selecting certain levels for output?

```
geoms:
  geom_1: &geom_1
    class: latlon
    im: 360
    jm: 180
    pole: PE
    dateline: DE
  geom_2: &geom_2
    class: swath
  geom_3: &geom_3
    class: trajectory
  geom_4: &geom_4
    class: station
  geom_5: &geom_5 
    class: cubed-sphere

# This is just copying what is in the old collection...
vertical_grids:
  pressure-levels: &pressure-levels 
    ref_var: DYN.PLE
    function: log
    levels: [1000, 975, 950, 925, 900, 875, 850, 825, 800, 775, 750, 725, 700, 650, 600, 550, 500, 450, 400, 350, 300, 250, 200, 150, 100, 70, 50, 40, 30, 20, 10, 7, 5, 4, 3, 2, 1, 0.7, 0.5, 0.4, 0.3, 0.2, 0.1, 0.07, 0.05, 0.04, 0.03, 0.02]
    unit: hPA # What if this doesn't match variable, MAPL2 had a conversion factor you could add
```

# Time Handling specification

```
time_specs:
  # instantaneous example on heartbeat
  hearbeat: &heartbeat
    # if frequency heartbeat, ref time can be omitted
    mode: instantaneous # instantaneous (default), average, min, max
    frequency: heartbeat # not default! dt of clock passed in...
  # time averaged output every 6 hours
  daily_avg21: &daily_avg21
    mode: time-averaged 
    frequency: P6H # default is timestep of clock passed in (heartbeat)
    ref_time: 21H # if frequency not heartbeat, must specify reference time
  # if we put the start/stop time of here rather than in active collections
  das_forecast: &das_forecast
    mode: instantaneous
    frequency: P3H
    ref_time: 21H
    end_datetime: 2000-04-15T03:00:00
    start_datetime: 2000-04014T21:00:00 # if not present, should default to initial model/clock time
  monthly: &monthly
    mode: time-averaged 
    frequency: P1M
    ref_time:    0Z
    # do we need more

```

# Variable sets
```
variable_sets:
  dyn:
    ...
  rad:
```

# Collection Definition
```
collections:
  geosgcm_prog:
    geom: *geom_1
    vertical_grid: *pressure_levels
    time_spec: *daily_avg21
    template: %e.%c.%y4%m2%d2_%h2%n2z.nc4
    # anything after this would have sensible defaults
    archive: %c/Y%y4 # do we need this?
    compression_level: 1
    bit_shave: 12
    file_format: netcdf # default, will we even support another?
    regrid_method: conservative # default bilinear
    chunking: [180,90,1,1]
    # The idea here is that the delimiter is how you separate the component/field
    delimiter = '.'
    fields:
      # basic single field output
      - {name: AGCM.PHIS, alias: phis, regrid_method: vote,  vertical_method: ..., time_regrid: min/max/mean, units: 'ft', chunking: [90,45,1,1] }
      - AGCM.PHIS     #  Gocart has . in name..., sigh

      # debate if we should allow both or only 1 or the other if no alias desired
      - AGCM.PHIS
      - [AGCM.PHIS]

      # two different ways to expression the item and alias
      - [AGCM.PHIS, phis]
      - {name: AGCM.PHIS, alias: phis} 

      # you many want to import a field into the component grid comp
      # for use in expression later, but not actually write to file
      - {name: DU.x, exclude: true, units: feet]

      # vector, then vector with alias
      - DYN.agrid_wind
      - [DYN.agrid_wind, [u,v]]
      - {name: DYN.agrid_wind, alias: [u,v]}

      # expressions
      - {expr: DU.x + SU.y, alias: weird}
      # if items in expression are a vector, must specify which component      
      - {expr: sqrt(DYN.uv[1]**2+dyn.uv[2]**2), alias: wind_speed} 

      
      # bundles, make the delimiter a general "diving"
      # From PHYSICS component, get MTRI bundle, from MTRI bundle get NI::NO3an1M
      - PHYSICS.MTRI.NI::NO3an1M
      - [PHYSICS.MTRI.NI::NO3an1IM, NISV]
      - {name: PHYSICS.NI::NO3an1IM, alias: NISV}
       
```

# File duration musings
## Duration in current History, **IT IS A MESS AND BASICALLY BROKEN IN CASES!**
In the current History, the "default" is that every time you write it writes to the file defined by the template. Of course if you have specified a frequency say of an hour and the template is %y4%m2%d2 you get an error, since it tries to create the file every hour and it already exists, if you allow clobbering, you just overwrite the file every hour...

But the user could also specify a "duration". The idea being your write this long to a file before writing to a new one. 

**BUT the user can shoot themselves in the foot in that you can define a conflicting duration and template where the template you provided negates your intent of duration. You could say I want a 24 hour duration, but if you give a template that is %y4 you will keep writing to the same file (if you allowed clobbering), overwriting the time, defeating the entire purpose of the duration. Even with what seem like sensible duration/template/frequency settings, you get nonsense sequences of files! It's just a mess, we need to start fresh in new History**.

## Proposed Idea From Todays Meeting
Let's just the frequency, ref_time, and the file template to decide how many time slices to in the file and leave it at that. In other words at any given time you evaluate the template. Then you can determine from the frequency and reference time, how many time slices would have already gone in this file (if any). Or another way to put it, how many units of the output frequency do you have to go back before it's not the same file.
