# Troubleshooting

| Problem | Fix |
|---|---|
| No serial connection when flashing | Bridge header pin 1 to GND before powering up; check TX/RX are crossed (adapter RX to pin 2, TX to pin 3) and the adapter is set to 3.3 V |
| Device does not show up in Home Assistant | Check Wi-Fi (2.4 GHz only). Without Wi-Fi the LED is red and Bluetooth turns on after 2 minutes for Improv |
| Improv refuses the Wi-Fi credentials | Press the rear button on the device first |
| Home Assistant cannot adopt the device | Add it within 15 minutes after boot; later, restart the device |
| Interval Mode does nothing | Update to the latest version; older builds ended the first cycle immediately |
| Scent shows nothing | Re-insert the cartridge; the tag must sit close to the reader |
| Fan Stalled is on | The fan was commanded on but stayed below 300 rpm for several readings; check that nothing blocks it |
| Fill level jumps | See [calibration](calibration.md) |
| Restore the original firmware | `esptool --chip esp32c6 write-flash 0 genie3-factory-4MB.bin` with your own backup |
