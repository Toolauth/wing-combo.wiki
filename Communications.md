<!-- Communications -->

# Core Functionality
**Communicate with local and remote systems for all functions.** Using a range of communication protocols, the [wing-combo](https://github.com/Toolauth/wing-combo) and its microcontroller communicate with servers and subsystems for complete functionality.

# Simple Use Explanation
The coordinating remote server(s) are contacted vi Wifi. 

Many systems on the [wing-combo](https://github.com/Toolauth/wing-combo) board and in the same control box communicate with various chip-to-chip or chip-to-peripheral protocols or standards. 

Details of these/ available protocols are listed below.

# Protocols Used
Several communication protocols are available with an ESP32 to work with peripherals. The use of these is outlined below. 

> [!NOTE]
> Technically, only [I2C](#i2c) and [Digital I/O](#digital-input-output) *must* be used with the [wing-combo](https://github.com/Toolauth/wing-combo) wholly or in part as described below. The rest of these protocols are subject to the firmware used, but what is here described their use in the full firmware that the original creators use with the board in the [cardsystem repo](https://github.com/makehaven/cardsystem).

## Wifi
The [wing-combo](https://github.com/Toolauth/wing-combo) uses Wifi as it's main communication channel with the server. All of the communication over wifi is done with API requests (instead of MQTT) as the API requests offer more feedback to sender and reciever for every call, and the full power of web tools to track and diagnose. 

[ESPHome](https://esphome.io/) and [Home Assistant](https://www.home-assistant.io/) use API calls natively to interact and the firmware, as written in in the [cardsystem repo](https://github.com/makehaven/cardsystem). These allow for event driven automations, within their ecosystem.

As the communication is done via HTTPS requests, several benefits are used in this communication:
* HTTPS ensures TLS encryption of the messages between sender/reciever
* Data is enclosed as JSON in the body of the message, rather than the URL
* Common & simple tools, such as [postman](https://www.postman.com/), allow for testing these requests


## Bluetooth
Bluetooth is not used with the [wing-combo](https://github.com/Toolauth/wing-combo) board. (Even though it is availble with most every ESP32 based board.)

## I2C
The ADE7953 current sensor chip uses I2C to communicate with the microcontroller. *This is hardwired into the board itself, and cannot change.*

The RFID reader breakout boards use I2C to communicate with the microcontroller, as described in the full firmware that the original creators use with the board (in the [cardsystem repo](https://github.com/makehaven/cardsystem)). *These RFID readers could be switched to SPI, if needed for some reason.*

There is one unused 4-pin JST header for I2C communication on the [wing-combo](https://github.com/Toolauth/wing-combo) board, avaiable for unknown future expansion.

## SPI
There is one unused 6-pin JST header for SPI communication on the [wing-combo](https://github.com/Toolauth/wing-combo) board, avaiable for future expansion. One possible use the board's creators envisioned for this was to add [e-paper displays](https://esphome.io/components/display/waveshare_epaper.html) for more visual feedback to users. 

## USB
The Microcontroller's USB port is the primary programming interface for the board. It can also be a useful venue for logging while setting up the microcontroller/ [wing-combo](https://github.com/Toolauth/wing-combo) board.

There is one power-only female USB port on the board. [Along with a pair of 5V/GND solderable connection points.] This exists so that low-power daughter boards (perhaps for managing an [e-paper displays](https://esphome.io/components/display/waveshare_epaper.html)) can be added without impacting the limited computing power of one microcontroller.

## Digital Input/ Output
General Purpose Input and Ouput is used for some of the essential and low-level control of the [wing-combo](https://github.com/Toolauth/wing-combo) board.

### Relays (Stage 1 Set & Reset)
The Twin Set & Reset relays, which make up the quinessential software controlled SR-latch for tool control are directly diven by GPIO pins. 
```yaml
switch:
  - platform: gpio
    pin: GPIO17
    name: "reset relay"
  - platform: gpio
    pin: GPIO16
    name: "set relay"
```
### Bypass Key
This key allows someone with the key to physically override any need for software authorization. As long as the key is "on" the tool will be left in its "enabled" mode via hardwired connection to the Set relay. This will even work if there is not a Feather microcontroller placed in the [wing-combo](https://github.com/Toolauth/wing-combo) board's socket.
```yaml
binary_sensor:
  - platform: gpio
    id: bypass
    name: "bypass key"
    pin:
      number: GPIO26
      mode:
        input: true
```
### Red/Green Bicolor LED
The binary LED is used to show visual feedback upon RFID card read, and that the tool is in its "enabled" state. 
* **RED** light shows a denied RFID authorization request
* **GREEN** light shows an approved RFID authorization request, and a tool in "enabled" mode
* **YELLOW** light shows some sort of error upon RFID authorization request
```yaml
light:
  - platform: status_led
    name: "Red LED"
    pin: GPIO32
  - platform: status_led
    name: "Green LED"
    pin: GPIO33
```
### Piezo Buzzer
The buzzer is used to provide audio feedback to indicate successful card read, and the reponse state: approved, denied, or error. This is all done with RTTTL audio encoding, so simple, recognizeable sounds can be played. 
```yaml
output:
  - platform: ledc
    pin: GPIO5
    id: rtttl_out
rtttl:
  output: rtttl_out

"chirp: d=32,o=5,b=90: 16e,16f" # RFID read success
"no: d=32,o=5,b=90: 8b,8g,4e" # Auth request denied
"yes: d=32,o=5,b=90: 16e,16g,16b,16e,16g,16b" # Auth request approved
"part_Jeopardy: d=4,o=6,b=140: c,f,c,f5,c,f,2c,c,f,c,f,a.,8g,8f,8e,8d,8c#,c,f,c,f5,c,f,2c,f.,8d,c,a#5,a5,g5,f5" # Auth Request error
```

### E-Stop Low-Voltage Feedback
The E-Stop is a critical part of controlling many tools. The [physical buttons](https://www.automationdirect.com/adc/shopping/catalog/pushbuttons_-z-_switches_-z-_indicators/emergency_stop_pushbuttons/ar22v0l-01e3r) control a stack of electrical switches. Two red, (Normally-Closed) switches operate at high voltage, and actaully cut power to the tool if activated. However, there is a [third, (Normally-Open) switch](https://www.automationdirect.com/adc/shopping/catalog/pushbuttons_-z-_switches_-z-_indicators/pushbutton_-z-_switch_-z-_indicator_accessories/contact_blocks_-z-_mounting_flanges/ar9b290) in the E-Stop that operates at 5 volts and lights a [BA9S indicator LED](https://a.co/d/16eJpAD) if the E-Stop is active. The state of this 5 volt indicator light circuit is monitored through a level shifter, and provides feedback to the microcontroller about the status of the E-Stop (without needing to directly interact with the high voltage switching).
![e-stop wiring, snippet of schematic](img/e-stop-wiring.png)
```yaml
binary_sensor:
  - platform: gpio
    name: "1st E-Stop"
    pin:
      number: GPIO27
      inverted: true
      mode:
        input: true
        pullup: false
  - platform: gpio
    name: "2nd E-Stop"
    pin:
      number: GPIO14
      inverted: true
      mode:
        input: true
        pullup: false
```