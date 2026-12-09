# Final Project

## Video Demo
<iframe width="560" height="315" src="https://www.youtube.com/embed/wDkMoqs4YlQ?si=tMYTmsV3_IGPaCbJ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


## Description and Project Documentation
### Original Project Goals
For my project, I was just going to use the Arduino UNO, SG-90 servo, the  MB V2 Power Supply, and HC-SR04 Ultrasonic sensor that came with the kit we bought for this class. The sensor will sense the distance of my car. Next, the Arduino would read the data then transform the distance into an equivalent angle for the servo to rotate to. Lastly, the servo would rotate to that angle to raise a long stick (via rotation) as I got closer while being powered separately by the MB V2 Power Supply. When the stick was raised at the highest point, it stops to let me know that my car is where it needs to be. However, this isn't a one time thing, it would rotate in the opposite direction as I leave from the garage so that it is ready to be used when I get back again.

### What I Actually Made
In the end, I took things a step further. On top of my original idea, I also added an LED to make it even easier to park in a better position. Furthermore, to make things more consistent or easier to adjust, I 3D printed CAD files I made in SolidWorks. They were mounts for the LED and Servo as well as a stand for the sensor. Additionally, I laser cut the stick and attached a piece of cloth to the tip to make it a flag. Lastly, I had to replace the MB power supply with one I bought from Micro Center.
#### Servo Mount 
##### Printing 
<iframe width="560" height="315" src="https://www.youtube.com/embed/TMJBUQY2_SM?si=oanCuZcyToE_uQb3" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
##### Final and Assembly
<iframe width="560" height="315" src="https://www.youtube.com/embed/1Aa29qC1rjo?si=NovoboK2dIDlKDbE" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

#### LED Mount
##### Printing 
<iframe width="560" height="315" src="https://www.youtube.com/embed/gs2-YzPL0cA?si=hP_y1yNxxG_wcIA3" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
##### Final and Assembly
<iframe width="560" height="315" src="https://www.youtube.com/embed/qbVbfUp1bfA?si=B0cPUvzwTEMh0Mvl" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

#### Ultrasonic Sensor Stand
##### Printing 
<iframe width="560" height="315" src="https://www.youtube.com/embed/Pb6H3uUvtTI?si=X7dBIGWdPwAcSQuk" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
##### Final and Assembly
<iframe width="560" height="315" src="https://www.youtube.com/embed/VBQueB4dQzw?si=bWlJjOV-17vU9o4l" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

#### Flag Attachment
##### Cutting
<iframe width="560" height="315" src="https://www.youtube.com/embed/zYV0X4wtl3Q?si=6ZOz8H5S62Gu0x3o" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
##### Final and Assembly
A four cross armed servo arm that comes with the kit is screwed into the holes of the stick at the kite. Then, you use a longer screw to screw the flag into the servo motors shaft. 


<img width="3000" height="4000" alt="20261123_223044" src="https://github.com/user-attachments/assets/0b14729f-eded-4320-89e5-f6b2bc9a457b" />


<img width="586" height="776" alt="image" src="https://github.com/user-attachments/assets/79ca37b2-44f6-4de5-9bab-f335e7c587a2" />

