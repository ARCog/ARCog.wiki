
**Under Construction! If you need this information/resource at this moment please let us know opening a new  <a href=" https://github.com/ARCog/ARCog/issues ">issue </a>.**


The CBR implementation is part of the high-level information of the **ARCog** architecture. This process takes the natural language output coming from the automata and sensors for producing a partial view of the UAV world. 

The incomplete scenes are compared against the cases recorded in the database. Thus, the UAV system can predict behaviors and can evaluate the effectiveness of the current flight plan.

Each scene is composed by a set of agents present in the frame besides its potential objects and respective positions. Moreover, the scene presents the actions of the perceived agents in resepct with the previous scene. 

The high-level representation is shown in the figure below.

<p align="center">[[Files/CBR.png]]</p>

The first CBR step is based on the background knowledge and the cases that are collected from the problem. Thus, the applications builds an appropriate case model representation and an initial case database. 

The similarity measurement and the retrieval functionality are crutial in this step. The API stage specifies the components interaction and it is responsible for programming graphical user interface (GUI). 

The application in JAVA was built using [myCBR](http://ww1.mycbr-project.net/). Besides, there is a socket interface to exchange information with the C++ algorithms implemented using [ROS](http://www.ros.org/) libraries.