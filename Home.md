This library works by communicating with TotemBus controller module and sending commands from Arduino code.  
In order to control specific module in Totem Bus - declare module class and access it's methods.  
[More about TotemBus](https://totemmaker.net/blog/totembus-mqtt-in-totem-2/)
```C++
#include <Totem.h>

FB00_Example board;

void loop() {
  board.write();
}
```
## Board name format:
> [FB][00]_[Name]  
> FB - Function Board  
> 00 - Function board number printed on PCB  
> Name - Name implying what this module does  


Reference manual for Totem function board modules:

* [FB20_Slider](https://github.com/totemmaker/TotemArduino/wiki/FB20_Slider)
* [FB22_Relay](https://github.com/totemmaker/TotemArduino/wiki/FB22_Relay)
* [FB48_Servo](https://github.com/totemmaker/TotemArduino/wiki/FB48_Servo)
* [FB53_ServoMotor](https://github.com/totemmaker/TotemArduino/wiki/FB53_ServoMotor)
* [FB61_MotorServo](https://github.com/totemmaker/TotemArduino/wiki/FB61_MotorServo)