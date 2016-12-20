# Introduction

Our models are implemented using the [SCS](https://github.com/mllofriu/scs) platform. In order to run them, java and R must be installed, the platform source must be cloned and compiled, and the model has to be ran from a terminal. We recommend to run them in ubuntu, as it is our main platform of development. 

# Installing Java

The Java SDK, version 7 or newer must be downloaded and installed. We recommend using the Oracle version. Follow [this](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html) instructions to install it.

# Installing R

Go to [this](https://www.r-project.org/) page for information. 

After installing R, the following packages must be installed (this vector is saved in installedpackages.rda in the scs folder).
 [1] "Rmpi"         "akima"        "manipulate"   "plotrix"      "rstudio"     
 [6] "RColorBrewer" "Rcpp"         "XML"          "animation"    "colorspace"  
[11] "dichromat"    "digest"       "doParallel"   "foreach"      "ggplot2"     
[16] "gtable"       "iterators"    "labeling"     "munsell"      "plotrix"     
[21] "plyr"         "proto"        "reshape2"     "rgeos"        "scales"      
[26] "shape"        "sp"           "stringr" 

# Getting SCS sources

On a Linux environment, we recommend to clone the source. To do so, open a terminal and type

`git clone git@github.com:mllofriu/scs.git`

Alternatively, a zip of the source can be downloaded and extracted from the [SCS](https://github.com/mllofriu/scs) page.

# Compiling

In a Linux environment, the script compile.sh can be invoked by typing:
`cd scs
./scripts/compile.sh`

It should all compile without errors. 

# Running a model

To run a model, one needs to specify the following:
* The experiment XML file to be used: defines which experiment, and thus which model, is going to be executed. The model's wiki page should specify this information. 
* The location where the logs should be stored: this is arbitrary, we usually use a subfolder of the logs/ folder.
* The group to be executed: each experiment xml defines one or more experimental groups. Different groups execute different sets of trials, and sometimes some tasks apply only to certain groups. For example, dorsal hippocampus deactivation will only be performed to the Dorsal group. The wiki page of the model should define the available groups.
* The individual to be executed: this is a numeric index. When running a single instance, this is irrelevant, it can be always 0. 

To run the model, the visualExec.sh script can be used. When in the scs folder:

`./scripts/visualExec.sh <XML file> <log folder> <group name> <individual number>`

For example, to run the Multiple-T with replay [model](https://github.com/mllofriu/scs/wiki/Multiple-T-Task-with-Intra-Hippocampal-Connectivity-Learning-and-Replay):

`./scripts/visualExec.sh multiscalemodel/src/edu/usf/ratsim/experiment/xml/multipleTexperiment.xml logs/multTtest/ Control 0`

# Visualizing the simulation

When using the VirtualUniverse simulator (default), the simulation can be visualized by enabling it in the experiment XML. The <universe> tag at the top, contains a <display> tag, which if set to true, the simulation is displayed. The <sleep> parameter in each trial (also in the XML file) specifies the sleep time in milliseconds between cycles. 