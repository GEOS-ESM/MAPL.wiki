# Overview
This is an overview of the new ExtData Next Generation component (ExtDataNG). This is a replacement for the ExtData component in the MAPL library with several goals.
* Maintainability - the existing component was developed in rather haphazard fashion historically making code maintenance difficult.
* Improve the input format - likewise the input format has no flexibility and is pretty much inextensible for new options. The upshot is that as options were added they were crammed into the existing format in a less than logical way.
* Likewise adding new functionality was becoming increasingly difficult because of the input format.
* No way to just leave an option out and use the default value that would probably be sufficient in many cases.

The primary difference from the user perspective is as follows:
* The input file will use the YAML format rather than the ESMF config format with a more clear and logical format.
* Rather than concatenating files to a master file that is sequentially parsed, each input file can itself have a list of other input files that get recursively parsed internally into a master list of dataset and rules for filling the input fields to the component.

# Possible New Future Functionality
* Hope to support new options such as allowing different file templates for different time periods. Right now this is handled at a scripting level and awkward. The new design should make this easier. Note not implemented, just putting there here as reminder for myself.
* If yaFyaml supports anchors, probably could do some stuff to condense the input even more.

# General function of ExtData
ExtData is a MAPL component that can provide data from external files. The component receives a list of fields. It then has a list of rules to fill those fields from a time varying sequence of files which is assumes contains no gaps. Each time it runs it runs, based on the rules it first checks if the user wants to even try to update the field at the current time, if so it fills it generally either from the last value in the past or interpolation to the current time, transforming the external data to the application grid if needed. It also has options in cases when the time may fall outside of the dataset such as persisting the closest value either in the future or past or using the closest FULL year of data as a climatology.

# Configuration File
The input file is currently hard coded to be "ExtData.yaml". The input file for ExtDataNG uses the YAML format, using the yaFyaml library for parsing in Fortran. The yaFyaml parser supports both flow and block styles. Note that many of the keywords are optional. If so the that will be noted along with the default in this document. Finally any options that represent time or time intervals will use the ISO 8601 time standard. For times this is something like 2000-01-01T21:00:00 and for time duration this is something like P1Y1M1DT1D1M0S. The input format consists of the following sections.
## Configuration File List
The input file may contain a list of other files that may be specified with the subconfigs keyword that specifies a list.
```subconfigs: [file1, file2, file3] ```

or

```
subconfigs:
   - file1
   - file2
   - file3
```

Each file is parsed recursively to a master list of datasets and rules internally.
## Dataset Section
This section defines a list of datasets that can be used by the rules. This allows multiple rules to use the dataset. By dataset we mean a file or files representing a time series of data. In addition to the user may specify a valid time range for the files. This is currently necessary to either extrapolate or persist data outside of the dataset as the the component needs to know this information to make decisions. In the future this functionality to detect this may be added but since this requires disk access it is faster if you the user just tell it, after all you took the time to make the data so you had to know this in the first place! 
```
data_sets:
   dataset1:
     - file_template: character string
     - file_reference_time: optional, character string
     - file_frequency: optional, character string
     - valid_range: optional, character string
```
* file_template - grads style character string specifying the file template path for the dataset
* file_reference_time - optional ISO time. This is used in conjunction with file frequency if the dataset frequency and reference time from that can't be specified by the application start time + the tokens in the template. By default this is the start time of the application.
* file_frequency - optional IOS time duration used to specify frequency of the dataset. By default this is "guessed" from the file template based on the right most token.
* valid_range - character string of form "IOS time 1,ISO time 2" specify the valid range of times for the dataset. You are telling the application that you should be able to find a valid file on disk by applying any time between that range to the template (within the constraints of the reference time and reference frequency of course). This is only needed if you with to perform some option that extrapolates outside of the range of the data, working on automatic detection. Right now this can be detected in limited cases (no tokens in the template), detection in general is yet to be implemented. Obviously could be expensive as there is really no way but brute forcing this without help from the user.
## Rules
The rules sections consists of a key/value mapping where the key is the name of the import to be filled (variable_name_in_field) and the value is the list of options for that key.
```
rules:
   variable_name_in_field:
      - file_template_key: character string
      - file_var: character string
      - extrap: optional, character string
      - scaling: optional, real number
      - shift: optional, real number
      - time_interpolation: optional, logical
      - regrid_method: optional, character string
      - update_reff_time: optional, character string
      - update_freq: optional, character string
      - update_offset: optional, character string 
      - source_time: optional, character string
```
* file_template_key - name of the dataset to use
* file_var - name of the variable in the dataset
* extrap - how to handle extrapolation outside of dataset, options "none" (default, if no data found that is bounded by the dataset fail), "clim" (treat first or last FULL year of the dataset as a climatology), "persist_closest" (simply persist the closest value if outside of the dataset, obviously this turns off time interpolation)
* scaling - scaling parameter to apply to the field i.e. 2.0, default none
* shift - shift to apply to the field, i.e. 2.0, default none
* time_interpolation - logical, apply time interpolation (default true) or if false, persist last value in the past
* regrid_method - regridding method, options "REGRID_METHOD_BILINEAR", "REGRID_METHOD_CONSERVE", "REGRID_METHOD_VOTE", "REGRID_METHOD_FRAETION;value", default bilinear
* update_reff_time - Reference time used in conjunction with frequency to determine when the pointer is updated, by default this is the application start time.
* update_frequency - ISO time duration, the frequency that the pointer will be updated, default is every time ExtData runs
* update_offset - ISO time duration representing an offset applied to the current time when updating the pointer.
* source_time - restrict usage of dataset to this time range specified as "IOS time 1,ISO time 2", if outside of this range use the rules for extrapolation outside of dataset. Example use would be to use a single year from a multiple year dataset as climatology. Obviously this must be a subset of the valid range of data in the file.

Vector handling - sometimes ExtData might get a pair of fields that represent of vector pair and should be treated as such when regridding for example. This can be specified by specify a rule like this:
```
rules:
  U;V: [file_template_key: dataset1, file_var: U;V]
```
The key is to put the two components in a single rule with the 2 names separated by a semi-colon, likewise with the file_var. These are broken apart during parsing but when regridding both components will be treated as a vector the first variable being treated as the east-west component.
## Derived Rules