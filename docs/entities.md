# Entities

All entities appear under the device in Home Assistant. Names define the entity IDs and stay stable between releases.

![Example dashboard](img/ha-dashboard.png)

*Demo dashboard with made-up values; the real entities come from the device.*

## Controls

| Entity | Type | Range / values | Notes |
|---|---|---|---|
| Perfume Genie Fan | fan | 4 speeds | Turns off by itself after `Fan Auto-Off Delay` |
| Fan Auto-Off Delay | number | 0-180 min (step 10), default 30 | 0 = never |
| Interval Mode | switch | on / off | Fan runs `Interval On Time`, pauses `Interval Off Time`, repeats |
| Interval On Time | number | 10-600 s, default 30 | |
| Interval Off Time | number | 10-3600 s, default 120 | |
| Room Size | select | 15 / 30 / 60 / 100 m² | Sets the two interval times (20/160, 30/120, 45/90, 60/60 s) |
| Intensity | number | 1-3, default 2 | Fan level during the on phase (about 23 / 46 / 70 % duty) |
| Boost | button | | Full speed for `Boost Duration`, then back to the interval |
| Boost Duration | number | 1-60 min, default 10 | |
| Status LED | switch | on / off | |
| Status LED Brightness | number | 10-100 %, default 100 | |
| Bluetooth Proxy | switch | on / off | Bluetooth still turns on without Wi-Fi so setup works |
| Restart | button | | |

The rear button of the device toggles the fan, or starts a boost while Interval Mode is on.

## Cartridge and sensors

| Entity | Meaning |
|---|---|
| Scent | Name read from the cartridge's NFC tag, e.g. "The Ritual of Mehr" |
| Cartridge / RFID Chip | UID of the inserted tag |
| Cartridge Data | Raw tag pages 4-11 (diagnostic) |
| Fill Level | Percent, calibrated per scent (noise about ±1 %) |
| Fill Level Raw | Capacitive sensor reading, about 4750 for a full cartridge, sent once a minute |
| Fill Span | Sensor span used for the percentage, see [calibration](calibration.md) |
| Cartridge Replaced | Button: take a new "full" reference now |
| Cartridge Runtime | Fan hours since the cartridge was inserted; starts at 0 after a cartridge change |
| Fan Speed | Tachometer, rpm (25 % duty is about 1150 rpm, 100 % about 5300 rpm) |
| Fan Stalled | On if the fan is commanded on but stays below 300 rpm for 4 readings in a row (about 40 s of fan time, interval pauses do not count); off once it spins again |
| WiFi Signal / Wifi Status | Connection diagnostics |
| Connect Button | The CONNECT button, usable in automations |

## Status LED

![LED colours](img/led-states.svg)

In interval mode the LED stays green during the pauses. During a firmware update over Wi-Fi the LED cycles through colours.
