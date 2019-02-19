# Problem Definition
Design a system which should be able to pick and place objects based on User's Gestures,and should be able to respond quickly.It must have command range(operational range) of about 10 meters. It should be light weight and cost must not exceed Rs.5000/-, and height should be under 1ft. The weight of the objects to be picked up should be under 500 grams.It should pick up object quickly with precision and also place them at desired location, and it should notify the user when it is crossing the operational range.
# Black Box
![black box](https://user-images.githubusercontent.com/47062600/53005091-81259100-3458-11e9-92ad-01002210cbe1.PNG)
# Functional Tree
![](https://user-images.githubusercontent.com/47137748/53008883-5a6b5880-3460-11e9-8079-78368614bdac.PNG)
# Glass Box
![](https://user-images.githubusercontent.com/47137748/53008869-52131d80-3460-11e9-8a0b-1dd815f1418d.PNG)


# Morphological chart
|Sl no.|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|------|----------|--------|----|-----|------|
|1|1.1)Sending Data|Mobile app|Flex Hand Gloves|Bluetooth|RF Transmitter|
|2|1.2)Receiving Data|Image Processing|Micro-controller|RF Receiver|Bluetooth|
|2|2.1)Movement|3 Wheels|Track Wheels|Rollers|4 wheels| 
|3|2.2)Methods to Pick and place|Gear based Gripper|Pneumatic Gripper|Claw gripper|Servo Electric Grabber| 
|4|3.1)Mechanism|Gear|Rack and Pinion|Magnet|Four bar|
|5|4.1)Sound Notification|NE555 piezo|Electromagnetic Buzzer|Passive Buzzer|Audio Jack| 

![](https://robotics.kawasaki.com/ja1/xyz/en/1803-01/img/1803-01_ph02.jpg)