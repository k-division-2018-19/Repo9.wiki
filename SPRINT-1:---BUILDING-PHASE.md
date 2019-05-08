Sprint 1 Building Phase: -

Subsystem name: - Movement division.

Fabrication plan: - Covered using foam sheet.

Interaction aspect details: - Foam sheet is fixed on the chassis using the nut and bolts.Chassis is connected to wheels which in turn is connected to the conveyor belt. Wheels are driven by dc motors using relay as the motor driver.

# Program: -

int LMup = 8; 

int LMdn = 9; 

int RMup = 6;  

int RMdn = 7;


void setup()

{

  Serial.begin(9600);

  pinMode(LMup,OUTPUT); 

  pinMode(LMdn,OUTPUT);

  pinMode(RMup,OUTPUT);

  pinMode(RMdn,OUTPUT);


} 


void loop() 
{
    
    char input = Serial.read(); 
    switch(input)
    {
     case '1' : forward();  
     break;
     case '2' : backward(); 
     break;
     case '3' : right(); 
     break;
     case '4' : left();
     break;
     case '5' :stopmotor();
     default : break;
    }
}

void forward()
{
  
  digitalWrite(LMup,HIGH); 

  digitalWrite(LMdn,LOW); 

  digitalWrite(RMup,HIGH);

  digitalWrite(RMdn,LOW);

  delay(50);

  digitalWrite(LMup,HIGH); 

  digitalWrite(LMdn,HIGH); 

  digitalWrite(RMup,HIGH);

  digitalWrite(RMdn,HIGH);

}


void backward()

{

  digitalWrite(LMup,LOW); 

  digitalWrite(LMdn,HIGH); 

  digitalWrite(RMup,LOW);

  digitalWrite(RMdn,HIGH);

  delay(50);

  digitalWrite(LMup,HIGH); 

  digitalWrite(LMdn,HIGH); 

  digitalWrite(RMup,HIGH);

  digitalWrite(RMdn,HIGH);

  
}


void left()

{

  digitalWrite(LMup,HIGH); 

  digitalWrite(LMdn,HIGH); 

  digitalWrite(RMup,HIGH);

  digitalWrite(RMdn,LOW);

  delay(50);

  digitalWrite(LMup,HIGH);
 
  digitalWrite(LMdn,HIGH); 

  digitalWrite(RMup,HIGH);

  digitalWrite(RMdn,HIGH);

  
}


void right()

{

  
  digitalWrite(LMup,HIGH); 

  digitalWrite(LMdn,LOW); 

  digitalWrite(RMup,HIGH);

  digitalWrite(RMdn,HIGH);

  delay(50);

  digitalWrite(LMup,HIGH); 

  digitalWrite(LMdn,HIGH); 

  digitalWrite(RMup,HIGH);

  digitalWrite(RMdn,HIGH);

  
}

void stopmotor()

{

  digitalWrite(LMup,HIGH); 

  digitalWrite(LMdn,HIGH); 

  digitalWrite(RMup,HIGH);

  digitalWrite(RMdn,HIGH);

}



Built sub system photo: -

![](https://user-images.githubusercontent.com/47050009/57347533-3a4e5a00-7170-11e9-80a9-1b66eaf78454.jpg)



