# SWMM5 API Expansion Docs

The following page illustrates some of the inital roadmapping strategies and todo items

## SWMM5 API

The Toolkit API on SWMM is mainly for interfacing with the simulation.  The Toolkit API up until recently gave the user the ability to open and run (or step through) a simlation, then end and close the model.  The API is currently being expanded to allow the user to retrieve results during a simulation for hydraulic and hydrologic entities and is going to be outfitted with parameter *setters* to allow control routines to be done outside of the actual engine.  For example, if the user would like to use Python to control a gate level, this interface will support the objective. 


## Exposing Data Model 

Exposing the SWMM5 data model will help begin the process of building a complete Input API.  A complete Input API will allow model objects to be created and destroyed.  For instance, the ```swmm_open``` function is called and an *.inp is parsed out an all attributes are placed inside the SWMM5 data model.  A compete input API will allow the user to add and remove hydralic components (such as junctions).  Moreover, once the input API is exposed and complete, we can move away from the using the traditional text-based input file and fill the swmm data model from any source.  

## Development to date:
As of 01/02/2017 the following functions functions are supported:

### Input API
#### Project
* swmm_getProjectSize
* swmm_getObjectId 

#### Node
* swmm_getNodeType 
* swmm_getNodeParam 

#### Link
* swmm_getLinkType 
* swmm_getLinkParam 
* swmm_getLinkConnections 
* swmm_setLinkSetting

#### Subcatchment
* swmm_getSubcatchOutConnection 
* swmm_getSubcatchParam 

### Toolkit API
#### Simulation I/O
* swmm_getVersion
* swmm_open 
* swmm_start 
* swmm_step 
* swmm_stride
* swmm_end 
* swmm_report
* swmm_close 
* swmmExec
* swmm_run 
* swmm_getMassBalErr 

#### Get Result (or Stream Result)
* swmm_getNodeResult 
* swmm_getLinkResult
* swmm_getSubcatchResult

#### Set Parameter / Value
* swmm_setNodeInflow
* swmm_setLinkSetting
 
