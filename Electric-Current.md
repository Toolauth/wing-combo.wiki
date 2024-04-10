<!-- Tool Electric Current Monitoring -->

> [!CAUTION]
> This section is incomplete.

This will explain how the tool is monitored.

# Core Functionality
**Control power to the attached tool.** A series of relays coordinate to provide or cut power to the eponymous tool. 

# Simple Use Explanation
A dedicated chip, the `ADE7953`, continuously monitors the electric current used by the tool at varying intervals. This chip can measure accurately down to about 10 milliamps, which is a very good assessment of how much energy is being used. After a bit of initial calibration, that current monitoring is translated into a `current_index` or `tool_amp_index` that maps the current to one of several states describing the tool's operation. This index is then used as a central mechanism of controlling the [wing-combo](https://github.com/Toolauth/wing-combo) board's operation.

With regard to the varying intervals of measurement: When the tool is in operation, the current is tracked many times a second. When the tool is off, the measurements happen every few minutes (as a heartbeat status check). 

# An Index to track Electric Current usage
