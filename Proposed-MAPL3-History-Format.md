# Proposed Format
For reference, all keywords in old history collection can be found [here.](https://github.com/GEOS-ESM/MAPL/wiki/MAPL-History-Component#24-collections)

Need to flesh out where these go, in with the time handling section or elsewhere:
- file duration (i.e. multiple time steps per file) and really define what behavior we want, rather than the old History where it evolved haphazardly. **One possibility is that we have no notion of a user defined duration in the sense that we had in the old history, rather we simply really on the file template + frequency to decide what file to put things in. You use whatever the file template evaluates to, if it has data already append to a new time.** This precludes totally arbitrary output periods of for a single file. I see no way to say I have hourly output and I want 6 hours per file from just examining the template + frequency, but then perhaps that's overkill...
- turn on/off collection

Esoteric features?
- level selection?
- field splitting?
- regex?
- tile regridding via locstream until ESMF implements (if ever)

# Global Metadata
``` 
version: 2
experiment:
  id: MAPL-v3
  source: GEOSgcm-v10.22.0
  description:  >
    long string across
    many lines"
```

# Turn collections on or off
- **Note the DAS needs the ability to turn off mid run**, see end datetime in time handling section, but maybe it should go here, i.e. whether a collection is active has the time constrains here? just thinking out loud
```
active_collections:
  - geosgcm_prog
  - geosgcm_surf
```

If the stop time or start time if you want it to turn on later in the run were embedded here, what would that even look like, like the values of the list could either be a scalar or a map?
```
active_collections:
  - geosgcm_prog
  - geosgcm_surf: {end_time: 2004-01-10T09:00:00}
  - geosgcm_turb: {start_time: 20004-01-01T9:00:00}
```

# Horizontal and Vertical Grid Definitions
- Does chunking go here?
- What about things like selecting certain levels for output?

```
horizontal_grids:
  geom_1:
    class: latlon
    im: 48
    jm: 25
    pole: PC
    dateline: DC
  geom_2:
    class: swath
  geom_3:
    class: trajectory
  geom_4:
    class: station
  geom_5:
    class: masked
  geom_6:
    class: cubed-sphere


vertical_grids:
  vert_1:
    ref_var: P
    function: log
    levels: [1000, 975, 950, 925, 900, 875, 850, 825, 800, 775, 750, 725, 700, 650, 600, 550, 500, 450, 400, 350, 300, 250, 200, 150, 100, 70, 50, 40, 30, 20, 10, 7, 5, 4, 3, 2, 1, 0.7, 0.5, 0.4, 0.3, 0.2, 0.1, 0.07, 0.05, 0.04, 0.03, 0.02]
    unit: hPA # What if this doesn't match variable, MAPL2 had a conversion factor you could add
```

# Time Handling specification
- Note that in MAPL2, the "monthly" is a special thing that trigger special checkpointing, but in MAPL3 since the coupler will be smarter, do we need a special "monthly" option or if the frequency is say 1 month, will the couplers be smart enough...
- There's just no overlap with ExtData here, they just have such different requirements and function, the only thing they have in common is they have a notion a frequency, but that's it, so no point in bringing this up anymore.
- The DAS requires the notion of an "end time", i.e. turn off a collection after a certain time, maybe this does not even belong here
- **The old History has this duration idea if you want to have more than 1 time per file, but weird interaction with template, what do we really mean by the duration? For example you could consider the duration how many multiple of the frequency to output**
```
time_specs:
  daily_avg21:
    mode: time-averaged # time-averaged, instantaneous, min, max
    frequency: P24H
    ref_time: 21H
  das_forcast:
    mode: instantaneous # time-averaged, instantaneous, min, max
    frequency: P3H
    ref_time: 21H
    end_datetime: 2000-04-15T03:00:00
    start_datetime: 2000-04014T21:00:00 # if not present, should default to initial model/clock time
  daily_file:
    mode: instantaneous
    frequency: P3H
    ref_time: 0Z
    ref_date: 2000-04-14
    file_duration: P24H # maybe the duration should be an integer i.e. the number of times to right to a file?
    file_ref_time: 0Z #maybe this should be the plain old ref_time?
    file_ref_date: 2000-04-14 # see above comment
  monthly:
    mode: time-averaged # time-averaged, instantaneous
    frequency: P1M
    ref_time:    0Z
    ref_date: .... # what would this be, do we need it

```

# Variable sets
```
variable_sets:
  dyn:
    ...
  rad:
```

# Collection Definition
- Tile to grid, see MAPL2, don't want to forget, I assume the answer will be but in MAPL3 the old tile stuff goes away...
```
collections:
  geosgcm_prog:
    horizontal_grid: geom_1
    vertical_grid: vgrid_1
    time_handling: daily_avg21
    template: %e.%c.%y4%m2%d2_%h2%n2z.nc4
    archive: %c/Y%y4
    compression_level: 1
    bit_shave: 12
    file_format: netcdf # default
    regrid_method: conservative # default bilinear

    delimiter = '.'
    fields:
      - {name: AGCM.PHIS, alias: phis, other: ...}
      - [DYN, [U,V], [u,v]] # vector (with alias)
      - AGCM.PHIS     #  CA.bcEM   "'CA.bcEM' + P"    CA.bcEM + P
      - DYN%SLP # fortranic
      - DYN::SLP # C++ ish but not friendly to YAML
      - DYN.SLP # pythonic
      - DYN~SLP
      - DYN/SLP # problem for expressions (sigh)
      - DYN.%
      - [[DYN::U,DYN::V], [u,v]]
      - DYN.uv
      - [DYN.uv, [uh, vh]]
      - {name: DU.x + SU.y, alias: weird}
      - {name: sqrt(DYN.uv[1]**2+dyn.uv[2]**2), alias: wind_speed} # maybe this is how to do expressions if we are encoding component.item?

  coll_2:
    geom: geom_2
    variables: dyn

```

# File duration musings
Old History has this notion of a file duration but its not clean what we really mean by this.
The whole notion of a file duration gets tricky once the samplers and time-averaging starts interacting with decisions when to write to a new file. **We need to decide what we really want as it is just a mess now in History.**
In other words the idea of the file duration is separate from this like time-averaging, it's just about what goes in what file, when it's time to write, not matter how the data was prepared.
What is if we define a file "spec", (I really don't know what to call this), so the collection doesn't define the template. 
```
file_specs:
   daily_file:
      template: %e.%c.%y4%m2%d2_%h2%n2z.nc4
      file_duration: P24H
      file_reference_time: 0Z
# and then the collection
collections:
  geosgcm_prog:
    horizontal_grid: geom_1
    vertical_grid: vgrid_1
    time_handling: daily_avg21
    file_spec: daily_file
```

**One option would be to dump the notion of any sort of user defined duration. How about this logic. A file writes at the frequency defined. That's it. At any time the template will evaluate to a unique file name. We write to the that file, if the file already has data, so be it. History will probably need to keep track of how many times have been written, mostly for the server as the server needs to know what time slice to write to. This does limit what you can do in that you are limited to what can be expressed in a template. If you want a daily file, then make sure the rightmost token is a %d2. If you say had a frequency of 3 hours and wanted 12 hours in a file, well, no way I can see to do this just by using any sort of template without extra information that could not possibly be encoded in that**