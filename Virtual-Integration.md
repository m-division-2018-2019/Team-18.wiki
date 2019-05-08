## Circuit Diagram of the Whole System
![assembly](https://user-images.githubusercontent.com/47062600/54363445-f7509880-4690-11e9-9038-cbae54c9294c.PNG)
## Flow Chart of the Entire System
![FullFlow](https://user-images.githubusercontent.com/47137748/54380027-91740900-46b0-11e9-9fee-1927b4e1f9bf.PNG)
## Bill Of Materials of the Whole system
| Sl no. | Part Name |  Material with which the part is made up of | Description about the part | Quantity required | 
|--------|------------|-----------------------|----------------------------------|----------------------------| 
|  1.  | Wheel | Rubber and plastic |  Diameter is 5 cm and thickness is 2 cm. |  4  |
|  2.  | DC geared motor | ---------|	12 V  |	4 |
|  3.  | Microcontroller | Arduino mega | AT2560 | 1 |
|  4.  | 2 Channel Relay  | ---------| 5 V | 4 |
|  5.  | Battery |--------| 12 V | 1 |
|  6.  | Breadboard | -------| 440 points | 1 |
|  7.  | Base | Acrylic sheet | Length 20 cm and breadth 18 cm | 1 |
|  8.  | Jumping Wires | Tin plated wires | 22 AWG |  20 |
|  9.  |  Single strand wire packet |-----| ------| 1  |
|  10. | HC-05 Bluetooth Serial Module |------|-----| 1 |
|  11. | Micro Servo - FS90R|Consists of Gear box| Power:4.8-6 V ,180 degree rotation,9 gram| 2 |  
|  12. | Metal Gear Servo -MG995|Consists of metal gears,double ball bearings,core-less motor|Power:4.8-7.2 V,55 gram|1|
## Image of assembly of entire system
![IMG-20190504-WA0003](https://user-images.githubusercontent.com/47062600/57349736-d3816e80-7178-11e9-9667-c898ecab5256.jpg)
## Program
`#include<Servo.h>
Servo S1,S2,S3;
int pos1=0;
int pos2=0;
int pos3=0;
void setup()
{
  pinMode(7,OUTPUT);
  pinMode(8,OUTPUT);
  pinMode(9,OUTPUT);
  pinMode(10,OUTPUT);
  pinMode(11,OUTPUT);
  pinMode(12,OUTPUT);
  pinMode(5,OUTPUT);
  pinMode(6,OUTPUT);
  S2.attach(3);
  S1.attach(2);
  S3.attach(4);
  S1.write(pos1);
  S2.write(pos2);
  S3.write(pos3);
  Serial.begin(9600);
}
void loop()
{
  char data;

  data=Serial.read();
  Serial.println(data);

  if(data=='B')
    {
    digitalWrite(7,HIGH);
    digitalWrite(8,LOW);
    digitalWrite(11,HIGH);
    digitalWrite(12,LOW);
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    digitalWrite(9,HIGH);
    digitalWrite(10,LOW);
    
    }
    else if(data=='S')
    {
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(11,LOW);
    digitalWrite(12,LOW);
    digitalWrite(5,LOW);
    digitalWrite(6,LOW);
    digitalWrite(9,LOW);
    digitalWrite(10,LOW);
  
    }
    else if(data=='F')
    {
    digitalWrite(7,LOW);
    digitalWrite(8,HIGH);
    digitalWrite(11,LOW);
    digitalWrite(12,HIGH);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    digitalWrite(9,LOW);
    digitalWrite(10,HIGH);
    
    }

    else if(data=='R')
    {
    digitalWrite(7,LOW);
    digitalWrite(8,HIGH);
    digitalWrite(11,LOW);
    digitalWrite(12,LOW);
    digitalWrite(5,LOW);
    digitalWrite(6,LOW);
    digitalWrite(9,LOW);
    digitalWrite(10,HIGH);

    
    }
    else if(data=='L')
    {
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(11,LOW);
    digitalWrite(12,HIGH);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    digitalWrite(9,LOW);
    digitalWrite(10,LOW);
   
    }
    if(data=='G')
  {
    pos1=pos1+10;
    S1.write (pos1);
  }
  else if(data=='I')
  {
    pos1=pos1-10; 
    S1.write (pos1);
  }
  else if(data=='W')
  {
    pos2=pos2+30; // 20 degree moves
    S2.write (pos2);
  }
  else if(data=='w')
  {
     pos2=pos2+30; // 20 degree moves
    S2.write (pos2);
  }
  else if(data=='H')
  {
    pos3=pos3+30;
    S3.write (pos3);
  }
  else if(data=='J')
  {
    pos3=pos3-30;
    S3.write (pos3);
  }
  else if(data=='U')
  {
    pos2=pos2-30; // 20 degree moves
    S2.write (pos2);
  }
   else if(data=='u')
   {
    pos2=pos2-30; // 20 degree moves
    S2.write (pos2);
   }
}`