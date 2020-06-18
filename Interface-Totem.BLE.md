> Interface to connect Totem modules over Bluetooth Low Energy

```cpp
void setup() {
  Totem.BLE.begin();
}
```
## Commands
> **All commands are case sensitive!**

| Result | Function | Parameter | Description |
| :----- | :------- | :-------- | :---------- |
| _none_ | [begin()](#begin) | _none_ | Initialize interface |
| [`TotemRobot`](../class-TotemRobot) | [findRobot()](#totemrobot-findrobot--totemrobot-findrobotfoundfunction) | `foundFunction` | Find available to connect robots |
| _none_ | [findRobotNoBlock()](#findrobotnoblock--findrobotnoblockfoundfunction) | `foundFunction` | Find available to connect robots |
| `bool` | [isFinding()](#bool-isfinding) | _none_ | Check if find process ongoing |
| _none_ | [stopFind()](#stopFind) | _none_ | Stop find process |
| `int` | [getConnectedCount()](#int-getconnectedcount) | _none_ | Get active connections count |
| [`TotemRobot`](../class-TotemRobot) | [getConnectedLast()](#totemrobot-getconnectedlast) | _none_ | Get last connected robot |
| [`TotemRobot[]`](../class-TotemRobot) | [getConnectedList()](#totemrobot-getconnectedlist) | _none_ | Get active connections list |

## Example
```cpp
#include <Totem.h>

TotemMinitrooper mini;

void onFoundRobot(TotemRobot *robot) { // Function that will list all discovered Totem robots
  // Check each found robot and connect to only whose name is "MyRobot".
  if (robot->getName().compareTo("MyRobot") == 0) {
    // Start BLE connection to selected robot.
    if (robot->connect())
      Serial.println("Robot connected"):
    else
      Serial.println("Robot connection failed");
    // After successfully connected, findRobot() will unblock and application proceeds.
  }
}

void setup() {
  // put your setup code here, to run once:
  Totem.BLE.begin(); // Initialize Bluetooth Low Energy interface
  // Totem.BLE.findRobot(); // Optional: automatically connect to first discovered Totem robot
  Totem.BLE.findRobot(onFoundRobot); // Start searching over BLE. This function will block until connected to any 
                                     // Totem robot. After connection is successful, loop() will be executed.
                                     // onFoundRobot will list every discovered robot.
}

void loop() {
  // put your main code here, to run repeatedly:
  // Example to open and close flipper on MiniTrooper
  mini.flipperOpen();
  delay(1000);
  mini.flipperClose();
  delay(1000);
}
```
## Description
***
> #### begin()

**Description:** Initialize Bluetooth Low Energy interface. Must be executed inside setup() function before using library.  
```cpp
void setup() {
  Totem.BLE.begin(); // Initialize Bluetooth Low Energy interface
}
```
***
> #### [`TotemRobot`](../class-TotemRobot) findRobot() | [`TotemRobot`](../class-TotemRobot) findRobot(`foundFunction`)

**Description:** Start searching for available Totem robots over Bluetooth Low Energy. This function will block until connection to any robot will be established.  
After connection is established, this process will be stopped. Additionally it can be stopped with call to [stopFind()](#stopFind).  
**Parameters:**  
`no parameter` - automatically connect to first discovered Totem robot.  
`foundFunction` - all discovered result will be passed to specified function. After calling connect() on received result - this function will be unblocked.  
```cpp
void function() {
  Totem.BLE.findRobot(); // Automatically connect to first discovered Totem robot
  Totem.BLE.findRobot(onFoundRobot); // List result before connecting to Totem robot
}
```
***
> #### findRobotNoBlock() | findRobotNoBlock(`foundFunction`)

**Description:** Start searching for available Totem robots over Bluetooth Low Energy. This function does not block main program execution. All connection process will be done in background.  
After connection is established, this process will be stopped. Additionally it can be stopped with call to [findRobot()](#totemrobot-findrobot--totemrobot-findrobotfoundfunction).  
**Parameters:**  
`no parameter` - automatically connect to first discovered Totem robot.  
`foundFunction` - all discovered result will be passed to specified function. After calling connect() on received result - this function will be unblocked.  
```cpp
void function() {
  Totem.BLE.findRobotNoBlock(); // Automatically connect to first discovered Totem robot
  Totem.BLE.findRobotNoBlock(onFoundRobot); // List result before connecting to Totem robot
}
```
***
> #### `bool` isFinding()

**Description:** Tells if [findRobot()](#totemrobot-findrobot--totemrobot-findrobotfoundfunction) or [findRobotNoBlock()](#findrobotnoblock--findrobotnoblockfoundfunction) was called and process is ongoing.  
**Result:** true if findRobot() process is active
```cpp
void function() {
  if (Totem.BLE.isFinding())
    Serial.println("Robot find is active");
  else
    Serial.println("Robot find is inactive);
}
```
***
> #### stopFind()

**Description:** Stop searching for robot and unblock [findRobot()](#totemrobot-findrobot--totemrobot-findrobotfoundfunction). Only used when required to stop this process manually. After connection, the search process is stopped automatically and calling this function is not required.  
```cpp
void function() {
  Totem.BLE.stopFind(); // Stop searching for robot over Bluetooth Low Energy
}
```
***
> #### `int` getConnectedCount()

**Description:** Returns count of currently connected Totem Robots.
```cpp
void function() {
  Serial.print("Currently connected robots count: ");
  Serial.println(getConnectedCount());
}
```
***
> #### [`TotemRobot`](../class-TotemRobot) getConnectedLast()

**Description:** Returns last connected [`TotemRobot`](../class-TotemRobot) object.
```cpp
void function() {
  TotemRobot *robot = getConnectedLast();
  Serial.print("Is last connected robot still connected: ");
  Serial.println(robot->isConnected() ? "Yes" : "No");
}
```
***
> #### [`TotemRobot[]`](../class-TotemRobot) getConnectedList()

**Description:** Returns list of connected [`TotemRobot`](../class-TotemRobot) objects.
```cpp
void function() {
  for (auto robot : getConnectedList()) {
    Serial.print("Connected robot: ");
    Serial.println(robot->getName());
  }
}
```
