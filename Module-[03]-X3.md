> Module with Bluetooth and TotemBUS connectivity. Used to join other Totem modules.

#### Module number: 03 (or alias X3)
```cpp
TotemModule moduleX3(X3);
```
## Commands
> **All commands are case sensitive!**

| Command | Parameter | Description |
| :------ | :-------- | :---------- |
| [robot/name](#robotname--string) | `string` | Set/Get robot name |
| [robot/model](#robotmodel--int) | `int` | Set/Get Totem robot model |
| [robot/color](#robotcolor--int) | `int` | Set/Get robot color |

## Description
> #### `robot/name` . `string`

**Description:** Set/Get Robot name that will be visible in Connect menu.  
**Value:** Any string value up to 30 bytes max.
```cpp
moduleX3.write("robot/name", "TotemMaker"); // Write robot name
```
***
> #### `robot/model` . `int`

**Description:** Set/Get Totem robot model (MiniTrooper, Truck, ...).  
This is used to easier recognize robot we are connecting to. By default it's 0 (Undefined). User must set this manually. Also, it's available before connection to device is made.  
**Value:** Number of Totem robot model.
```cpp
moduleX3.write("robot/model", 1); // Write robot model to MiniTrooper
```
***
> #### `robot/color` . `int`

**Description:** Set/Get Robot color.  
This is used to easier recognize robot appearance by it's color. It may be displayed inside mobile application or on-board RGB LED.  
**Value:** 16bit high color encoding.
```cpp
moduleX3.write("robot/color", 0x041F); // Write robot color to blue
```