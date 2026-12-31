# Changelog

## [Unreleased]

## [1.1.0] - 2026-12-31

**New**
- `Status LED Brightness` (10-100 %); the LED stays green during the pauses of interval mode (#32).
- Fill level and raw reading are kept in Home Assistant's long-term statistics; the raw reading is sent once a minute instead of every 5 seconds (#31).

**Fixed**
- `Fan Stalled` now also works in interval mode (#28).
- A boost longer than `Fan Auto-Off Delay` runs for its full duration (#29).
- Swapping between used cartridges keeps their fill level, and removing a cartridge early no longer spoils the calibration (#30).

## [1.0.0] - 2026-11-28

First public version of the firmware.

**New**
- Local ESPHome firmware for the Perfume Genie 3 (ESP32-C6), no cloud.
- Fan with 4 speeds, interval mode with room size presets, boost and auto-off.
- Fill level in percent, calibrated per scent like the original firmware.
- Scent name read from the cartridge; the fill level is written back to the cartridge.
- Fan speed, stalled-fan alarm and runtime per cartridge.
- Guide pages with an entity reference, calibration notes, troubleshooting and diagrams in `docs/`.
- Flashing guide for the six-hole programming header on the board (pins 1-6), with annotated photos.
- Status LED and Bluetooth proxy can be switched off; Bluetooth turns on by itself without Wi-Fi so setup via phone keeps working.
- The status LED changes colour about once per second while a firmware update runs.

**Fixed**
- Interval mode now starts the fan when it is switched on or restored after a reboot.

**Security**
- Home Assistant creates the API encryption key when you add the device; a device without a key accepts one only during the first 15 minutes after boot.
- No firmware updates from the internet: updates only come from your own ESPHome build.
