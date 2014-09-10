History of Descript-Driven System and Framework
-----------------------------------------------

The idea of Description-Driven Framework was originated from the system called Cristal which was developed at CERN to manage the contruction of the CMS/ECAL detector. Due to the scientfic nature and the extended timescale of the construction (5+ years), the users (physicists) wanted to gradualy define and change detector elements, their data structures, contruction steps and scientific calculations in order to produce the best possible device. In order to meet these requirments the team had to develop a system which could *cope with change* by desing. Such unique design constraint has inspired the research teams at UWE/CERN to synthesize the research theme called Description-Driven approach in which all logic and data structures have “descriptions” which can be modified, versioned and instantiated as the  of the system changes. 

The original Cristal software was a fully functional description-driven system, it had to be configured and installed so it could be used like a CRM or WFM system. On the other hand the current version of cristalise-kernel offers building blocks to build fully functional description-driven system. If

Building blocks of cristalise-kernel framework
----------------------------------------------

The Kernel has packages to implement the description-driven functionalities common to many software systems. It also has an instantiation mechanism to read descriptions to create objects.


Entity, LifeCycle, Outcome, Events, Property, Collection


The following paper explains the full concept of description-driven approach in great details:

[Designing Reusable Systems that Can Handle Change - Description-Driven Systems : Revisiting Object-Oriented Principles](http://eprints.uwe.ac.uk/22532/1/ENASE%20final%20copy%2020140204.pdf)


Guidlines to use the Description-Driven Approach for software developement
--------------------------------------------------------------------------
