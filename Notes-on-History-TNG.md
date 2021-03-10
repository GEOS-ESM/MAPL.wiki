# Notes on History, The Next Generation
These are @WilliamJamieson's notes on History TNG to help document the current progress on this effort.

## Overview
History TNG is intended to be a replacement for the current GEOS history component, which utilizes NUOPC's "asynchronous" capabilities. In theory, NUOPC should (or will be extended to) allow us to perform similar IO functions as our IO-server without the need for our current IO-server. Moreover, this process affords us the opportunity to "reimagine" how GEOS history operates and works.

Currently, GEOS history has accumulated lots of different use cases/configurations some of which have been added in a very ad hoc fashion over its lifespan. Supporting all of this while allowing for the ability to add new features is becoming increasingly difficult. Especially, due to the fact that choices in the configuration format are starting to become self-limiting. Hence, part of creating History TNG includes a thorough survey of the current GEOS history features, so that History TNG can be built so that it can accommodate all of these features in a sustainable way. In particular, this includes a redesign of the History input file from the `HISTORY.rc` file into a `History.yaml` file including the creation of a flexible infrastructure to parse the new file format in an easily extendible fashion.

I see three central goals of the History TNG project:
1. Creating an NUOPC based history component (or set of components).
2. Migration of the IO-server's capabilities into NUOPC.
3. Creation of an easily extendable yaml import format together with solid documentation of its limitations.

Note that I consider a _functional history component_ to be a configurable component which can take in a collection (or set of collections) and write all the fields in that collection to a file.

## Roadmap
Rocky Dunlap (@rsdunlapiv) has proposed what he calls the "scooter", "car", etc. method of developing History TNG. By this, he means that after every major developmental step (and hopefully at every point in between) we maintain an operational history component (not full featured, but a functional history component). 

So the steps in this roadmap are as follows:
1. Create a "scooter" which is a history component which takes in an input file containing a single collection, and then writes that collection to a file. There should be no fancy features, basically writing all the fields in the collection to a file with no re-gridding, interpolation, or other "fancy" operations. This will be a severely limited history component, with the basic goal of creating a clean NUOPC based History Writer component together with the necessary changes to GEOS to allow NUOPC to facility the coupling of the components.
2. Create "scooter 2.0" which is the same as "scooter" accept that the model allows one to add multiple collections, via the creation of additional History writer components.
3. Create "Motorcycle". This would introduce the basic re-gridding and interpolation functionality that history currently supports. This could be done by adding NUOPC mediator components between the History Writer Components and GEOS. NUOPC mediators are intended to allow NUOPC to implement automatic re-gridding, interpolation, and other model interoperability features.
4. Create "Car". Here one might introduce a "main" history component which exists on both the history GEOS pet lists. This main history would attempt to orchestrate how all the History Writers are operating by assigning collections to different writers as needed. Here is where we start introducing IO-server capabilities into History TNG.

Note that this is a rough road map, which should be refined over time. In particular, all of the features that history currently supports should be implemented when appropriate in this timeline (I have a feeling that "motorcycle" will go through several iterations). The big question for me is if the NUOPC connectors are flexible enough to support the features that "car" will need.

### Current status
Currently the project is between 50% and 60% on the basic "scooter" step. Here the goals were:
1. Create a functional NUOPC cap for GEOS which would allow the correct fields to make it to history (complete)
2. Create a History Writer which could write a collection to a netcdf file using MAPL's PFIO utilities.
3. Create the start of a new yaml format to configure the NUOPC cap and writer (complete).
4. Create a standalone test program to test the current state of History TNG (partially complete).

