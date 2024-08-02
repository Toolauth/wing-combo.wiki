<!-- Secondary Uses -->

> [!CAUTION]
> This section is incomplete.

We know that this hardware can be more generally useful than for its purpose as designed. 
Below are some of the uses that we know of (and maaybe use). 

# Dust Handler
The [wing-combo](https://github.com/Toolauth/wing-combo) board is an excellent choice for controlling any heavy-duty dust handlers, as might be in a woodshop. The [wing-combo](https://github.com/Toolauth/wing-combo) can use a contactor to control power to the Dusthandler, so you have essentially unlimited voltage/current options for the type of dusthandler that you can drive. Also, it is _assumed_ by the default [cardsystem](https://github.com/makehaven/cardsystem)/ESPHome [firmware](Firmware.md) that when the [wing-combo](https://github.com/Toolauth/wing-combo) board is driving a dust-handler, one E-Stop will be used. For large scale Dust handlers, this is best practice as smoldering dust can lead to fires. The high-voltage output `G.light` can either be left unpopulated, or the light can be added as an indicator of what the Dust Handler _should_ be doing.

Jumper the following items with wire of at least 16AWG:
- `E-Stp2:stage1` E-Stop2: stage 1
- `E-Stp2:stage2` E-Stop2: stage 2
- `G.btn` Green Button
- `R.btn` Red Button.

Leave Unpopulated:
- `G.light` green light (unless you want the green lite to indicate dust handler _intended_ state.)

Connect to nominal outputs: 
- `OUT` should output to drive a contactor
- `E.Stp1:stage1` E-Stop1: stage 1
- `E.Stp1:stage2` E-Stop1: stage 2
- The E-Stop1 low-voltage light & sensor lines should also be conencted on the low-voltage side of the [wing-combo](https://github.com/Toolauth/wing-combo) board


# Door Access (Passive)
> [!NOTE]
> Use an [Olimex EVB](https://www.olimex.com/Products/IoT/ESP32/ESP32-EVB/open-source-hardware), [Olimex POE](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE/open-source-hardware), or some other simpler board. The [wing-combo](https://github.com/Toolauth/wing-combo) board is overkill for this.

This uses the [wing-combo](https://github.com/Toolauth/wing-combo) board in an unusual way: to connect two wires as a switch. With this configuration, the [wing-combo](https://github.com/Toolauth/wing-combo) board simply connects the wires attached in the "Door" terminals - no power is applied. This means that you've basically gotten a smart relay out of the [wing-combo](https://github.com/Toolauth/wing-combo) board.

## Conenctions to enable
There are labels on the bottom silkscreen to help with this configuration. 

Jumper the following items:
- A to A (`EStp2:stage 1`)
- B to B (`EStp1:stage 1`)
- C to C (`R.btn`)
- D to D (`G.btn`)

Leave Unpopulated:
- `G.light` green light
- `EStp2:stage2`
- `OUT` south pin ~ not labeled "Door" on back
- `EStp1:stage2` north pin ~ not labeled "Door" on back

Then, you can connect the wires into the two terminals labeled "Door" on the bottom silkscreen.

<!-- ## Connections to enable
Passive Door Control [when contact between wires is all that is needed]
***** Includes Green Light for open-able indication (optional)
***** Needs S2 relay installed for the correct voltage 
***** SW: requires 'set' and 'reset' relays to open/close door
- Jumper shut as labeled: R.btn, [top/ starred on bottom] EStpA, EStpB
- DO NOT connect in any way: G.light, [bottom/ unstarred] EStpA, EStpB
- Attach the green indicator light in screw terminals labeled: G.btn
      to show when the door is open-able
      **A light or jumper MUST be installed across G.btn terminals
      **Revert to jumper if LED Green light blocks operation of S2 relay
        (or a parallel reverse-bias diode may allow LED light use)
- Connect door-actvation wires as labled on back of board
      pins labeld with '*DOOR' [bottom] EStpA & [top] OUT

## Diagram to show hookup -->


# Door Access (Active)
Here, you can use the [wing-combo](https://github.com/Toolauth/wing-combo) board to directly power a solenoid that control's the locking/ unlocking of a door. This use case does not need any current sensing and will jumper shut several of the buttons to operate without manual input from a user. 

## Connections to enable
There are labels on the bottom silkscreen to help with this configuration. 

Jumper the following items:
- A to A (EStp2, stage 1)
- B to B (EStp1, stage 1)
- C to C (R.btn)

> [!WARNING]
> Ensure the current drawn by the solenoid is less than the fused 4.0 amps limit on the [wing-combo](https://github.com/Toolauth/wing-combo) board.

Then connect the powered solenoid in the two screw terminals labeled "D" on the bottom silkscreen (G.btn, on top silkscreen). This will apply (fused) mains voltage to the solenoid. 

<!-- ## Connections to enable
***** Used nearly as intended as a tool, follow most labels
***** SW: requires 'set' and 'reset' relays to open/close door
- Jumper shut as labeled: G.btn, R.btn, (both)EStpA, (both)EStpB
- Use G.light as normal to indicate when door is open-able
- Connect solenoid across OUT screw terminals

## Diagram to show hookup -->