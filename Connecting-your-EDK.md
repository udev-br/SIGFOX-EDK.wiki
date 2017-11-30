To connect your EDK to your computer via USB, simply plug in the Micro USB cable. From there on, you can use SAM-BA to upload to the board the binary file of any application you wish.
<br>The board should turn on with a solid blue light, indicating it is on _Bootloader Mode_.
<br>It can enter this state with an application already uploaded, by keeping the button pressed while powering up the board.

[[/images/edk-usb-small-400px.png | "EDK connected via Micro USB, in Bootloader Mode"]]

When using an on-chip programmer, such as the ATMEL-ICE, you may write your program directly from Atmel Studio 7.0 or similar.

[[/images/edk-atmel-ice-700px.png | "EDK connected via the ATMEL-ICE, with Micro USB as a power source"]]

<b>When using a programmer to write directly to the chip, remember to write your program starting at the address 0x6000 or higher,
or you'll risk writing over the bootloader!</b>

<sub>Next: [[Test Programs]]</sub>