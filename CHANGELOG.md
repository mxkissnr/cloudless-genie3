# Changelog

## [Unreleased]

**Fixed**
- Documentation: the flashing wiring now matches the six-hole programming header on the board (pins 1-6), with annotated photos.

## [1.0.0] - 2026-11-28

First public version of the firmware.

**New**
- Local ESPHome firmware for the Perfume Genie 3 (ESP32-C6), no cloud.
- Fan with 4 speeds, interval mode with room size presets, boost and auto-off.
- Fill level in percent, calibrated per scent like the original firmware.
- Scent name read from the cartridge; the fill level is written back to the cartridge.
- Fan speed, stalled-fan alarm and runtime per cartridge.
- The status LED cycles through colours while a firmware update is uploaded.
- Guide pages with an entity reference, calibration notes, troubleshooting and diagrams in `docs/`.
- Status LED and Bluetooth proxy can be switched off; Bluetooth turns on by itself without Wi-Fi so setup via phone keeps working.
- The status LED changes colour about once per second while a firmware update runs.

**Fixed**
- Interval mode now starts the fan when it is switched on or restored after a reboot.

**Security**
- Home Assistant creates the API encryption key when you add the device; a device without a key accepts one only during the first 15 minutes after boot.
- No firmware updates from the internet: updates only come from your own ESPHome build.
