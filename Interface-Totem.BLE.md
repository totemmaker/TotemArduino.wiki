> Interface to connect Totem modules over Bluetooth Low Energy.  
> Provides API to find & connect robots and communication gateway to TotemBUS.

```cpp
void setup() {
  Totem.BLE.begin(); // Initialize Bluetooth Low Energy interface
}
```
## Functions
| Result | Function | Description |
| :----- | :------- | :---------- |
| _none_ | [begin()](#begin) | Initialize interface |
| [`TotemRobot`](class-TotemRobot) | [findRobot()](#totemrobot-findrobot--totemrobot-findrobotrobotreceiver) | Find available to connect robots |
| _none_ | [findRobotNoBlock()](#findrobotnoblock--findrobotnoblockrobotreceiver) | Find available to connect robots |
| `bool` | [isFinding()](#bool-isfinding) | Check if find process is active |
| _none_ | [stopFind()](#stopFind) | Stop find process |
| _none_ | [attachOnConnect(`RobotReceiver`)](#attachonconnectrobotreceiver) | Register on robot connected function |
| `int` | [getConnectedCount()](#int-getconnectedcount) | Get active connections count |
| [`TotemRobot`](class-TotemRobot) | [getConnectedLast()](#totemrobot-getconnectedlast) | Get last connected robot |
| [`TotemRobot[]`](class-TotemRobot) | [getConnectedList()](#totemrobot-getconnectedlist) | Get active connections list |

## Example
```cpp
// Include Totem library
#include <Totem.h>
// Use MiniTrooper as example robot
TotemMiniTrooper mini;
// User defined function that receives all discovered Totem robots
void onFoundRobot(TotemRobot robot) {
  // Check each found robot and connect to only whose name is "MyRobot"
  // For String reference check: https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/
  if (robot.getName().compareTo("MyRobot") == 0) {
    // Start BLE connection to selected robot.
    if (robot.connect())
      Serial.println("Robot connected");
    else
      Serial.println("Robot connection failed");
    // After successfully connected, findRobot(onFoundRobot) will unblock and application proceeds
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
> #### [`TotemRobot`](class-TotemRobot) findRobot() | [`TotemRobot`](class-TotemRobot) findRobot(`RobotReceiver`)

**Description:** Start searching for available Totem robots over Bluetooth Low Energy. This function will block until connection to any robot is established.  
On successful connection find process will be stopped. Additionally it can be stopped with call to [stopFind()](#stopFind).  
`RobotReceiver` is a user defined function with any name, but must have [`TotemRobot`](class-TotemRobot) as a parameter. It will receive all found Totem robots and by calling [connect()](class-TotemRobot#bool-connect) user can decide which robot to select.   
**Parameters:**  
`no parameter` - automatically connect to first discovered Totem robot.  
`RobotReceiver` - all discovered result will be passed to specified function. After calling [connect()](class-TotemRobot#bool-connect) on received result - this function will be unblocked.  
```cpp
void onFoundRobot(TotemRobot robot) {
  // Totem robot discovered
  robot.connect();
}
void function() {
  Totem.BLE.findRobot(); // Automatically connect to first discovered Totem robot
  Totem.BLE.findRobot(onFoundRobot); // List result in onFoundRobot before connecting to Totem robot
}
```
***
> #### findRobotNoBlock() | findRobotNoBlock(`RobotReceiver`)

**Description:** Start searching for available Totem robots over Bluetooth Low Energy. This function does not block main program execution. All connection process will be done in background.  
After connection is established, this process will be stopped. Additionally it can be stopped with call to [stopFind()](#stopFind).  
`RobotReceiver` is a user defined function with any name, but must have [`TotemRobot`](class-TotemRobot) as a parameter. It will receive all found Totem robots and by calling [connect()](class-TotemRobot#bool-connect) user can decide which robot to select.   
**Parameters:**  
`no parameter` - automatically connect to first discovered Totem robot.  
`RobotReceiver` - all discovered result will be passed to specified function. After calling [connect()](class-TotemRobot#bool-connect) on received result - this function will be unblocked.  
```cpp
void onFoundRobot(TotemRobot robot) {
  // Totem robot discovered
  robot.connect();
}
void function() {
  Totem.BLE.findRobotNoBlock(); // Automatically connect to first discovered Totem robot
  Totem.BLE.findRobotNoBlock(onFoundRobot); // List resultin onFoundRobot before connecting to Totem robot
}
```
***
> #### `bool` isFinding()

**Description:** Tells if [findRobot()](#totemrobot-findrobot--totemrobot-findrobotrobotreceiver) or [findRobotNoBlock()](#findrobotnoblock--findrobotnoblockrobotreceiver) was called and process is active.  
**Result:** true if process is active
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

**Description:** Stop searching for robot and unblock [findRobot()](#totemrobot-findrobot--totemrobot-findrobotrobotreceiver). Only used when required to stop this process manually. After connection, the search process is stopped automatically and calling this function is not required.  
```cpp
void function() {
  Totem.BLE.stopFind(); // Stop searching for robot over Bluetooth Low Energy
}
```
***
> #### attachOnConnect(`RobotReceiver`)

**Description:** Register function that will be called when [findRobot()](#totemrobot-findrobot--totemrobot-findrobotrobotreceiver) process connects to a robot. This is handy when using non-blocking find process and we don't know when connection is established.  
`RobotReceiver` is a user defined function with any name, but must have [`TotemRobot`](class-TotemRobot) as a parameter.  
**Parameters:**  
`RobotReceiver` - Will be called on robot connect.  
```cpp
void onConnectedRobot(TotemRobot robot) {
  // findRobotNoBlock connected to robot in background and ended find procedure
  Serial.print("Connected robot: ");
  Serial.println(robot.getName());
}
void function() {
  Totem.BLE.findRobotNoBlock(); // Automatically connect to first discovered Totem robot
                                // Code execution continues with active find procedure
}
```
***
> #### `int` getConnectedCount()

**Description:** Returns count of currently connected Totem Robots.
```cpp
void function() {
  Serial.print("Currently connected robots count: ");
  Serial.println(Totem.BLE.getConnectedCount());
}
```
***
> #### [`TotemRobot`](class-TotemRobot) getConnectedLast()

**Description:** Returns last connected [`TotemRobot`](class-TotemRobot) object.  
If no connection was made before, this function returns a dummy device that isn't connected.  
```cpp
void function() {
  TotemRobot robot = Totem.BLE.getConnectedLast();
  Serial.print("Is last connected robot still connected: ");
  Serial.println(robot.isConnected() ? "Yes" : "No");
}
```
***
> #### [`TotemRobot[]`](class-TotemRobot) getConnectedList()

**Description:** Returns list of connected [`TotemRobot`](class-TotemRobot) objects.
```cpp
void function() {
  for (auto robot : getConnectedList()) {
    Serial.print("Connected robot: ");
    Serial.println(robot.getName());
  }
}
```
