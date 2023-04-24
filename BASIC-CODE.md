![](https://mail.google.com/mail/u/0?ui=2&ik=b3673d8cb0&attid=0.1&permmsgid=msg-f:1764079835315022543&th=187b45438361aacf&view=fimg&fur=ip&sz=s0-l75-ft&attbid=ANGjdJ_gNAAcW_t1ko7DRPmdXZle8l6N7-n8CDpOPlQiTF9SK2f2lqSSy8ys5nOCdPyJSd-KmjzCD9tHYrS6pZw97UefNQTnPe3JrSZ3gK3eNZux3EkTIGQy97YZ8M8&disp=emb&realattid=187b453f43012510e5f1)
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