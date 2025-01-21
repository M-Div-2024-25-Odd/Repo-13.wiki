const int irSensor1 = 11; 

const int irSensor2 = 12;

void setup() 

{

 pinMode(4,OUTPUT); //Dc of Crankslide

 pinMode(5,OUTPUT); //Dc of Crank slider

 pinMode(6,OUTPUT); //Dc of Blade

 pinMode(7,OUTPUT); //Dc of Blade

 pinMode(8,OUTPUT); //Dc of Rack and Pinion

 pinMode(9,OUTPUT); //Dc of Rack and Pinion

 pinMode(10,OUTPUT); //DC of Conveyor Belt

 pinMode(11,OUTPUT); //DC of Conveyor Belt

 pinMode(12,INPUT); //IR sensor near Blade

 pinMode(13,INPUT); //IR sensor near Conveyor belt

}

void loop() 

{

 int sensor1Value = digitalRead(irSensor1);

 int sensor2Value = digitalRead(irSensor2);

 if (sensor1Value == LOW )

 {

  digitalWrite(4,HIGH);

  digitalWrite(5,LOW);

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW);

  digitalWrite(8,LOW);

  digitalWrite(9,LOW);

  digitalWrite(10,LOW);

  digitalWrite(11,LOW);

  delay(100);

 }

 delay(100000);

 if(sensor2Value == LOW )

 {

  digitalWrite(4,LOW);

  digitalWrite(5,LOW);

  digitalWrite(6,LOW);

  digitalWrite(7,LOW);

  digitalWrite(8,HIGH);

  digitalWrite(9,LOW);

  digitalWrite(10,HIGH);

  digitalWrite(11,LOW);

 }

}