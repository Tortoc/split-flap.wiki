**☰ Menu > Units** shows every detected unit with its live status.

![Units dialog](images/units.png)

| Column | Meaning |
| --- | --- |
| **Unit n** | I2C address set with the jumpers on J4 (0, 1, 2, ...). |
| Status | *Ready*, *Busy / recalibrating* (moving) or *Offline* (not answering). |
| **Offset** | Calibration offset stored in the unit's EEPROM. |
| **FW** | Unit firmware version (`Unit.ino`); *FW unknown* for old firmware without version reporting. |

## Unit detection

At startup the ESPMaster scans addresses 0-63 and counts the units that answer **in sequence from
address 0**; the first gap ends the count. Addresses therefore have to be consecutive (0, 1, 2, ...),
see "Set Unit Address" in the
[README](https://github.com/Tortoc/split-flap#set-unit-address).

- **Rescan units** repeats the scan, e.g. after connecting or repairing a unit - no reboot needed.
- **Refresh** reloads the status of the listed units.

## Calibration offset

The blank flap is found by driving the drum to the hall sensor and then a fixed number of steps
further - the **offset**. It differs from unit to unit; a good start is about **100**.

1. Enter a new value next to the unit and press **Save & recalibrate**.
2. The unit does a full revolution to home with the new offset and ends on the blank flap.
3. If the blank flap isn't exactly in place, adjust the value and repeat.

Saving the value the unit already has sends nothing (the unit would not move); use **Reset unit
calibration** to make the units home again.

The offset is stored in the unit and survives power cuts and firmware updates over I2C. Erasing the
chip over ISP clears it - note the values before you do that.

**Reset unit calibration** makes every unit home again (it doesn't change the offsets) - useful if
a drum slipped.
