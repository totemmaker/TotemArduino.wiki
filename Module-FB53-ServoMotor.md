> Module for motor control. Has 2 servo channels and 1 DC motor channel.  
It's a number 53 function board that need to be stacked on X2 module.

#### Module number: 53
```cpp
TotemModule module53(53);
```
## Commands
> **All commands are case sensitive!**

| Command | Parameter | Description |
| :------ | :-------- | :---------- |
| [dc/power](#dcpower--int) | `int` | Set motor output power |
| [serv/posA](#servposa--int) | `int` | Set servo output A angle |
| [serv/posB](#servposb--int) | `int` | Set servo channel B angle |

## Description
***
> #### `dc/power` . `int`

**Description:** Write motor channel power.  
**Value:** Percentage of power 0-100%. Negative value will spin backwards.
```cpp
module53.write("dc/power", 100); // Write motor channel. Set power to 100% forward.
```
***
> #### `serv/posA` . `int`

**Description:** Write servo A channel position.  
**Value:** Position of servo angle. Value [-100:100] maps to [0°:180°]. 0 equals 90°.
```cpp
module53.write("serv/posA", 0); // Write servo channel A. Set position to 90°.
```
***
> #### `serv/posB` . `int`

**Description:** Write servo B channel position.  
**Value:** Position of servo angle. Value [-100:100] maps to [0°:180°]. 0 equals 90°.
```cpp
module53.write("serv/posB", 100); // Write servo channel B. Set position to 180°.
```