This board is designed to operate in situations that require low-power, such as IoT applications without easy access to replace batteries.
<br>In order to use USB Debugging, the board cannot be in low-power mode. USB connection requires a minimum of constant power, and that isn't supplied in low-power mode.

Low-power mode is the <b>default</b>, and as such, will not permit the use of USB serial communications with a terminal or alike.

Operation mode is dictated by a boolean variable that can be present at the start of your program. If this variable isn't declared, the program will start in low-power mode.
<br>
The code below will start the system in low-power, same as the default case.
```c
bool __b_system_low_power_enabled_ = true;
```

To use the USB serial communication, the variable must be <b>false</b>:
```c
bool __b_system_low_power_enabled__ = false;
```

Either way, the variable definition must be global, before the user setup and loop functions.

<sub>Next: [[Headers and Functions]]</sub>