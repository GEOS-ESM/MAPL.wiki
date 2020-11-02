# Overview
This is an overview of the new ExtData Next Generation component (ExtDataNG). This is a replacement for the ExtData component in the MAPL library with several goals.
* Maintainability - the existing component was developed in rather haphazard fashion historically making code maintenance difficult.
* Improve the input format - likewise the input format has no flexibility and is pretty much inextensible for new options. The upshot is that as options were added they were crammed into the existing format in a less than logical way.
* Likewise adding new functionality was becoming increasingly difficult because of the input format.

# Configuration File
The input file for ExtDataNG uses the YAML format, using the yaFyaml library for parsing in Fortran. The 
## Configuration File List
## Dataset Section
## Rules
## Derived Rules