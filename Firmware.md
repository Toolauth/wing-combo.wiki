<!-- Firmware -->

> [!CAUTION]
> This section is incomplete.

This will explain how the Firmware (might) work.

# Simple Use Explanation
Technically, the firmware is not part of the hardware (and what this Wiki is about). However, you really can't have any fun with the board without some firmware. So, here is some information that primarily relates to the main uses of this board, as the designers' see fit. Certainly, you can write/use whatever firmware you like. 

# 'Hello World' Examples
There are several `hello world` examples, that are just meant to test that all the components are working as expected. They are provided in a variety of frameworks/ languages, but the ESPHome firmware is the one we mostly use.

## ESPHome hello-world
> [!TIP]
> This is how we test our boards are working.

This is the "main" hello world program, as we see it. Since it is the one we use to test things.
This firmware requires you to be running [ESPHome](https://esphome.io/) somewhere: your computer, docker, a Raspberry Pi. 

The firmware itself is located [here](https://github.com/Toolauth/wing-combo/tree/main/hello-world-firmware/esphome) and you will probably want to copy/paste the YAML into your running version of ESPHome.

## Arduino hello-world
> [!NOTE]
> We <3 Arduino, but know we use this io_test less.

This is the "second string" hello world program, as we see it.
This firmware requires you to be running the [Arduino IDE](https://www.arduino.cc/en/software) somewhere. (Or [PlatformIO](https://platformio.org/) if you're *really fancy*.)

Download the [folder of this sketch and its libraries](https://github.com/Toolauth/wing-combo/tree/main/hello-world-firmware/arduino). From there, you'll open the folder and have the Arduino IDE open the `io_test.ino` file. 

## Python hello-world
> [!WARNING]
> This version is under development

We'll put something here when wee have it. 
For now, [here](https://github.com/Toolauth/wing-combo/tree/main/hello-world-firmware/python) is the empty folder...

# Main Firmware
The main firmware is much more complex than any of the `hello world` examples. The full firmware that the original creators use with the board isn't even in this repo: it is in the [cardsystem repo](https://github.com/makehaven/cardsystem). You can go there to learn more. Here, we have a basic logical flowchart to show what we do in that firmware, without going into much of the more technical details. 

## Logical Diagram
The image below describes the main firmware, as used by the board's creators in [ESPHome](https://esphome.io/). Of course, other control structures could be used; but this is the one that we work with. Use at your own discretion.
![logic diagram, tool-control inputs](./img/combo-wing.png)