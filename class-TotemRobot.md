> Object representing remote Totem robot connection over Bluetooth Low Energy

## Commands
> **All commands are case sensitive!**

| Result | Function | Description |
| :----- | :------- | :---------- |
| `String` | [getName()](#string-getname) | Get robot name |
| `String` | [getAddress()](#string-getaddress) | Get robot MAC address |
| `int` | [getModel()](#int-getmodel) | Get robot Totem model number |
| `int` | [getColor()](#int-getcolor) | Get robot appearance color |
| `bool` | [isConnected()](#bool-isconnected) | Check if connection is active |
| _none_ | [connect()](#connect) | Connect to robot |
| _none_ | [disconnect()](#disconnect) | Disconnect from robot |
| _none_ | [attach](#attachtotemmodule)([`TotemModule`](class-TotemModule)) | Attach module to connection |
| _none_ | [detach](#detachtotemmodule)([`TotemModule`](class-TotemModule)) | Detach module from connection |

## Description
***
> #### `String` getName()

**Description:** Get robot Bluetooth name.  
**Result:** String containing robot Bluetooth name.
```cpp
void setup() {
  TotemRobot *robot = Totem.BLE.findRobot();
  Serial.print("Connected to: ");
  Serial.println(robot->getName());
}
```
***
> #### `String` getAddress()

**Description:** Get robot Bluetooth MAC address (example: "00:11:22:33:44:55"). Each robot has unique address.  
**Result:** String containing robot Bluetooth address.
```cpp
void setup() {
  TotemRobot *robot = Totem.BLE.findRobot();
  Serial.print("Connected robot MAC address: ");
  Serial.println(robot->getAddress());
}
```
***
> #### `int` getModel()

**Description:** Get robot Totem model number. Each one has assigned unique number to tell apart what Totem product is used with particular controller.  
**Result:** Totem robot model number.
```cpp
void setup() {
  TotemRobot *robot = Totem.BLE.findRobot();
  Serial.print("Connected robot model number: ");
  Serial.println(robot->getModel());
}
```
***
> #### `int` getColor()

**Description:** Get robot appearance color. Each robot can have different color to tell then apart easier. Also this color can be used for on board RGB LEDs.  
**Result:** 16bit High color encoding.
```cpp
void setup() {
  TotemRobot *robot = Totem.BLE.findRobot();
  Serial.print("Connected robot color code: 0x");
  Serial.println(robot->getColor(), HEX);
}
```
***
> #### `bool` isConnected()

**Description:** Check if robot is connected over Bluetooth Low Energy.  
**Result:** true if robot is connected, false if otherwise.
```cpp
void function() {
  RemoteRobot *robot = Totem.BLE.getConnectedLast(); // Get last connected robot
  if (robot->isConnected())
    Serial.println("Robot is connected");
  else
    Serial.println("Robot is not connected");
}
```
***
> #### connect()

**Description:** Connect to Totem robot over Bluetooth Low Energy.
```cpp
void onFoundRobot(TotemRobot *robot) { // findRobot event listing each discovered device
  robot->connect(); // Establish connection to selected robot
}
```
***
> #### disconnect()

**Description:** Manually disconnect from robot connected over Bluetooth Low Energy.  
```cpp
void function() {
  TotemRobot *robot = Totem.BLE.getConnectedLast(); // Get last connected robot
  robot->disconnect(); // Robot will be disconnected
}
```
***
> #### attach([`TotemModule`](class-TotemModule))

**Description:** Attach selected [`TotemModule`](class-TotemModule) to active Bluetooth Low Energy connection.  
All initialized modules are automatically attached to active connection. This is required if connecting to more than one robot at the same time and to use separate [`TotemModule`](class-TotemModule) objects in multiple connections.
```cpp
TotemModule module(53);
void function() {
  TotemRobot *robot = Totem.BLE.getConnectedLast(); // Get last connected robot
  robot->attach(module); // Assign module 53 object to selected robot connection
}
```
***
> #### detach([`TotemModule`](class-TotemModule))

**Description:** Detach selected [`TotemModule`](class-TotemModule) from active Bluetooth Low Energy connection.  
```cpp
TotemModule module(53);
void function() {
  TotemRobot *robot = Totem.BLE.getConnectedLast(); // Get last connected robot
  robot->attach(module); // Assign module 53 object to selected robot connection
}
```