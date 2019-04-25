### Subsystem : Picking and placing unit
### Built subsystem photo



### Program
 `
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
  }` 