This header has the functions for the __user button__ and the user-accessible __LED__.
<br>By default these components are always initialized, eliminating the need for an _Init()_ function.

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnGPIO_LED_Set_Level(_bool_ __level__) | Sets the LED level. | __level__: <br>_true_ for __on__, <br>_false_ for __off__. | None |
| fnGPIO_LED_Toggle() | Toggles ("inverts") the current state of the LED.<br>If __on__, turns it off; if __off__, turns it on. | None | None |
| fnGPIO_Button_Get_Level() | Returns the current status of the user button. Returns __false__ when the button is pressed down, and __true__ when the button is unpressed, released. | None | __bool__ |
