# Rituals Perfume Genie 3 – ESPHome firmware

Local-only ESPHome firmware for the Rituals Perfume Genie 3 (board SC-Rituals-v2.5, ESP32-C6). No cloud.

> Work in progress. Not affiliated with Rituals Cosmetics. Flashing replaces the original firmware; keep a full flash dump before you start.

## Features

- Fan with 4 speeds, interval mode (on/off cycle like the original firmware), boost, auto-off
- Room size presets for the interval timing
- Fill level in % from the capacitive sensor, calibrated per scent
- Scent name read from the cartridge's NFC tag; fill level written back to the tag like the original firmware
- Fan speed (tachometer) and a stalled-fan alarm
- Runtime per cartridge
- Status LED and Bluetooth proxy can be switched off
- Wi-Fi setup via Improv (BLE, confirmed with the rear button, or USB serial)

## Hardware notes

See [PINOUT.md](PINOUT.md) for the pinout and protocol details reverse-engineered from the original firmware (German for now).

## Usage

1. Add `genie_ota_password` to your ESPHome `secrets.yaml`.
2. Use `perfume-genie3.yaml` as the device config in ESPHome and install it.

A full flashing and setup guide will follow.

## Credits and license

Based on [pvizeli/esphome-genie](https://github.com/pvizeli/esphome-genie) (Apache License 2.0). Changes: see the header of `perfume-genie3.yaml` and the commit history.

Licensed under the Apache License 2.0, see [LICENSE](LICENSE).
