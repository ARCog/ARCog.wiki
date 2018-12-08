
A comprehensive look in the complete ARCog architecture detail is currently under review. The main proposal is based in the usage of a ROS to control a compatible FCU. Currently this means FCU’s based Openpilot, which has the mavlink interface, and some parrot UAV’s that has bebop_autonomy drivers.
The architecture will be implemented on the ROS Environment along the lines shown in the Figure bellow:
<p align="center">[[Files/FCU_CPU.png]]</p>

<br>
<br>
The cognitive levels where designed to build functionality in accordance with the level of autonomy or decision making of the system. The proposed components layout can be seen in:

<br>
<br>

<p align="center">[[Files/cognitive_levels.png]]</p>

