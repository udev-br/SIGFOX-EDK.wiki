The SI7021 internal Temperature / Humidity sensor has functions for measuring and retrieving such data.

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnSI7021_Init() | Initializes the sensor. | None | __bool__<sup><a name="1si7021up">[1](#1si7021)</a></sup> |
| fnSI7021_Start_Measure() | Begins a new measurement of both temperature and relative humidity. | None | __bool__<sup><a name="2si7021up">[2](#2si7021)</a></sup> |
| fnSI7021_CALLBACK_Measure_Done() | Function is called automatically when measurement is complete. | None | None |
| fnSI7021_Get_Temperature() | Returns the temperature measured. | None | __int32_t__ |
| fnSI7021_Get_RH() | Returns the relative humidity measured. | None | __uint32_t__ |
| fnSI7021_Get_Data_Pointer() | Returns a pointer to the full data structure, containing both the humidity and the temperature.<sup><a name="3si7021up">[3](#3si7021)</a></sup> | None | _const_ __st_si7021_data_t*__ |

<sup><a name="1si7021">[1](#1si7021up)</a></sup><sub><i>Returns <b>true</b> when the initialization occurs without error.</i></sub><br>
<sup><a name="2si7021">[2](#2si7021up)</a></sup><sub><i>Returns <b>true</b> after the CALLBACK function is called. We don't recommend using this function for anything other than starting a measurement.</i></sub><br>
<sup><a name="3si7021">[3](#3si7021up)</a></sup><sub><i>Check the header to see what the structure contains.</i></sub>
