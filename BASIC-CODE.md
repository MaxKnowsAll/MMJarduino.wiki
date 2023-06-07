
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

````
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
#include  <LiquidCrystal.h>
LiquidCrystal lcd(1, 2, 4, 5, 6, 7); // rs , en, d4, d5, d6, d7  

// setting animation speed (delay between frames)
int x = 300;
// setting time for Man waiting
int y = 3000;

// START setting all the pixel-art
//setting pixels for standing man:
//step 1 of 1:
  byte stepA1[8] = {B00011,B00111,B00111,B00111,B00111,B00001,B00011,B00111};
  byte stepA2[8] = {B00001,B00001,B00011,B00011,B00011,B00001,B00000,B00001};
  byte stepA3[8] = {B11111,B11111,B11111,B11111,B11111,B11011,B10001,B10001};
  byte stepA4[8] = {B11111,B11111,B11101,B11101,B11111,B11111,B11111,B11111};
  byte stepA5[8] = {B11000,B11100,B11100,B11100,B11100,B10000,B11000,B11100};
  byte stepA6[8] = {B00000,B10000,B11000,B00000,B11000,B11100,B11000,B10000};
  
//setting pixels for running man right:
//step 1 of 3:
  byte stepB1[8] = {B00011,B00011,B00011,B00011,B00001,B00000,B00000,B00000};
  byte stepB2[8] = {B00000,B00001,B00001,B00011,B00011,B00011,B00000,B00001};
  byte stepB3[8] = {B11111,B11111,B11111,B11111,B11111,B11111,B11111,B11110};
  byte stepB4[8] = {B11111,B11111,B11101,B11101,B11111,B11111,B11111,B11111};
  byte stepB5[8] = {B00000,B00000,B10000,B10000,B10000,B00000,B10000,B00000};
  byte stepB6[8] = {B00000,B11000,B00000,B11000,B11100,B11000,B10000,B00000};

//step 2 of 3
  byte stepC1[8] = {B11111,B11111,B11101,B00011,B00111,B01111,B01111,B00111};
  byte stepC2[8] = {B00000,B00001,B00001,B00011,B00011,B00011,B00000,B00111};
  byte stepC3[8] = {B11111,B11111,B11111,B11111,B11111,B10011,B00000,B00000};
  byte stepC4[8] = {B11111,B11111,B11101,B11101,B11111,B11111,B11111,B11111};
  byte stepC5[8] = {B11110,B11110,B01100,B11100,B11100,B11100,B00000,B00000};
  byte stepC6[8] = {B00000,B11000,B00000,B11000,B11100,B11000,B10000,B00000};
  
//step 3 of 3
  byte stepD1[8] = {B00001,B00011,B00111,B00111,B00111,B01111,B01100,B00000};
  byte stepD2[8] = {B00000,B00000,B00001,B00001,B00011,B00011,B00011,B00000};
  byte stepD3[8] = {B11111,B11111,B11111,B11111,B11111,B11111,B11110,B11111};
  byte stepD4[8] = {B00000,B11111,B11111,B11101,B11101,B11111,B11111,B11111};
  byte stepD5[8] = {B10000,B11000,B10000,B00000,B00000,B00000,B00000,B00000};
  byte stepD6[8] = {B00000,B00000,B11000,B00000,B11000,B11100,B11000,B10000};

//setting pixels for man slipping right
//step 1 of 3
  byte slipA1[8] = {B00111,B00111,B00011,B00011,B00001,B01111,B01111,B00111};
  byte slipA2[8] = {B00000,B00011,B00111,B01111,B01111,B00111,B00011,B00111};
  byte slipA3[8] = {B11111,B11111,B11111,B11111,B11111,B11111,B11000,B10000};
  byte slipA4[8] = {B11111,B11111,B11101,B11101,B11111,B11111,B11111,B11111};
  byte slipA5[8] = {B11000,B11000,B10000,B00000,B00000,B00000,B00000,B00000};
  byte slipA6[8] = {B00000,B11000,B00000,B11100,B11100,B11000,B10000,B11000};

