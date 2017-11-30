This is an emulated EEPROM, from within the board's Flash Memory.
<br>Be aware that the maximum EEPROM size is 60 bytes. Any requests to read or write not within address values in 0-59 bytes will be ignored by the routine.
<br>This module is initialized by default, hence there is no "Init" function. 

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnEEPROM_Get_Value(_uint8_t_ __u8_address__) | Returns the contents of the specified address in the EEPROM. If the address is larger than the maximum memory address, returns 0xFF. | __u8_address__: Address of the content to access. | __uint8_t__ |
| fnEEPROM_Set_Value(_uint8_t_ __u8_address__, _uint8_t_ __u8_value__) | Sets and readies a value to be written to a certain address in the EEPROM. | __u8_address__: The address to which the data is to be written.<br>__u8_value__: The data to be written. | None |
| fnEEPROM_Get_Value_Array(_uint8_t_ __u8_address__) | Returns a 4-byte array of values, starting at the address specified. | __u8_address__: The starting address of the array | _const_ __uint8_t__ |
| fnEEPROM_Set_Value_Array(_uint8_t_ __u8_address__, _uint8_t *_ __pu8_value__, _uint8_t_ __u8_size__) | Readies a byte array of a specific size to be written in the EEPROM memory. | __u8_address__: The starting address on which to store the array.<br>__pu8_value__: The array variable you want to write in the EEPROM.<br>__u8_size__: The size of said array. | None |
| fnEEPROM_Commit() | Effectively writes to the emulated EEPROM, with the value and address set previously, in the _Set_Value_ function. | None | None |