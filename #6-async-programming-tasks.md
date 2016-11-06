Build and program these electronic systems:

· a couple (2, 3, 4, ...) leds blinking at different rates (led1 at 1000ms, led2 at 10001, etc)

(`)int time=1000;

// the setup routine runs once when you press reset:
void setup() {
  // initialize the digital pin as an output.
  pinMode(13, OUTPUT);
  pinMode(12, OUTPUT);
  pinMode(11, OUTPUT);
  pinMode(10, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  for(int i=0; i < 4; i++){
  digitalWrite(10+i, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(time+i);               // wait for a second
  digitalWrite(10+i, LOW);    // turn the LED off by making the voltage LOW
  delay(time+i);               // wait for a second
  }

}(`)