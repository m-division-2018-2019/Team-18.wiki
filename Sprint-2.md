### Subsystem: Picking and Placing Unit
### Fabrication plan :
* Assemble all the links which are made up of acrylic sheet and joined with washers, screws and nuts.
### Built subsystem photo
![Screenshot (53)](https://user-images.githubusercontent.com/47138745/56755021-2556eb80-67ac-11e9-991e-e7efc223c0be.png)

![Screenshot (55)](https://user-images.githubusercontent.com/47138745/56755313-e07f8480-67ac-11e9-92b5-7b25cef52a63.png)


3D model
![Screenshot (13)](https://user-images.githubusercontent.com/47138745/57231049-5ac6c900-7037-11e9-9d88-e8ee6978a73b.png)




### Program

    #include<Servo.h>
    Servo S1,S2,S3;
    int pos1=0;
    int pos2=0;
    int pos3=0;

    void setup()
    {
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
     pos2=pos2+30; 
     S2.write (pos2);
    }

    else if(data=='w')
    {
     pos2=pos2+30; 
     S2.write (pos2);
    }

    else if(data=='U')
    {
      pos2=pos2-30; 
      S2.write (pos2);
    }

    else if(data=='u')
    {
      pos2=pos2-30; 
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

### Functionality test report:
Gripper picks and places a box with help of gesture controlled via Bluetooth module and RC controller app.