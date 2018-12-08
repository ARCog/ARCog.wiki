
Under Construction! If you need this information/resource at this moment please let us know opening a new  <a href=" https://github.com/ARCog/ARCog/issues ">issue </a>.


In the **ARCog** architecture, the case-based system implementation is part of the high-level information processing, taking the natural language output coming from the automata and sensors data to produce a partial view of the UAV world. This incomplete scene is compared against the cases in the database to predict UAV behaviors and to evaluate if the current flight plan is effective. 

As the computational vision represents the larger load for the onboard processing and dictates the speed of the
processing, the scenes are updated after completing the image processing algorithms. Each scene is composed by a set of
agents present in the frame (people and cars), its potential objects and respective positions in space and time as wells as by the actions of the perceived agents in relation to the previous scene. To allow a more complete decision, the last
action as well as the information if the drone is tracking a target are added to the database cases.

The high-level representation is shown in the figure below.

**FIGURA!!**

Note that the development of the CBR application is taken in few steps. First, based on the background knowledge and cases collected from the problem, an appropriate case model representation and an initial case database are built. The loop in this figure indicates that the models should change in accordance with the new data in the database as well as new words will require new values of similarity. It is crucial in this stage an adequate similarity measure and a retrieval functionality. The API stage specifies the interaction of the components of the software and is responsible for programming graphical user interface (GUI) as well. The application in JAVA was built using [myCBR](http://ww1.mycbr-project.net/), which allows an easy combination with other applications and extensions, e.g. similarity calculations and case representation
from existing raw data. In addition, there is a socket interface to exchange information with the C++ algorithms implemented using [ROS](http://www.ros.org/) libraries.