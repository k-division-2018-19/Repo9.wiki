Sprint 2 Building Phase: -

Subsystem name: - Picking and placing division.

Fabrication plan: - Arms of the robot and the gripper are prepared by acrylic sheets.

Interaction aspect details: - Arms are connected to the base(chassis) using the square cut pieces of acrylic sheet which is connected to the foam sheet placed on the chassis. Arms are interconnected to each other through nut and bolts. At one end of the lower arm a servo motor is connected and another servo motor is connected to acrylic sheet which is placed on chassis. This servo motor is connected to the link arm (made by acrylic sheet). Link arm is also connected to upper end of lower arm. At the front end of the upper arm gripper is mounted which has a toy servo attached to it.

 # Program: - 

#include <Servo.h>

  Servo s1,s2,s3

  int pos1=0;

  int pos2=0;

  int pos3=0;

void setup()

{

  Serial.begin(9600);

  s1.attach(2);

  s2.attach(3);

  s3.attach(10);

} 

void loop() 
{
    
    char input = Serial.read(); 
    switch(input)
    {
     case '6' :s1up();
     break;
     case '7' :s1dn();
     break;
     case '8' :s2up();
     break;
     case '9' :s2dn();
     break;
     case 'C':gripcont();
     break;
     case 'E':gripexpnd();
     default : break;
    }
}
void s1up()

{
    
    if(pos1<180)
    pos1=pos1+10;
    s1.write(pos1);
}

void s1dn()

{     
     
    if(pos1>0)
    pos1=pos1-10;
     s1.write(pos1);
}
void s2up()

{     
    
     if(pos2<180)
     pos2=pos2+10;
     s2.write(pos2);
}
void s2dn()

{     
     
     if(pos2>0)
     pos2=pos2-10;
     s2.write(pos2);
}

void gripcont()

{

  
  pos3=pos3+10;

  s3.write(pos3);

}

void gripexpnd()

{

  
  pos3=pos3-10;

  s3.write(pos3);

}


****
Built sub system photo: -

![](https://user-images.githubusercontent.com/47050009/57351679-6f62a880-7180-11e9-9c0e-ee45d21d2c14.jpg)
