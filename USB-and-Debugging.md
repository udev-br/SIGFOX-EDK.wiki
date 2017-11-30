These functions are for communication using the USB Virtual COM Ports.
<br>If you need to debug your program, include __console_usb.h__ to activate the communication, and __debug.h__ (both below) to send messages via UART Serial Communication.
<br>This module is recommended to be disabled by default, to prioritize low-power consumption.
<br>That being said, most of the examples use debugging to display data on a terminal, such as [Tera Term](#useful-links), a great open-source terminal software that allows an easy connection to the USB COM Port. 


### console_usb.h

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnCONSOLE_USB_Init() | Initializes the USB Virtual COM Port for debugging and communication. | None | None |

### debug.h

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnDEBUG_Const_String<br>(_const char *_ __p_char__) | Sends a _const_ string to the terminal. | __p_char__: The _const_ string to be sent. | None |
| fnDEBUG_String_Size<br>(_char *_ __p_char__, <br>_uint8_t_ __size__) | Sends a string of a fixed size to the terminal. | __p_char__: The _const_ string to be sent.<br>__size__: The size of the string to be sent. | None |
| <sup><a name="1debugup">[1](#1debug)</a></sup>fnDEBUG_Uint8_Value<br>(_const char *_ __p_char__ , <br>_const uint8_t_ __u8_data__, <br>_const char *_ __p_char_after__) | Sends a message to the terminal, containing a _const_ string before, a value of _unsigned 8-bit integer_ type, and a _const_ string after. Useful for sending full messages. | __p_char__: The _const_ string to be sent preceding the value.<br>__u8_data__: The numerical value to be sent, in _unsigned 8-bit integer_ type.<br>__p_char_after__: A string sent to the terminal after the value. | None |
| <sup><a name="1debugup">[1](#1debug)</a></sup>fnDEBUG_Int8_Value<br>(_const char *_ __p_char__ , <br>_const int8_t_ __u8_data__, <br>_const char *_ __p_char_after__) | Same as the previous function, except with a numerical value of _signed 8-bit int_ type. | __p_char__: Same as previous function.<br>__u8_data__: Value in _signed 8-bit integer_ type.<br>__p_char_after__: Same as previous function. | None |

<sup><a name="1debug">[1](#1debugup)</a></sup><b>These functions are also available for integers up to 32-bit values, both _signed_ and _unsigned_. Simply replace the 8 with 16 or 32 in either function to send a 16 or 32-bit value, respectively.</b>