
Under Construction! If you need this information/resource at this moment please let us know opening a new  <a href=" https://github.com/ARCog/ARCog/issues ">issue </a>.


In the **ARCog** architecture, the case-based system implementation is part of the high-level information processing, taking the natural language output coming from the automata and sensors data to produce a partial view of the UAV world. This incomplete scene is compared against the cases in the database to predict UAV behaviors and to evaluate if the current flight plan is effective. 

As the computational vision represents the larger load for the onboard processing and dictates the speed of the
processing, the scenes are updated after completing the image processing algorithms. Each scene is composed by a set of
agents present in the frame (people and cars), its potential objects and respective positions in space and time as wells as by the actions of the perceived agents in relation to the previous scene. To allow a more complete decision, the last
action as well as the information if the drone is tracking a target are added to the database cases.

The high-level representation is shown 