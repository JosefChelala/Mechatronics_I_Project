# Final Project

## Video Demo

## Description and Project Documentation
### Original Project Goals
For my project, I was just going to use the Arduino UNO, SG-90 servo, the  MB V2 Power Supply, and HC-SR04 Ultrasonic sensor that came with the kit we bought for this class. The sensor will sense the distance of my car. Next, the Arduino would read the data then transform the distance into an equivalent angle for the servo to rotate to. Lastly, the servo would rotate to that angle to raise a long stick (via rotation) as I got closer while being powered separately by the MB V2 Power Supply. When the stick was raised at the highest point, it stops to let me know that my car is where it needs to be. However, this isn't a one time thing, it would rotate in the opposite direction as I leave from the garage so that it is ready to be used when I get back again.

### What I Actually Made
In the end, I took things a step further. On top of my original idea, I also added an LED to make it even easier to park in a better position. Furthermore, to make things more consistent or easier to adjust, I 3D printed CAD files I made in SolidWorks. They were mounts for the LED and Servo as well as a stand for the sensor. Additionally, I laser cut the stick and attached a piece of cloth to the tip to make it a flag. Lastly, I had to replace the MB power supply with one I bought from Micro Center.
#### Servo Mount 
##### Printing 
<iframe width="560" height="315" src="https://www.youtube.com/embed/TMJBUQY2_SM?si=oanCuZcyToE_uQb3" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
##### Final 


##### How does it attach?



#### LED Mount
##### Printing 
<iframe width="560" height="315" src="https://www.youtube.com/embed/gs2-YzPL0cA?si=hP_y1yNxxG_wcIA3" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
##### Final 

##### How does it attach?


#### Ultrasonic Sensor Stand
##### Printing 
<iframe width="560" height="315" src="https://www.youtube.com/embed/Pb6H3uUvtTI?si=X7dBIGWdPwAcSQuk" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
##### Final 

##### How does it attach?

#### Flag Attachment
##### Cutting
<iframe width="560" height="315" src="https://www.youtube.com/embed/zYV0X4wtl3Q?si=6ZOz8H5S62Gu0x3o" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
##### Final

#### Power Supply 
Since the original power supply did not work, I had to find a new one. 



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

## Circuit Diagram and Design

## Code
### Original Final Code I Created


### Final AI Revamped Code



## Reflection and Discussion
At least a few sentences on: what went well, what you learned, what was difficult.

A short paragraph on: What could be improved and/or expanded on? How could you actually turn your project into a usable product and/or how does it relate to products that are available for purchase? What changes would you make to the sensor(s) and/or actuator(s) if you had a budget and/or more time? Are there other options could work?
### What Went Well?
For the most important distances, the product works somewhat correctly. 

### What I Learned?
First time I ended up using AI to revamp my code. A decade or more ago I used ultrasonic sensor for 1 day and I was given the code. Implemented everything I learn


### What Was Difficult
CAD models
Video editing
Coding by far the hardest

### What Could Be Improved?

### What Components Can Be Replaced to Improve It?

### What Adjustments to Make It a Real Product?


