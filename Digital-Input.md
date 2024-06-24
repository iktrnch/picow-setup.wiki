#### There is two methods in `pins.hpp` providing read and write functionality
### PinIn(pin)
- This class instantiates an object with a specified pin
- Use `PinIn.get()` to get the `bool` value from the pin assigned to an object

### Example
```
#include "pico/stdlib.h"
#include "pins.hpp"

int main() {
    stdio_init_all();

    auto pin = PinIn(0);

    while (true) {
        printf("Value of pin 0 %d", pin.get())
    }
    return 1;
}
``` 