//step 2 of 3
  byte slipB1[8] = {B00011,B00011,B00001,B00001,B00000,B00111,B00111,B00011};
  byte slipB2[8] = {B00000,B00001,B00011,B00111,B00111,B00011,B00001,B00011};
  byte slipB3[8] = {B11111,B11111,B11111,B11111,B11111,B11111,B11100,B11000};
  byte slipB4[8] = {B11111,B11111,B11110,B11110,B11111,B11111,B11111,B11111};
  byte slipB5[8] = {B11100,B11100,B11000,B10000,B10000,B00000,B00000,B00000};
  byte slipB6[8] = {B00000,B11000,B10000,B11100,B11110,B11100,B11000,B11100};

//step 3 of 3
  byte slipC1[8] = {B00001,B00001,B00000,B00000,B00000,B00011,B00011,B00001};
  byte slipC2[8] = {B00000,B00000,B00001,B00011,B00011,B00001,B00000,B00001};
  byte slipC3[8] = {B11111,B11111,B11111,B11111,B11111,B11111,B11110,B11100};
  byte slipC4[8] = {B01111,B11111,B11111,B11111,B11111,B11111,B11111,B11111};
  byte slipC5[8] = {B11110,B11110,B11100,B11000,B11000,B10000,B00000,B00000};
  byte slipC6[8] = {B10000,B11100,B11000,B11110,B11111,B11110,B11100,B11110};

//setting pixels for man running left
//step 1 of 3
  byte stepE1[8] = {B00000,B00001,B00001,B00001,B00000,B00000,B00001,B00000};
  byte stepE2[8] = {B00000,B00011,B00000,B00011,B00111,B00011,B00001,B00000};
  byte stepE3[8] = {B11111,B11111,B11111,B11111,B11111,B11111,B11111,B01111};
  byte stepE4[8] = {B11111,B11111,B10111,B10111,B11111,B11111,B11111,B11111};
  byte stepE5[8] = {B11000,B11000,B11000,B11000,B10000,B00000,B00000,B00000};
  byte stepE6[8] = {B00000,B10000,B10000,B11000,B11000,B11000,B10000,B10000};
  
//step 2 of 3
  byte stepF1[8] = {B01111,B01111,B01100,B00111,B00111,B00111,B00000,B00000};
  byte stepF2[8] = {B00000,B00011,B00000,B00011,B00111,B00011,B00001,B00000};
  byte stepF3[8] = {B11111,B11111,B11111,B11111,B11111,B11001,B00000,B00000};
  byte stepF4[8] = {B11111,B11111,B10111,B10111,B11111,B11111,B11111,B11111};
  byte stepF5[8] = {B11111,B11111,B10111,B11000,B11100,B11110,B11110,B11100};
  byte stepF6[8] = {B00000,B10000,B10000,B11000,B11000,B11000,B00000,B11100};
  
//step 3 of 3
  byte stepG1[8] = {B00001,B00011,B00001,B00000,B00000,B00000,B00000,B00000};
  byte stepG2[8] = {B00000,B00000,B00011,B00000,B00011,B00111,B00011,B00001};
  byte stepG3[8] = {B11111,B11111,B11111,B11111,B11111,B11111,B01111,B11111};
  byte stepG4[8] = {B00000,B11111,B11111,B10111,B10111,B11111,B11111,B11111};
  byte stepG5[8] = {B10000,B11000,B11100,B11100,B11100,B11110,B00110,B00000};
  byte stepG6[8] = {B00000,B00000,B10000,B10000,B11000,B11000,B11000,B00000};
  
//setting pixels for man slipping left
//step 1 of 3
  byte slipD1[8] = {B00011,B00011,B00001,B00000,B00000,B00000,B00000,B00000};
  byte slipD2[8] = {B00000,B00001,B00000,B00011,B00111,B00011,B00001,B00011};
  byte slipD3[8] = {B11111,B11111,B11111,B11111,B11111,B11111,B00011,B00001};
  byte slipD4[8] = {B11111,B11111,B10111,B10111,B11111,B11111,B11111,B11111};
  byte slipD5[8] = {B11100,B11100,B11000,B11000,B10000,B11110,B11110,B11100};
  byte slipD6[8] = {B00000,B11000,B11100,B11110,B11110,B11100,B11000,B11100};

