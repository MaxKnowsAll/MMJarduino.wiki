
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
![unnamed (1)](https://user-images.githubusercontent.com/131699519/234367529-73b14cb3-0abf-42b1-9960-53a45e86a581.jpg)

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
