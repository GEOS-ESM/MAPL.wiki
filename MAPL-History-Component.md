# Overview
The History component in the MAPL library is one of several specialized components provided by the library. History exists to write diagnostic data from the export state of a gridded component in a MAPL hierarchy. **Note, History does not handle the checkpointing of the component states for subsequent use as restarts. That is a separate code from History.**

# Input file specification
The History resource file uses the ESMF config format. The structure is built around the concept of a collection, where a collection is a set of fields that will be written to a common file stream and processed for output with the same options. The basic History resource file consists of three sections and some option keywords that apply to the output as a whole.
## Global options
## Collection List
## Grid Labels
## Collections