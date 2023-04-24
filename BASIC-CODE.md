![](https://ci3.googleusercontent.com/mail-img-att/AEXG51kcR_2eFetKfHEVSbuWLsQNYxPBxrk6g01R0rW-A25DXUWUhcGto3VnEhGoT3JINJFGF0zSrZSNaO6aOA1-0KW7-Vc9_-TqEkXlt17uO5RHTxbdHXuiZISGPZNbuXVKAIGv57cisvSY74C8uyd-qjKij52rrVlAsSSczWgq7T32hGy3HsyQBUlXkYMaecm9CN-tYDCttxtTUD12SLvdXMEFk6ooHcQr-1OfABWLTOj93FqhEsZ2P8zIM2l9VfwoHrJUI9UYE5QmxbJLUDiFLFrZlKbB1gyayukU2yy9SfljaaG5m8Abs18YOKOtSzA11eT58H6hBlIbNcmsoLwozHGwqVrkCX_WLoO1bNHpriuMAecXBAOAEcVmNOGZSkkj3kZ5qtmh41P48tbGPIi9kmuve-1vZkS2jfMSEwh44lWKh4RDLd8EfMaQFGWigW31lhLbNexGbvOtM-xKFqNrfiInlGdvRhSs2Pwk3LMqfLXTLTKM0AMowfUpHk264DKAUzf0kOSlkPEqy2XKMZHWgdhzxPBGmrTjn6hoh4Rz1blPqUWxoqvC9p58qfgebRD7Jc63NKiLDBf9DTfaCxyxExVn1KuJIjVyb4_5WG7LVqC59rABp7OcgVdcgma5My3FOjFTrLLwF7oSBFXJlgKr0dWpxW7VsodUnxnwuS0jARS-ake_up4aMdLoWwnc5bR-xxQU9Cz2Ffsta_kgPxi7pWMGCvzQVcyB7HKOkCO9LqpeJ7P2QsWSpUJ-IQJ9RKLQmQ6iSlO8BZTHaPeLNSK-kXCSv4hAsMO5cPhhkHYA0_8MsGbPzs_qzwhZOeOa2OqbObfC7S58dGAHQhA6D5DK14oPGu6MEU0t3vVI5TbNeUzwbpKFqsTl9IY2i9OmzdMreRV2aCXIkrNT7k2A02i2ehzsbq9p3DxhTQ2x0IVIhti7f1QWe8eg6DvZsdC5q5Ala-pjDtGVEuw009JBOocahK5yqZ2tAZh3T9lK6Sxdls7tt8hlzkyxmFEbvUhsNbZpladPpNrnBoQTuEM7pQ=s0-l75-ft)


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