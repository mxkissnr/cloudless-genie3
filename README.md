# cloudless-genie3 – local ESPHome firmware for the Perfume Genie 3

Local ESPHome firmware for the Perfume Genie 3 diffuser by Rituals (board SC-Rituals-v2.5, ESP32-C6). No cloud, no account, full control from Home Assistant.

> Not affiliated with or endorsed by Rituals Cosmetics. Flashing replaces the original firmware and may void your warranty. Back up the original flash first (step 2 below), it is the only way back.
>
> Rituals and Perfume Genie are trademarks of their respective owner. They are used here only to name the compatible device.

## Features

| Feature | Entities |
|---|---|
| Fan with 4 speeds and auto-off | `Perfume Genie Fan`, `Fan Auto-Off Delay` |
| Interval mode like the original firmware (fan on X s, off Y s) | `Interval Mode`, `Interval On Time`, `Interval Off Time`, `Intensity` (1-3) |
| Room size presets for the interval timing | `Room Size` (15 / 30 / 60 / 100 m²) |
| Boost: full speed for a while, then back to the interval | `Boost`, `Boost Duration`, rear button in interval mode |
| Fill level in percent, calibrated per scent | `Fill Level`, `Fill Span`, `Cartridge Replaced`, `Fill Level Raw` |
| Scent name read from the cartridge's NFC tag | `Scent`, `Cartridge`, `Cartridge Data` |
| Fan speed and stalled-fan alarm | `Fan Speed`, `Fan Stalled` |
| Fan runtime of the current cartridge | `Cartridge Runtime` |
| Status LED (white boot, blue idle, green fan on, red no Wi-Fi, changing colours during a firmware update), can be switched off | `Status LED` |
| Bluetooth proxy for Home Assistant, can be switched off | `Bluetooth Proxy` |
| CONNECT button exposed for automations | `Connect Button` |

The fill level is written back to the cartridge every hour like the original firmware does, and re-inserting the same cartridge keeps its level.

![Example Home Assistant dashboard with the Genie entities](docs/img/ha-dashboard.png)

*Example dashboard built from demo helpers that mirror the entity names; values are made up.*

## What you need

- A USB-to-UART adapter with 3.3 V logic
- Jumper wires or test clips
- A Torx/Phillips screwdriver to open the base
- ESPHome (the Home Assistant ESPHome Device Builder app works)
- [esptool](https://docs.espressif.com/projects/esptool/) for the backup

## Installation

### 1. Open the device and connect the adapter

Open the base and locate the ESP32-C6-WROOM-1 module (see [PINOUT.md](PINOUT.md)). Connect:

| Adapter | Genie 3 | Purpose |
|---|---|---|
| 3.3 V | 3V3 | power |
| GND | GND | ground |
| TX | RX (U0RXD) | data |
| RX | TX (U0TXD) | data |
| – | GPIO9 → GND | boot mode, hold during power-up |

Hold GPIO9 to GND while you power the device up, then release it. The module is now in download mode.

![Wiring for flashing](docs/img/wiring.svg)

### 2. Back up the original firmware

```bash
esptool --chip esp32c6 read-flash 0 0x400000 genie3-factory-4MB.bin
```

Keep this file safe and private: it contains the vendor firmware and your Wi-Fi credentials. To restore later: `esptool --chip esp32c6 write-flash 0 genie3-factory-4MB.bin`.

### 3. Prepare your secrets

Copy `secrets.example.yaml` to your ESPHome `secrets.yaml` and set your own OTA password:

```bash
openssl rand -hex 16      # genie_ota_password
```

### 4. Flash

Add `perfume-genie3.yaml` as a device in ESPHome and install it via USB (or `esphome run perfume-genie3.yaml`). Later updates go over Wi-Fi.

### 5. Wi-Fi setup with Improv

Power the Genie normally. Then either:

- **Phone (Bluetooth):** open the Home Assistant companion app or [improv-wifi.com](https://www.improv-wifi.com/), select the Genie, **press the rear button** to authorize, and enter your Wi-Fi details. Without the button press the device refuses new credentials.
- **USB:** use ESP Web Tools / the ESPHome installer in the browser.

If the device has no Wi-Fi for 2 minutes, Bluetooth turns on by itself, so Improv works even with `Bluetooth Proxy` switched off.

### 6. Add it to Home Assistant

Home Assistant discovers the device. When you add it, Home Assistant creates the API encryption key and stores it on the device. Add the device within 15 minutes after it boots; after that it only accepts a key again after a restart.

## Updating

Change or pull the config, then install it from ESPHome over Wi-Fi. The firmware never downloads updates from the internet by itself.

## Documentation

- [Entities](docs/entities.md)
- [Fill level calibration](docs/calibration.md)
- [Troubleshooting](docs/troubleshooting.md)

## Hardware notes

[PINOUT.md](PINOUT.md) has the pinout, the fill sensor and NFC protocols and the scent table, reverse-engineered from the original firmware.

## Credits and license

Based on [pvizeli/esphome-genie](https://github.com/pvizeli/esphome-genie) (Apache License 2.0), including its Genie 3 flashing notes. Changes: see the header of `perfume-genie3.yaml` and the commit history.

Licensed under the Apache License 2.0, see [LICENSE](LICENSE).
