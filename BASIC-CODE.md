
![unnamed](https://user-images.githubusercontent.com/131699519/234073689-1602ee3d-1263-4e41-9831-3b4e3c0770d6.jpg)



````
int red = 10;
int yellow = 9;
int green = 8;

void setup(){
    pinMode(red, OUTPUT);
    pinMode(yellow, OUTPUT);
    pinMode(green, OUTPUT);
}

void loop(){
    changeLights();
    delay(15000);
}

void changeLights(){
    // green off, yellow on for 3 seconds
    digitalWrite(green, LOW);
    digitalWrite(yellow, HIGH);
    delay(3000);

    // turn off yellow, then turn red on for 5 seconds
    digitalWrite(yellow, LOW);
    digitalWrite(red, HIGH);
    delay(5000);

    // red and yellow on for 2 seconds (red is already on though)
    digitalWrite(yellow, HIGH);
    delay(2000);

    // turn off red and yellow, then turn on green
    digitalWrite(yellow, LOW);
    digitalWrite(red, LOW);
    digitalWrite(green, HIGH);
    delay(3000);
}
````
Pedestrian crossing

https://user-images.githubusercontent.com/131699519/234373826-42f7ae7d-4063-4109-9642-18befd6e1c05.mov



````
int red = 10;
int yellow = 9;
int green = 8;
int button = 12; // switch is on pin 12

void setup(){
pinMode(yellow,INPUT);
pinMode(green, OUTPUT);
pinMode(button, INPUT);
digitalWrite(green, HIGH);
}

void changeLights(){
// green off, yellow on for 3 seconds
digitalWrite(green, LOW);
digitalWrite(yellow, HIGH);
delay(3000);


}
void loop() {
if (digitalRead(button) == HIGH){
delay(15); // software debounce
if (digitalRead(button) == HIGH) {
changeLights();
// if the switch is HIGH, ie. pushed down - change the lights!
delay(1000); // wait for 15 seconds

}
}
}
````
Apr 25 Progress: Struggling to get dual traffic light to work.
![IMG_6199](https://user-images.githubusercontent.com/131699519/234379054-f6ed56ad-e47d-422f-ae5e-0e80b2e3b03a.jpg)


````
// light one
int red1 = 10;
int yellow1 = 9;
int green1 = 8;

// light two
int red2 = 13;
int yellow2 = 12;
int green2 = 11;

void setup(){
  // light one
  pinMode(red1, OUTPUT);
  pinMode(yellow1, OUTPUT);
  pinMode(green1, OUTPUT);

  // light two
  pinMode(red2, OUTPUT);
  pinMode(yellow2, OUTPUT);
  pinMode(green2, OUTPUT);
}

void loop(){
changeLights();
delay(1000);
}

void changeLights(){
  // turn both yellows on
  digitalWrite(green1, LOW);
  digitalWrite(yellow1, HIGH);
  digitalWrite(yellow2, HIGH);
  delay(1000);

  // turn both yellows off, and opposite green and red
  digitalWrite(yellow1, LOW);
  digitalWrite(red1, HIGH);
  digitalWrite(yellow2, LOW);
  digitalWrite(red2, LOW);
  digitalWrite(green2, HIGH);
  delay(2000);

  // both yellows on again
  digitalWrite(yellow1, HIGH);
  digitalWrite(yellow2, HIGH);
  digitalWrite(green2, LOW);
  delay(3000);

  // turn both yellows off, and opposite green and red
  digitalWrite(green1, HIGH);
  digitalWrite(yellow1, LOW);
  digitalWrite(red1, LOW);
  digitalWrite(yellow2, LOW);
  digitalWrite(red2, HIGH);
  delay(4000);
}
````

April 26th Progress: Figured out why board wasn't working. Cause: MISPLACED WIRING BY MAX.
Code was also rewrote in the process.

https://user-images.githubusercontent.com/131699519/234660334-bb70e249-c190-4117-af91-523b964fe21b.mov

````
// light one
int red1 = 10;
int yellow1 = 9;
int green1 = 8;

// light two
int red2 = 13;
int yellow2 = 12;
int green2 = 11;

void setup(){
  // light one
  pinMode(red1, OUTPUT);
  pinMode(yellow1, OUTPUT);
  pinMode(green1, OUTPUT);

  // light two
  pinMode(red2, OUTPUT);
  pinMode(yellow2, OUTPUT);
  pinMode(green2, OUTPUT);
}

void loop(){
changeLights();
delay(1000);
}

void changeLights(){
  // turn yellows off and turn on first green and second red
  digitalWrite(yellow1, LOW);
  digitalWrite(yellow2, LOW);
  digitalWrite(green1, HIGH);
  digitalWrite(red2, HIGH);
  delay(5000);

  // turn off first green and second red, turn on both yellows
  digitalWrite(green1, LOW);
  digitalWrite(red2, LOW);
  digitalWrite(yellow1, HIGH);
  digitalWrite(yellow2, HIGH);
  delay(3000);

  // turn both yellows off, and now turn on first red and second green
  digitalWrite(yellow1, LOW);
  digitalWrite(yellow2, LOW);
  digitalWrite(red1, HIGH);
  digitalWrite(green2, HIGH);
  delay(5000);

  // turn off first red and second green, turn on both yellows on again
  digitalWrite(red1, LOW);
  digitalWrite(green2, LOW);
  digitalWrite(yellow1, HIGH);
  digitalWrite(yellow2, HIGH);
  delay(3000);
  
}
````
April 27th progress day, got buzzer to activate when green, fixed traffic light to be realistic and Josh got traffic light done same thing as yesterday 
for us.

https://user-images.githubusercontent.com/131699519/234965183-eef52ea2-f244-4c8d-b44a-bc2d12e9d13f.mov

````

// light one
int red1 = 10;
int yellow1 = 9;
int green1 = 8;

// light two
int red2 = 13;
int yellow2 = 12;
int green2 = 11;

//buzzer
int buzzerPin = 7;

void setup() {
  // light one
  pinMode(red1, OUTPUT);
  pinMode(yellow1, OUTPUT);
  pinMode(green1, OUTPUT);

  // light two
  pinMode(red2, OUTPUT);
  pinMode(yellow2, OUTPUT);
  pinMode(green2, OUTPUT);

  // buzzer
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  changeLights();
}

void changeLights() {
  // turn both yellows off, and opposite green and red
  digitalWrite(green1, HIGH);
  digitalWrite(red1, LOW);
  digitalWrite(yellow2, LOW);
  digitalWrite(red2, HIGH);
  digitalWrite(buzzerPin, HIGH);
  delay(7000);

  // turn both yellows on
  digitalWrite(buzzerPin, LOW);
  digitalWrite(green1, LOW);
  digitalWrite(yellow1, HIGH);
  delay(3000);

  // turn both yellows off, and opposite green and red
  digitalWrite(yellow1, LOW);
  digitalWrite(red1, HIGH);
  digitalWrite(red2, LOW);
  digitalWrite(green2, HIGH);
  digitalWrite(buzzerPin, HIGH);
  delay(7000);

  // both yellows on again
  digitalWrite(buzzerPin, LOW);
  digitalWrite(yellow2, HIGH);
  digitalWrite(green2, LOW);
  delay(3000);
}

````
28th- Restarted board and put in 7 digit lcd for cross walk no code today for that board. Josh no luck on board but code is working
![unnamed (2)](https://user-images.githubusercontent.com/131699519/235218948-308adaf4-e515-49ec-85b3-907b0f20a890.jpg)
![unnamed (3)](https://user-images.githubusercontent.com/131699519/235218971-cdde2c11-5436-4704-adf8-a55a95378294.jpg)
````
int red = 10;
int yellow = 9;
int green = 8;
//buzzer
int buzzerPin = 7;
void setup(){
pinMode(red, OUTPUT);
pinMode(yellow, OUTPUT);
pinMode(green, OUTPUT);
pinMode(buzzerPin, OUTPUT);}

void loop(){
changeLights();
delay(15000);
}

void changeLights(){
// green off, yellow on for 3 seconds
digitalWrite(green, LOW);
digitalWrite(yellow, HIGH);
digitalWrite(buzzerPin, HIGH);
delay(3000);

// turn off yellow, then turn red on for 5 seconds
digitalWrite(yellow, LOW);
digitalWrite(red, HIGH);
 digitalWrite(buzzerPin, LOW);
delay(5000);

// red and yellow on for 2 seconds (red is already on though)
digitalWrite(yellow, HIGH);
delay(2000);

// turn off red and yellow, then turn on green
digitalWrite(yellow, LOW);
digitalWrite(red, LOW);
digitalWrite(green, HIGH);
delay(3000);
}
````
![IMG_6243](https://user-images.githubusercontent.com/131699519/235513321-ddd3d067-2bcb-4e37-b2d4-719dd5073c7d.jpg)
![IMG_6242](https://user-images.githubusercontent.com/131699519/235513331-680853ae-edaf-42ba-b70a-e0f22738d03a.jpg)
Joshes code (same as last buzzer code above) works and buzzer makes noise but code doesn't go through arduino.
Me and Maheen have started working the lcd for light switch.
````
May 2 Maheen and Max weren't here. I was trying my luck with the buzzer so far no luck. I have used another code and taken off the other parts for the buzzer. so far it still did not upload to the board using only the traffic light code my board does not want to use the code. it still uses the code that lights up everything
int red = 10;
int yellow = 9;
int green = 8;

void setup(){
    pinMode(red, OUTPUT);
    pinMode(yellow, OUTPUT);
    pinMode(green, OUTPUT);
}

void loop(){
    changeLights();
    delay(15000);
}

void changeLights(){
    // green off, yellow on for 3 seconds
    digitalWrite(green, LOW);
    digitalWrite(yellow, HIGH);
    delay(3000);

    // turn off yellow, then turn red on for 5 seconds
    digitalWrite(yellow, LOW);
    digitalWrite(red, HIGH);
    delay(5000);

    // red and yellow on for 2 seconds (red is already on though)
    digitalWrite(yellow, HIGH);
    delay(2000);

    // turn off red and yellow, then turn on green
    digitalWrite(yellow, LOW);
    digitalWrite(red, LOW);
    digitalWrite(green, HIGH);
    delay(3000);
}
````
![IMG_6268](https://user-images.githubusercontent.com/131699519/236020216-fb9fc2e5-0a84-4203-a930-15a7aaa0be83.jpg)
SOS LCD DISPLAY IS REALLY HARD But little progress we have started again and josh has finished both lights and working on buzzer
````
Watch video, finished the lcd got it to work and moves back and forth
https://user-images.githubusercontent.com/131699519/236288731-be35a1b7-a44c-4216-95d4-8da63a59bcee.mov
````

````
#include <LiquidCrystal.h>

LiquidCrystal lcd(1, 2, 4, 5, 6, 7);
const int shiftDelay = 200; // delay between shifts in milliseconds
const int pauseDelay = 5000; // pause at each end of the display in milliseconds

void setup() {
  lcd.begin(16, 2);
  lcd.setCursor(0, 0);
  lcd.print("MAX SUCKS");
  lcd.setCursor(0, 1);
  lcd.print("aaaa");
}

void loop() {
  // Shift to the right
  for (int i = 0; i < 16; i++) {
    lcd.scrollDisplayRight();
    delay(shiftDelay);
  }
  delay(pauseDelay);
  
  // Shift back to the left
  for (int i = 0; i < 16; i++) {
    lcd.scrollDisplayLeft();
    delay(shiftDelay);
  }
  delay(pauseDelay);
}



````
may 8 Joshua's program for sensor and buzzer

#define echo 2
#define trig 3
#define outA 8// Red LED
#define outB 9// Green LED
#define outC 10// Buzzer
  
float  duration; // time taken by the pulse to return back
float  distance; // oneway distance travelled by the pulse

const int intruderDistance = 10;  // the minimum distance upto which the sensor is able to sense any object

void setup() {

pinMode(trig, OUTPUT);
pinMode(echo, INPUT);

pinMode(outA, OUTPUT);
digitalWrite(outA, LOW);

pinMode(outB, OUTPUT);
digitalWrite(outB, LOW);

pinMode(outC, OUTPUT);
digitalWrite(outC, LOW);
Serial.begin(9600);

}

void loop() {
  
time_Measurement();
distance = (float)duration * (0.0343) / 2;   // calculate the oneway distance travelled by the pulse
Serial.println(distance);
alarm_condition(); 

}

void time_Measurement()
{ // function to measure the time taken by the pulse to return back
digitalWrite(trig, LOW);
delayMicroseconds(2);
digitalWrite(trig, HIGH);
delayMicroseconds(10);
digitalWrite(trig, LOW);
duration = pulseIn(echo, HIGH);
}

void alarm_condition()
{ //function to execute the output commands based on the sensor input
if(distance<=intruderDistance)
{ digitalWrite(outA,HIGH);
digitalWrite(outB,LOW);
analogWrite(outC,200);}
else
{  digitalWrite(outA,LOW);
digitalWrite(outB,HIGH);
analogWrite(outC,0);
}
}
````

https://user-images.githubusercontent.com/131699519/236895240-3c4c4638-7b9d-4a49-ace7-e1209cd6b19a.mov


https://user-images.githubusercontent.com/131699519/236895231-367c9c93-b493-4107-ab0a-fb5d8dd8a211.mov
Got code to display walking man and got buzzer to work with sensor

````
