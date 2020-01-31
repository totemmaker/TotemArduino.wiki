**Number: 22**  
Module: Relay  
Detail: 2 channels relay module to control high power electronics.

# Channels
* **RelayA**  
* **RelayB**  

# API
X - channel letter (A or B)
## RelayX.write(bool on)
Detail: Switch relay on or off  
Value: [false : true]

# Example:
```C++
#include <Totem.h>

FB22_Relay relay;

void setup() {
  
}

void loop() {
  // Turn RelayA channel on, RelayB - off
  relay.RelayA.write(true);
  relay.RelayB.write(false);
  delay(1000);
  // Turn RelayA channel off, RelayB - on
  relay.RelayA.write(false);
  relay.RelayB.write(true);
  delay(1000);
}
```