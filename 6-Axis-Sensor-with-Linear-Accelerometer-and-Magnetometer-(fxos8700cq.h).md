This file contains functions to read both the integrated accelerometer and magnetometer (both present in the FXOS8700CQ component) in the EDK board.

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnFXOS8700CQ_Init<br>(_en_fxos8700cq_operation_mode_t_ __en_mode__) | Initializes the sensor for use. | __en_mode__: Determines with which mode the sensor should start.<sup><a name="1fxosup">[1](#1fxos)</a></sup> | __bool__<sup><a name="2fxosup">[2](#2fxos)</a></sup> |
| fnFXOS8700CQ_Enable() | Enables the sensor and makes a reading in whichever mode was set in __Init__. | None | None |
| fnFXOS8700CQ_Disable() | Disables the sensor, setting it into standby mode. | None | None |
| fnFXOS8700CQ_Get_Data_Pointer() | Returns a pointer to the register data, containing every raw measurement. | None | _const_ __st_fxos8700cq_data_t*__ |
| fnFXOS8700CQ_Get_Accel_Data() | Returns a pointer to a struct with data from the three axes from the <b>accelerometer</b>, in milli g-force | None | _const_ <br><b>st_fxos8700cq_converted_data_t</b><sup><a name="3fxosup">[3](#3fxos)</a></sup> |
| fnFXOS8700CQ_Get_Mag_Data() | Returns a pointer to a struct with data from the three axes from the <b>magnetometer</b>, in µT (micro Tesla)| None | _const_ <br><b>st_fxos8700cq_converted_data_t</b><sup><a name="3fxosup">[3](#3fxos)</a></sup> |
| fnFXOS8700CQ_CALLBACK_Measure_Done() | This function is called automatically when the measurement is properly complete. | None | None |

<sup><a name="1fxos">[1](#1fxosup)</a></sup>Possible __modes__ for the sensor to operate:
* __FXOS8700CQ_OPERATION_MODE_MAG_ONLY__: Magnetometer measurement only.
* __FXOS8700CQ_OPERATION_MODE_ACCEL_ONLY__: Accelerometer measurement only.
* __FXOS8700CQ_OPERATION_MODE_HYBRID__: Both sensors are measured.

<sup><a name="2fxos">[2](#2fxosup)</a></sup><i>Returns <b>true</b> when the initialization occurs without error.</i>

<sup><a name="3fxos">[3](#3fxosup)</a></sup>This struct contains the following variables:
* _int16_t_ __i16_converted_x__
* _int16_t_ __i16_converted_y__
* _int16_t_ __i16_converted_z__
Depending on which function was called to return it, he struct will contain data for each axis of either the accelerometer or the magnetometer.

_Be aware that not all EDK models include the 6-axis sensor. Please check which version you require prior to purchasing._