# Changelog

## [Unreleased]

First version of the firmware.

**New**
- Local ESPHome firmware for the Rituals Perfume Genie 3 (ESP32-C6), no cloud.
- Fan with 4 speeds, interval mode with room size presets, boost and auto-off.
- Fill level in percent, calibrated per scent like the original firmware.
- Scent name read from the cartridge; the fill level is written back to the cartridge.
- Fan speed, stalled-fan alarm and runtime per cartridge.
- Status LED and Bluetooth proxy can be switched off; Bluetooth turns on by itself without Wi-Fi so setup via phone keeps working.

**Security**
- The API uses a static encryption key from `secrets.yaml`; the device never accepts a key from the network.
- No firmware updates from the internet: updates only come from your own ESPHome build.
