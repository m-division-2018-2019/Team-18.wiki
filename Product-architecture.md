## Subsystems
1. Sending and receiving unit.
2. Movement unit.
3. Picking and placing unit.

## Interaction details
 SUBSYSTEM 1

|     |SUBSYSTEM 2|SUBSYSTEM 3|
|------|---------|--------|
|Energy interaction| 0|0|
|Data|1|1|
|Material|0|0|
|Spatial|0|0|

Explanation:-          
    Subsystem 1 sends commands from the sending and receiving unit, hence there is data interaction.Subsystem send the data to pick and place.

 SUBSYSTEM 2

|     |SUBSYSTEM 1|SUBSYSTEM 3|
|------|---------|--------|
|Energy interaction| 0|0|
|Data|1|0|
|Material|0|0|
|Spatial|0|0|

Explanation:-
    Subsystem 2 receive commands from the sending and receiving  moving unit, hence there is data interaction.Subsystem receive data to pick and place.

 SUBSYSTEM 3


|     |SUBSYSTEM 1|SUBSYSTEM 2|
|------|---------|-------|
|Energy interaction| 0|0|
|Data|0|0|
|Material|0|0|
|Spatial|0|0|

Explanation:
   There is no interaction with the other subsystems. 