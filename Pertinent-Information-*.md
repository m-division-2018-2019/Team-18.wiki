# Need statement
##  Gesture controlled a robot which picks and places the objects and dispenses at the given point  
 # Gesture Controlled Robot
 Gesture controlled robot is a kind of robot which functions depending upon the signals given through hand gestures. Here one only needs to move the hand to control the robot. Interacting with the devices in 3Dspace is a special, almost a surreal kind of fe## ## filing and applications for gesture-based input are limitless.
Instead of using a remote control with buttons or a joystick, the gestures of the hand are used to control the motion of the robot.
## Existing Solutions
 ## Pick and Place Robot  using Arduino - Spinel Crux L2 

![](https://hackster.imgix.net/uploads/attachments/582736/spinel-crux-l2-758x752_cD0Rbfyyah.jpg?auto=compress%2Cformat&amp;w=680&amp;h=510&amp;fit=max)
## Principle of Hand Gesture Controlled Robot
The first part is getting data from the MPU6050 Accelerometer Gyro Sensor by the Arduino. The Arduino continuously acquires data from the MPU6050 and based on the predefined parameters, it sends data to the RF Transmitter.

The second part of the project is the Wireless Communication between the RF Transmitter and RF Receiver. The RF Transmitter, upon receiving data from Arduino (through the Encoder IC), transmits it through the RF Communication to the RF Receiver.

Finally, the third part of the project is decoding the Data received by the RF Receiver and sending appropriate signals to the Motor Driver IC, which will activate the Wheel Motors of the Robot.

https://www.electronicshub.org/hand-gesture-controlled-robot/#Working_of_Hand_Gesture_Controlled_Robot. 

## Components used
1]Arduino Nano

2]434MHz RF Transmitter

3]HT-12E Encoder IC

4]MPU6050 Accelerometer/Gyroscope Sensor

5]750KΩ Resistor

6]DC Motors

7]Accelerometer

8]HT12D

9]HT12E

10]Servo motor 

### components and their functions
|SI NO|components|working|links|
|-----|----------|-------|-----|
| 01  |Arduino Nano|Arduino Uno is micro-controller board based on the ATmega328P. It has 14 digital input or output pins(of which six can be used as PWM outputs), six analogue inputs, 16 MHz quartz crystal, a USB connection, a power jack, an ICSP header and a reset button. Arduino Uno can be programmed with the Arduino Software(IDE)|https://electronicsforu.com/tag/arduino-uno-projects|
| 02  | capacitors |Capacitor is a passive component that stores energy in the form of an electrostatic field. It consists of two conducting plates separated by insulator material called dielectric. Capacitance also depends on the dielectric constant of the substance separating plates. The capacitor is commonly used in conjunction with transistors in dynamic random access memory(DRAM). They must be recharged thousands of times per second or the DRAM will lose its data.|https://whatis.techtarget.com/definition/capacitor-capacitance|
| 03 | Servo motor   |Servo motor is a linear or rotary actuator that provides fast precision position control for closed loop position-controlled applications. They have a high-speed response due to low inertia and are designed with small diameter and long rotor length. Servo motor work on servo mechanism that uses position feedback to control speed and final position of the motor. It uses encoder or speed feedback and position. This feedback signal is compared with the input command position and produces an error signal. The error signal available at the output of the error detector is not enough to drive motor. Error detector followed by a servo amplifier raises voltage and power level of the error signal and then turns the shaft of the motor to the desired position.|https://www.electronicshub.org/servo-motors/|
| 04 | DC Motors |Working principle of a DC motor. A motor is an electrical machine which converts electrical energy into mechanical energy. The principle of working of a DC motor is that "whenever a current carrying conductor is placed in a magnetic field, it experiences a mechanical force".|https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html| 05 | 10K pot-Variable resistor | Variable resistor or they often called potentiometers are used in many areas of electronics. They are used for volume and gain control as well as a variety of other application. For convenience, variable resistors are made by having a fixed resistor with a variable tapping point. As a result of this arrangement, these devices are often called potentiometers or 'pots' for short. This name is derived from the configuration used for many in the early days of electricity for measuring voltage. Potentiometer consisted of a length of resistance wire with a tapping point that could be moved along the wire the same configuration as that used in these variable resistors.|