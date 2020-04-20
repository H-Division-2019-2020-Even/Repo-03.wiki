### void setup() {
### Serial.begin(9600);
### pinMode(11,INPUT);  // for sensor
### pinMode(3,OUTPUT);  // for motor
### pinMode(4,OUTPUT);  // for LED
### }

### void loop() {
###   int x = digitalRead(11); // reads if peanuts are present
###   if (x == 1){  // if present
###   digitalWrite(3,HIGH); // motor starts
###    digitalWrite(4,HIGH); // LED is on
###    }
###  }