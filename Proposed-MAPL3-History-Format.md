# Topics that needs a talk/yet to be pinned down syntactically
- field splitting, define behavior and syntax, (sidebar, do we allow crazy things like arithmetic on split fields etc. someone asked...). Could we make field splitting just a use case of subsetting?
- ~~Does template and only template define what goes in file, no duration in other words~~
- Do we make time index consistent for "missing" times that weren't written based on the template and application starting time (**current History we do not**), i.e if the template is a something_%y4%m2%d2.nc4, instantaneous output, we have a frequency of 6 hours relative to 21z, and we start the application at 18z, and the first time is written is 21z do we write to time index 4 or 1 and is the start time of the file 3z or 21z, as there are "naturally" 4 times per file starting at 3z, but for this first time the file didn't exist it really is the first time we write to the file? **Once again in the old History we would write to time index 1, with a start time of 21z.** The question is do we want to enforce consistency across ALL files, even if it means some files have time slices that are all missing?
- if we do allow a start time index of not 1, (even if first time written), does this work with unlimited time dimension
- ~~chunking, another per-collection with override power in each variable?~~
- ~~for that matter, deflate, bit shaving, global to collection, overridable per variable?~~
- make a decision where to put the start/stop collection time
- vertical grid and vertical regridding specification
- regex
- level selection, is that just a variant of "vertical" regridding? Does this belong elsewhere? Because you could do this on a dimension that has nothing to do with the special "vertical" ungridded dimension, it could be just subsetting ANY ungridded dimension
- Variable sets, do we even need this?
- do we expand output limitations mixed/center edge, 4-D variables i.e. vertical + ungridded dimension, not a syntax question per-se but something we should decide on for initial implementation
- tile regridding (assume ESMF will have this done so don't have to worry about it like we do now in History so nothing to actually do syntax wise?)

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

synoptic_start: &synoptic_start 2000-04014T21:00:00
synoptic_end: &synoptic_end 2000-04-15T03:00:00

# Time Handling specification
```
time_specs:
  # all times in ISO times
  # all frequencies in ISO durations
  # instantaneous relative to reference time
  six_hourly: %six_hourly
    mode: instantaneous
    frequency: P6H # ISO duration
    ref_time: T21H  # ISO time with no date
    start_datetime: *synoptic_time # optional, default is start of calender
    end_datetime: *synoptic_end # optional, default is end of universe
  # instantaneous example on heartbeat
  hearbeat: &heartbeat
    # if frequency heartbeat, ref time is disallowed
    mode: instantaneous # instantaneous (default), time-averaged, min, max
    frequency: heartbeat # not default! dt of clock passed in...
  # time averaged output every 6 hours
  sixh_avg21: &sixh_avg21
    mode: time-averaged
    frequency: P6H # default is dt of clock passed in (heartbeat)
    ref_time: 21H # if frequency not heartbeat, must specify reference time
  # ref_time disallowed because frequency is a non-constant duration
  # natural ref_time is clearly beginning of month
  monthly: &monthly
    mode: time-averaged 
    frequency: P1M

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
    file_format: netcdf # default, will we even support another?
    # the following can be overridden per-entry in the fields
    compression_level: 1 # default 0
    bit_shave: 12 # default no bit shaving, all kept
    regrid_method: conservative # default bilinear
    chunking: [180,90,1,1]
    # The idea here is that the delimiter is how you separate the component/field
    delimiter = '.'
    fields:
      # basic single field output
      - {name: AGCM.PHIS, alias: phis, regrid_method: vote,  vertical_method: ..., time_regrid: min/max/mean, units: 'ft', chunking: [90, 45, 1, 1] }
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
      - [DYN.agrid_wind, [u, v]]
      - {name: DYN.agrid_wind, alias: [u, v]}

      # expressions
      - {expr: DU.x + SU.y, alias: weird}
      # if items in expression are a vector, must specify which component      
      - {expr: sqrt(DYN.agrid_wind[1]**2+dyn.agrid_wind[2]**2), alias: wind_speed} 
      # or "dive" into vector like any other container?
      - {expr: sqrt(DYN.agrid_wind.u**2+dyn.agrid_wind.v**2), alias: wind_speed} 

      
      # bundles, make the delimiter a general "diving"
      # From PHYSICS component, get MTRI bundle, from MTRI bundle get NI::NO3an1M
      - PHYSICS.MTRI.NI::NO3an1M
      - [PHYSICS.MTRI.NI::NO3an1IM, NISV]
      - {name: PHYSICS.NI::NO3an1IM, alias: NISV}

      # example of override collection defaults for an entry
      - {name: AGCM.PHIS, alias: phis, chunking: [90,90,1], compression_level: 2, bit_shave: 14, regrid_method: bilinear} 

       
```

# File duration musings
## Old History
Old history has the "duration" keyword for collection but very problematic.  One option just do ditch it as described below.

## Proposed Idea From Todays Meeting
Let's have no duration keyword at all. Just use the frequency, ref_time, and the file template to decide how many time slices to in the file and leave it at that. In other words at any given time you evaluate the template. Then you can determine from the frequency and reference time, how many time slices would have already gone in this file (if any). Or another way to put it, how many units of the output frequency do you have to go back before it's not the same file. If this 1, its time index 1, if this is 2, then you are now writing time index 2 (and the file had better exist already!)
