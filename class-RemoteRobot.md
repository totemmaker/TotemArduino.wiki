> Object representing remote connection to Totem Robot over Bluetooth Low Energy

## Commands
> **All commands are case sensitive!**

| Result | Function | Parameter | Description |
| :----- | :------- | :-------- | :---------- |
| `bool` | [isConnected()](#bool-isconnected) | _none_ | Tell if connection is active |
| _none_ | [disconnect()](#disconnect) | _none_ | Disconnect from robot |

## Description
***
> #### `bool` isConnected()

**Description:** Tells if robot is still connected over Bluetooth Low Energy.  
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
> #### disconnect()

**Description:** Manually disconnect from robot connected over Bluetooth Low Energy.  
```cpp
void function() {
  RemoteRobot *robot = Totem.BLE.getConnectedLast(); // Get last connected robot
  robot->disconnect(); // Robot will be disconnected
}
```