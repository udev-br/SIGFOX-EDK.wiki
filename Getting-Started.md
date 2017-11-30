We recommend having the following software to work on your EDK:
* Atmel Studio 7.0
* Microchip's SAM Bootloader Assistant (SAM-BA) 2.17
* A terminal software of your choice
Check our [[useful links section|Useful Links]] to find where to obtain these.

When writing your application, it is of utmost importance to pay attention to its memory addressing.
<br><u>Your program __MUST__ be built with its Flash Memory address starting at 0x6000. Lower addresses are reserved for our Bootloader.</u>
<br>To write any program on the board via USB, you may use SAM-BA (version 2.16 or 2.17 are guaranteed to work).
<br>Refer to our full manual for a guide for installing and using your EDK with SAM-BA.

<b>Instructions on how to change your program's memory address, install and use SAM-BA are in our full manual, available [[here|/manual/uDEV-SIGFOX-edk-manual-v010.pdf]].</b>

Note that addressing instructions are available only for Atmel Studio 7.0.
<br>In this manual you will also find informations about each sensor, along with their datasheets and full specifications.

<sub>Next: [[Connecting your EDK]]</sub>