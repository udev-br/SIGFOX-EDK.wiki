This header has functions for events that the system monitors. There are two possible methods to observe and make use of these events. A list of possible events is below the following tables.

### Attaching method
| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnEVENT_Attach_Callback(_en_event_t_ __en_event__, <br>_pfn_event_callback_t_ __pfn_callback__) | Attaches a function to an event, so that the function will be called when the event occurs. | __en_event__: The event to be associated with the function<br>__pfn_callback__: The function to be called when the event occurs | __bool__<sup>[1](#1event)</sup> |
| fnEVENT_Deattach_Callback (_en_event_t_ __en_event__) | Deattaches any callback function associated with the event. | __en_event__: The event whose callbacks are to be detached. | __bool__<sup><a name="1eventup">[1](#1event)</a></sup> |

### Switch method
| Function | Description | Parameters | Return type |
| --- | --- | --- | --- |
| fnEVENT_Callback(_en_event_t_ __en_event__) | A function that gets called when any event occurs, and you can implement how it reacts to each one.<sup><a name="2eventup">[2](#2event)</a></sup> | __en_event__: The event that occurred. | None |

The possible __events__ are:
* __EVENT_SYSTEM_NONE__: A default event, never occurs.
* __EVENT_SYSTEM_INIT__: Occurs once at the bootup of the system.
* __EVENT_SYSTEM_RTC__: This event occurs every one (1) second, using the Real-Time Clock.
* __EVENT_INPUT_BUTTON_PRESS__: Occurs when the user button is pressed down.
* __EVENT_INPUT_BUTTON_RELEASE__: Occurs when the user button is released.
* __EVENT_INPUT_BUTTON_PRESS_HOLD__: When the user button is pressed and held down, this event occurs.
* __EVENT_INPUT_BUTTON_RELEASE_HOLD__: After being released, if the button isn't pressed again in a few moments, this event occurs. <sup><a name="3eventup">[3](#3event)</a></sup>
* __EVENT_INPUT_EXTERNAL_PRESS__: When the analog input is configured to receive an external button, this event occurs when that button is pressed down.
* __EVENT_INPUT_EXTERNAL_RELEASE__: Same as the previous event, but when the button is released.
* __EVENT_INPUT_EXTERNAL_PRESS_HOLD__: Parallel to the user button PRESS_HOLD, when the external button is pressed and held down for a few moments, this event occurs.
* __EVENT_INPUT_EXTERNAL_RELEASE_HOLD__: This event occurs after the external button is released and not pressed again for a few moments.