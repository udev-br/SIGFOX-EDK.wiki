The input connectors labeled "Therm" are meant to be used with thermocouple connectors. These components act as sturdy and reliable thermometers.

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnMCP9600_Init() | Initializes the MCP9600 thermocouple controller. | None | bool<sup>1</sup> |
| fnMCP9600_Config<br>(_st_mcp9600_config_t_ * __pst_mcp9600_config__) | Configures the thermocouple controller with a specific set of instructions, defined within the struct it receives. | __pst_mcp9600_config__: A struct containing all the configurations for the thermocouple controller. (more info below) | bool<sup><a name="1thermoup">[1](#1thermo)</a></sup> |
| fnMCP9600_Measure_Start_Blocking_Mode() | Starts a measurement in _Blocking Mode_. | None | bool<sup><a name="1thermoup">[1](#1thermo)</a></sup> |
| fnMCP9600_Measure_Start_Callback_Mode() | Starts a measurement in _Callback Mode_. | None | bool<sup><a name="2thermoup">[2](#2thermo)</a></sup> |
| fnMCP9600_Measure_Done_Callback() | This function is called automatically when a measurement in _Callback Mode_ is complete. | None | None |
| fnMCP9600_Get_Data_Pointer() | Returns a pointer to the entire raw data struct obtained from the device. | None | _const_ __st_mcp9600_data_t__ |
| fnMCP9600_Get_Temperature() | Returns an _int32_t_ with the temperature value measured in the thermocouple, in hundreds of degrees celsius. You have to divide the resulting value by a factor of 100 to obtain the correct decimal value in degrees celsius. | None | _int32_t_ |

<sup><a name="1thermo">[1](#1thermoup)</a></sup><i><sub>Returns <b>true</b> when the function finishes without error.</sub>
<br><sup><a name="2thermo">[2](#2thermoup)</a></sup><sub>Returns <b>true</b> after the Measure_Done_Callback function is called successfully.</sub></i>

The <b>pst_mcp9600_config</b> struct contains four (4) enumerations with parameters that must be established:

| Enumeration | Description | Options |
| --- | --- | --- |
| en_adc_res_bits | Resolution of the Analog-Digital conversion, ranging from 12 to 18 bits. | MCP9600_ADC_MEASUREMENT_RESOLUTION_18_BITS<br>MCP9600_ADC_MEASUREMENT_RESOLUTION_16_BITS<br>MCP9600_ADC_MEASUREMENT_RESOLUTION_14_BITS<br>MCP9600_ADC_MEASUREMENT_RESOLUTION_12_BITS |
| en_cold_junction_res | Resolution of the cold junction measurement. | MCP9600_COLD_JUNCTION_RESOLUTION_0_0625<br>MCP9600_COLD_JUNCTION_RESOLUTION_0_25 |
| en_filter_coefficients | The coefficients of the chosen filter.<br>Check the [MCP9600 page and datasheet](http://www.microchip.com/wwwproducts/en/MCP9600) for more information to choose the correct filter. | MCP9600_FILTER_0<br>through<br>MCP9600_FILTER_7 |
| en_thermocouple_type | Type of thermocouple used. | MCP9600_TYPE_K<br>MCP9600_TYPE_J<br>MCP9600_TYPE_T<br>MCP9600_TYPE_N<br>MCP9600_TYPE_S<br>MCP9600_TYPE_E<br>MCP9600_TYPE_B<br>MCP9600_TYPE_R |

Check our <b>Thermocouple Example</b> for an example of how to set these parameters.

_Please be aware that not all EDK models include the Thermocouple controller and its input connectors. Please check which version you require prior to purchasing._