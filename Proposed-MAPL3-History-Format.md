# Topics for next discussion
- duration, think we have an idea, see end of page
- vertical grid specification
- where does chunking go, with collection or per variable?
- do we need "monthly" keyword or does that go away, i.e. if the frequency is 1 month things just work...
- regex
- field splitting
- level selection,is that just a variant of "vertical" regridding? Does this belong elsewhere? Because you could do this on a dimension that has nothing to do with the special "vertical" ungridded dimension, it could be just subsetting ANY ungridded dimension
- tile regridding (currently supported in History but messy), maybe we just assume "ESMF" will make any sort of special handling this unnecessary...
- make a decision where to put the start/stop collection time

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
- Does chunking go here?
- What about things like selecting certain levels for output?

```
geoms:
  geom_1: &geom_1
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

# This is just copying what is in the old collection...
vertical_grids:
  vert_1:
    ref_var: DYN.PLE
    function: log
    levels: [1000, 975, 950, 925, 900, 875, 850, 825, 800, 775, 750, 725, 700, 650, 600, 550, 500, 450, 400, 350, 300, 250, 200, 150, 100, 70, 50, 40, 30, 20, 10, 7, 5, 4, 3, 2, 1, 0.7, 0.5, 0.4, 0.3, 0.2, 0.1, 0.07, 0.05, 0.04, 0.03, 0.02]
    unit: hPA # What if this doesn't match variable, MAPL2 had a conversion factor you could add
```

# Time Handling specification
- discuss duration
- monthly output

```
time_specs:
  # instantaneous example on heartbeat
  inst_example_hearbeat:
    # if frequency heartbeat, ref time can be omitted
    mode: instantaneous # instantaneous (default), average, min, max
    frequency: heartbeat # not default! dt of clock passed in...
  # instantaneous output every 6 hours
  daily_avg21:
    mode: time-averaged 
    frequency: P6H # default is timestep of clock passed in (heartbeat)
    ref_time: 21H # if frequency not heartbeat, must specify reference time
  # time averaged example
  daily_avg21:
    mode: time-averaged 
    frequency: P24H
    ref_time: 21H 
  # if we put the start/stop time of here rather than in active collections
  das_forcast:
    mode: instantaneous # time-averaged, instantaneous, min, max
    frequency: P3H
    ref_time: 21H
    end_datetime: 2000-04-15T03:00:00
    start_datetime: 2000-04014T21:00:00 # if not present, should default to initial model/clock time
  # file duration?
  # does that belong here?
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
```
collections:
  geosgcm_prog:
    geom: *geom_1
    vertical_grid: vgrid_1
    time_spec: daily_avg21
    template: %e.%c.%y4%m2%d2_%h2%n2z.nc4
    # anything after this would have sensible defaults
    archive: %c/Y%y4 # do we need this?
    compression_level: 1
    bit_shave: 12
    file_format: netcdf # default, will we even support another?
    regrid_method: conservative # default bilinear
    # The idea here is that the delimiter is how you separate the component/field
    delimiter = '.'
    fields:
      # basic single field output, we have the component name+delimiter+short_name, maybe an alias
      - {name: AGCM.PHIS, alias: phis,  override: {regrid_method: vote,  vertical_method: ..., time_regrid: min/max/mean, units: 'ft'}}
      - {name: AGCM.PHIS, alias: phis, regrid_method: vote,  vertical_method: ..., time_regrid: min/max/mean, units: 'ft'}
      - AGCM.PHIS     #  Gocart has . in name..., sigh

      - AGCM.PHIS
      - [AGCM.PHIS]
      - [AGCM.PHIS, phis]
      - {name: AGCM.PHIS, alias: phis} 
      - {name: DU.x, exclude: true, units: feet]

      # vector, then vector with alias
      - DYN.agrid_wind
      - [DYN.agrid_wind, [u,v]]
      - {name: DYN.agrid_wind, alias: [u,v]}
      # expressions
      - {expr: DU.x + SU.y, alias: weird}      
      - {expr: sqrt(DYN.uv[1]**2+dyn.uv[2]**2), alias: wind_speed} 

      
      # bundles, make the delimiter a general "diving"?
      # so this means, from export state of physics, dive and get mtri, mtri is a bundle
      # that's a container in itself so dive again, get field foo
      - {PHYS.MTRI.foo, alias: foo_bar}

  coll_2:
    geom: geom_2
    variables: dyn

```

# File duration musings
## Duration in current History, **IT IS A MESS AND BASICALLY BROKEN IN CASES!**
In the current History, the "default" is that every time you write it writes to the file defined by the template. Of course if you have specified a frequency say of an hour and the template is %y4%m2%d2 you get an error, since it tries to create the file every hour and it already exists, if you allow clobbering, you just overwrite the file every hour...

But the user could also specify a "duration". The idea being your write this long to a file before writing to a new one. 

**BUT the user can shoot themselves in the foot in that you can define a conflicting duration and template where the template you provided negates your intent of duration. You could say I want a 24 hour duration, but if you give a template that is %y4 you will keep writing to the same file (if you allowed clobbering), overwriting the time, defeating the entire purpose of the duration. Even with what seem like sensible duration/template/frequency settings, you get nonsense sequences of files! It's just a mess, we need to start fresh in new History**.

## Proposed Idea From Todays Meeting
Let's just the frequency and the file template to decide how many time slices to in the file and leave it at that. Will require a little work but this should be well defined. I think the algorithm would be something like this:
- determine right most token, this defines one duration, like an hour, day, etc..., lets call "template duration"
- compare the "template duration" to the frequency of output
- if the frequency of output < "template duration" more than one time slice per file
- if the frequency of output >= "template duration" one time slice per file

Still some limitations on the file you can produce, but I think this would work for all the use cases I can think of currently. The use case that wouldn't work, suppose you wanted a file every 6 hours relative to 21 z, so the times in the daily file would be 3z,9z,15z,21z, but suppose you wanted the file timestamped at 3z, the above would not work because if you give it this template %y4%m2%d2_%h2z.nc4, it would assume you want a single time per file. Now I suppose you could just give it this template ....
%y4%m2%d2_03z.nc4 and problem solved...

## Other ideas

For new History, assuming we still want some notion of a duration for a file(see end of this section), we need to pin down the behavior we want (how do the template and duration interact or at least make sure they are logically consistent with each other


One idea the idea of the file duration is separate from this like time-averaging, its really more about file organization, when it's time to write, not matter how the data was prepared.

### Having a file spec?

What is if we define a file "spec", (I really don't know what to call this), so the collection doesn't define the template. 
```
file_specs:
   six_hour_file:
      template: %e.%c.%y4%m2%d2_%h2%n2z.nc4
      file_duration: P6H
      file_reference_time: 0Z
      file_reference_date: ???
# and then the collection
collections:
  geosgcm_prog:
    horizontal_grid: geom_1
    vertical_grid: vgrid_1
    time_handling: daily_avg21
    file_spec: daily_file
```

Possible problem, it seems like the a duration is not in sync with the frequency and you are time averaging, you would not want to output in the middle of the averaging interval?

### What about just ditching the "duration" all together

What if we just ditch duration and say the template defines the duration, i.e. every time you write the template defines what concrete file you open, if you wanted daily files make the template %y4%m2%d2.nc4 for example. When you hit a new day, you naturally get a new file.

If you wanted a new file on the hour make the template %y4%m2%d2_%h2.nc4 

But there's no way to way then define a file every 6 hours but this is simpler...

On the other hand, if you want to write to the same file for the entire run (this is useful), just specify a template with no tokens and you will naturally get that. Must less confusing that this whole "duration = 0" business in the current History.