# Gathering Pertaining Information
## Need Statement: 
Robotics is  current emerging technology in field of science.Hence there is a need of Gesture based robotics which is slowly gaining its momentum in industrial applications. 
## Introduction
Robotics is the new emerging booming field,which will be of great use to society in the coming years.These days many type of wireless robots are being developed and are used in various applications.Robotic arm is controlled wirelessly with help of hand gestures which transmit signals to robot through an auto device fixed on gloves put on hands rather than controlling it manually through a conventional remote controller.Robot moves and acts in manner depending on the gesture made by the fingers and hand from a distance.[1]

![](https://i.ytimg.com/vi/piU4-JfBWEU/maxresdefault.jpg)

fig 1
--------------------------
1.Some of the Sources for information are:
We searched through internet,YouTube videos and other online sites.
#####
2.Existing solutions to our need statement : 
https://www.youtube.com/watch?v=QDZi815duTo
* In this case we can use our smartphone orientation sensor to control a robotic arm.The servo motors are controlled by the orientation sensors data through mapping function,and the grabber is controlled with proximity sensor.
#####
https://www.youtube.com/watch?v=_BdAGCs56NI
* It is microcontroller based project kit allows user to control robotic arm wirelessly using hand motions.
#####
https://www.youtube.com/watch?v=Q1O_wVTt_VM
* Flex sensing glove made with sensors from strips of Velostat that controls 3D printed robotic arm.
#####
 https://www.youtube.com/watch?v=uWDuePQoSIs
* It is made of bluetooth controlled robotic arm using arduino.
#####
3.Referred Websites are:
* https://www.youtube.com/watch?v=ysECFSmehhY
* https://www.youtube.com/watch?v=ouda7E6OGUU
* https://www.youtube.com/watch?v=AUseKV4cGWU
* https://www.youtube.com/watch?v=Us62Z9nC6wM
* https://www.youtube.com/watch?v=_BdAGCs56NI
* https://www.youtube.com/watch?v=ebx1oecOEl4
* https://www.youtube.com/watch?v=5z5evInThP4
#####
4.
[2]Components and sub-components needed for the gesture controlled robotic arm are:
### 
* Arduino Mega
* Servo motor(SG 90-three pieces)
* Power supply(5V,12V)
* Metal gear servo-MG995
### Arduino Mega 2560
![](https://cdn-reichelt.de/bilder/web/xxl_ws/B300/ARDUINO_MEGA_A03.png)
                                            fig 2
#####
The Arduino Mega 2560 is a microcontroller board based on the ATmega2560. It has 54 digital input/output pins (of which 15 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support the microcontroller , simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.[3]
### 1000 µF Capacitor
![](https://tse4.mm.bing.net/th?id=OIP.yf7Sm5hvMgCxEbjTmu5G2gAAAA&pid=15.1&P=0&w=206&h=168)
                                 fig 3
#####
Capacitor is a passive component that stores energy in the form of an electrostatic field.It consists of two conducting plates separated by insulator material called dielectric.Capacitance also depends on dielectric constant of the substance separating plates.Capacitor is commonly used in conjunction with transistors in dynamic random access memory(DRAM).They must be recharged thousands of times per second or the DRAM will lose its data.[4]
### Servo motor
![](https://tse2.mm.bing.net/th?id=OIP.LAiMBlsxd7VS8zot3LvBnwHaFj&pid=15.1&P=0&w=207&h=156)
                                      fig 4
#####
Servo motor is a linear or rotary actuator that provides fast precesion position control for closed loop position controlled applications.They have a high speed response due to low inertia and are designed with small diameter and long rotor length.Servo motor work on servo mechanism that uses position feedback to control speed and final position of the motor.It uses encoder or speed feedback and position.This feedback signal is compared with the input command position and produces error signal.The error signal available at the output of error detector is not enough to drive motor.Error detector followed by a servo amplifier raises voltage and power level of error signal and then turns the shaft of motor to desired position.[5]
### 10K pot-Variable resistor
![](https://tse3.mm.bing.net/th?id=OIP.gcZZ2pJjypeX2kOnqnnQvgHaIr&pid=15.1&P=0&w=300&h=300)
                                     fig 5
#####
Variable resistor or they often called potentiometers are used in many areas of electronics.They are used for volume and gain control as well as a variety of other application.For convenience variable resistors are made by having a fixed resistor with a variable tapping point.As result of this arrangement these devices are often called potentiometers or 'pots' for short.This name is derived from the configuration used for many in early days of electricity for measuring voltage. Potentiometer consisted of length of resistance wire with a tapping point that could be moved along the wire the same configuration as that used in these variable resistors.[6]
### Power Supply
![](https://tse1.mm.bing.net/th?id=OIP.60QVa4VC9q0z38FGdrjwSwAAAA&pid=15.1&P=0&w=300&h=300)
                                   fig 6
#####
Power supply is a component that supplies power to at least one electric load.As it converts one type of electrical power to another,but it may convert different form of energy such as solar,mechanical,chemical into electrical energy.Power supply provides components with electric power.It is also known as power supply unit,power brick or power adapter.[7]


# components and their working principle 
|SI NO|components used | mechanism or principle|links|
|-----|----------------|-----------------------|-----|
| 01  |   MPU6050      |The MPU6050 is one of the most commonly used Sensor Modules by hobbyists and enthusiasts. It consists of Accelerometer and Gyroscope on the same IC and provides 6 Degrees of Freedom (3-axis of Accelerometer and 3-axis of Gyroscope).                            |https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 02  |RF Transmitter and Receiver Modules|This is a ASK Hybrid Transmitter and receiver module operates at 433Mhz frequency. This module has a crystal stabilized oscillator for maintain accurate frequency control for best range. There we have to need only one antenna externally for this module.|https://circuitdigest.com/electronic-circuits/rf-controlled-robot-without-microcontroller/|
| 03  |  HT12E          |HT12E starts working with a low signal on the TE pin. After receiving a low signal the HT12E starts the transmission of 4 data bits as shown in the timing diagram above. And the output cycle will repeats based on the status of the TE pin in the IC. If the TE pin retains the low signal the cycle repeats as long as the low signal in the TE pin exists. The encoder IC will be in standby mode if the TE pin is disabled and thus the status of this pin was necessary for encoding process. The address of these bits can be set through A0 – A7 and the same scheme should be used in decoders to  retrieve the signal bits.                   |https://www.gadgetronicx.com/working-of-ht12e-encoder-ic/|
| 04  |    HT12D        |HT12D converts the serial input into parallel outputs. It decodes the serial addresses and data received by, say, an RF receiver, into parallel data and sends them to output data pins. The serial input data is compared with the local addresses three times continuously. The input data code is decoded when no error or unmatched codes are found. A valid transmission in indicated by a high signal at VT pin.|https://www.engineersgarage.com/electronic-components/ht12d-datasheet|  







References:
#####
[1]http://ripublication.com/aeee/80_pp%20%20%20%20601-606.pdf                              
[2]https://circuitdigest.com/microcontroller-projects/diy-arduino-robotic-arm-tutorial                 
[3]https://store.arduino.cc/usa/mega-2560-r3              
[4]https://whatis.techtarget.com/definition/capacitor-capacitance             
[5]https://www.electronicshub.org/servo-motors/         
[6]https://www.electronics-notes.com/articles/electronic_components/resistors/variable-resistors-potentiometers.php
[7]https://www.techopedia.com/definition/1756/power-supply 
             
