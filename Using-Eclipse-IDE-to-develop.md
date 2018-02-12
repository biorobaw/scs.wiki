# Introduction

This page contains instructions on how to configure Eclipse to develop SCS.

# Versions

This was last tested with Eclipse Oxygen and Oracle Java 8.

# Instructions

On the SCS folder, run ./scripts/setupEclipseProject.sh.

Then, import the projects in eclipse:
* Right click on the package explorer
* Import...
* General/Existing projects into workspace
* Browse - go to the SCS folder
* Unselect the projects on the deps/ folder
* Finish

Add dependencies to each project:
* Right click on the project
* Build path
* Add external archives
* Add all jars in scs/deps/

If the micronsl project does not compile once this is done, the source folder might have to be reset:
* Right click on the failing project
* Build path - configure build path
* Source
* Add folder: src
* Say yes to the option of removing the project as the source folder


