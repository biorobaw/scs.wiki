# Introduction

This page contains instructions on how to configure Eclipse to develop SCS.

# Versions

This was last tested with Eclipse Oxygen and Oracle Java 8.

# Instructions for the master branch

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

# Instructions for the v2 branch

The v2 branch uses maven to manage dependencies and compile. 

Some initial steps must be followed to use maven with eclipse: http://www.vogella.com/tutorials/EclipseMaven/article.html

Once the maven indexes are updated, the projects can be imported:
* Right click on the project explorer
* Import...
* General/existing projects
* select the scs folder
* import all three projects

Add dependencies:
* Right click on models - build path - configure build path
* In projects add both projects
* The same with the platform project, but add only micronsl

For each project:
* Right click - configure - convert to maven project
* build the pom.xml file, as explained here http://www.vogella.com/tutorials/EclipseMaven/article.html section 3.2.




