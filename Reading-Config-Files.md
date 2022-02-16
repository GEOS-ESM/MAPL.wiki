# Overview
MAPL currently uses the ESMF config format to specify external RC files to provide input to source code at runtime. There are two ways to access this, one is directly through the ESMF API's the other is the wrappers provided by MAPL to use the config associated with a gridded component (if applicable).
# VIA ESMF API
If you want to directly access a config file on disk (let's call it myfile.rc) in any Fortran application using ESMF here is the method. Note that all ESMF calls have an optional return code (rc=) that you can obtain when calling and then checking.
```
# must declare a config object
type(ESMF_Config) :: config
# the rest are for the example code below
logical :: isPresent
integer :: myval
# create the config (this is necessary unfortunately) then load the file
config = ESMF_ConfigCreate()
call ESMF_ConfigLoadFile(config,"myfile.rc")
# Now you can do a few things. All further interactions are with the config object 
# You can check if the file has a particular key, lets call it mykey, with the isPresent option
# Note this is not strictly necessary but if you don't and the key is not present the ESMF log file
# will fill with warnings
call ESMF_ConfigFindLabel(config,"mykey",isPresent=isPresent)
# Now retrieve a value, you can pass a default
call ESMF_ConfigGetAttribute(config,myval,label="mykey",default=11)
```

# VIA MAPL_GetResource
If you are in a gridded component in the GEOS (or another model using MAPL for the hierachy) each gridded component has an ESMF_Config that is internally stored in the gridded component. Values from this can be obtained via the MAPL_GetResource wrapper that pulls from the internally stored ESMF_Config. In the code example below I will demonstrate.
