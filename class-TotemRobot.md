> Object representing remote Totem robot connection over Bluetooth Low Energy
```cpp
void setup() {
  Totem.BLE.begin();
  TotemRobot robot = Totem.BLE.findRobot(); // TotemRobot is returned after library establishes connection
}
```
## Functions
| Result | Function | Description |
| :----- | :------- | :---------- |
| [`String`](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/) | [getName()](#string-getname) | Get robot name |
| [`String`](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/) | [getAddress()](#string-getaddress) | Get robot MAC address |
| `int` | [getModel()](#int-getmodel) | Get robot Totem model number |
| `int` | [getColor()](#int-getcolor) | Get robot appearance color |
| `bool` | [isConnected()](#bool-isconnected) | Check if connection is active |
| `bool` | [connect()](#bool-connect) | Connect to robot |
| _none_ | [disconnect()](#disconnect) | Disconnect from robot |
| _none_ | [attach](#attachtotemmodule)([`TotemModule`](class-TotemModule)) | Attach module to connection |
| _none_ | [detach](#detachtotemmodule)([`TotemModule`](class-TotemModule)) | Detach module from connection |

## Description
***
> #### [`String`](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/) getName()

**Description:** Get robot Bluetooth name.  
**Result:** [`String`](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/) containing robot Bluetooth name.
```cpp
void setup() {
  TotemRobot robot = Totem.BLE.findRobot(); // Find and connect a robot
  Serial.print("Connected to: ");
  Serial.println(robot.getName());
}
```
***
> #### [`String`](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/) getAddress()

**Description:** Get robot Bluetooth MAC address (example: "00:11:22:33:44:55"). Each robot has unique address.  
**Result:** [`String`](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/) containing robot Bluetooth address.
```cpp
void setup() {
  TotemRobot robot = Totem.BLE.findRobot(); // Find and connect a robot
  Serial.print("Connected robot MAC address: ");
  Serial.println(robot.getAddress());
}
```
***
> #### `int` getModel()

**Description:** Get robot Totem model number. Each one can have assigned model number to tell apart what Totem product is used with particular controller.  
**Result:** Totem robot model number.
```cpp
void setup() {
  TotemRobot robot = Totem.BLE.findRobot(); // Find and connect a robot
  Serial.print("Connected robot model number: ");
  Serial.println(robot.getModel());
}
```
***
> #### `int` getColor()

**Description:** Get robot appearance color. Each robot can have different color to tell them apart easier. Also this color can be used for on board RGB LEDs.  
**Result:** 16bit High color encoding.
```cpp
void setup() {
  TotemRobot robot = Totem.BLE.findRobot(); // Find and connect a robot
  Serial.print("Connected robot color code: 0x");
  Serial.println(robot.getColor(), HEX);
}
```
***
> #### `bool` isConnected()

**Description:** Check if robot is connected over Bluetooth Low Energy.  
**Result:** true if robot is connected, false otherwise.
```cpp
void function() {
  TotemRobot robot = Totem.BLE.getConnectedLast(); // Get last connected robot
  if (robot.isConnected())
    Serial.println("Robot is connected");
  else
    Serial.println("Robot is not connected");
}
```
***
> #### `bool` connect()

**Description:** Connect to Totem robot over Bluetooth Low Energy.  
**Result:** true if connected, false on failure.
```cpp
void onFoundRobot(TotemRobot robot) { // findRobot event listing each discovered device
  if (robot.connect()) // Establish connection to selected robot
    Serial.println("Totem robot connected");
  else
    Serial.println("Connection failed");
}
```
***
> #### disconnect()

**Description:** Manually disconnect from robot connected over Bluetooth Low Energy.  
```cpp
void function() {
  TotemRobot robot = Totem.BLE.getConnectedLast(); // Get last connected robot
  robot.disconnect(); // Robot will be disconnected
}
```
***
> #### attach([`TotemModule`](class-TotemModule))

**Description:** Attach selected [`TotemModule`](class-TotemModule) to active Bluetooth Low Energy connection.  
All initialized modules are automatically attached to active connection. This is required if connecting to more than one robot at the same time and to use separate [`TotemModule`](class-TotemModule) objects in multiple connections.
```cpp
TotemModule module(53);
void function() {
  TotemRobot robot = Totem.BLE.getConnectedLast(); // Get last connected robot
  robot.attach(module); // Assign module 53 object to selected robot connection. 
                        // "module" now will only control 53 modules that are available in provided "robot" connection.
}
```
***
> #### detach([`TotemModule`](class-TotemModule))

**Description:** Detach selected [`TotemModule`](class-TotemModule) from active Bluetooth Low Energy connection.  
```cpp
TotemModule module(53);
void function() {
  TotemRobot robot = Totem.BLE.getConnectedLast(); // Get last connected robot
  robot.detach(module); // Detach module 53 object from selected robot connection. 
                        // "module"' will no longer respond to commands
}
```