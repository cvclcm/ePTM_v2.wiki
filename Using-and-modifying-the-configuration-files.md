To run ePTM v2, several configuration CSV files are needed. These are packaged in the configFiles folder here: [Link](https://github.com/cvclcm/ePTM_v2/tree/main/configFiles). When you setup your own DSM2 model with a different grid, you will have to redo these files. We subsequently describe the structure of these files.

# DSM2 Grid files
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

# River bends and channel junctions files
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

# Disaggregating water velocities
As DSM2 is a 1D shallow water equation solver, and ePTM v2 is a 3D particle tracking code, we need a way to disaggregate water velocity profiles from the flows simulated by DSM2. In ePTM v2, this is achieved by specifying dimensionless lateral and vertical water velocity and mixing profiles, which can be mutiplied by the channel width, water depth and mean current to get the water velocity and turbulent diffusion coefficients at any location. These quantities are used to hydrodynamically drive behavior, as well as randomly move fish laterally and vertically.

The files *latVel*, *latEps*, *latdEp*, *latd2Ep*, *VerEps*, and *VerdEp* respectively indicate dimensionless lateral velocity profile going from -1 on the left bank to +1 on the right bank, lateral turbulent diffusivity, lateral gradient of lateral turbulent diffusivity, lateral second derivative of lateral turbulent diffusivity, vertical turbulent diffusivity and vertical derivative of vertical turbulent diffusivity. The structure of this file goes from -1 to 1 in the lateral and 0 to 1 (bottom to free surface) in the vertical along rows, and 0 to 360 degrees in bend angle along the columns in increments of 5.625 degrees. The lateral profiles have been obtained from laboratory experiments conducted by Gandhi et al. (2016), and the vertical profiles are assumed to be given by a logarithmic law of the wall. Quantities for a channel with any topology can be interpolated from these tables. 


![Image](https://img.shields.io/static/v1?label=Pro&message=Tip&color=critical&style=plastic&logo=appveyor)

You may have another way of coming up with these tables. If so, please remember to maintain the same structure.  

**latVel.csv** 

![Image](https://github.com/cvclcm/ePTM_v2/blob/main/SupportingMaterial/latVel.jpg)