This component can read ambient light values, as well as the current UV index on the board.
<br>In its header you'll find functions for measuring and reading such values.

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnSI1133_Init() | Initializes the ambient light sensor. | None | __bool__<sup><a name="1lightup">[1](#1light)</a></sup> |
| fnSI1133_Measure_Start_Blocking_Mode() | Begins a measurement in _blocking mode_, halting the program's execution until its completion. | None | __bool__<sup><a name="2lightup">[2](#2light)</a></sup> |
| fnSI1133_Measure_Start_Callback_Mode() | Begins a measurement in _callback mode_, and calls the Done_Callback function when completed. | None | __bool__<sup><a name="3lightup">[3](#3light)</a></sup> |
| fnDS18B20_Measure_Done_Callback() | This function is called automatically after the measurement started in _callback mode_ is finished. | None | None |
| fnSI1133_Get_Data_Pointer() | Returns a pointer to the struct containing all the raw data obtained. | None | _const_ __st_si1133_data_t*__ |
| fnSI1133_Get_Lux() | Returns a _float_ with the ambient light value, in Lux. | None | __float__ |
| fnSI1133_Get_Uvi() | Returns a _float_ with the current ambient UV index detected by the sensor. | None | __float__ |


<sup><a name="1light">[1](#1lightup)</a></sup><sub><i>Returns <b>true</b> when the initialization occurs without error.</i></sub><br>
<sup><a name="2light">[2](#2lightup)</a></sup><sub><i>Returns <b>true</b> when the measurement finishes without error.</i></sub><br>
<sup><a name="3light">[3](#3lightup)</a></sup><sub><i>Returns <b>true</b> after the callback function is called.</i></sub><br>
