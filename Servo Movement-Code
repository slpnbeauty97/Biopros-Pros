#include <Servo.h>

Servo myservo;

void setup() {
  myservo.attach(8); // using pin 8
}

void loop() {

  // Move from 0 to 180 slowly
  for (int pos = 0; pos <= 180; pos++) {
    myservo.write(pos);
    delay(10); // smaller delay = faster, bigger = slower
  }

  delay(500);

  // Move from 180 back to 0 slowly
  for (int pos = 180; pos >= 0; pos--) {
    myservo.write(pos);
    delay(10);
  }

  delay(1000);
}