#### Power Supply 
Since the original power supply did not work, I had to find a new one. In the end, [I found this 1.3A variable power supply from Micro Center](https://www.microcenter.com/product/710639/CPUAC1U1300_Universal_Power_Adapter?iitt=Rf8_RMhWhyULaeighM_-xFYDOFxlOF_7&MccGuid=4DB231AC-D731-446A-8E25-7CC67683918C). There are couple great reasons why I chose it, but two main ones. For one, it allowed me to switch between 5V and 6V. I wanted to increase the voltage to 6V for the servo try to increase the overall speed that would help reduce latency. If it turns out the 6V kills the servo, I have a plan to fall back on with my spare servo motor. Second, it has overload protection so in case I somehow greatly mess this up it reduces the risk of fire and components breaking. Especially great if I accidentally short circuit its wires on accident. 



<img width="4000" height="3000" alt="20261124_013351" src="https://github.com/user-attachments/assets/c34f822f-e631-414e-8a7e-413b6a225dca" />

### How It Works
After all the components are connected to their add-ons and the circuit is put together, the final version overall works nearly the same as I originally intended. 
#### Step 1 : Sensing
First, the Arduino tells the ultrasonic sound sensor to shoot out ultrasonic sound from its transmitter. Once the sound hits something, it bounces off, some of which will hit the receiver. Once the sound hits the receiver, the sensor sends a signal to the Arduino to let it know. It should be noted that since sound isn't instant and sound waves that sensor can read might interrupt one another, the spec sheet recommended to make sure there was at least a 60ms delay between each sending and receiving cycle.

#### Step 2: Arduino 
Once the Arduino receives the signal from the sensor, it takes in the time it takes for the pulse to be sent from the transmitter and received by the receiver. Based on that, it multiplies the time it takes by the speed of sound and then divides it by 2 to find the distance. The Arduino then takes this info and has four paths it can take.


#### Step 3A: Distance > 13ft or Nothing Received
If the Arduino Calculates a distance greater then 13ft or simply the receiver did not catch anything, then nothing happens. Neither the LED or the Servo do anything.

#### Step 3B: 13ft ≥ Distance ≥ 3.55ft
Now, when the Arduino calculates to find the distance between 13ft ≥ Distance ≥ 3.55ft, this is when the Servo starts to rotate. The way I set it up was to equate the distances from 13ft to 3.55ft to the angles 170 degrees to 0 degrees that the servo will move to. So lets say I am at 5ft, then the servo is told to go to about 26 degrees. However, this is all continuous, where the servo will continue to try and line up to the angle that is given. So you could go back and fourth and the flag will be rotated back and fourth along with it. One big issue that will be discussed later is that the sensor has hard actually getting readings correctly past 8.5 ft.

#### Step 3C: 3.55ft ≥ Distance ≥ 3.2ft
Once 3.55ft is hit and the car gets closer, the servo stays at 0 degrees. This range is the perfect place for my garage to park. 3.55 ft away from the sensor is the furthest away that will keep a safe distance from the garage door. Then 3.2ft is the closest maximum that my Dad said was acceptable for me to park (yes I did ask haha). While the sensor reads between this range, the LED then stays on without any blinking. This lets the driver know that they are in the correct range to park.

#### Step 3D: Distance < 3.2ft
However, if the user goes past the perfect range, then they are undesirably or even dangerously close to the sensor. The servo still stays at 0 degrees, but the LED starts to blink on and off. This lets the user known that they need to back up.

#### Step 4: Leaving
Leaving is the exact same, except now in reverse. 

#### Additionals
There is a bit more to the code that AI added. For one, I had AI add a debug mode to shoot out the sensor readings and sometimes what the angle was for the servo. There was some nice improvements when I made ChatGPT completely revamp my code. I had it smooth out the clock wise rotation as much as it could, but gravity made smoothing out counter-clock wise rotation without making drastic changes. The revamp also improved the range that the ultrasonic sensor could take readings from, bumping it from around 6.5ft to 8.5ft. Lastly, it used more efficient coding techniques to try to bring the overall delay down as much as it could.

## System Diagram
<img width="1295" height="1301" alt="Parking_Indicator_System_Diagram" src="https://github.com/user-attachments/assets/10a0ee34-1c08-4a6c-8198-73d1e11bba6c" />



## Circuit Diagram and Design
<img width="1843" height="1333" alt="image" src="https://github.com/user-attachments/assets/f46a688d-44d7-43d0-bc15-5b4baf483aba" />



<img width="2687" height="1613" alt="CIRCUIT" src="https://github.com/user-attachments/assets/e9822229-46ac-44f8-9582-149192c838f3" />


## Code
### Original Final Code I Created
```arduino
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


### Final AI Revamped Code
```arduino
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

I did use AI to just more easily know what the readings the sensor was getting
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


## Reflection and Discussion
### What Went Well?
Focusing on the the most important distances (the last 6 feet), the product works mostly correct. The servo senses the right distances. The flag follows the car moving back and fourth at the right distances and it doesn't feel like there is a massive delay. Lastly, the LED also follows the right distances as well. So really, I succeeded in the final goal for my project and parking is now a lot easier.
### What I Learned?
Throughout the semester I learned to use a servo and LED, but I only ever used an ultrasonic sensor once in my life and the code was given to me. So for the first time, I was able to learn how the sensor works and apply it myself. Furthermore, this is the first time in my life that I have successfully combined some of my manufacturing skills with circuitry because I would always mess up something with the circuit. This leads me to the last major thing I learned. AI is way better at writing code then me, but can still help me to learn. I still have my serious personal issues with AI, but this project really showed me that I have to learned to use it better or else I will be left behind.


### What Was Difficult
Creating the CAD files was rather rough because of the time commitment it took to create. The servo mount was a bit tough at times, but I am decently experienced with CAD so it was mostly just the time commitment it took to create everything. Video editing was a bit difficult for me as well since I have never edited videos before in my life before this semester. Thankfully DaVinci Resolve was easy to use and AI helped me figure out some things I just had no idea what to do. Coding was by far the hardest. Coding took a very long time because I never coded something this advanced before. Luckily I found the example code from IDE and online along with the professors code, so it became more manageable. Also grateful I took a coding class over summer break to prime me a little bit. 

### What Could Be Improved?
There were three major issues with my product.
#### Issue 1
Prior to the revamped code, the sensor briefly detects the car at 8–10 ft but only consistently detects it at 6.5–6.8 ft, despite having a rated range of 13 ft. The revamped code was able to bring the consistent range to 8.5ft, but not further. This is where the cracks start to show for the ultrasonic sensor. So what is wrong with the ultrasonic sensor? It is really easy for the environment to reduce its effective range, such as simple factors like humidity and temperature. Additionally, the spec sheet recommends measuring objects with at least 5.38 sq ft of smooth surface, which most cars lack. While code can partially mitigate these issues, it cannot completely compensate for a cheap, low-quality sensor.
#### Issue 2
While parked within the range where the light should remain on, it began flickering randomly. Using the serial monitor, I found that measurements fluctuated by about 3.5 inches, significantly higher than the expected 3 mm the spec sheet states. I am almost certain this is my lack of knowledge at fault and not the sensor. My understanding of circuits is still very limited. I suspect some form of interference is causing these fluctuations, but I lack the knowledge and remaining time to properly diagnose the issue. At this point, I am just glad it partially works.
#### Issue 3
Even within the sensor's consistent range, the flag experiences noticeable jittering. While the sensor may explain some of this with the fluctuation issue, the SG90 servo may also be responsible. What is wrong with the servo? I noticed significantly less jitter when raising the flag than when lowering it. Through testing and extensive assistance from ChatGPT, I identified two possible hardware issues:

- Gear backlash: Small gaps between the internal gears allow unwanted movement during minor adjustments.
- Internal controller: The cheap SG90 may struggle with smooth, slow rotations despite handling larger, faster movements well.
  


### What Components Can Be Replaced to Improve It?
#### Sensor
The sensor should absolutely be replaced with a more advanced component that does the same thing, like LiDAR. LiDAR operates similarly to an ultrasonic sensor but uses light instead of sound. Its faster signal propagation and more focused beam can reduce latency and some detection issues. Unlike sound waves, which spread out significantly over distance, light will just stay in a straight line (although it may deflect into a different direction).
#### Servo
A servo is still great for this. The problem is that the one that comes with the Arduino is very cheaply made. A higher-quality servo would likely provide smoother movement and possibly reduce latency a bit.
#### Micro Controller
The Arduino is simply overkill for this use case. A significant amount of it is useless for my product, it takes too much space, and alternatives can be made cheaper. Alternatives as in a micro controller specifically made for this product that is incredibly stripped down.
### What Adjustments to Make It a Real Product?
Besides improving the components and ironing out the issues. One big way to make it a real product is to condense the servo and micro controller into a small compartment with all the wiring contained inside. Having all my wires out is obviously very unprofessional and possibly dangerous. I would still keep the sensor separate from the other, though still connected, two to allow different options on how to place everything considering everyone will have different garage setups and even just plain personal preferences. Additionally, I would only have one power source. I only did it because I did not how to do it effectively and did not want to spend the extra time trying to figure out how.

