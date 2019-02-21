## Subsystems
1. Sending and receiving unit.
2. Movement unit.
3. Pick and place unit.
4. Notification unit.

## Interaction details
 SUBSYSTEM 1

|     |SUBSYSTEM 2|SUBSYSTEM 3|SUBSYSTEM 4|
|------|---------|--------|------|
|Energy interaction| 0|0|0|
|Data|1|1|1|
|Material|0|0|0|
|**Spatial|0|0|1|**

Explanation:-          
    Subsystem 1 sends commands from the sending and receiving unit, hence there is data interaction.Subsystem send the data to pick and place,the notification unit is spatially connected to the sending and receiving unit.

 SUBSYSTEM 2

|     |SUBSYSTEM 1|SUBSYSTEM 3|SUBSYSTEM 4|
|------|---------|--------|------|
|Energy interaction| 0|0|0|
|Data|1|0|0|
|Material|0|0|0|
|Spatial|0|0|0|

Explanation:-
    Subsystem 2 receive commands from the sending and receiving  moving unit, hence there is data interaction.Subsystem receive data to pick and place,the notification unit is spatially connected to the sending and receiving unit.

 SUBSYSTEM 3


|     |SUBSYSTEM 1|SUBSYSTEM 2|SUBSYSTEM 4|
|------|---------|--------|------|
|Energy interaction| 0|0|0|
|Data|0|0|1|
|Material|0|0|0|
|Spatial|0|0|0|

Explanation:
    After picking and placing a object, it sends data to notification unit.

 SUBSYSTEM 4

|     |SUBSYSTEM 1|SUBSYSTEM 2|SUBSYSTEM 3|
|------|---------|--------|------|
|Energy interaction| 0|0|0|
|Data|1|0|0|
|Material|0|0|0|
|Spatial|1|0|0|

Explanation:
       Notification unit has an interaction with data and it is spatially connected to sending and receiving unit. 