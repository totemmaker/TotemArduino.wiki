# FB20_Slider

Number: 20  
Module: Slider  
Detail: Linear potentiometer returning value from 0 to 100

## int read()
Detail: Returns potentiometer possition reading  
Value: [0 : 100]

### Example:
```C++
#include <Totem.h>

FB20_Slider slider;

void setup() {
  Serial.begin(9600);
}

void loop() {
  // Read current possition value
  int possition = slider.read();
  // Print out possition value
  Serial.println(possition);
  delay(200);
}
```

