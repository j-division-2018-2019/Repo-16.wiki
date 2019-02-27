PRIORITIZED OBJECTIVES

1. STABILITY
2. SAFETY
3. EASY TO HANDLE
4. PORTABLE
5. RUGGED

WEIGHTS TO PRIORITISED OBJECTIVES

objectives|weight-age
-|-
stability|8
safety|6
easy to handle| 5
portable| 5
rugged| 7

# PUGH CHART
objectives|weightage|design 1|design 2|design 3|design 4|design 5
-|-|-|-|-|-|-
stability|8|-|datum|0|-|+
safety|6|0|datum|-|+|-
easy to handle| 5|+|datum|0|-|--
portable| 5|0|datum|0|-|--
rugged| 7|-|datum|-|+|+
positive score||5|0|0|13|15
negative score||15|0|13|18|-26
total||-10|0|-13|-5|-11

JUSTIFICATION

DESIGN NO|OBJECTIVE|SCORE GIVEN|JUSTIFICATION
-|-|-|-
1.| STABILITY|-8|Compared to the datum which is having 3 supports this model has only 2 hence is obviously less stable.
|| SAFETY|0|both the device have a harness in the end in case of any mishandling hence are equally stable.
|| EASY TO HANDLE|5|as this design has only 2 supports and has a handy shape its likely easy to handle
|| PORTABLE|0| they are equally portable as both are nearly of the same shape and size.
|| RUGGED|7| comparatively this device is rugged enough as the clamp in the end is strong.
2.| STABILITY|0|DATUM
|| SAFETY|0|DATUM
|| EASY TO HANDLE|0|DATUM
|| PORTABLE|0|DATUM
|| RUGGED|0|DATUM
3.| STABILITY|0|both are equally stable as having four arm has a stable posture and even a triple arm with 2 arms and one harness gives equal stability
|| SAFETY|-6|having a harness gives an extra edge to the safety but four arms is likely to loose balance at times
|| EASY TO HANDLE|0|both are equally easy to handle as both designs use nearly the same mechanism
|| PORTABLE|0|equally portable comparing the shape size and weight of the 2 bodies
|| RUGGED|-7|comparatively the 4 armed is less rugged as in harsh conditions it is likely to fall off the rope, again having an harness gives the machine extra ruggedity
4.| STABILITY|-8|piston mechanism is a bit less stable compared to the datum as there is lot complexity in one movement itself unlike to the 2 arm
|| SAFETY|6|as the piston mechanism has a tight grip on the rope it is less likely to fall down
|| EASY TO HANDLE|-5|the device needs a delicate handling because of the pistons
|| PORTABLE|5| as these is no involvement of gears here the weight is likely reduced supporting portability
|| RUGGED|7| as mentioned above the device is delicate and hence less rugged
5.| STABILITY|8|the device is a combination of piston and arms hence likely to be more stable
|| SAFETY|-6|its likely not safe because using extra mechanisms add a weight to the bottom of the device as gears and pistons both are being used hence chances of body falling are more
|| EASY TO HANDLE|-10|it has 2 mechanisms controlling both of them simultaneously can be a really tedious task 
|| PORTABLE|-10|considering the shape and size and weight of this machine is way heavier than datum and hence less portable
|| RUGGED|+7|as 2 mechanisms are used the device has an extra edge during harsh conditions, if any one mechanism fails the other is to the rescue



# Selected design- DESIGN 2- 2 ARMED 
# GLASS BOX CLUSTERING
![glass_box_2 2](https://user-images.githubusercontent.com/47116151/53481489-5617ee80-3aa3-11e9-9bd2-32b6fb1dab9d.jpg)

# LIST OF SUBSYSTEMS
SL.NO|SUBSYSTEM NAME
-|-
1.|CONTROL UNIT
2.|STORAGE UNIT
3.|TRANSPORT UNIT
4.|BRAKING UNIT

# FUNCTION TREE VERSUS COMPONENT HIERARCHY
![component hierarchy](https://user-images.githubusercontent.com/47072071/53472471-a421f780-3a8d-11e9-9f2d-8ca3b7400c53.png)

# SYSTEM INTERACTION TABLE

## CONTROL UNIT
||STORAGE UNIT|TRANSPORT UNIT|BRAKING UNIT
-|-|-|-
ENERGY INTERACTION|0|0|0|
DATA INTERACTION|1|1|1|
MATERIAL INTERACTION|0|0|0|
SPATIAL INTERACTION|0|0|0|

 EXPLAINATION:
1. data flows from subsystem 1 to subsystem 2
2. data flows from subsystem 1 to subsystem 3
3. data flows from subsystem 1 to subsystem 4


## STORAGE UNIT
||CONTROL UNIT|TRANSPORT UNIT|BRAKING UNIT
-|-|-|-
ENERGY INTERACTION|0|0|0|
DATA INTERACTION|1|1|1|
MATERIAL INTERACTION|0|0|0|
SPATIAL INTERACTION|0|0|0|

EXPLAINATION:
1. data flows from subsystem 2 to subsystem 1
2. data flows from subsystem 2 to subsystem 3
3. data flows from subsystem 2 to subsystem 4


## TRANSPORT UNIT

||STORAGE UNIT|CONTROL UNIT|BRAKING UNIT
-|-|-|-
ENERGY INTERACTION|0|0|0|
DATA INTERACTION|1|1|1|
MATERIAL INTERACTION|0|0|0|
SPATIAL INTERACTION|0|0|0|
EXPLAINATION:
1. data flows from subsystem 3 to subsystem 1
2. data flows from subsystem 3 to subsystem 2
3. data flows from subsystem 3 to subsystem 4


## BRAKING UNIT

||STORAGE UNIT|TRANSPORT UNIT|CONTROL UNIT
-|-|-|-
ENERGY INTERACTION|0|0|0|
DATA INTERACTION|0|0|0|
MATERIAL INTERACTION|0|0|0|
SPATIAL INTERACTION|0|0|0|









