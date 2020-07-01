## Introduction
This library is designed to easily interact with Totem product lineup. With provided simple API (Application Programming Interface) user can connect to a robot for controlling individual modules on it. Each module has different capabilities (motor control, sensors, etc.) and by combining variety of them - user can build sophisticated robots with a lot of programmable functionality.

## TotemBUS
TotemBUS is our implemented communication protocol to join Totem modules into one CAN bus network and control their individual functionality. It's designed to control large modular systems, but also allows to interact with basic robots without a hassle. The key factors are fast response and easy integration with multiple development platforms. Communication is peer-to-peer, so no host module is required.

## Class API
There are some class objects to define main library things like [TotemModule](class-TotemModule) and [TotemRobot](class-TotemRobot). Each object provides functions to do certain things with it. To see a list of all class objects - look for `class ...` in the Pages list on the right.

## Interfaces
Library is designed to support multiple ways to connect TotemBUS network. The preferred way is to use [Bluetooth Low Energy interface](Interface-Totem.BLE) as it's accessible from most devices and development platforms. Some Totem modules provides ability to access this network over Bluetooth Low Energy and communicate from mobile phones or other supported devices. Also, some modules are on-board programmable and provides direct access to the TotemBUS. To see all supported interfaces - look for `Interface ...` in the Pages list on the right. More of them are coming.

## Modules
Modules are the main thing that connects to the TotemBUS network. Each robot consists of one or multiple interconnected modules to achieve required functionality. They are differentiated by a squared number printed on the board. To see the list of supported Totem modules and their capabilities - look for `Module [number] ...` in the Pages list on the right. More of them are coming. 

## Example
An example of bare minimum code required to connect a Totem robot and send a command to it:
```cpp
// Include Totem Library
#include <Totem.h>
// Declare Totem X3-FBI module
TotemModule module(X3_FBI);
// Arduino initialization function
void setup() {
  Totem.BLE.begin(); // Start Bluetooth Low Energy interface
  Totem.BLE.findRobot(); // Wait until connected to first found Totem robot
  // At this point further execution of setup() is blocked until library connects to the robot
}
// Arduino infinite loop function
void loop() {
  module.write("motorA", 100); // Set motor A channel to 100% power
  delay(1000); // Wait 1 second
  module.write("motorA", 0); // Stop motor on A channel
  delay(1000); // Wait 1 second
}
```
By declaring multiple modules and commands, more entertaining things can be done. Also, there is an extended API for more advanced programming.

## How it works
All connected Totem modules listens for traffic on TotemBUS network, which is based on CAN-bus. Each module has it's own number and unique serial. When write() function is called, command string gets encoded to hash value and packed alongside data in TotemBUS protocol message. Then this message is sent over the network and received by module it's addressed for. This network type is connectionless peer-to-peer. If someone wants to get device status on the network - it just sends ping request.

## Wiki structure
- `class ...` - library API
- `Interface ...` - physical interfaces to communicate with TotemBUS
- `Module [number] ...` - Totem modules description and functionality. Number corresponds to a squared number printed on the board.