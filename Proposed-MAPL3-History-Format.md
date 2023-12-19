# Proposed Format


``` 
version: 2
experiment:
  id: MAPL-v3
  source: GEOSgcm-v10.22.0
  description:  >
    long string across
    many lines"

active_collections:
  - geosgcm_prog
  - geosgcm_surf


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
    ref_var: T
  vert_2:
    ref_var: P

time_specs:
  daily_avg21:
    mode: ??? # time-averaged, instantaneous
    frequency: P24H
    offset:    21H
  monthly:
    mode: ??? # time-averaged, instantaneous
    frequency: P1M
    offset:    0H

variable_sets:
  dyn:
    ...
  rad:
```