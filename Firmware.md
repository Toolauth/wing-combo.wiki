<!-- Firmware -->

> [!CAUTION]
> This section is incomplete.

This will explain how the Firmware (might) work.

# Simple Use Explanation
Technically, the firmware is not part of the hardware (and what this Wiki is about). However, you really can't have any fun with the board without some firmware. So, here is some information that primarily relates to the main uses of this board, as the designers' see fit. Certainly, you can write/use whatever firmware you like. 

# 'Hello World' Examples
There are several `hello world` examples, that are just meant to test that all the components are working as expected. They are provided in a variety of frameworks/ languages, but the ESPHome firmware is the one we mostly use.

## ESPHome hello-world
This is the "main" hello world program, as we see it. Since it is the one we use to test things.

## Arduino hello-world
more words about the Arduino version.

## Python hello-world
more words about the Python version.

# Main Firmware
The main firmware is much more complex than any of the `hello world` examples. The full firmware that the original creators use with the board isn't even in this repo: it is in the [cardsystem repo](https://github.com/makehaven/cardsystem). You can go there to learn more. Here, we have a basic logical flowchart to show what we do in that firmware, without going into much of the more technical details. 

## Logical Diagram
The image below describes the main firmware, as used by the board's creators in [ESPHome](https://esphome.io/). Of course, other control structures could be used; but this is the one that we work with. Use at your own discretion.
![logic diagram, tool-control inputs](./img/combo-wing.png)