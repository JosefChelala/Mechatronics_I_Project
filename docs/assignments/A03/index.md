# A3 – [Topic]

## LED Added and My Final Code I Wrote
Although I could have kept the project finished at the point I stated for the last checkup. I decided to add another indicator to the mix with an LED. The flag is useful for the starting point of the car getting closing to the desired parking spot, it can be hard to know exactly the position I should be once the Flag reaches the top. Furthermore, there is no way to know after it reached the top if I am too close to my garage rack once I pass the flags highest point. So I decided that I could use an LED for the last couple inches of the parking positon. My thoughts was that I could have the LED be a solid color once I reached the exact position that I wanted to be in, and if I get too close 


### Finished Code
```cpp
/*
Arduino parking indicator


How I was able to get the sensor to get distances for my use case
Isaac100 HC-SR04: https://projecthub.arduino.cc/Isaac100/7cabe1ec-70a7-4bf8-a239-325b49b53cd4

Spec Sheet I used for HC-SRO4
https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf

Spec Sheet and Selling Website I used to inform how to use SG90 Servo to its extremes:
https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf
https://www.thingbits.in/products/sg90-micro-gear-servo-motor

From examples given with the Arduino IDE Program
Servo Knob: https://github.com/arduino-libraries/Servo/blob/master/examples/Knob/Knob.ino
Blink Without Delay : https://docs.arduino.cc/built-in-examples/digital/BlinkWithoutDelay/
pulseIn: https://docs.arduino.cc/language-reference/en/functions/advanced-io/pulseIn/


Further includes code that I learned from Mechatronics I, including documentation from examples the Professor gave

I did use AI to just more easily know what the readings the sensor was getting to debug
*/
#include <Servo.h>  // Includes the library for controlling the servo.

Servo myServo;  // Creates a servo object.

int trigPin = 8;   // Sensor trig pin
int echoPin = 7;   // Sensor echo pin
int servoPin = 9;   // Servo pin
int ledPin = 10;   // LED pin

// below is in feet
float safedis = 13.0;   // Max distance of sensor according to spec sheet in feet
float maxdis = 3.55;  // Max safe distance to park car without garage door hitting car (shortened further for safety)
float mindis = 3.2;  // Minimum distance to park car, past this and LED blinks


bool blinking = false; // stops or allows LED from blinking
int ledState = LOW; // Variable for state of LED
unsigned long previousMillis = 0; // Time when LED changed, thanks to Mech I
unsigned long blinkInterval = 250; // Time in milliseconds between LED changes.

void setup() {  
  Serial.begin(115200);    // Starts the Serial Monitor at 115200 baud, recommended in class for more accurate readings

  pinMode(trigPin, OUTPUT);  // Allows the Arduino to trigger the sensor.
  pinMode(echoPin, INPUT);  // Allows the Arduino to read the echo.
  pinMode(ledPin, OUTPUT);  // Allows the Arduino to control the LED.
  digitalWrite(ledPin, LOW);  // Starts with the LED off.

  myServo.attach(servoPin);  // Connects the servo object to pin 9.
  myServo.write(170);  // Starts the flag at 170 degrees.
}

void loop() { 
  // Send pulse to the sensor. Massive Help from user Isaac100
  digitalWrite(trigPin, LOW);  // Makes sure the trigger starts LOW.
  delayMicroseconds(2);   // Waits 2 microseconds.
  digitalWrite(trigPin, HIGH); // Starts the trigger pulse.
  delayMicroseconds(10);    // Keeps the trigger HIGH for 10 microseconds.
  digitalWrite(trigPin, LOW);  // Ends the trigger pulse.

  
  unsigned long duration = pulseIn(echoPin, HIGH); // Measure the echo using the technique in Isaac100's HC-SR04 example.

  if (duration != 0) {  // Only runs if an echo is found
    // Distance formula take from Isaac100 example:
    float distanceCm = duration * 0.0343 / 2; // Turns echo reading into distance in centimeters
    float distance = distanceCm / 30.48; // I added this this make it easier with my measuring tools

    // Heavy influence from the arduino IDE Servo Knob example that shows the idea of scaling an input:
    float dispast = distance - maxdis;  // distance beyond the stop point
    float disrange = safedis - maxdis;  // Range of movement
    float ratio = dispast / disrange; // angle conversion ratio for servo
    float angle = ratio * 170; // Based on ratio it equates certain distances to an angle

    if (angle < 0) { // Stops the serco from trying to go past 0
      angle = 0;       
    }
    if (angle > 170) {   // Stops the serco from trying to go past 170
      angle = 170;  
    }

    myServo.write(angle); // Moves the servo to the angle

  
    if (distance < mindis) {  // When car goes past the minimum distance, makes sure LED is blinking
      if (blinking == false) {  // SKips if LED is already blinking
        blinking = true;
        ledState = HIGH; 
        digitalWrite(ledPin, ledState); // Turns the LED on
        previousMillis = millis();   // Starts the blink timer
      }
    }
    else if (distance <= maxdis) { // When the car is between the min and max distances
      blinking = false; // makes sure the LED isnt blinking
      ledState = HIGH;  // Makes sure LED is on
      digitalWrite(ledPin, ledState);// Turns the LED on
    }
    else {  // When the car is behind the max distance
      blinking = false; // makes sure the LED isnt blinking
      ledState = LOW; Makes sure LED is off
      digitalWrite(ledPin, ledState); // Turns the LED off
    }

    // Needed help from ChatGPT in this section when I was trying to debug, I got it mostly working 
    // but this allows me to more easily tell what is happening
    Serial.print("Distance: ");    // Prints the distance label.
    Serial.print(distance, 3);     // Prints the distance to three decimal places.
    Serial.print(" ft | Echo: ");  // Prints units and the echo label.
    Serial.print(duration);        // Prints the raw echo time.
    Serial.println(" us");         // Prints microseconds and starts a new line.
  }
  else {                            // The sensor did not receive a complete echo.
    Serial.println("NO ECHO");      // Reports the missing reading.
  }
  // With no echo, keep the previous servo position and LED mode.

  // Adapted example codes with examples Professor gave in Mech I class
  unsigned long currentMillis = millis();                // Get the current time in ms.
  unsigned long timePassed = currentMillis - previousMillis; // Time since last LED change.

  if (blinking == true) { // When the car is too close, this blinks the LED
    // More help by merging professor example codes and IDE example code
    if (timePassed >= blinkInterval) { // Check if 250 ms have passed
      previousMillis = currentMillis; // To indicate when LED last changed
      if (ledState == LOW) { // If the LED is off, it turns it on
        ledState = HIGH;               
      }
      else {  // If the LED is off, it turns it on
        ledState = LOW; 
      }
      digitalWrite(ledPin, ledState); // Sets the LED to turn on and off
    }
  }

  // Spec sheet indicates to use higher than 60ms delay
  delay(65);  // Waits 65 ms before starting another measurement, debugging showed 65 was better
}


```


## Code Made Effiecent
After using the code above, I decided to use ChatGPT to make the code more efficient. After discussing with it what I wanted. 


## 


## 

