# Gathering Pertaining Information
## Need Statement: 
Robotics is  current emerging technology in field of science.Hence there is a need of Gesture based robotics which is slowly gaining its momentum in industrial applications. 
## Introduction
Robotics is the new emerging booming field,which will be of great use to society in the coming years.These days many type of wireless robots are being developed and are used in various applications.Robotic arm is controlled wirelessly with help of hand gestures which transmit signals to robot through an auto device fixed on gloves put on hands rather than controlling it manually through a conventional remote controller.Robot moves and acts in manner depending on the gesture made by the fingers and hand from a distance.[1]

![](https://d2t1xqejof9utc.cloudfront.net/screenshots/pics/b9227d1e76039d062d509d281f479037/large.png)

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
[2]Main Components needed for the gesture controlled robotic device are:
### 
* Arduino Mega
* Servo motor(SG 90-three pieces)
* Power supply(5V,12V)
* Metal gear servo MG995
* Bluetooth Module HC-05
### Arduino Mega 2560
![](https://cdn-reichelt.de/bilder/web/xxl_ws/B300/ARDUINO_MEGA_A03.png)
                                            fig 2
#####
The Arduino Mega 2560 is a microcontroller board based on the ATmega2560. It has 54 digital input/output pins (of which 15 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support the microcontroller , simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.[3]
#####
### Servo motor
![](https://tse2.mm.bing.net/th?id=OIP.LAiMBlsxd7VS8zot3LvBnwHaFj&pid=15.1&P=0&w=207&h=156)
                                      fig 4
#####
Servo motor is a linear or rotary actuator that provides fast precesion position control for closed loop position controlled applications.They have a high speed response due to low inertia and are designed with small diameter and long rotor length.Servo motor work on servo mechanism that uses position feedback to control speed and final position of the motor.It uses encoder or speed feedback and position.This feedback signal is compared with the input command position and produces error signal.The error signal available at the output of error detector is not enough to drive motor.Error detector followed by a servo amplifier raises voltage and power level of error signal and then turns the shaft of motor to desired position.[5]

### Power Supply
![](https://tse1.mm.bing.net/th?id=OIP.60QVa4VC9q0z38FGdrjwSwAAAA&pid=15.1&P=0&w=300&h=300)
                                   fig 6
#####
Power supply is a component that supplies power to at least one electric load.As it converts one type of electrical power to another,but it may convert different form of energy such as solar,mechanical,chemical into electrical energy.Power supply provides components with electric power.It is also known as power supply unit,power brick or power adapter.[7]


# components and their working principle 
|SI NO|components used | mechanism or principle|Link|
|-----|----------------|-----------------------|-----|
| 01  |     HC05  |The Bluetooth module HC-05 is a MASTER/SLAVE module.By default the factory setting is SLAVE.The Role of the module (Master or Slave) can be configured only by AT COMMANDS.The slave modules cannot initiate a connection to another Bluetooth device, but can accept connections.Master module can initiate a connection to other devices.The user can use it simply for a serial port replacement to establish connection between MCU and GPS, PC to your embedded project, etc.|https://wiki.eprolabs.com/index.php?title=Bluetooth_Module_HC-05|
|  02  | RC Controller App |The app lets you control the car with either buttons or the phone's accelerometer. A slider bar allows you to control your car's velocity if the car's control circuit has this feature. There are also two buttons for front and back lights. A flashing light lets you know when the phone is connected to the car, and arrows light up letting you know the car's driving direction.|https://sites.google.com/site/bluetoothrccar/|

References:
#####
[1]http://ripublication.com/aeee/80_pp%20%20%20%20601-606.pdf                              
[2]https://circuitdigest.com/microcontroller-projects/diy-arduino-robotic-arm-tutorial                 
[3]https://store.arduino.cc/usa/mega-2560-r3              
[4]https://whatis.techtarget.com/definition/capacitor-capacitance             
[5]https://www.electronicshub.org/servo-motors/         
[6]https://www.electronics-notes.com/articles/electronic_components/resistors/variable-resistors-potentiometers.php
[7]https://www.techopedia.com/definition/1756/power-supply 
             
