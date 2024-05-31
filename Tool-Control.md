<!-- Tool Control -->

> [!WARNING]
> This section is incomplete.

# Core Functionality
**Control power to the attached tool.** A series of relays coordinate to provide or cut power to the eponymous tool. 

# Simple Use Explanation
In order to control a tool, add an appropriate contactor and use it to link the tool to power (this is the Stage 3 relay, as described below). Then, the contactor will be activated by power running from the two wires labeled `OUT` on the [wing-combo](https://github.com/Toolauth/wing-combo) board. 

The firmware for a board like this is extremely important. While this project does not guarantee a certain firmware, you can go look at the logic we generally use with [ESPHome](https://esphome.io/) on the [firmware](Firmware) page.

> [!WARNING]
> The box shown below is from a previous version. Shown for impression, not instructions.

Control of the tool is primarily done through the RFID reader and large buttons on the surface of the control box. These all extend from the [wing-combo](https://github.com/Toolauth/wing-combo) board. 

![tool-control box front, showing controls](./img/box-front.jpg)

# Three Stages of Relays
Three layers of relays work to coordinate control of the tool. More details on each of the layers are provided below.

Considering the several inputs to control the tool, the following logic diagram may help clarify the various ways that the tool can be turned ON or OFF. All controls to start the tool are in the green area, including the Stage 1 `SET` relay needed for the ESP32 to 'enable' the tool. All the controls to stop the tool are in the red area, including the Stage 1 `RESET` relay needed to end an 'enable' session, or timeout the tool. The stage two relay is represented in the magenta, SR-Latch area. By extension, the stage 3 contactor is equivalent to the 'Tool' as shown here.\

![logic diagram, tool-control inputs](./img/logic.png)

## Stage 1 || S-R Relays
Two relays that are actived directly by the microcontroller. They act as the `SET` and `RESET` controls of a classic [set-reset latch](https://en.wikipedia.org/wiki/Flip-flop_(electronics)#Simple_set-reset_latches) that enables the tool to be turned on. This stage is also able to interrupted by the E-Stops.

![Stage One, Set Relay Diagram](./img/s1-set.png) 
![Stage One, Reset Relay Diagram](./img/s1-reset.png)

## Stage 2 || Mains Control
A single relay that is controlled by, and controls,mains-level power. This stage is also able to interrupted by the E-Stops.
    * The main role of this stage is to provide power to activate the third stage.
    * There are multiple alternative versions of the `Omron-MY2-02` relay, so you can choose one for your needed voltage. [This relay must be hand-soldered into place, for this reason.]
    * _Technically you could power a tool directly from the output of the stage 2 relay. This is not recommended, as the current draw could exceed the circuit board maximum._

![Stage Two Relay Diagram](./img/s2-relay.png)

## Stage 3 || Contactor
3. The Third stage is an off-board [contactor](https://en.wikipedia.org/wiki/Contactor). Power to the tool is carried through the contactor. This structure allows for: 
    * The current drawn by the tool itself is not passed through the Wing Board at all. 
    * More flexibility in choosing the right contactor for the given application.
    * Adding any specific power-filtering circuits that may be needed on a case-by-case basis.