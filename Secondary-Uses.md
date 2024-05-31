<!-- Secondary Uses -->

> [!CAUTION]
> This section is incomplete.

We know that this hardware can be more generally useful than for its purpose as designed. 
Below are some of the uses that we know of (and maaybe use). 

# Door Access (Active)
Here, you can use the [wing-combo](https://github.com/Toolauth/wing-combo) board to directly power a solenoid that control's the locking/ unlocking of a door. This use case does not need any current sensing and will jumper shut several of the buttons to operate without manual input from a user. 

<!-- ## Connections to enable
***** Used nearly as intended as a tool, follow most labels
***** SW: requires 'set' and 'reset' relays to open/close door
- Jumper shut as labeled: G.btn, R.btn, (both)EStpA, (both)EStpB
- Use G.light as normal to indicate when door is open-able
- Connect solenoid across OUT screw terminals

## Diagram to show hookup -->

# Door Access (Passive)
> [!NOTE]
> This use is not recommended. Use an [Olimex EVB](https://www.olimex.com/Products/IoT/ESP32/ESP32-EVB/open-source-hardware), [Olimex POE](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE/open-source-hardware), or some other simpler board.

This uses the [wing-combo](https://github.com/Toolauth/wing-combo) board in an unusual way: to connect two wires as a switch. 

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