> Integrated controller module with Bluetooth connectivity, 4 DC motor channels and 2 servo channels.

#### Module number: 58 (or alias X3_FBI)
```cpp
TotemModule moduleX3fbi(X3_FBI);
```
## Commands
> **All commands are case sensitive!**

| Command | Parameter | Description |
| :------ | :-------- | :---------- |
| [motorABCD](#motorabcd---intintintint) | `int`, `int`, `int`, `int` | Set all motor outputs power |
| [motorA](#motora--int) | `int` | Set motor output A power |
| [motorB](#motorb--int) | `int` | Set motor output B power |
| [motorC](#motorc--int) | `int` | Set motor output C power |
| [motorD](#motord--int) | `int` | Set motor output D power |
| [servoA](#servoa--int) | `int` | Set servo output A angle |
| [servoB](#servob--int) | `int` | Set servo output B angle |
| [leds](#leds--int) | `int` | Set module individual LEDs |
| [robot/name](#robotname--string) | `string` | Set/Get robot name |
| [robot/type](#robottype--int) | `int` | Set/Get Totem robot model |
| [robot/color](#robotcolor--int) | `int` | Set/Get robot color |

## Description
***
> #### `motorABCD` . `int`,`int`,`int`,`int`

**Description:** Write all motor channels with one command. Ensures that all channels are updated at the same moment.  
**Value:** Percentage of power 0-100%. Negative value will spin backwards.
```cpp
moduleX3fbi.write("motorABCD", 100, 50, 0, -100); // Write channels A, B, C, D
```
***
> #### `motorA` . `int`

**Description:** Write motor A channel power.  
**Value:** Percentage of power 0-100%. Negative value will spin backwards.
```cpp
moduleX3fbi.write("motorA", 100); // Write channel A
```
***
> #### `motorB` . `int`

**Description:** Write motor B channel power.  
**Value:** Percentage of power 0-100%. Negative value will spin backwards.
```cpp
moduleX3fbi.write("motorB", 100); // Write channel B
```
***
> #### `motorC` . `int`

**Description:** Write motor C channel power.  
**Value:** Percentage of power 0-100%. Negative value will spin backwards.
```cpp
moduleX3fbi.write("motorC", 100); // Write channel C
```
***
> #### `motorD` . `int`

**Description:** Write motor D channel power.  
**Value:** Percentage of power 0-100%. Negative value will spin backwards.
```cpp
moduleX3fbi.write("motorD", 100); // Write channel D
```
***
> #### `servoA` . `int`

**Description:** Write servo A channel position.  
**Value:** Position of servo angle. Value from -100 to 100. It maps to 0° to 180°. 0 equals 90°.
```cpp
moduleX3fbi.write("servoA", 0); // Write channel A
```
***
> #### `servoB` . `int`

**Description:** Write servo B channel position.  
**Value:** Position of servo angle. Value from -100 to 100. It maps to 0° to 180°. 0 equals 90°.
```cpp
moduleX3fbi.write("servoB", 0); // Write channel B
```
***
> #### `leds` . `int`

**Description:** Control red LED bar.  
**Value:** 12 bits, each representing individual on-board LED. 1 - on, 0 - off.
```cpp
moduleX3fbi.write("leds", 0b110011110011); // Set led bar to: on|on|off|off|on|on|on|on|off|off|on|on
```
***
> #### `robot/name` . `string`

**Description:** Set/Get Robot name that will be visible in Connect menu.  
**Value:** Any string value up to 30 bytes max.
```cpp
moduleX3fbi.write("robot/name", "TotemMaker"); // Write robot name
```
***
> #### `robot/type` . `int`

**Description:** Set/Get Totem robot type (MiniTrooper, Truck, ...).  
This is used to easier recognize robot model we are connecting to. By default it's 0 (Undefined). User must set this manually. Also, it's available before connection to devices is established.  
**Value:** Number of Totem robot type.
```cpp
moduleX3fbi.write("robot/type", 1); // Set robot type to MiniTrooper
```
***
> #### `robot/color` . `int`

**Description:** Set/Get Robot color.  
This is used to easier recognize robot appearance by it's color. It may be displayed inside mobile application or on-board RGB LED.  
**Value:** 16bit high color encoding.
```cpp
moduleX3fbi.write("robot/color", 0x041F); // Set robot color to blue
```