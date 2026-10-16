This page covers getting the firmware onto the hardware for the first time and keeping it up to
date afterwards. Short reference with all build options:
[`firmware/README.md`](https://github.com/Tortoc/split-flap/blob/main/firmware/README.md).

## What goes where

| Component | Runs on | First installation | Later updates |
| --- | --- | --- | --- |
| **ESPMaster** (`ESPMaster.bin`) | ESP-12F module | USB-serial adapter | Browser |
| **Web UI** (`littlefs-<lang>.bin` / `index-<lang>.html.gz`) | ESP-12F module (file system) | USB-serial adapter, together with ESPMaster | `curl` upload |
| **Unit firmware** (`Unit.hex` / `Unit.bin`) | ATmega328P of every unit | ISP programmer | Browser, over I2C |
| **Bootloader** (`twiboot.hex`) | ATmega328P of every unit | ISP programmer, once | - |

The hardware is the [fae-pcb](https://github.com/codingcatgirl/split-flap-fae-pcb); see its
repository for the position and pinout of the serial header (J8), the ISP header and the address
jumpers (J4).

## Getting the files

Take the files from the latest [release](https://github.com/Tortoc/split-flap/releases). Each
component has its own release tag:

| Release | Files |
| --- | --- |
| `esp-vX.Y.Z` | `ESPMaster.bin`, `littlefs-en.bin`, `littlefs-de.bin`, `index-en.html.gz`, `index-de.html.gz` |
| `unit-vX.Y.Z` | `Unit.hex` (for ISP), `Unit.bin` (for the update over I2C) |
| `twiboot-vX.Y` | `twiboot.hex`, `twiboot.bin` |

To build them yourself, follow
[`firmware/README.md`](https://github.com/Tortoc/split-flap/blob/main/firmware/README.md#building).

> ⚠️ **Build ESPMaster only with `firmware/compile-espmaster.sh`.** The firmware needs the flash
> layout `eesz=4M1M` and two linker flags. A build without `eesz=4M1M` compiles without any error,
> but the device then can't find its settings (it looks factory-reset) and OTA updates fail halfway.
> Since ESPMaster 5.0.9 the library ESPAsyncWebSrv also needs the patch from `firmware/patches/`
> (limits for incoming requests); without it the build stops with an error.

## ESPMaster: first installation over the serial cable

You need a **3.3 V** USB-serial adapter (e.g. FTDI FT232R) on the serial header J8 and
[esptool](https://github.com/espressif/esptool) (`pip install esptool`).

1. Connect the adapter (TX → RX, RX → TX, GND → GND). Don't feed the board 5 V.
2. Bring the ESP into its flash mode. If the adapter's DTR/RTS lines are wired for auto-reset,
   esptool does this itself. Otherwise hold GPIO0 to GND while you reset or power up the module.
3. Write the firmware and the web UI in one go (pick `littlefs-en.bin` or `littlefs-de.bin` for the
   language):

   ```bash
   esptool.py --port /dev/ttyUSB0 write_flash 0x0 ESPMaster.bin 0x300000 littlefs-en.bin
   ```

   On Windows the port is called e.g. `COM3`. If the upload stops partway through, use the more
   robust mode without the flasher stub, and if needed a lower speed:

   ```bash
   esptool.py --port /dev/ttyUSB0 --no-stub --baud 115200 write_flash 0x0 ESPMaster.bin 0x300000 littlefs-en.bin
   ```

4. Reset the module (or power-cycle it) without GPIO0 held low.

**Used module?** `esptool.py --port /dev/ttyUSB0 erase_flash` before step 3 removes old WiFi data
and settings. The admin password then falls back to `splitflap`.

**Check the flash layout** after every cable flash (once the device is on your WiFi):

```bash
curl "http://192.168.1.50/api/diag?type=heap" -H "X-OTA-Password: splitflap"
```

`flashConfigured` and `flashReal` must both be `4194304`.

The serial log (115200 baud) shows the startup, the IP address and, while the setup hotspot is open,
its password.

## First start and WiFi setup

If the device doesn't know a WiFi network, it opens the setup hotspot **`Split-Flap-AP`**.

1. The display shows the hotspot password (8 random characters; with fewer than 8 units in parts,
   each round starting after a row of dashes).
2. Connect a phone or laptop to `Split-Flap-AP` with that password. The setup page usually opens by
   itself; otherwise open `http://192.168.4.1/`.
3. Choose your WiFi, enter its password and save. The device restarts and joins your network.
4. Find the device's address: in your router's list of devices, in the serial log, or as
   `http://split-flap.local/` if your network supports mDNS.
5. Open it in the browser, log in with `splitflap` and change the password under
   [Access control](System-Settings#access-control).

Afterwards the hotspot only opens again if the device can't find its WiFi at startup, or after
**Reset WiFi** ([Network](System-Settings#network)). A fixed hotspot password can be set there too.

## Units: first installation over ISP

The ATmega328P sits directly on the fae-pcb (no USB port), so the first installation needs an ISP
programmer (e.g. USBasp, AVRISP mkII or an Arduino as ISP) on the unit's ISP header and `avrdude`.
Connect **only the unit you are working on**.

### Recommended: bootloader + firmware

With the twiboot bootloader installed once, all later unit updates go through the browser. The full
procedure with background, the reason for every value and a test plan is in
[`Unit/BOOTLOADER_SETUP.md`](https://github.com/Tortoc/split-flap/blob/main/Unit/BOOTLOADER_SETUP.md)
- **go through its test plan on a spare unit before touching an installed one.**

The steps per unit (example for a USBasp; the same files for every unit, whatever its jumpers):

```bash
# 1. Bootloader - erases the whole chip, including firmware and calibration offset
avrdude -c usbasp -B 125kHz -p m328p -U flash:w:twiboot.hex:i

# 2. Fuses for the fae-pcb (16 MHz crystal, 2 KB bootloader section, 2.7 V brown-out)
avrdude -c usbasp -B 125kHz -p m328p -U lfuse:w:0xff:m -U hfuse:w:0xda:m -U efuse:w:0xfd:m

# 3. Unit firmware - with -D, so the bootloader just written stays
avrdude -c usbasp -B 125kHz -p m328p -D -U flash:w:Unit.hex:i
```

- `-B 125kHz` slows the ISP clock down; without it the chip often doesn't answer.
- **`-D` only in step 3, directly after step 1.** Writing `Unit.hex` *without* `-D` erases the chip
  again and removes the bootloader: the unit then runs normally, but every update from the browser
  fails with "Unit did not respond in bootloader mode".
- The fuse values belong to this board. Other values (e.g. twiboot's examples) let the unit run at the
  wrong clock or put the bootloader in the wrong place, without any error message.

### Without bootloader

If you don't want browser updates for the units, set the fuses as in step 2 and write `Unit.hex`
without `-D`. In this case set `UNIT_BOOTLOADER_ENABLE` to `false` in `ESPMaster.ino` - ESPMaster
otherwise also uses twiboot to restart a unit that stopped answering.

### After the installation

1. Set the address jumpers on J4: unit 1 = address 0, unit 2 = 1, and so on without gaps (see
   "Set Unit Address" in the [README](https://github.com/Tortoc/split-flap#set-unit-address)).
2. Power everything up and check the [Units](Units) dialog: every unit should show *Ready*.
3. Set each unit's [calibration offset](Units#calibration-offset).

## Updates from the browser

**☰ Menu > Firmware update** has one tab for the ESPMaster and one for the units.

### ESPMaster

![Firmware update - ESPMaster](images/firmware-esp.png)

1. Choose `ESPMaster.bin` and press **Upload firmware**.
2. The file is sent in 4 KB pieces; keep the page open and the power on.
3. When everything has arrived and checks out, the device restarts with the new firmware. If the
   upload fails at any point, the current firmware stays active - just try again.

This replaces only the firmware; settings, WiFi and the web UI stay as they are.

Occasionally the ESP's WiFi stalls in the middle of an upload; the device then restarts with the old
firmware. Retrying usually works.

### Web UI and language

The browser update doesn't touch the web UI. To update it or to switch its language, upload
`index-en.html.gz` or `index-de.html.gz` - the file name on the device has to be `index.html.gz`:

```bash
curl -X POST http://192.168.1.50/api/web-file -H "X-OTA-Password: <your password>" \
  -F "file=@index-de.html.gz;filename=index.html.gz;type=application/gzip"
```

Settings are not affected. Reload the page afterwards.

### Units

![Firmware update - Units](images/firmware-units.png)

Needs the twiboot bootloader on the units (see above).

1. Choose `Unit.bin` (the raw binary, not `Unit.hex`) and press **Upload**. Since ESPMaster 5.0.10
   the update refuses any other file (for example `twiboot.bin`) before the unit is touched.
2. Pick **All units** or **One unit** and start the update.
3. Each unit restarts into its bootloader, gets the new firmware page by page with verification and
   then starts it. The units are updated one after another; with *All units* the update stops at the
   first failure. Calibration offsets are kept.

There is no rollback: the old firmware is overwritten in place. If a transfer is interrupted, the
unit stays in its bootloader instead of starting a half-written firmware. Such a unit (and every unit
after it) is missing from the unit scan - choose **One unit**, then **Other unit number...**, enter its
number and run the update again.

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| esptool can't connect | Check TX/RX, GND and 3.3 V; make sure the ESP is in flash mode (GPIO0 low at reset). Try `--no-stub` and `--baud 115200`. |
| After a cable flash the device looks factory-reset, or browser updates fail halfway | Wrong flash layout. Flash a build made with `compile-espmaster.sh` (or the release file) over the cable and check `flashConfigured`/`flashReal`. |
| Browser update of the ESPMaster fails | The old firmware stays active. Retry; if the device stopped responding, power-cycle it. |
| "Unit did not respond in bootloader mode" | The unit has no twiboot (e.g. `Unit.hex` was written without `-D`). Install the bootloader again over ISP. |
| A unit is missing after an aborted update | It is waiting in its bootloader. Update it again with **One unit > Other unit number...** |
| Units missing in the list | Address gap or wiring: the scan stops at the first missing address. Fix it, then **Rescan units**. |
| Admin password forgotten | Not recoverable from the web UI. Erase the flash over the serial cable (`erase_flash`) and flash again; all settings including WiFi are lost and the password is `splitflap` again. |
