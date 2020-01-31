**Number:53**  
Module: Servo, Motor  
Detail: 2 channel servo and 1 channel DC motor control module.

# Channels
* **MotorA**  
* **ServoA**  
* **ServoB**  

# API
X - servo channel letter (A, B)

## MotorA.write(int power)
Set DC motor power and direction  
> Value: [-100 : 100]  
> -100 = Spin backward at 100% power  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 = Stop spin. 0% power  
> &nbsp;&nbsp;100 = Spin forward at 100% power  

## ServoX.write(int angle)
Possition servo motor to provided angle.  
> Value: [-100 : 100]  
> -100 = Angle 0   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 = Angle 90  
> &nbsp;&nbsp;100 = Angle 180

# Example:
```C++
#include <Totem.h>

FB53_ServoMotor servoMotor;

void setup() {
  
}

void loop() {
  // Circle servo rotations
  servoMotor.MotorA.write(-100); // Set MotorA spin backwards at 100% power
  motorServo.ServoA.write(-100); // Set ServoA angle to 0 degree
  motorServo.ServoB.write(100);  // Set ServoB angle to 180 degree
  delay(1000);
  servoMotor.MotorA.write(100);  // Set MotorA spin forward at 100% power
  motorServo.ServoA.write(100);  // Set ServoA angle to 180 degree
  motorServo.ServoB.write(-100); // Set ServoB angle to 0 degree
  delay(1000);
}
```