//step 2 of 3
  byte slipE1[8] = {B00111,B00111,B00111,B00011,B00001,B00000,B00000,B00000};
  byte slipE2[8] = {B00000,B00011,B00001,B00111,B01111,B00111,B00011,B00111};
  byte slipE3[8] = {B11111,B11111,B11111,B11111,B11111,B11111,B00111,B00011};
  byte slipE4[8] = {B11111,B11111,B01111,B01111,B11111,B11111,B11111,B11111};
  byte slipE5[8] = {B11000,B11000,B10000,B00000,B10000,B11100,B11100,B11000};
  byte slipE6[8] = {B00000,B00000,B11000,B11100,B11100,B11000,B10000,B11000};
  
//step 3 of 3
  byte slipF1[8] = {B01111,B01111,B00111,B00111,B00011,B00001,B00000,B00000};
  byte slipF2[8] = {B00001,B00111,B00011,B01111,B11111,B01111,B00111,B01111};
  byte slipF3[8] = {B11111,B11111,B11111,B11111,B11111,B11111,B01111,B00111};
  byte slipF4[8] = {B11110,B11111,B11111,B11111,B11111,B11111,B11111,B11111};
  byte slipF5[8] = {B00000,B00000,B00000,B00000,B00000,B11000,B11000,B10000};
  byte slipF6[8] = {B00000,B00000,B10000,B11000,B11000,B10000,B00000,B10000};
// END setting all the pixel-art

//setting up basics
void setup() {
 // set up the LCD's number of columns and rows:
 lcd.begin(16,2);
 // clear the LCD screen:
 lcd.clear();
 

        // get the standing man part on the screen:
        standingMan();
       // delay(y);
    lcd.setCursor(3,0);
    lcd.print("Pedestrian");

   lcd.setCursor(3,1);
   lcd.print("Traffic Light"); 
   delay(2000);
   lcd.clear();
   standingMan();
       // delay(y);
    lcd.setCursor(3,0);
    lcd.print("By Maheen,");

   lcd.setCursor(3,1);
   lcd.print("Max, & Joshua"); 
   delay(5000);
        lcd.clear();
        }

//putting all the pieces together in a loop:
void loop() {
 // start the Man animation:
          // run to the the right:
          runningManR();
          // slip to the right:
          ManslipR();
          // now run to the left:
          runningManL();
          // slip to the left:
          ManslipL();
}

// START putting al the pixel-art we defined before in his place for each animation part
// standing man animation part
void standingMan(){
  int a = 0;
  int b = a + 1;
  int c = a + 2;
  lcd.createChar(1, stepA1);
  lcd.createChar(2, stepA2);
  lcd.createChar(3, stepA3);
  lcd.createChar(4, stepA4);
  lcd.createChar(5, stepA5);
  lcd.createChar(6, stepA6);
  lcd.setCursor(a,1);
  lcd.write(1);
  lcd.setCursor(a,0);
  lcd.write(2);
  lcd.setCursor(b,1);
  lcd.write(3);
  lcd.setCursor(b,0);
  lcd.write(4);
  lcd.setCursor(c,1);
  lcd.write(5);
  lcd.setCursor(c,0);
  lcd.write(6);
}

// running man to the right animation part
void runningManR() {
  for (int a=0;a<11;a+=4){
  int b = a + 1;
  int c = a + 2;
  int d = a + 3;
  int e = a + 4;
  int f = a + 5;
  int g = a + 6;
  lcd.clear();
  lcd.createChar(1, stepB1);
  lcd.createChar(2, stepB2);
  lcd.createChar(3, stepB3);
  lcd.createChar(4, stepB4);
  lcd.createChar(5, stepB5);
  lcd.createChar(6, stepB6);
  lcd.setCursor(b,1);
  lcd.write(1);
  lcd.setCursor(b,0);
  lcd.write(2);
  lcd.setCursor(c,1);
  lcd.write(3);
  lcd.setCursor(c,0);
  lcd.write(4);
  lcd.setCursor(d,1);
  lcd.write(5);
  lcd.setCursor(d,0);
  lcd.write(6);
  delay(x);
  lcd.clear();
  lcd.createChar(1, stepC1);
  lcd.createChar(2, stepC2);
  lcd.createChar(3, stepC3);
  lcd.createChar(4, stepC4);
  lcd.createChar(5, stepC5);
  lcd.createChar(6, stepC6);
  lcd.setCursor(c,1);
  lcd.write(1);
  lcd.setCursor(c,0);
  lcd.write(2);
  lcd.setCursor(d,1);
  lcd.write(3);
  lcd.setCursor(d,0);
  lcd.write(4);
  lcd.setCursor(e,1);
  lcd.write(5);
  lcd.setCursor(e,0);
  lcd.write(6);
  delay(x);
  lcd.clear();
  lcd.createChar(1, stepB1);
  lcd.createChar(2, stepB2);
  lcd.createChar(3, stepB3);
  lcd.createChar(4, stepB4);
  lcd.createChar(5, stepB5);
  lcd.createChar(6, stepB6);
  lcd.setCursor(d,1);
  lcd.write(1);
  lcd.setCursor(d,0);
  lcd.write(2);
  lcd.setCursor(e,1);
  lcd.write(3);
  lcd.setCursor(e,0);
  lcd.write(4);
  lcd.setCursor(f,1);
  lcd.write(5);
  lcd.setCursor(f,0);
  lcd.write(6);
  delay(x);
  lcd.clear();
  lcd.createChar(1, stepD1);
  lcd.createChar(2, stepD2);
  lcd.createChar(3, stepD3);
  lcd.createChar(4, stepD4);
  lcd.createChar(5, stepD5);
  lcd.createChar(6, stepD6);
  lcd.setCursor(e,1);
  lcd.write(1);
  lcd.setCursor(e,0);
  lcd.write(2);
  lcd.setCursor(f,1);
  lcd.write(3);
  lcd.setCursor(f,0);
  lcd.write(4);
  lcd.setCursor(g,1);
  lcd.write(5);
  lcd.setCursor(g,0);
  lcd.write(6);
  delay(x);
  }
}

