### Subsystem: Movement Unit

Program
`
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
}
'
### Functionality test report:
The bot follows gesture command(forward,backward,right,left,stop) via Bluetooth module.