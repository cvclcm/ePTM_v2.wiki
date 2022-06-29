# Settings
The ePTM model has various settings that can be modified by the user. 

## Configuration file
In the ePTM configuration file, the following items can be modified. See the DSM2 manual on he PTM for specific instructions.

run_start_date, run_end_date, run_start_time, run_end_time, ptm_time_step, ptm_no_animated, ptm_random_seed  

![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

Of these *ptm_time_step*, while modifiable, is currently set at 15 minutes. This is the value that the model has been calibrated to. Note that the actual trajectory computations happen at much smaller subtimesteps. For your fish in your system, the typical mesoscopic behavior timescale may be different. Modify the timestep according to your needs.


We recommend keeping *ptm_no_animated* to less than 2,000 for stability reasons. This is a legacy of the 32-bit Java we are currently using. To enable the model to generate a binary file which tracks entire particle histories, apply the following line of code in the *IO_FILE* section of the ePTM configuration.inp file:

ptm        anim      out     TIMESTEP       $PATH_TO_ANIMATION_FILE

![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

*ptm_random_seed* can be periodically changed when running very large scale simulations to avoid getting trapped in pseudo-random number generator cycles.


If you are simulating things such as fish guidance structures, non-physical barriers, and other guidance architectures, you can use particle filters in your configuration file. These filters allow the model to screen fish from entering a particular region with some efficiency. See the DSM2 PTM manual on how to implement these filters.

![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

The routing model out of sample validation figure in the readme file of this repo was made using such a particle filter for the Winter-run Chinook in 2014. 

## Behaviors file
The guts of the model can be changed to some degree even without making changes to the source code by altering the modes of operation in the behaviors HDF5 file.

**Checkpoints** are virtual telemetry stations that can be placed anywhere you like within your domain, and these will track the timeseries of every fish that passed them. We recommend restricting these to 25 or so for a stable run. Of course, if you enable the animation output, this will generate a very large binary file (typically about 60 MB for one-month's worth simulation with 1,000 particles tracked). Most users of the model will never need this. There is very little primary scientific information that cannot be conveyed through other, simpler means. This is more of a flash and bang thing to make beautiful animations of virtual fish zipping around in a tidal domain, like you might have seen in the readme for this repo.

**immortal** when set to 0 allows fish to be killed in the model. When set to 1, fish will not die, but their survival over each timestep will be compounded until the simulation ends or they exit the domain.

**nodeDecision** can be set to 0 or 4. 0 enables the "fish go with the flow" mode. In this mode, when fish come to a junction, they will get randomly pushed into a downstream channel depending on how much flow is entering that channel. This is useful when simulating passive particles, or rearing juveniles with very immature behaviors. 4 enables the "critical streakline" (Perry et al. 2014) or "bifurcating streamline" mode. In this mode, fish will go to a downstream channel depending on where they were in the cross-section of the water column relative to the position of the bifurcating streamline that separates the flow entering the downstream channels. This is a more realistic routing algorithm that gives extra weight to where the fish is, and allows fish to make routing decisions based on local sensory cues.

**variableMigrationRate**. Setting this to 1 allows the model to randomly choose swimming speeds at each timestep for each fish. Setting this to 0 makes every fish at all times swim with the same speed.

**swimCode**. During the development of ePTM v1, many different behavior modes were evaluated. But by the time ePTM v2 came around, we realized that mode 11 does the best job in representing real salmonids. The various possible modes are:
0: never move (used to test particle environment queries) 
1: passive drift (basic PTM) 
11: swim downstream when the velocity is above a threshold, hold otherwise
2: swim downstream all the time 
3: swim downstream when the flow is towards the ocean (positive), otherwise drift 
4: hold still when flow is negative, swim towards the ocean when positive 
5: swim with the flow when tide falls, otherwise drift 
6: swim with the flow when tide falls, otherwise hold still 
7: swim towards higher salinity all the time (This will require you to run DSM2 QUAL as well)
8: swim downstream during certain times (e.g., nighttime), otherwise hold 
9: swim downstream at a constant swimming speed; with advection 
10: swim downstream at a constant swimming speed, with "downstream" varying by channel; with advection 

![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

The code only allows mode 0 or 11 now. To run any of the other modes, you would have to make source code changes in *BehavedParticle* and *Particle* classes.    

# Animating ePTM v2 outputs
If you had enabled the animation output, you should have got a machine readable binary file in your outputs. The included program *readEPTMBinary.java* available here [Link](https://github.com/cvclcm/ePTM_v2/tree/main/animateEPTM), can be compiled in Eclipse and run directly from the IDE to produce a HDF5 file containing the entire Lagrangian history of each particle. The structure of this HDF5 file is as follows:

>FILENAME

     >TIMESTEP (zero indexed)
          
          >Information on which channel each particle is located in and at what percentage distance from the upstream end of the channel the particle is at 

You can then use your own scripts to visualize this output. To build and configure this code, follow the instructions to do the same for the ePTM v2 code here [Link](https://github.com/cvclcm/ePTM_v2/blob/main/documentation/ePTM_Eclipse_setup_02mar20.docx). **If you do decide to go this route, make sure to export the compiled package from the IDE as a runnable JAR and bundle the HDF5 library into the JAR**.

![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

Building this from the source code can give you a lot of options to customize your visuals if you are a Java expert, as you can build off of the bare-bones code we have provided. Alternately, if you are not very fluent in Java, you can save yourself a lot of heartache and use the prebuilt JAR file located here: [Link](https://github.com/cvclcm/ePTM_v2/blob/main/animateEPTM.jar). Simply open a command prompt and enter the following command:

java -Xss5M -Xms512M -Xmx1024M -jar PATH_TO_JAR_FILE/animateEPTM.jar PATH_TO_FOLDER_CONTAINING_ANIMATION_BINARY_FILE BINARY_FILE_NAME

You can also use the helper script in the Scripts folder and modify the filename and path variables.

**Be careful not to specify the file extension in this command**

# Configuration files
To run ePTM v2, several configuration CSV files are needed. These are packaged in the configFiles folder here: [Link](https://github.com/cvclcm/ePTM_v2/tree/main/configFiles). When you setup your own DSM2 model with a different grid, you will have to redo these files. We subsequently describe the structure of these files.

## DSM2 Grid files
These are needed by the model to understand what the DSM2 grid looks like. To the model, the grid is not a geospatially laid out collection of regions. Rather, it is a graph specified by its connectivity matrix. 

The file *channels.csv* specifies the connectivity matrix. The first column in this file specifies the link number on the system graph, or the DSM2 channel representing a reach along the river, and the next two columns specifies what nodes on the graph this channel originates from and ends at. DSM2 has two grid element referencing schemes: an *internal* number and an *external* number. The *external* number allows us as the user to associate a node or a channel to a physical region in space, while the *internal* number is the serial number that the model sees for that particular channel or node. The numbers in this file are all *internal* numbers. By convention, open water bodies are treated as channels in this file and are specified at the end serialized from 801 onwards to as many open water bodies there are. 


![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

For example, if you are simulating a system with two lakes, you will number them 801 and 802 in this file. 

**channels.csv**

![Image](https://github.com/cvclcm/ePTM_v2/blob/main/SupportingMaterial/channels.jpg)

The files *channelsIntExt* and *nodesIntExt* specify to ePTM v2 the serial order in which the channels and nodes in the model grid are defined.

**channelsIntExt.csv**

![Image](https://github.com/cvclcm/ePTM_v2/blob/main/SupportingMaterial/channelsIntExt.jpg)

**nodesIntExt.csv**

![Image](https://github.com/cvclcm/ePTM_v2/blob/main/SupportingMaterial/nodesIntExt.jpg)

## River bends and channel junctions files
The file *chansOreintsBends.csv* allows ePTM v2 to incorporate river bends and the critical streakline following routing model. 

A description of this model is available in the model description video here: [Link](https://github.com/cvclcm/ePTM_v2/blob/main/SupportingMaterial/Sridharan_04_09_21_BDSC_ePTMV2Description.mp4). This file contains the grid connectivity matrix using the *internal* numbering scheme in the first three columns. 

The next column specifies which way a channel is pointed. In DSM2, a "hand of god" assumption is made that fish know which way the ocean is. There are numerous mechanisms postulated in the literature as to why this may be the case. The most popular theories are that there is a chemical cue from the ocean and a strong urge to swim towards it, or that there is olfactory signal imprinting about the natal stream at a young age and a strong urge to swim away from it, or that fish is able to utilize the earth's geomagnetic field to identify which way to go. Whatever may be the case, in the model, we need to specify which way the ocean is, and which way each DSM2 channel is pointing relative to this. Positive values indicate that the channel points oceanwards, and negative values indicate that the channel points landwards. This is also useful to assign signs to the different phases of the tide. 

The next five columns describe the morphology of the river bend. We determine whether a rriver reach described by a DSM2 channel is straight or curved by fitting circles to the georeferenced cross-sectional locations along each channel. A channel is deemed straight if the radius of curvature of the circle is larger than 10,000 Km. It is important to realize that like any hydrodynamic model, DSM2 is a cartoonized representation of the actual domain. See the model grid here [Link](https://github.com/cvclcm/ePTM_v2/blob/main/modelFiles/DSM2_Grid2.0_updated.pdf) to get an idea of how sometimes very sinuous channels are represented by straight links. So, when the model channel is much longer than a sinuous reach of river, we have to simplify the curvature assumption by assuming that there is a single river bend with a constant radius of curvature. Clearly in meandering rivers, this is not the case, but this assumption smooths over high wavenumber river bends and retains only the overall morphology of the bend. 


![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

A simple workaround is to densify the DSM2 grid, but remeber that doing so will require a full DSM2 model recalibration. Attention must also be given to the model stability if a very dense 1D grid is used. Sridharan et al. (2018) [Link](https://escholarship.org/uc/item/0vm955tw) showed that for the Sacramento-San Joaquin Delta, the model grid can be refined up to 50-100m spatial resolution and still meet stability constraints. 


The columns *BendFlag*, *EffLength*, *RadCurv*, and *Curv* describe respectively whether the channel is considered straight or bent, its effective length, its radius of curvature, and the angle subtended by its end at the center of the circle fit to it. The last column is positive when a channel is bent clockwise and negative when it is anticlockwise.

**chansOrientsBends.csv**

![Image](https://github.com/cvclcm/ePTM_v2/blob/main/SupportingMaterial/chansOrientsBends.jpg)  

Next, the file *junctions.csv* contains each DSM2 *internal* node, and the *internal* channels or reservoirs connected to it in clockwise order. Channels connected at the node at their downstream end are positive and those connected at their upstream ends at the node are negative. To achieve the critical streakline based routing model at junctions, junctions with more than three channels are "blown up" into sub-junctions with "artificial connections." These artificial connections are such that a collection of subjunctions makes up a real junction. These subjunctions have channels numbered 1,000 times the node number and upwards from there onwards. The nodes of the subjunctions are also numbered in a similar way. Note that reservoirs will always be numbered negatively.

**junctions.csv**

![Image](https://github.com/cvclcm/ePTM_v2/blob/main/SupportingMaterial/Junctions.jpg)

Shown here are two blown up junctions. Let's see an example with the first one at node 383. Consider a simulated fish entering node 383. Going clockwise around it, the channels connected are 416, 53, 279, 277 and 482. Of these 277 and 482 are connected at their upstream ends. You can verify this by comparing the KML layer with the static grid map, or by looking at the *channels.csv* file. So, first, we create the first subjunction with 3 channels going clockwise starting at channel 416: 416, 53 and -38300. It does not matter where you start, but only that you go clockwise. Also, note that the first artificial connection we have created is numbered -38300. This is 1,000 times the node number, 383, and the minus sign allows for flow continuity. So, 38300's upstream end is connected to this subjunction. The next subjunction is numbered 38300, and is fed by channel 38300, so it is positive. 
As this is a fake subjunction that doens't exist in reality, we just need to choose any of the other real channels next. Let us pick 482. Then, we must have a new connector 38301. We can pick the sign of this to be positive or negative. Then to include the last two channels, we need yet another subjunction 38301. And we are done. Note that there will be two fewer subjunctions than channels connecting at a real junction always. 


![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

Can you work out junction 320? A couple of these will help you familiarize yourself with the scheme.


![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

When you change grids, it can be cumbersome to manually construct this file. We recommend writing an automatic script to do this.

## Disaggregating water velocities
As DSM2 is a 1D shallow water equation solver, and ePTM v2 is a 3D particle tracking code, we need a way to disaggregate water velocity profiles from the flows simulated by DSM2. In ePTM v2, this is achieved by specifying dimensionless lateral and vertical water velocity and mixing profiles, which can be mutiplied by the channel width, water depth and mean current to get the water velocity and turbulent diffusion coefficients at any location. These quantities are used to hydrodynamically drive behavior, as well as randomly move fish laterally and vertically.

The files *latVel*, *latEps*, *latdEp*, *latd2Ep*, *VerEps*, and *VerdEp* respectively indicate dimensionless lateral velocity profile going from -1 on the left bank to +1 on the right bank, lateral turbulent diffusivity, lateral gradient of lateral turbulent diffusivity, lateral second derivative of lateral turbulent diffusivity, vertical turbulent diffusivity and vertical derivative of vertical turbulent diffusivity. The structure of this file goes from -1 to 1 in the lateral and 0 to 1 (bottom to free surface) in the vertical along rows, and 0 to 360 degrees in bend angle along the columns in increments of 5.625 degrees. The lateral profiles have been obtained from laboratory experiments conducted by Gandhi et al. (2016), and the vertical profiles are assumed to be given by a logarithmic law of the wall. Quantities for a channel with any topology can be interpolated from these tables. 


![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

You may have another way of coming up with these tables. If so, please remember to maintain the same structure.  

**latVel.csv** 

![Image](https://github.com/cvclcm/ePTM_v2/blob/main/SupportingMaterial/latVel.jpg)