> Interface to control any connected Totem module
```cpp
TotemModule module(53); // Initializing object of module number 53. Each Totem module has it's own number printed on.
```
## Functions
| Result | Function | Description |
| :----- | :------- | :---------- |
|  | [TotemModule(`number`)](#totemmodulenumber) | Create module with number |
|  | [TotemModule(`number`, `DataReceiver`)](#totemmodulenumber-datareceiver) | Create module with number and data receiver |
|  | [TotemModule(`number`, `serial`)](#totemmodulenumber-serial) | Create module with number and serial |
|  | [TotemModule(`number`, `serial`, `DataReceiver`)](#totemmodulenumber-serial-datareceiver) | Create module with number, serial and data receiver |
| _none_ | [write(`command`)](#writecommand) | Send command to module |
| _none_ | [write(`command`, `int`)](#writecommand-int) | Write command with value |
| _none_ | [write(`command`, `string`)](#writecommand-string) | Write command with value |
| _none_ | [write(`command`, `array`, `length`)](#writecommand-arraylength) | Write command with value |
| _none_ | [write(`command`, `int`, `int`, `int`, `int`)](#writecommand-int-int-int-int) | Write command with value |
| `bool` | [read(`command`)](#bool-readcommand) | Non-blocking read command from module |
| `bool` | [read(`command`, `ModuleData`)](#bool-readcommand-moduledata) | Blocking read command from module |
| `bool` | [subscribe(`command`, `interval`)](#bool-subscribecommand-interval) | Subscribe command read with time interval |
| _none_ | [attachOnData(`DataReceiver`)](#attachondatadatareceiver) | Register data receive function |

## Description
***
> #### TotemModule(`number`)

**Description:** Create module object by number. It's printed on the module in white rectangle. All modules with the same functionality has same identification number.  
**Parameter:** Module identification number.  
```cpp
TotemModule module(53); // Create object with module number 53
```
***
> #### TotemModule(`number`, `DataReceiver`)

**Description:** Create module object by number. It's printed on the module in white rectangle. All modules with the same functionality has same identification number.  
Specified `DataReceiver` function is used to get all incoming data from the module. It's a user defined function with any name, but must have [`ModuleData`](class-ModuleData) parameter. Same as function [attachOnData()](#attachondatadatareceiver).  
**Parameter:** Module identification number and `DataReceiver` function.  
```cpp
void onModuleData(ModuleData data) {
  // Received data from module 53
}
TotemModule module(53, onModuleData); // Create object with module number 53 and data receiver
```
***
> #### TotemModule(`number`, `serial`)

**Description:** Create module object by number. It's printed on the module in white rectangle. All modules with the same functionality has same identification number.  
Each module has unique identifier (serial) and it is required when controlling multiple modules with the same number.  
**Parameter:** Module identification number and serial number.  
```cpp
TotemModule module(53, 25485); // Create object with module number 53 and serial number 25485 to control specific module on the TotemBUS
```
***
> #### TotemModule(`number`, `serial`, `DataReceiver`)

**Description:** Create module object by number. It's printed on the module in white rectangle. All modules with the same functionality has same identification number.  
Each module has unique identifier (serial) and it is required when controlling multiple modules with the same number.  
Specified `DataReceiver` function is used to get all incoming data from the module. It's a user defined function with any name, but must have [`ModuleData`](class-ModuleData) parameter. Same as function [attachOnData()](#attachondatadatareceiver).  
**Parameter:** Module indentification number, serial and `DataReceiver` function.  
```cpp
void onModuleData(ModuleData data) {
  // Received command result from module 53 with serial number 25485
}
TotemModule module(53, 25485, onModuleData); // Create object with module number 53, serial 25485 and data receiver
```
***
> #### write(`command`)

**Description:** Call module command.  
**Parameter:** Command string.  
```cpp
void function() {
  module.write("indicate"); // Blink LED on module
}
```
***
> #### write(`command`, `int`)

**Description:** Write module command with integer value.  
**Parameter:** Command string and up to 32bit value.  
```cpp
void function() {
  module.write("motorA", 50); // Write motor channel A power to 50%
}
```
***
> #### write(`command`, `string`)

**Description:** Write module command with string value.  
**Parameter:** Command string and string value.  
```cpp
void function() {
  module.write("robot/name", "TotemMaker"); // Write robot name to "TotemMaker"
}
```
***
> #### write(`command`, `array`,`length`)

**Description:** Write module command with fixed length array data.  
**Parameter:** Command string and array data with fixed length.  
```cpp
void function() {
  char data[] = {'N', 'a', 'm', 'e'};
  module.write("robot/name", data, sizeof(data)); // Write robot name from data array
}
```
***
> #### write(`command`, `int`, `int`, `int`, `int`)

**Description:** Write module command with four 8bit values. These values internally are merged into one 32bit value. Used only for certain commands.  
**Parameter:** Command string and four 8bit values.  
```cpp
void function() {
  module.write("motorABCD", 50, 0, -60, 20); // Write all 4 motor channels at once
}
```
***
> #### `bool` read(`command`)

**Description:** Read command from module. This function sends a read request. It will not block program execution and result of the read will be returned in the function attached with [attachOnData()](#attachondatadatareceiver).  
If false is returned - DataReceiver function is not attached or failed to send read request.  
 **Parameter:** Command string.  
```cpp
void onModuleData(ModuleData data) {
  if (data.is("robot/name")) { // Check if received data is from 'robot/name' command
    char *name;
    data.get(name); // Get name pointer
    Serial.println(name); // Print name
  }
}
void setup() {
  module.attachOnData(onModuleData); // Register onModuleData as data receive function
}
void function() {
  if (!module.read("robot/name")) { // Send read request for 'robot/name'
    Serial.println("Receive function not attached or failed to send request to TotemBUS");
  }
}
```
***
> #### `bool` read(`command`, [`ModuleData`](class-ModuleData))

**Description:** Read command from module. This function sends a read request and waits for the result. It will block program execution until result is received or timeouted.  
If returned true - read operation was successful and [`ModuleData`](class-ModuleData) contains received data.  
 **Parameter:** Command string and [`ModuleData`](class-ModuleData) as receiver.  
```cpp
void function() {
  ModuleData data;
  if (module.read("robot/name", data)) { // Read robot name
    char *name;
    data.get(name);
    Serial.print("Received robot/name: ");
    Serial.println(name);
  }
  else { // Reading failed. No connection to module
    Serial.println("Read robot/name failed");
  }
}
```
***
> #### `bool` subscribe(`command`, `interval`)

**Description:** Subscribe to periodically receive a certain command. Result will be returned in DataReceiver function registered with [attachOnData()](#attachondatadatareceiver).  
Periodic result sending is done by module itself. To stop sending - call `module.subscribe("battery", 0)`.  
**Parameter:** Command string and time interval in milliseconds.  
```cpp
void onModuleData(ModuleData data) {
  // Receiving "battery" value every 1 second
  if (data.is("battery")) {
    Serial.print("Battery level: ");
	Serial.println(data.get());
  }
}
void setup() {
  module.attachOnData(onModuleData); // Register onModuleData as data receive function
}
void function() {
  module.subscribe("battery", 1000); // Request to receive to "battery" command every 1 second
}
```
***
> #### attachOnData(`DataReceiver`)

**Description:** Register module data receiver function. Specified `DataReceiver` function is used to get all incoming data from the module. It's a user defined function with any name, but must have [`ModuleData`](class-ModuleData) parameter.  
**Parameter:** Data receiver function.  
```cpp
void onModuleData(ModuleData data) {
  // Receiving all data from 'module'
}
void function() {
  module.attachOnData(onModuleData); // Register this module data receiver
}
```