# Security Policy

## Supported Versions

Only the **latest release** receives security fixes. Please update before reporting.

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Please open a **[private security advisory](https://github.com/mxkissnr/rituals-genie-esphome/security/advisories/new)** on GitHub and include:

- A clear description of the vulnerability
- Steps to reproduce (proof-of-concept if possible)
- Potential impact

I will acknowledge your report within **7 days** and aim to release a fix within **30 days** depending on severity.

## Scope

The firmware runs on the diffuser's ESP32-C6 and talks only to the local network. It has no cloud connection and no update source on the internet. The attack surface is:

- The ESPHome native API (TCP 6053), encrypted with a key that Home Assistant provisions at first connection. Trade-off: a device that has no key yet (fresh install or erased flash) accepts the first key offered on the network during the first 15 minutes after boot, and that key also authorizes OTA. Add the device to Home Assistant right after setup. Once the device has a key, a new key can only be set over a connection that is already encrypted with the current key (in practice, by Home Assistant); after the window closes, unprovisioned key requests are refused. For a fixed key instead, set `api: encryption: key: !secret ...` in your own config
- OTA updates (ESPHome OTA), protected by the API key and an OTA password from `secrets.yaml`
- Wi-Fi setup via Improv over BLE, which only accepts new credentials after the rear button on the device is pressed, and via Improv over USB serial (physical access)
- The Bluetooth proxy, which forwards BLE advertisements to Home Assistant and can be switched off
- The NFC tag in the cartridge: the firmware reads pages 4-11 and writes the fill level to page 6

Keep `secrets.yaml` out of version control. Out of scope: vulnerabilities in ESPHome or Home Assistant themselves (report those upstream).