// slipping man the the right animation part
void ManslipR(){
  int a = 13;
  int b = a + 1;
  int c = a + 2;
  lcd.clear();
  lcd.createChar(1, slipA1);
  lcd.createChar(2, slipA2);
  lcd.createChar(3, slipA3);
  lcd.createChar(4, slipA4);
  lcd.createChar(5, slipA5);
  lcd.createChar(6, slipA6);
  lcd.setCursor(a,1);
  lcd.write(1);
  lcd.setCursor(a,0);
  lcd.write(2);
  lcd.setCursor(b,1);
  lcd.write(3);
  lcd.setCursor(b,0);
  lcd.write(4);
  lcd.setCursor(c,1);
  lcd.write(5);
  lcd.setCursor(c,0);
  lcd.write(6);
  delay(x);
  lcd.clear();
  lcd.createChar(1, slipB1);
  lcd.createChar(2, slipB2);
  lcd.createChar(3, slipB3);
  lcd.createChar(4, slipB4);
  lcd.createChar(5, slipB5);
  lcd.createChar(6, slipB6);
  lcd.setCursor(a,1);
  lcd.write(1);
  lcd.setCursor(a,0);
  lcd.write(2);
  lcd.setCursor(b,1);
  lcd.write(3);
  lcd.setCursor(b,0);
  lcd.write(4);
  lcd.setCursor(c,1);
  lcd.write(5);
  lcd.setCursor(c,0);
  lcd.write(6);
  delay(x);
  lcd.createChar(1, slipC1);
  lcd.createChar(2, slipC2);
  lcd.createChar(3, slipC3);
  lcd.createChar(4, slipC4);
  lcd.createChar(5, slipC5);
  lcd.createChar(6, slipC6);
  lcd.setCursor(a,1);
  lcd.write(1);
  lcd.setCursor(a,0);
  lcd.write(2);
  lcd.setCursor(b,1);
  lcd.write(3);
  lcd.setCursor(b,0);
  lcd.write(4);
  lcd.setCursor(c,1);
  lcd.write(5);
  lcd.setCursor(c,0);
  lcd.write(6);
  delay(x);
}

