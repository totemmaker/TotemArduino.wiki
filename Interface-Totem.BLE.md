> Interface to connect Totem modules over Bluetooth Low Energy

```cpp
Totem.BLE.begin();
```
## Commands
> **All commands are case sensitive!**

| Function | Parameter | Description |
| :------ | :-------- | :---------- |
| [begin()](#begin) | _none_ | Initialize interface |
| [findRobot()](#findrobot--findrobotresultfunction) | `resultFunction` | Find available to connect robots |
| [stopFind()](#stopFind) | _none_ | Stop finding robots |

## Example
```cpp
#include "Totem.h"

TotemMinitrooper robot;

void onScanResult(FoundRobot scanResult) { // Function that will list all discovered Totem robots
  // Check each find robot and connect to only whose name is "MyRobot".
  if (scanResult.getName().compare("MyRobot") == 0) {
    // Start BLE connection to selected robot.
    scanResult.connect();
    // After successfully connected, findRobot() will unblock and application proceeds.
  }
}

void setup() {
  // put your setup code here, to run once:
  Totem.BLE.begin(); // Initialize Bluetooth Low Energy interface
  // Totem.BLE.findRobot(); // Optional: automatically connect to first discovered Totem robot
  Totem.BLE.findRobot(onScanResult); // Start searching over BLE. This function will block until connected to any 
                                     // Totem robot. After connection is successful, loop() will be executed.
                                     // onScanResult will list every discovered robot.
}

void loop() {
  // put your main code here, to run repeatedly:
  // Example to open and close flipper on MiniTrooper
  robot.flipperOpen();
  delay(1000);
  robot.flipperClose();
  delay(1000);
}
```
[`FoundRobot` documentation]()
## Description
***
> #### begin()

**Description:** Initialize Bluetooth Low Energy interface. Must be excecuted inside setup() function before using library.  
```cpp
Totem.BLE.begin(); // Initialize Bluetooth Low Energy interface
```
***
> #### findRobot() | findRobot(`resultFunction`)

**Description:** Start searching available Totem robots over Bluetooth Low Energy. This function will block until connection to any robot will be established. This function can be used in two different ways:  
`no parameter` - automatically connect to first discovered Totem robot.  
`resultFunction` - all discovered result will be passed to specified function. After calling connect() on received result - this function will be unblocked.  
```cpp
Totem.BLE.findRobot(); // Automatically connect to first discovered Totem robot
Totem.BLE.findRobot(onScanResult); // List result before connecting to Totem robot
```
> #### stopFind()

**Description:** Stop searching for robot and unblock findRobot(). Only used when required to stop this process manually. After connection, the search process is stopped automaticaly and calling this function is not required.   
```cpp
Totem.BLE.stopFind(); // Stop searching for robot over Bluetooth Low Energy
```
***