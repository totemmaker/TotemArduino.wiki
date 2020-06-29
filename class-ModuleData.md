> Object containing data received from [TotemModule](class-TotemModule)

## Functions
| Result | Function | Description |
| :----- | :------- | :---------- |
| `bool` | [is(`command`)](#bool-iscommand) | Check if data came of specified command |
| `int` | [get()](#int-get) | Read integer from data |
| `bool` | [get(`array`)](#bool-getarray) | Read array pointer of data |
| `bool` | [get(`array`, `length`)](#bool-getarray-length) | Read array pointer and data length |

## Example
```cpp
#include <Totem.h>
// Declare that we are willing to communicate with X3-FBI module
TotemModule module(X3_FBI);
// Receiver function for result of read() function
void onModuleData(ModuleData data) {
  if (data.is("robot/name")) { // robot/name received
    char *name;
    data.get(name); // Information is written to name variable
    Serial.print("'robot/name' is ");
    Serial.println(name); // Prints: 'robot/name' is Totem Robot
  }
  else if (data.is("robot/model")) { // robot/model received
    Serial.print("Value of 'robot/model': ");
    Serial.println(data.get()); // Prints: Value of 'robot/model': 4
  }
}
// Arduino initialization function
void setup() {
  // put your setup code here, to run once:
  Totem.BLE.begin(); // Initialize Bluetooth Low Energy interface
  Totem.BLE.findRobot(); // Start searching over BLE. This function will block until connected to any 
                         // Totem robot. After connection is successful, setup() will continue.
  module.attachOnData(onModuleData); // Register module read() data receiver function
  module.read("robot/name"); // Read robot/name from module X3-FBI. Result will be passed to onModuleData
  module.read("robot/model"); // Read robot/model from module X3-FBI. Result will be passed to onModuleData
}
// Arduino loop function
void loop() {
  // put your main code here, to run repeatedly:
}
```

## Description
***
> #### `bool` is(`command`)

**Description:** Check if received data is from specified `command`.  
**Result:** True if `command` and result command match.
```cpp
void function() {
  ModuleData data;
  if (module.read("robot/name", data)) // Read robot name. Read result will be stored to "data".
    if (data.is("robot/name"))
      Serial.println("Data came from 'robot/name' command");
}
```
***
> #### `int` get()

**Description:** Read 4 bytes value from received data.  
**Result:** 4 bytes value.
```cpp
void function() {
  ModuleData data;
  if (module.read("robot/model", data)) { // Read robot model. Read result will be stored to "data".
    Serail.print("Value of 'robot/model': ");
    Serial.println(data.get()); // Prints: Value of 'robot/model': 4
  }
}
```
***
> #### `bool` get(`array`)

**Description:** Get pointer to data array. In case of printing received data, TotemBUS protocol always adds null terminator at the end of the data, so it's safe not to check the total length.  
**Result:** Pointer to data array.
```cpp
void function() {
  ModuleData data;
  if (module.read("robot/name", data)) { // Read robot name
    char *name;
    data.get(name); // Information is pointed to name variable
    Serial.print("'robot/name' is ");
    Serial.println(name); // Prints: 'robot/name' is Totem Robot
  }
}
```
***
> #### `bool` get(`array`, `length`)

**Description:** Get pointer to data array and it's length. In case of printing received data, TotemBUS protocol always adds null terminator at the end of the data, so it's safe not to check the total length.  
**Result:** Pointer to data array and it's length.
```cpp
void function() {
  ModuleData data;
  if (module.read("robot/name", data)) {// Read robot name
    char *name;
    int length;
    data.get(name, length); // Information is pointed to name and length variables
    Serial.print("'robot/name' is ");
    Serial.print(name);
    Serial.print(", length: ");
    Serial.println(length); // Prints: 'robot/name' is Totem Robot, length: 11
  }
}
```