// running man to the left animation part
void runningManL(){
  for (int a=16;a>4;a-=4){
  int b = a - 1;
  int c = a - 2;
  int d = a - 3;
  int e = a - 4;
  int f = a - 5;
  int g = a - 6;
  lcd.clear();
  lcd.createChar(1, stepE1);
  lcd.createChar(2, stepE2);
  lcd.createChar(3, stepE3);
  lcd.createChar(4, stepE4);
  lcd.createChar(5, stepE5);
  lcd.createChar(6, stepE6);
  lcd.setCursor(d,1);
  lcd.write(1);
  lcd.setCursor(d,0);
  lcd.write(2);
  lcd.setCursor(c,1);
  lcd.write(3);
  lcd.setCursor(c,0);
  lcd.write(4);
  lcd.setCursor(b,1);
  lcd.write(5);
  lcd.setCursor(b,0);
  lcd.write(6);
  delay(x);
  lcd.clear();
  lcd.createChar(1, stepF1);
  lcd.createChar(2, stepF2);
  lcd.createChar(3, stepF3);
  lcd.createChar(4, stepF4);
  lcd.createChar(5, stepF5);
  lcd.createChar(6, stepF6);
  lcd.setCursor(e,1);
  lcd.write(1);
  lcd.setCursor(e,0);
  lcd.write(2);
  lcd.setCursor(d,1);
  lcd.write(3);
  lcd.setCursor(d,0);
  lcd.write(4);
  lcd.setCursor(c,1);
  lcd.write(5);
  lcd.setCursor(c,0);
  lcd.write(6);
  delay(x);
  lcd.clear();
  lcd.createChar(1, stepE1);
  lcd.createChar(2, stepE2);
  lcd.createChar(3, stepE3);
  lcd.createChar(4, stepE4);
  lcd.createChar(5, stepE5);
  lcd.createChar(6, stepE6);
  lcd.setCursor(f,1);
  lcd.write(1);
  lcd.setCursor(f,0);
  lcd.write(2);
  lcd.setCursor(e,1);
  lcd.write(3);
  lcd.setCursor(e,0);
  lcd.write(4);
  lcd.setCursor(d,1);
  lcd.write(5);
  lcd.setCursor(d,0);
  lcd.write(6);
  delay(x);
  lcd.clear();
  lcd.createChar(1, stepG1);
  lcd.createChar(2, stepG2);
  lcd.createChar(3, stepG3);
  lcd.createChar(4, stepG4);
  lcd.createChar(5, stepG5);
  lcd.createChar(6, stepG6);
  lcd.setCursor(g,1);
  lcd.write(1);
  lcd.setCursor(g,0);
  lcd.write(2);
  lcd.setCursor(f,1);
  lcd.write(3);
  lcd.setCursor(f,0);
  lcd.write(4);
  lcd.setCursor(e,1);
  lcd.write(5);
  lcd.setCursor(e,0);
  lcd.write(6);
  delay(x);
  }
}

// slipping man to the leftt animation part
void ManslipL(){
  int a = 1;
  int b = a + 1;
  int c = a + 2;
  lcd.clear();
  lcd.createChar(1, slipD1);
  lcd.createChar(2, slipD2);
  lcd.createChar(3, slipD3);
  lcd.createChar(4, slipD4);
  lcd.createChar(5, slipD5);
  lcd.createChar(6, slipD6);
  lcd.setCursor(a,1);
  lcd.write(1);
  lcd.setCursor(a,0);
  lcd.write(2);
  lcd.setCursor(b,1);
  lcd.write(3);
  lcd.setCursor(b,0);
  lcd.write(4);
  lcd.setCursor(c,1);
  lcd.write(5);
  lcd.setCursor(c,0);
  lcd.write(6);
  delay(x);
  lcd.clear();
  lcd.createChar(1, slipE1);
  lcd.createChar(2, slipE2);
  lcd.createChar(3, slipE3);
  lcd.createChar(4, slipE4);
  lcd.createChar(5, slipE5);
  lcd.createChar(6, slipE6);
  lcd.setCursor(a,1);
  lcd.write(1);
  lcd.setCursor(a,0);
  lcd.write(2);
  lcd.setCursor(b,1);
  lcd.write(3);
  lcd.setCursor(b,0);
  lcd.write(4);
  lcd.setCursor(c,1);
  lcd.write(5);
  lcd.setCursor(c,0);
  lcd.write(6);
  delay(x);
  lcd.createChar(1, slipF1);
  lcd.createChar(2, slipF2);
  lcd.createChar(3, slipF3);
  lcd.createChar(4, slipF4);
  lcd.createChar(5, slipF5);
  lcd.createChar(6, slipF6);
  lcd.setCursor(a,1);
  lcd.write(1);
  lcd.setCursor(a,0);
  lcd.write(2);
  lcd.setCursor(b,1);
  lcd.write(3);
  lcd.setCursor(b,0);
  lcd.write(4);
  lcd.setCursor(c,1);
  lcd.write(5);
  lcd.setCursor(c,0);
  lcd.write(6);
  delay(x);
}
````