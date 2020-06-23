> Module with Bluetooth and TotemBUS connectivity. Used to join other Totem modules.

#### Module number: 3 (or alias X3)
```cpp
TotemModule moduleX3(X3);
```
## Commands
> **All commands are case sensitive!**

| Command | Parameter | Description |
| :------ | :-------- | :---------- |
| [robot/name](#robotname--string) | `string` | Set/Get robot name |

## Description
***
> #### `robot/name` . `string`

**Description:** Set Robot name that will be visible in Connect menu.  
**Value:** Any string value up to 30 bytes max.
```cpp
moduleX3.write("robot/name", "TotemMaker"); // Write robot name
```