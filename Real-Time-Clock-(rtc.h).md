The Real-Time Clock's header contains functions for measuring the amount of seconds that passed since initializing the component.

| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnRTC_Get_Count() | Returns the amount of seconds that passed since the RTC initialization. | None | __uint32_t__ |

To implement a function that gets called every second, make use of the [Events](#eventseventsh) funcionality, attaching the RTC callback to whatever you need.