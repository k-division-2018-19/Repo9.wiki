# Weightage Assigned To Prioritized Objectives
Objectives|Weightage
-|-
Portability| 5
Work in smooth and rugged conditions| 7
Build castle in systematic manner| 5
Stability| 6
Safety| 9

# PUGH Chart
Objectives|Weightage|Design 1|Design 2|Design 3|Design 4
-|-|-|-|-|-
Portability| 5|-|DATUM|-|-
Work in smooth and rugged conditions| 7|++|DATUM|+|+
Build castle in systematic manner| 5|+|DATUM|+|-
Stability| 6|+|DATUM|+|+
Safety| 9|+|DATUM|+|-
Positive Score(+)||34|0|27|13
Negative Score(-)||5|0|5|19
TOTAL|32|29|0|22|-6
# JUSTIFICATIONS
DESIGN 1;

Objective|Score Given|Justification|
-|-|-
Portability|-5|Less portable as compared to datum(termites)|
Works in smooth and rugged conditions|14|Conveyor mechanism works better in smooth and rugged conditions|
Build castle in systematic manner|5|It is slightly good in building castle since it is controlled by user|
Stability|6|It is far more stable as it has firm belts|
Safety|9|It is safer to use as it is controlled by wireless devices|

DESIGN 2; **DATUM**

DESIGN 3;

Objective|Score Given|Justification|
-|-|-
Portability|-5|This is slightly portable as compared freely moving termites|
Works in smooth and rugged conditions|7|This is pretty tough machine and can work in smooth and rugged conditions|
Build castle in systematic manner|5|This can build castle as input given to it in correct order|
Stability|6|It is a still machine, therefore it is pretty stable|
Safety|9|This is a safer machine to use as it is stable and can be controlled remotely|

DESIGN 4;

Objective|Score Given|Justification|
-|-|-
Portability|-5|As compared to datum, this  machine is not so portable since termite-robots are free moving body|
Works in smooth and rugged conditions|7|This machine has pretty good foundation which leads to work in both conditions properly|
Build castle in systematic manner|-5|This cannot build castle in systematic manner because placing the block in correct way is tough(because blocks are held to pipe because of suction)|
Stability|6|It has a firm stability as it has complete uniformity in its base|
Safety|-9|Since this is based on suction mechanism, there is always a danger of other materials getting sucked into pipe while grabbing the block|

The Best Selected Design is Design1;
![](https://user-images.githubusercontent.com/47115842/53224021-4199b780-3699-11e9-87c1-a13b93fcdf63.jpg)

# Functional Tree Clustering to form SubSystems
![](https://user-images.githubusercontent.com/47137788/53228465-4f563980-36a7-11e9-97bc-201be278cc6c.PNG)
# Functional Tree v/s Component Hierarchy
![](https://user-images.githubusercontent.com/47137788/53228224-88da7500-36a6-11e9-9b12-5d449a37509b.png)


# IDENTIFIED SUBSYSTEM
Sl.no.|Sub system name|
-|-|
1|Picking Division|
2|Movement Division|
3|Assembly Division|

# INTERACTION DETAILS BETWEEN SUBSYSTEMS
 | | Subsystem1 | |
-|-|-|
| |Subsystem 2 | subsystem 3|
Energy Interaction| YES | Yes|
Data interaction|NO|YES|
Material Interaction|NO|YES|
Spatial Interaction|No|Yes|

Explanation-Subsystems with picking division,movement and assembly division involves energy interaction that is electrical energy which is used to switch on the device and mechanical energy is used to move and assemble the blocks.Picking division with assembly division involves data interaction.Picking division with assembly division involves material interaction so as to build the castle using materials that is blocks. Picking division with assembly division involves spatial interaction as they are connected by linkage,joints etc.


| | Subsystem2 | |
-|-|-|
| |Subsystem 1| subsystem 3|
Energy Interaction| YES | YES|
Data interaction|NO|NO|
Material Interaction|NO|NO|
Spatial Interaction|YES|YES|

Explanation-Movement division is spatially connected with assembly division and picking division.And the electrical energy passes through all the 3 divisions.Since the movement division is independent of other 2 divisions there is no data and material interaction. 
 


| | Subsystem 3| |
-|-|-|
| |Subsystem 1| subsystem 2|
Energy Interaction| YES | YES|
Data interaction|NO|NO|
Material Interaction|NO|NO|
Spatial Interaction|YES|YES|

Explanation-The electrical energy passes through all the 3 divisions.And since the subsystems are connected either by linkages or joints,all subsystems are spatially interconnected.And since assembly division is independent of other 2 subsystems therefore there is no data and material interaction.







