The ODYM Tutorials use Jupyter notebooks that can be found under the docs folder. Here a quick overview is provided.

## ODYM Example no. 1. System with two processes, two parameters, one material.

A simple MFA system with one material (represented by the indicator element carbon 'C'), a time horizon of 30 years [1980-2010], two processes, and a time-dependent parameter is analysed.

##ODYM Example no. 2. Alloying elements in recycling.

A recycling system with two end-of-life (EoL) products, two scrap types, one secondary material, and several types of losses are studied. Three chemical elements are considered: iron, copper, and manganese. A time horizon of 30 years [1980-2010], five processes, and time-dependent parameters are analysed. The processes have element-specific yield factors, meaning that the loss rates depend on the chemical element considered.

## ODYM Example no. 3. Dynamic stock modelling.

ODYM includes the Python class dynamic_stock_modelling for handling the inflow-driven and stock driven model of in-use stocks (http://www.teaching.industrialecology.uni-freiburg.de/ Methods section 3). Here it is shown how the dynamic stock model is used in the ODYM framework. Other methods of the dynamic_stock_modelling class can be used in a similar way.


## ODYM Example no. 4. ODYM classification and database

This tutorial shows how to use the ODYM data structure, including the classification file, the configuration file, and formatted parameter datasets.

## ODYM Example no. 5. Estimating the material content of the global vehicle fleet¶

ODYM was designed to handle extensive MFA systems by covering multiple aspects (time, age-cohort, region, material, chemical elements, processes, goods, components, ...) in a systematic manner. Its data format is used to structure and store input data, its software structure determines how the information is organised in the computer, and its application scripts provide a working environment for conducting reproducible dynamic MFA research with comprehensive and multi-aspect systems.

This example shows a fully-fledged application of ODYM to estimate the material composition of the global passenger vehicle fleet in 2017, covering 130 countries, 25 age-cohorts, and 25 materials. The application is controlled by a config file, reads the model parameters in standard format, performs the model computations and a Monte-Carlo simulation of the uncertainties stemming from vehicle lifetime and material composition, performs automatic mass balance checks, and stores the model procedures in a log file.

The research questions asked are: **How big is the material stock currently embodied in the global passenger vehicle fleet, and when will this material become available for recycling?**

The research questions asked are: How big is the material stock currently embodied in the global passenger vehicle fleet, and when will this material become available for recycling?

To answer these questions a dynamic material flow analysis of the global passenger vehicle fleet and the waste management industries is performed.

The dynamic MFA model has the following indices:

*     t: time (1990-2017)
*     c: age-cohort (1990-2017)
*     r: region (130 countries accounting for most of the global vehicle fleet)
*     g: good (passenger vehicle)
*     p: process (vehicle markets, use phase, waste management industries, scrap markets)
*     m: engineering materials (25)
*     e: chemical elements (all)
*     w: waste types (steel, Al, Cu scrap, plastics, glass, and other waste)

The system definition of the model is given in the figure below. The data availability limits the temporal scope to 2017. The figure also shows the aspects of the different system variables. The total registration of vehicles, for example, is broken down into individual materials, whereas the flow of deregistered vehicles is broken down into regions, age-cohorts, and materials.
![System Definition](https://github.com/IndEcol/ODYM/blob/master/docs/Images/ODYM_Tutorial5_SysDef.png)


