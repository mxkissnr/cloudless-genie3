# Fill level calibration

The cartridge has no fill sensor of its own. The Genie measures capacitance through the cartridge wall (I2C sensor at 0x33); a full cartridge reads about 4750 and the value moves away from that as the liquid drops.

- When you insert a new cartridge and the readings are stable, the firmware stores the current value as "full".
- Fill level = 100 % minus the absolute deviation from that reference, divided by the span (in percent).
- The span depends on the scent (170-250, default 230). It is taken from the table the original firmware uses, see [PINOUT.md](../PINOUT.md).
- The level is written back to the cartridge's NFC tag every hour. Re-inserting the same cartridge keeps its level.

## If the percentage looks wrong

- Press **Cartridge Replaced** with a full cartridge inserted to take a new reference.
- Adjust **Fill Span**: a larger span makes the percentage drop more slowly.
- Fill Level Raw jumping by more than a few counts usually means a poorly seated cartridge.
