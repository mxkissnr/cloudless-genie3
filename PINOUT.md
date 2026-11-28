# Perfume Genie 3 – hardware notes (board SC-Rituals-v2.5, ESP32-C6-WROOM-1)

Reverse-engineered from a factory flash dump (4 MB, not part of this repo:
SHA256 `fc8133a1d4eebd8e7247fc010b57001aff007bc512db74a9b832573cecc1a137`,
app `7aa5cb8`, ESP-IDF v5.4.1, ota_0 == ota_1) and verified on a running device
with ESPHome 2026.11.1.

## Pinout

![Front of the board: CONNECT button SW1 and the ESP32-C6 module](docs/img/board-front.jpg)

The codes on the module and the board, and the vendor logo, are blurred.

| GPIO | Function | Details from the original firmware |
|---|---|---|
| 0 | I2C SDA | port 0, 100 kHz, internal pull-ups on |
| 1 | I2C SCL | pvizeli/esphome-genie drives this as `fan_speed_unknown` PWM, which is wrong |
| 3 | LED blue | LEDC, inverted (common anode) |
| 4 | SPI MISO | RFID PN512 (U6), SPI2 |
| 5 | SPI MOSI | |
| 6 | SPI SCK | 5 MHz |
| 10 | RFID NRSTPD (reset) | output, low for 5 ms, then high |
| 11 | SPI CS RFID | |
| 15 | unknown | called as `f(15, 0/1)` from the fill sensor and button code, maybe an error state; not verified |
| 17 | rear button "BOOST" | ISR on any edge; short press = boost |
| 18 | fan PWM | LEDC timer 1 / channel 3, 18 kHz, 10 bit |
| 20 | fan tachometer | ISR on any edge, counts edges, reports every 50 ("Fan Works" / "Fan error") |
| 21 | button "CONNECT" (SW1) | input without pull-up, any edge; short = provisioning, long = Wi-Fi reset |
| 22 | LED green | LEDC, inverted |
| 23 | LED red | LEDC, inverted |

Flashing: six-hole header `JP2` (pin 1 = square pad), measured on a device:

| Pin | Function |
|---|---|
| 1 | DTR, continuity to `TP-DTR1`, 1.0 kΩ to IO9 (GPIO9): bridge to GND for download mode |
| 2 | module TXD0, connect to the adapter's RX |
| 3 | module RXD0, connect to the adapter's TX |
| 4, 5 | not needed (no continuity to `TP-3V3`, `TP-ESP_Reset1`, `TP-RX1`) |
| 6 | GND |

The adapter's 3.3 V is not connected; the device runs on its own power supply. Other test points on the board: `TP-ESP_Reset1`, `TP-Connect1`, `TP-RX1`, `TP-RPM1` (fan tachometer), `TP-NFC_SS1`, `TP-AUX1/2`, `TP-MRT1/2`, `TP-3V3`, `TP-5VFAN1`, `TP-VBUS1`.

## Fill level sensor (capacitive, I2C address 0x33)

- Read: `START, 0x66, 0x00, RESTART, 0x67, 4 bytes (last one NACK), STOP`, i.e. register 0x00,
  32 bit big-endian.
- The original computes `capa = 7000 - raw` every 250 ms.
- Raw value with a full cartridge: about 4750 ± 10.

## Fill level calibration (original firmware)

- Span per scent from the cloud table `fillList`, stored in NVS as `storage/list_N`
  (u64: low word = span, high word = scent code). Default span 205, fallback without a list 230.
- The "full" reference is set when a new cartridge is inserted and the readings are stable;
  smoothing 0.7 / 0.3.

| N | Span | Scent code | Code as text |
|---|---|---|---|
| 0 | 250 | 0x044616f0 | Dao |
| 1 | 220 | 0x04c61750 | Lau |
| 2 | 195 | 0x053616b0 | Sak |
| 3 | 205 | 0x04179750 | Ayu |
| 4 | 230 | 0x05370720 | Spr |
| 5 | 195 | 0x048616d0 | Ham |
| 6 | 205 | 0x06b61720 | kar |
| 7 | 230 | 0x0476f6a0 | Goj |
| 8 | 230 | 0x04f72690 | Ori |
| 9 | 185 | 0x0426c610 | Bla |
| 10 | 220 | 0x05072650 | Pre |
| 11 | 195 | 0x05377650 | Swe |
| 12 | 205 | 0x0496d700 | Imp |
| 13 | 200 | 0x05361760 | Sav |
| 14 | 0 | 0x00013a0c | (invalid entry) |
| 15 | 225 | 0x04a696e0 | Jin |
| 16 | 195 | 0x06d65680 | meh |
| 17 | 210 | 0x056616e0 | Van |
| 18 | 245 | 0x0426c6f0 | Blo |
| 19 | 230 | 0x04772650 | Gre |
| 20 | 210 | 0x04772750 | Gru |
| 21 | 170 | 0x04773750 | Gsu |
| 22 | 170 | 0x04774750 | Gtu |

## RFID (cartridge)

- NXP PN512 (MFRC522 compatible) on SPI; VersionReg reads 0x82. The original uses an MFRC522 driver.
- The PN512 only reads tags with ControlReg (0x0C) = 0x10 (initiator bit). ESPHome's `rc522`
  does not set it (the bit is reserved on the MFRC522), so the firmware sets it via raw SPI.
- Init also writes TModeReg=0x80, TPrescaler=0xA9, TReload=0x03E8, TxASK=0x40, Mode=0x3D.
- Cartridge tag: NTAG with a 7-byte UID. The original reads pages 4, 6 and 8 (READ 0x30) and
  writes the fill level back (WRITE 0xA2).
- Scent code = page 4 bytes shifted right by one nibble; page 4 holds the start of the scent
  name in ASCII, e.g. `meh` (The Ritual of Mehr), `Sak` (Sakura), `Ayu` (Ayurveda).
- Example (The Ritual of Mehr), pages 4-11:
  `6D 65 68 00 | 0E 60 00 00 | 00 00 00 64 | 00 00 00 00 | 00 00 00 1A | 00 ...`:
  page 4 = `meh`, page 6 = 100 (fill level written by the original firmware), pages 5 and 8 unknown.
- ESPHome's `rc522` turns the antenna off before `on_tag` fires, so reading tag memory needs:
  antenna on, WUPA, SELECT cascade levels 1/2 with the known UID, READ.

## Fan

- Original duty per level: level × 340 × 0.7 / 1023 = 23 / 46 / 70 %.
- Measured: 25 % ≈ 1150 rpm, 100 % ≈ 5300 rpm, noise while stopped 50-70 rpm.
- ESPHome's LEDC shares one timer between two channels, so all LEDC outputs run at 18 kHz;
  otherwise an LED pulls the fan to 1 kHz and it whines without spinning.

## Room size and interval (original firmware)

- The cloud sends `roomc: [on, off]` in seconds; the fan task runs `on` seconds at the
  selected level and pauses `off` seconds. The values per room size are not in the firmware.
