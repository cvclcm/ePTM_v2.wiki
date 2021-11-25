# Minimum requirements
Please install the following software first:
1. 32-bit Java runtime environment v.1.8
2. Eclipse IDE for Java
3. Notepad ++
4. R 4.0 or above and Python 3.6 or above 
5. HDF5 suite of tools
6. Google Earth Pro

# Hydrodynamics engine
1. Please download the DSM2 model from DWR's website referenced here: [Link](https://github.com/cvclcm/ePTM_v2#readme). Please be careful to download version 8.1.2. You can have multiple DSM2 builds on your machine for specific applications, but for ePTM v2, v8.1.2 is required. Please be careful not to have any whitespaces in the path to your DSM2 folder.
2. Create a windows environment variable that points to the DSM2 folder and add it to the system path.

# Libraries and scripting
1. Add python and JRE to the system path.
2. Download the HDF5 suite of tools. This should include the HDF5 reader, as well as various precompiled libraries that can be run in DOS batch scripts. A description of how to install the HDF5 suite is beyond the scope of this document, but guidance can be found in the link specified here: [Link](https://github.com/cvclcm/ePTM_v2#readme).

#Cloning and working the Git repository
You can either clone this repository or download the contents as a zipped folder. The repository will contain the following documents:
1. A folder named documentation: This contains a set of instructions on how to make modifications to the source code and recompile it, and how to deploy the model for your specific needs.
2. A folder named modelFiles: This contains an updated DSM2 model grid static PDF, and two folders with KML files that you can import into Google Earth. These will be very useful for searching specific grid cells in the California Central Valley context.
3. A folder named ptm_SWFSC: This contains the model source code and open source libraries needed. Please note that the model has native Fortran dependencies from the DSM2 model to read the hydrodynamic outputs, and will not work without DSM2 installed on your machine already.
4. A folder named configFiles: This contains all the configuration CSV files required to run the model, including a set of model behavior parameters calibrated for salmonids in the California Central Valley. For your specific application, you will need to modify these accordingly.
5. A folder named scripts: A collection of lean R and python scripts to configure and run a single instance of the model. You will have to build on these from here on out. 
6. A precompiled JAR file: If you are only planning to use the model without making changes to the source code, we strongly recommend using this JAR file. It is a stable build and will work with any DSM2 hydrodynamic model outputs so long as the configuration files are appropriately updated. It can also be used to recalibrate the model for salmonids in a different system. Of course, if you are studying a different species of fish, you would need to make changes to the source code.   

**PLEASE DO NOT PUSH ANY CHANGES YOU HAVE MADE TO THE MAIN BRANCH**

It is most preferable if you are an independent user to have your personal or organizational GitHub account for your project. If you are a developer and feel you can make a significant contribution to the project, please fork the repository, update your changes and create a pull request. Instructions on how to do this can be found here: [Link](https://opensource.com/article/19/7/create-pull-request-github).


