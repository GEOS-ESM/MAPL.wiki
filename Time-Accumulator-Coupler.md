# This page is simply a scratch pad to enable use of markdown for simple equations.

### Simple export

  Produces values at times   t<sup>n</sup><sub>e</sub> = t<sup>0</sup><sub>e</sub> + n dt<sub>e</sub>


### Simple import

  Consumes values at times   t<sup>n</sup><sub>i</sub> = t<sup>0</sup><sub>i</sub> + n dt<sub>i</sub>


## Constraint for coupling simple import to simple export:   

   Each import time must correspond to an export time.  This implies a relationship both between the offsets as well as the time steps

   1. dt<sub>i</sub> = $\kappa$ dt<sub>e</sub> where $\kappa$ is an integer 
   2.  (t<sup>0</sup><sub>i</sub> -  dt<sup>0</sup><sub>e</sub>) = $\kappa$ dt<sub>e</sub> where $\kappa$ is an integer

## Time accumulation Coupler

  Associated with simple export (see times above) and integrates over M timesteps:

  Produces values at times t<sup>n</sup><sub>c</sub> = t<sup>0</sup><sub>e</sub> + n M dt<sub>c</sub>
