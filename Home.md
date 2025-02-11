<!-- 
Formatting Guide:
https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax 
-->

> [!IMPORTANT]
> This Wiki describes the [wing-combo](https://github.com/Toolauth/wing-combo) board only. 
> 
> For more information about the [_Toolauth_ project](https://github.com/Toolauth/site) in general, visit the [main site](https://toolauth.github.io/site/).

![Combined use feather wing, front and back.](https://raw.githubusercontent.com/Toolauth/wing-combo/main/docs/img/offset-rt-both.png)

This **Combined Use Feather Wing board** is the main flagship of the [_Toolauth_ project](https://github.com/Toolauth/site). It is designed to be a compliant [Adafruit Feather Wing](https://learn.adafruit.com/adafruit-feather/feather-specification) so that any microcontroller that is also compliant with the Feather specification may act as the processing unit and provide network communication.

The circuit board can:
* [control power to a tool with relays and a contactor](Tool-Control)
* [measure the electrical current used by the tool](Electric-Current)
* [Easily add an RFID card reader for authorization](RFID-Reader)
* [Power itself off the connected tool's power supply](Power-Required)
* [Communicate via WiFi, using the central Feather](Communications)

More information needed for use:
* [Required external, End User Controls](Controls)
* [Basic Breakdown of Standard Use](Standard-Use)
* [Overview of Firmware, hello-world and more](Firmware)
* [Set-Up guide for the board in a controller box](Setup-Guide)

This board was designed at and for MakeHaven. A nonprofit community Fab Lab, Makerspace, workshop in New Haven, Connecticut, USA. A small team of dedicated members and employees worked together to design these boards based on knowledge gained from a legacy system that was in place.

[![Video Thumbnail](img/thumbnail.png)](https://youtu.be/qBZH4NdUpAE?si=CSTqKDHLxYVgVBAT)