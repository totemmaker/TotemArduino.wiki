> Interface to control any connected Totem module
```cpp
TotemModule module(53); // Provide module number to initialize object
```
## Commands
> **All commands are case sensitive!**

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
| `bool` | [read(`command`, `ModuleData`)](#bool-readcommand-moduledata) | Read command from module |
| `bool` | [subscribe(`command`, `interval`)](#bool-subscribecommand-interval) | Subscribe command with time interval |
| _none_ | [attachOnData(`DataReceiver`)](#attachondatadatareceiver) | Register data receive function |

## Description
***
> #### TotemModule(`number`)

**Description:** Create module object by number.  
**Parameter:** Module indentification number.  
```cpp
TotemModule module(53); // Create object with module number 53
```
***
> #### TotemModule(`number`, `DataReceiver`)

**Description:** Create module object by number. Also provide receiver function for incomming data from module.  
**Parameter:** Module indentification number and `DataReceiver` function.  
```cpp
void onModuleData(ModuleData data) {
  // Received command result from module 53
}
TotemModule module(53, onModuleData); // Create object with module number 53 and data receiver
```
***
> #### TotemModule(`number`, `serial`)

**Description:** Create module object by number and serial. Each module has unique identifier (serial) and it is required when controlling multiple modules with the same number.  
**Parameter:** Module indentification number and serial number.  
```cpp
TotemModule module(53, 25485); // Create object with module number 53 and serial number 25485 to control specific module on the TotemBUS
```
***
> #### TotemModule(`number`, `serial`, `DataReceiver`)

**Description:** Create module object by number, serial. Also provide receiver function for incomming data from module.  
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

**Description:** Write module command with array data.  
**Parameter:** Command string and array data with array length.  
```cpp
void function() {
  char data[] = {'N', 'a', 'm', 'e'};
  module.write("robot/name", data, sizeof(data)); // Write robot name with data array
}
```
***
> #### write(`command`, `int`, `int`, `int`, `int`)

**Description:** Write module command with four 8bit values. These values are merged into one 32bit value. Used only for certains commands.  
**Parameter:** Command string and four 8bit values.  
```cpp
void function() {
  module.write("motorABCD", 50, 0, -60, 20); // Write all 4 motor channels at once
}
```
***
> #### `bool` read(`command`, `ModuleData`)

**Description:** Read command from module. This function sends read request and waits for a result. This will block program execution until result is received or timeouted.  
If returned true - read operation was successfull and ModuleData contains received data.  
Result is passed trough ModuleData.  
 **Parameter:** Command string and ModuleData as receiver.  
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

**Description:** Subscribe to periodic reading of certain command. Results will be displayed in DataReceiver function registered with attachOnData().  
**Parameter:** Command string and time interval in milliseconds.  
```cpp
void onModuleData(ModuleData data) {
  // Receiving "battery" value every 1 second
  if (data.is("battery")) {
    Serial.print("Battery level: ");
	Serial.println(data.get());
  }
}
void function() {
  module.subscribe("battery", 1000); // Request to receive to "battery" command every 1 second
}
```
***
> #### attachOnData(`DataReceiver`)

**Description:** Register module data receiver function.  
**Parameter:** Data receiver function.  
```cpp
void onMyModuleData(ModuleData data) {
  // Receiving all data from 'myModule'
}
void function() {
  myModule.attachOnData(onMyModuleData); // Register this module data receiver
}
```