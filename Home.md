Welcome to the wiki of this split-flap display fork. It explains how to use the web interface and how
to get the firmware onto the hardware.

![Main view of the web interface](images/mode-text.png)

## Pages

| Page | Content |
| --- | --- |
| [Web UI](Web-UI) | Logging in, the layout, the settings shared by every mode |
| [Display Modes](Display-Modes) | Text, Clock, Date, Countdown, Countup, Rotation and scheduled messages |
| [System Settings](System-Settings) | Network, time zone, quiet hours, crash log, access control, multiple displays |
| [Units](Units) | Unit status, calibration offset, rescan |
| [Flashing](Flashing) | First installation over cable/ISP, updates from the browser, recovery |

## The system in short

- **Units:** every character is one unit, a fae-pcb with an ATmega328P running `Unit.ino`. Each unit
  homes its drum with a hall sensor and shows the letter it is told to.
- **ESPMaster:** one of the boards also carries an ESP-12F (ESP8266) module running `ESPMaster.ino`.
  It talks to up to 64 units over I2C, keeps the time and serves the web interface.
- **Web interface:** a single page served by the ESPMaster, in English or German (you pick the
  language when you flash or upload the web UI, see [Flashing](Flashing#web-ui-and-language)).

Everything the web interface does is also available as an HTTP API, documented with `curl` examples
in [`ESPMaster/API.md`](https://github.com/Tortoc/split-flap/blob/main/ESPMaster/API.md) and in
the web interface itself (**☰ Menu > System > Help**).

The screenshots show the English web interface in dark mode; the interface follows the light/dark
setting of your system. Addresses such as `192.168.1.50` are examples - use your device's address.
