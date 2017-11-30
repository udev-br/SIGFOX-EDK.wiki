This header contains functions for measuring analog input and battery voltage.

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnINPUT_ANALOGIC_Init() | Initializes the analog input component. | None | None |
| fnINPUT_ANALOGIC_Read_Value (_en_input_analogic_definition_t_ __en_input__,<br> _uint16_t_ * __p_adc_raw__,<br> _uint16_t_ * __p_adc_mv__) | Returns the value measured in the analog input or the battery voltage. | __en_input__: Defines what to measure. <br><b>INPUT_ANALOGIC_DEFINITION_VBAT</b> for battery voltage;<br><b>INPUT_ANALOGIC_DEFINITION_4_20_MA</b> for analog input voltage; <br>__p_adc_raw__: A pointer to the value that contains the raw value converted by the analog-digital converter (ADC); <br>__p_adc_mv__: A pointer to the value that has the value converted by the ADC, in volts (V); | None<sup><a name="1analogup">[1](#1analog)</a></sup> |

<sup><a name="1analog">[1](#1analogup)</a></sup><sub><i>This function returns the values via pointers. Define two __uint16_t__ variables, and assign their addresses to the function parameters. The variable values will contain the results.</i></sub>