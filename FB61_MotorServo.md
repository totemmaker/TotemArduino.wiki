**Number:61**  
Module: Motor, Servo  
Detail: 1 channel servo and 2 channel DC motor control module.

# Channels
* **MotorA**  
* **MotorB**  
* **ServoA**  

# API
X - motor channel letter (A, B)

## MotorX.write(int power)
Set DC motor power and direction  
> Value: [-100 : 100]  
> -100 = Spin backward at 100% power  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 = Stop spin. 0% power  
> &nbsp;&nbsp;100 = Spin forward at 100% power  

## ServoA.write(int angle)
Possition servo motor to provided angle.  
> Value: [-100 : 100]  
> -100 = Angle 0   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 = Angle 90  
> &nbsp;&nbsp;100 = Angle 180

# Example:
```C++
#include <Totem.h>

FB61_MotorServo motorServo;

void setup() {
  
}

void loop() {
  // Circle servo rotations
  motorServo.MotorA.write(-100); // Set MotorA spin backwards at 100% power
  motorServo.MotorB.write(100);  // Set MotorB spin forward at 100% power
  motorServo.ServoA.write(-100); // Set ServoA angle to 0 degree
  delay(1000);
  motorServo.MotorA.write(100);  // Set MotorA spin forward at 100% power
  motorServo.MotorB.write(-100); // Set MotorB spin backwards at 100% power
  motorServo.ServoA.write(100);  // Set ServoA angle to 180 degree
  delay(1000);
}
```