**Number: 48**  
Module: Servo  
Detail: 3 channel servo motors control module.

# Channels
* **ServoA**  
* **ServoB**  
* **ServoC**  

# API
X - channel letter (A, B, C)
## ServoX.write(int angle)
Possition servo motor to provided angle.  
> Value: [-100 : 100]  
> -100 = Angle 0   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 = Angle 90  
> &nbsp;&nbsp;100 = Angle 180  

# Example:
```C++
#include <Totem.h>

FB48_Servo servo;

void setup() {
  
}

void loop() {
  // Circle servo rotations
  servo.ServoA.write(-100); // Set ServoA angle 0 degree
  servo.ServoB.write(0);    // Set ServoB angle 90 degree
  servo.ServoC.write(100);  // Set ServoC angle 180 degree
  delay(1000);
  servo.ServoA.write(100);  // Set ServoA angle 180 degree
  servo.ServoB.write(-100); // Set ServoB angle 0 degree
  servo.ServoC.write(0);    // Set ServoC angle 90 degree
  delay(1000);
  servo.ServoA.write(0);    // Set ServoA angle 90 degree
  servo.ServoB.write(100);  // Set ServoB angle 180 degree
  servo.ServoC.write(-100); // Set ServoC angle 0 degree
  delay(1000);
}
```