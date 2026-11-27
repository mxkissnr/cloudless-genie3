# Rituals Perfume Genie 3 – Pinout (Board SC-Rituals-v2.5, ESP32-C6-WROOM-1)

Rekonstruiert am 2026-11-27 aus einem Werks-Dump (4 MB, nicht im Repo)
(SHA256 fc8133a1d4eebd8e7247fc010b57001aff007bc512db74a9b832573cecc1a137,
App 7aa5cb8, ESP-IDF v5.4.1, ota_0 == ota_1).

| GPIO | Funktion | Details aus Firmware |
|---|---|---|
| 0 | I2C SDA | Port 0, 100 kHz, interne Pull-ups an |
| 1 | I2C SCL | (pvizeli nennt das `fan_speed_unknown` PWM – falsch, ist SCL) |
| 3 | LED blau | LEDC, invertiert (Common-Anode) |
| 4 | SPI MISO | RFID PN512 (U6), SPI2 |
| 5 | SPI MOSI | |
| 6 | SPI SCK | 5 MHz |
| 10 | RFID NRSTPD (Reset) | Output, low 5 ms → high |
| 11 | SPI CS RFID | |
| 15 | ? | in Capa-/Button-Code `f(15, 0/1)` – evtl. Fehlerstatus, nicht verifiziert |
| 17 | Taster hinten "BOOST" | ISR any-edge; kurz = Boost |
| 18 | Lüfter PWM | LEDC Timer 1 / Kanal 3, 18 kHz, 10 Bit |
| 20 | Lüfter-Tacho | ISR any-edge, zählt Flanken, meldet alle 50 → "Fan Works"/"Fan error" |
| 21 | Taster "CONNECT" (SW1) | Input ohne Pull, any-edge; kurz = Provisioning, lang = WLAN-Reset |
| 22 | LED grün | LEDC, invertiert |
| 23 | LED rot | LEDC, invertiert |

## Füllstandsensor (kapazitiv, I2C 0x33)
- Lesen: `START, 0x66, 0x00, RESTART, 0x67, 4 Bytes (letztes NACK), STOP`
  → Register 0x00, 32 Bit Big-Endian.
- Original rechnet `capa = 7000 - raw`, Takt 250 ms.
- Kalibrierung: bei neuer Kartusche und stabilen Werten min/max neu setzen ("fillList" in NVS).

## RFID (Kartuschen-ID / Duft)
- NXP PN512 (MFRC522-kompatibel), SPI, Original nutzt MFRC522-Treiber.
- Init schreibt u. a. TModeReg=0x80, TPrescaler=0xA9, TReload=0x03E8, TxASK=0x40, Mode=0x3D.
- ESPHome: `rc522_spi` mit `cs_pin: GPIO11`, `reset_pin: GPIO10`.

## Füllstand-Kalibrierung (Original-FW)
- Spannweite pro Duft aus Cloud-Tabelle `fillList`, im NVS `storage/list_N` (u64: low = Spannweite, high = Duft-Code).
- Duft-Code = 4 Bytes aus dem Tag-Speicher (nicht UID). Default-Spannweite 205, Fallback ohne Liste 230.
- Referenz voll wird bei neuer Kartusche gesetzt, sobald Werte stabil; Glättung 0.7/0.3; Prozent über 100/0.01.

| N | Spannweite | Duft-Code |
|---|---|---|
| 0 | 250 | 0x044616f0 |
| 1 | 220 | 0x04c61750 |
| 2 | 195 | 0x053616b0 |
| 3 | 205 | 0x04179750 |
| 4 | 230 | 0x05370720 |
| 5 | 195 | 0x048616d0 |
| 6 | 205 | 0x06b61720 |
| 7 | 230 | 0x0476f6a0 |
| 8 | 230 | 0x04f72690 |
| 9 | 185 | 0x0426c610 |
| 10 | 220 | 0x05072650 |
| 11 | 195 | 0x05377650 |
| 12 | 205 | 0x0496d700 |
| 13 | 200 | 0x05361760 |
| 14 | 0 | 0x00013a0c |
| 15 | 225 | 0x04a696e0 |
| 16 | 195 | 0x06d65680 |
| 17 | 210 | 0x056616e0 |
| 18 | 245 | 0x0426c6f0 |
| 19 | 230 | 0x04772650 |
| 20 | 210 | 0x04772750 |
| 21 | 170 | 0x04773750 |
| 22 | 170 | 0x04774750 |

## Erkenntnisse aus dem Betrieb (2026-11-27, ESPHome 2026.11.1)
- RFID-Chip meldet VersionReg 0x82 = PN512. Liest erst mit ControlReg (0x0C) = 0x10 (Initiator), das ESPHome-rc522 nicht setzt.
- Kartusche: 7-Byte-UID (NTAG), z. B. 04-8D-7D-2A-49-76-80.
- Lüfter: Original-Duty = Stufe x 340 x 0.7 / 1023 -> 23 / 46 / 70 %. Gemessen: 25 % ~1150 rpm, 100 % ~5300 rpm, Stillstand-Rauschen 50-70.
- ESPHome-LEDC: je 2 Kanäle teilen einen Timer -> alle LEDC-Ausgänge auf 18 kHz, sonst Lüfter auf 1 kHz (fiept, läuft nicht).
- Füllstand-Rohwert mit voller Kartusche ~4750 +-10.

## Duftname und Intervall (aus Original-FW, 2026-11-27)
- Tag (NTAG, 7-Byte-UID): Original liest Seiten 4 (Duft-Code), 6 und 8 (READ 0x30) und schreibt den Füllstand zurück (Seite 8, WRITE 0xA2).
- Duft-Code = Seite-4-Bytes um 1 Nibble nach rechts = ASCII-Anfang des Namens: 0x06d65680 "meh" (Mehr),
  0x053616b0 "Sak" (Sakura), 0x04179750 "Ayu" (Ayurveda), 0x048616d0 "Ham" (Hammam), 0x044616f0 "Dao" ...
- Raumgröße: Cloud schickt `roomc: [an, aus]` (Sekunden); Lüfter-Task: an für `an` s, aus für `aus` s, Stufe 1-3 = Duty
  Stufe x 340 x 0.7 / 1023. Die Sekundenwerte je Raumgröße stehen nicht in der FW (kamen aus der Cloud).
- ESPHome-rc522 schaltet vor `on_tag` die Antenne ab -> für Tag-Speicher: Antenne an, WUPA, SELECT CL1/CL2 mit UID, READ.
- Gemessen (Mehr, UID 04-8D-7D-2A-49-76-80), Seiten 4-11:
  `6D 65 68 00 | 0E 60 00 00 | 00 00 00 64 | 00 00 00 00 | 00 00 00 1A | 00...` -> S4 "meh" (Code), S6 = 100 (Füllstand von Original-FW geschrieben), S5/S8 unklar.
- Lesen in ESPHome läuft (on_tag-Lambda), Spannweite wird automatisch aus der Tabelle gesetzt.
