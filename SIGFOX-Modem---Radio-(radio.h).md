In this header are included functions for initializing the SIGFOX modem, and sending messages over its network. Also included are a few callbacks for successfull and failed transmissions, for messages both with or without receive confirmation from the server.

| Function | Description | Parameters |  Return Type |
| --- | --- | --- | --- |
| fnRADIO_Init()  | Initializes the SIGFOX modem, making it ready to transmit and receive. Returns _false_ if some error occurs in initialization. | None | __bool__ |
| fnRADIO_Send_Message <br>(<i>uint8_t</i> * __pu8_data__, <br><i>uint8_t</i> __u8_size__, <br><i>bool</i> __b_receive__) | Sends a message (max. size 12 characters) over the SIGFOX modem. Returns _true_ when the process is finished, regardless of being successfully transmitted / received. |  __pu8_data__: the data to be sent; <br>__u8_size__: the size of the data to be transmitted; <br>__b_receive__: <br>_true_: server tries to send confirmation of receiving the message,<br>_false_: server doesn't send confirmation. | __bool__ |
| fnRADIO_CALLBACK_Tx_End_Ok() | Gets called automatically whenever the system says there was a successful transmission, after the fnRADIO_Send_Message function is finished. | None | None |
| fnRADIO_CALLBACK_Tx_End_Error() | Gets called automatically whenever the system says there was an unsuccessful transmission.<sup><a name="1radioup">[1](#1radio)</a></sup> | None | None |
| fnRADIO_CALLBACK_Rx_End_Ok() | Called automatically when the server informs it received the message successfully.<sup><a name="2radioup">[2](#2radio)</a></sup> | None | None |
| fnRADIO_CALLBACK_Rx_End_Error() | Called automatically when the server informs some error while receiving the message.<sup><a name="2radioup">[2](#2radio)</a></sup> | None | None |

<sup><a name="1radio">[1](#1radioup)</a></sup> <sub><i>This may include serial communication errors, and whatever errors may occur before sending the message via the modem.</i></sub><br>
<sup><a name="2radio">[2](#2radioup)</a></sup> <sub><i>Only available when __b_receive__ is set to __true__.</i></sub> <br>

<b>Be sure to be careful when sending messages over the SIGFOX Modem</b>:
<br>The messages will only be received if your device is registered within the SIGFOX network
<br>The number of messages must be within the limits your contracted plan.
<br>Receival confirmation is only available on some plans.