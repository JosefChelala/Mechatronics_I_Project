# Project Check In Part 2 

## LED Added and My Final Code I Wrote
Although the project was originally finished, I decided to add another indicator to the mix with an LED. The flag is useful for the starting point of the car getting closing to the desired parking spot, but it can be hard to know exactly the position I should be once the Flag reaches the top. Furthermore, there is no way to know after it reached the top if I am too close to my garage rack once I pass the flags highest point. So I decided that I could use an LED for the last couple inches of the parking position. My idea was that I could have the LED stay on once I reached the exact position that I wanted to be in, and if I get too close, I will have the LED blink to send that message.


### Finished Code
Using other example code given as part of Arduino IDE (I also linked their github source page) and example code given to us in class, I was able to get exactly what I wanted after a lot of trial and error. A problem with my setup is that there seems to be some sort of interference affecting the sensors data after looking at the debug output. The spec sheet said it should only be fluctuating at an equivalent of 3mm, but it was fluctuating .3 inches at the worst. So I decided on using a range of distances. Honestly, interference or not, I should have done that in the first place since being at an exact position with the car is really hard to do. Below is the last code I think I am honestly going to write after spending at least 12 hours writing over a couple days.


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
      ledState = LOW; // Makes sure LED is off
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

### Video of the Code Working
<iframe width="560" height="315" src="https://www.youtube.com/embed/_A4nvFK2JMM?si=UTChquexxIh60btS" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Code Made Efficient
As stated last week, I feel as though that I needed to somehow make this code more efficient. Timing is essential for this project to work correctly, so reducing any delays can be beneficial to the product, even at a fraction of a second. I honestly have very little experience with using an Arduino so I really don't know how to do this. After spending way too long on the code, I decided that it would be fair for me to finally use AI to revamp it. I decided to use ChatGPT to make the code more efficient and to fix up some issues I noticed with it. I discussed what I wanted: mainly for the code to be more efficient (obviously), to make the flag jitter less while rotating, and to try to reduce the fluctuation with the sensor's readings. In return, well, it did a lot and I can currently only understand some of it. The most obvious difference is that it sorted and grouped the code based on the specific function a section of the code was to be used for. Doing so with titles and custom void functions. Next, I noticed that it skipped over certain parts of my code such as converting the echo responses into units of measurements and made the entire debug section option with a variable at the start of the code. Also, include another Arduino package that seemed to add more efficient functions, variable types and maybe even more raw ways for the Arduino to run code. For example, it seems the code uses uint32_t and uint8_t as variable types to make storage and usage of the code more efficient. Lastly, after a deeper discussion on fixing the jitter and fluctuations, it later added a smoothing function for the servo and little techniques to make sure certain sensor readings are valid. These are all things I never would have come up with in my own, and it completely blew my mind once it was all said and done. Although, I think it only made the overall code just barely more efficient in execution, but it certainly did succeded in helping the flag to move smoother and let the sensor record a little better.
### Assisted Code
```cpp
#include <Arduino.h>  // Provides Arduino pin, timing, and serial functions.
#include <Servo.h>    // Provides servo motor control.

#define DEBUG 1       // 1 enables Serial Monitor; 0 removes debugging code.

Servo myServo;        // Creates the servo control object.

// -------------------- Pin assignments --------------------
const uint8_t trigPin  = 8;  // Sends the ultrasonic trigger pulse.
const uint8_t echoPin  = 7;  // Receives the ultrasonic echo pulse.
const uint8_t servoPin = 9;  // Sends position commands to the SG90.
const uint8_t ledPin   = 10; // Controls the stop/warning LED.

// -------------------- Timing (microseconds) --------------------
const unsigned long measurementIntervalUs = 65000UL; // 65 ms between triggers.
const unsigned long servoIntervalUs = 20000UL;        // 20 ms between servo steps.
const unsigned long echoTimeoutUs = 26000UL;          // Maximum echo wait: 26 ms.
const unsigned long blinkIntervalUs = 250000UL;        // 250 ms ON/OFF: 2 Hz.

// -------------------- Distance endpoints --------------------
// Echo times assume a speed of sound of 343 m/s.
const uint16_t minEchoUs   = 6309;  // About 3.55 ft: servo reaches 0 degrees.
const uint16_t maxEchoUs   = 23104; // About 13 ft: servo reaches 170 degrees.
const uint16_t blinkEchoUs = 5687;  // About 3.20 ft: blinking threshold.
const uint16_t echoRangeUs = maxEchoUs - minEchoUs; // Span used for interpolation.

// -------------------- Servo settings --------------------
const uint8_t maxServoAngle = 170; // Maximum nominal servo angle.
const uint8_t ledAngleLimit = 3;   // Bypass smoothing in the final 3 degrees.
const int minPulseUs = 544;        // Existing nominal 0-degree pulse width.
const int maxPulseUs = 2296;       // Existing nominal 170-degree pulse width.
const int pulseRangeUs = maxPulseUs - minPulseUs; // Servo pulse-width span.
const uint8_t smoothSteps = 3;     // Split upward movement into three commands.

// -------------------- Timing state --------------------
unsigned long lastMeasurementUs; // Time the last measurement began.
unsigned long lastServoUs;       // Time of the last smoothing step.
unsigned long triggerTimeUs;     // Time the trigger pulse ended.
unsigned long echoStartUs;       // Time the echo pin first went HIGH.
unsigned long lastBlinkUs;       // Time the LED last changed during blinking.

// -------------------- Servo state --------------------
int currentPulse = maxPulseUs; // Most recently commanded pulse, not measured position.
int targetPulse = maxPulseUs;  // Desired pulse calculated from the sensor.
uint8_t stepsRemaining = 0;    // Number of pending smoothing steps.

// -------------------- LED state --------------------
enum LedMode {                 // Defines the three possible LED modes.
  LED_OFF,                     // Farther than 3.55 ft.
  LED_SOLID,                   // Approximately 3.20 to 3.55 ft.
  LED_BLINK                    // Closer than approximately 3.20 ft.
};
LedMode ledMode = LED_OFF;     // Starts with the LED off.
bool ledState = false;        // Tracks the actual commanded LED output.

// -------------------- Sensor state --------------------
enum EchoState {               // Defines the stages of a measurement.
  IDLE,                        // Waiting to start a new measurement.
  WAITING_FOR_RISE,             // Waiting for the echo pin to go HIGH.
  WAITING_FOR_FALL              // Waiting for the echo pin to return LOW.
};
EchoState echoState = IDLE;    // Starts with no measurement in progress.

#if DEBUG                     // Include these variables only in debug mode.
unsigned long reportDuration = 0; // Stores the raw echo duration for printing.
bool reportPending = false;       // Indicates that a new report is ready.
#endif                        // End of debug-only variables.

// Explicit declaration ensures Arduino sees the custom enum type first.
void setLedMode(LedMode newMode, unsigned long now);

// -------------------- Servo output --------------------
void setServoPulse(int pulse) { // Sends a new pulse width when needed.
  if (pulse != currentPulse) {  // Avoids repeating an unchanged command.
    myServo.writeMicroseconds(pulse); // Commands a finer-resolution position.
    currentPulse = pulse;       // Remembers the most recent command.
  }
}

// -------------------- LED mode --------------------
void setLedMode(LedMode newMode, unsigned long now) {
  if (newMode == ledMode) return; // Do not reset the timer if the mode is unchanged.
  ledMode = newMode;             // Stores the newly selected mode.
  lastBlinkUs = now;             // Resets the blinking timer on a mode change.
  ledState = (ledMode != LED_OFF); // Starts solid or blinking mode with LED on.
  digitalWrite(ledPin, ledState ? HIGH : LOW); // Applies the new LED output.
}

// -------------------- Process a valid echo --------------------
void processEcho(unsigned long duration, unsigned long now) {
#if DEBUG
  reportDuration = duration; // Saves the original, unclamped measurement.
  reportPending = true;      // Schedules a serial report after the measurement.
#endif

  // Select LED mode before clamping the distance for servo control.
  if (duration < blinkEchoUs) {         // Below about 3.20 ft.
    setLedMode(LED_BLINK, now);         // Warns the driver that the car is too close.
  } else if (duration <= minEchoUs) {   // About 3.20 to 3.55 ft, inclusive.
    setLedMode(LED_SOLID, now);         // Indicates the intended stopping zone.
  } else {                             // Farther than about 3.55 ft.
    setLedMode(LED_OFF, now);           // Leaves the LED off during approach.
  }

  // Clamp only the servo calculation to its operating range.
  if (duration < minEchoUs) duration = minEchoUs; // Hold 0 degrees when closer.
  if (duration > maxEchoUs) duration = maxEchoUs; // Hold 170 degrees when farther.
  uint32_t offset = duration - minEchoUs; // Distance above minimum in echo units.

  // Convert echo time to the nearest whole nominal degree for the smoothing rule.
  uint8_t angle = (offset * maxServoAngle + echoRangeUs / 2) / echoRangeUs;
  // Convert echo time directly to pulse width, retaining finer position resolution.
  targetPulse = minPulseUs + (offset * pulseRangeUs + echoRangeUs / 2) / echoRangeUs;

  if (angle <= ledAngleLimit) { // Reaching the final 3 nominal degrees.
    stepsRemaining = 0;        // Cancels any unfinished smoothing steps.
    setServoPulse(targetPulse); // Commands the stop-area position immediately.
    return;                    // Skips ordinary movement smoothing.
  }

  if (targetPulse < currentPulse) {    // Decreasing angle raises the flag.
    stepsRemaining = smoothSteps;     // Schedules three upward position updates.
    lastServoUs = now - servoIntervalUs; // Makes the first step due immediately.
  } else {                             // Lowering the flag, or holding position.
    stepsRemaining = 0;                // Cancels pending smoothing.
    setServoPulse(targetPulse);        // Commands the new position directly.
  }
}

// -------------------- Non-blocking ultrasonic measurement --------------------
void updateSensor(unsigned long now) {
  if (echoState != IDLE && now - triggerTimeUs >= echoTimeoutUs) {
    echoState = IDLE; // Abandons an incomplete measurement after 26 ms.
#if DEBUG
    reportDuration = 0;   // Zero marks a missing echo, not zero distance.
    reportPending = true; // Requests a NO ECHO message.
#endif
    return; // Retains the last valid target and LED mode.
  }

  switch (echoState) { // Runs the appropriate stage without waiting in a loop.
    case IDLE: // No measurement currently active.
      if (now - lastMeasurementUs >= measurementIntervalUs &&
          digitalRead(echoPin) == LOW) { // Time for a new trigger, echo line idle.
        lastMeasurementUs = now;         // Records this measurement's start time.
        digitalWrite(trigPin, LOW);      // Ensures the trigger starts LOW.
        delayMicroseconds(2);            // Gives the trigger a clean LOW period.
        digitalWrite(trigPin, HIGH);     // Begins the ultrasonic trigger pulse.
        delayMicroseconds(10);           // Holds HIGH for the required 10 us.
        digitalWrite(trigPin, LOW);      // Ends the trigger pulse.
        triggerTimeUs = micros();       // Records when the echo wait began.
        echoState = WAITING_FOR_RISE;    // Advances to the next measurement stage.
      }
      break; // Returns control to the other tasks.

    case WAITING_FOR_RISE: // Looking for the start of the echo pulse.
      if (digitalRead(echoPin) == HIGH) { // Detects the rising edge.
        echoStartUs = micros();          // Records the pulse start time.
        echoState = WAITING_FOR_FALL;    // Advances to the falling-edge stage.
      }
      break; // Returns control while waiting for the echo.

    case WAITING_FOR_FALL: // Looking for the end of the echo pulse.
      if (digitalRead(echoPin) == LOW) { // Detects the falling edge.
        unsigned long duration = micros() - echoStartUs; // Calculates pulse width.
        echoState = IDLE;               // Marks the measurement as complete.
        if (duration > 0) processEcho(duration, micros()); // Uses a valid duration.
      }
      break; // Returns control to the other tasks.
  }
}

// -------------------- Smooth upward motion --------------------
void updateServo(unsigned long now) {
  if (stepsRemaining == 0) return; // No smoothing movement is scheduled.
  if (now - lastServoUs < servoIntervalUs) return; // Wait until the next 20 ms step.
  lastServoUs = now; // Records the time of this step.
  int difference = targetPulse - currentPulse; // Calculates the remaining movement.
  int nextPulse = currentPulse + difference / stepsRemaining; // Takes one step.
  stepsRemaining--; // Counts one completed step.
  if (stepsRemaining == 0) nextPulse = targetPulse; // Reaches the exact target.
  setServoPulse(nextPulse); // Commands the new intermediate position.
}

// -------------------- Non-blocking LED blinking --------------------
void updateLed(unsigned long now) {
  if (ledMode != LED_BLINK) return; // Solid and off modes require no blinking.
  if (now - lastBlinkUs >= blinkIntervalUs) { // Checks if 250 ms have elapsed.
    lastBlinkUs = now; // Restarts the timer for the next transition.
    ledState = !ledState; // Toggles the LED between on and off.
    digitalWrite(ledPin, ledState ? HIGH : LOW); // Applies the new LED output.
  }
}

// -------------------- Debug-only serial monitoring --------------------
#if DEBUG
void updateSerial() {
  if (!reportPending || echoState != IDLE ||
      Serial.availableForWrite() < 48) return; // Print only when idle, with buffer room.
  reportPending = false; // Marks the pending report as handled.

  if (reportDuration == 0) { // Checks for a missing echo.
    Serial.println(F("NO ECHO | Holding last indication")); // Prints the warning.
    return; // Avoids showing a false zero-foot distance.
  }

  // Round the measured distance to thousandths of a foot, using integers.
  unsigned long distance1000 = (reportDuration * 1715UL + 1524UL) / 3048UL;
  Serial.print(F("Distance: "));    // Prints the distance label from flash memory.
  Serial.print(distance1000 / 1000); // Prints the whole number of feet.
  Serial.print('.');                // Prints the decimal point.
  unsigned long fraction = distance1000 % 1000; // Extracts three decimal places.
  if (fraction < 100) Serial.print('0'); // Pads a missing hundreds digit.
  if (fraction < 10) Serial.print('0');  // Pads a missing tens digit.
  Serial.print(fraction);           // Prints the fractional part of the distance.
  Serial.print(F(" ft | Echo: "));   // Prints units and the echo label.
  Serial.print(reportDuration);      // Prints the raw echo time for troubleshooting.
  Serial.println(F(" us"));          // Prints microsecond units and a newline.
}
#endif // Excludes the entire serial function from non-debug builds.

// -------------------- Setup: runs once --------------------
void setup() {
#if DEBUG
  Serial.begin(115200); // Starts serial communication at the selected baud rate.
  Serial.println(F("Parking Indicator Initialized")); // Prints a startup message.
#endif
  pinMode(trigPin, OUTPUT); // Configures the trigger pin to send signals.
  pinMode(echoPin, INPUT);  // Configures the echo pin to receive signals.
  pinMode(ledPin, OUTPUT);  // Configures the LED pin as an output.
  digitalWrite(trigPin, LOW); // Starts with the trigger inactive.
  digitalWrite(ledPin, LOW);  // Starts with the LED off.
  myServo.attach(servoPin);   // Connects the servo object to D9.
  myServo.writeMicroseconds(maxPulseUs); // Starts the flag at nominal 170 degrees.
  lastMeasurementUs = micros() - measurementIntervalUs; // Makes first trigger due.
  lastServoUs = micros(); // Initializes the servo update timer.
}

// -------------------- Main loop: repeats continuously --------------------
void loop() {
  updateSensor(micros()); // Checks for a new measurement or an echo edge.
  updateServo(micros());  // Performs an upward smoothing step when due.
  updateLed(micros());    // Updates blinking without interrupting measurements.
#if DEBUG
  updateSerial();         // Prints a pending measurement when safe to do so.
#endif
}
```
### Video of the New Code

<iframe width="560" height="315" src="https://www.youtube.com/embed/026mbVc0J4o?si=MBbTOOixwxXPJklv" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Flag Goal Missed
One goal I set last week was to look into getting the flag to stay up right throughout the entire rotation of it. The problem is that I got so focused on adding the LED along with work for other classes that I just ran out of time to get it done by today. In all honesty, it really is not necessary and is only for aesthetics. If anything, it may just create further issues by adding more torque and allowing the flag to get caught which could lead to the entire flag breaking. 


## What now?
Honestly, I feel the non-writing portion of the project is now complete. Maybe I might straighten out the flag, but right now I need to study for Finals and finish up some other projects. In my mind, I believe I am just going to do the writing portion of the project when I get the chance, and finish it over the weekend. If I have the time, I will fix the flag. I am very close to finishing, so close to finally being done with this project.
