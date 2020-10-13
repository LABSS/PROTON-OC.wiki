# PyPROTON-OC

------

PyPROTON-OC in the Python version of POTON-OC.

[TOC]

## 1. General implementation

:construction_worker_man: 

## 2. Differences with Netlogo version 

 1. **setup_siblings()**
    
The fundamental part of the standard setup of the model is the creation of the household (setup_households) where households consisting of one or two parents and one to several children are generated. At this point, however, we only have groups of agents who do not have any kind of connection between them except for the household. The standard setup_siblings procedure takes parents within households and creates sibling type links by creating a network of relatives outside the household. In both the Netlogo :turtle: code and the Python :snake:  code, the agents eligible for this operation are selected and merged recursively. But the Netlogo :turtle: code contains a bug, the agents that are merged with each other do not leave the pool and continue to be added to other siblings creating an exaggerated number of siblings. In Python :snake:  this procedure has been fixed by removing from the pool the agents who have already received their siblings. For more information on how to reproduce the error: #194
    
    
    
 2. 

 3. 

 4. 

 5. 