Use this header to implement temperature readings using the DS18B20 sensor, with a 1-wire thermometer connected to the analog input connectors.

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnDS18B20_Init() | Initializes the DS18B20 sensor. Returns __true__ when no errors occur, and __false__ if the wire is not present or some other error occurs | None | __bool__<sup><a name="1ds18b20up">[1](#1ds18b20)</a></sup> |
| fnDS18B20_Measure_Start_Blocking_Mode() | Begins a new temperature measurement, in _blocking mode_. | None | __bool__<sup><a name="1ds18b20up">[1](#1ds18b20)</a></sup> |
| fnDS18B20_Measure_Start_Callback_Mode() | Begins a new temperature measurement, in _callback mode_. | None | __bool__<sup><a name="2ds18b20up">[2](#2ds18b20)</a></sup> |
| fnDS18B20_Measure_Done_Callback() | This function gets called automatically after a measurement in _callback mode_ is finished. | None | None |
| fnDS18B20_Get_Data_Pointer() | Returns a _const_ pointer to the struct that has all the raw data obtained. Check the header for info on the struct. | None | _const_ __st_ds18b20_data_t*__ |
| fnDS18B20_Get_Temperature() | Returns a _float_ in proper temperature format, in degrees Celsius. | None | __float__ |

<sup><a name="1ds18b20">[1](#1ds18b20up)</a></sup><sub>Returns __true__ when it ends without errors.</sub>
<br><sup><a name="2ds18b20">[2](#2ds18b20up)</a></sup><sub>Returns __true__ after calling the _Callback_ function.</sub>
