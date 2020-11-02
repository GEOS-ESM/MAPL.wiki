# Overview
This is an overview of the new ExtData Next Generation component (ExtDataNG). This is a replacement for the ExtData component in the MAPL library with several goals.
* Maintainability - the existing component was developed in rather haphazard fashion historically making code maintenance difficult.
* Improve the input format - likewise the input format has no flexibility and is pretty much inextensible for new options. The upshot is that as options were added they were crammed into the existing format in a less than logical way.
* Likewise adding new functionality was becoming increasingly difficult because of the input format.

The primary difference from the user perspective is as follows:
* The input file will use the YAML format rather than the ESMF config format.
* Rather than concatenating files to a master file that is sequentially parsed, each input file can itself have a list of other input files that get recursively parsed internally into a master list of dataset and rules for filling the input fields to the component.

# Configuration File
The input file for ExtDataNG uses the YAML format, using the yaFyaml library for parsing in Fortran. The input format consists of the following sections.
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

Each file is parsed recursively to master list of datasets and rules internally.
## Dataset Section
## Rules
## Derived Rules