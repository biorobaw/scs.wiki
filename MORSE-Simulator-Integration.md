# Introduction

The MORSE simulator is a robotics simulator developed for the academic environment. It adds physics and sensor based simulation capabilities to SCS.

It provides a socket based interface that allows the programmer to control the simulation from any language that supports them.

The integration with MORSE simulation is done through the robot and universe interfaces, so any model programmed for the virtualuniverse should work with the MORSE simulator.

# Pre-requisites

Besides being able to run normal SCS models (see [here](https://github.com/mllofriu/scs/wiki/How-to-Run-our-Models)), one has to install the MORSE simulator.

In a new Ubuntu, this is done through apt-get:

`sudo apt-get install morse-simulator`

# Example - Multi-Scale Actor Critic Morris Maze with MORSE

The multi-scale actor critic Morris maze [model](https://github.com/mllofriu/scs/wiki/Multi-Scale-Actor-Critic-Morris-Maze-Model) runs also with the MORSE simulator. 

The XML file is in multiscalemodel/src/edu/usf/ratsim/experiment/xml/morris/multiscale/actorcritic/morse.xml. 

This model can be run with the usual visualExec.sh script, as explained [here](https://github.com/mllofriu/scs/wiki/How-to-Run-our-Models). 

One should see a screen as follows:

![](https://github.com/mllofriu/scs/blob/master/documentation/morse/morse.png)
