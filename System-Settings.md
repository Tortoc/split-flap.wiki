**☰ Menu > System** collects the device settings in tabs. Each tab saves on its own button; nothing
here needs the **Submit** button of the main page.

## Network

![Network tab](images/system-network.png)

- **Reset WiFi** erases the stored WiFi and restarts the device into the setup hotspot (see
  [First start](Flashing#first-start-and-wifi-setup)).
- **Connect directly to a different WiFi network** without the hotspot: **Scan for networks**, pick
  one, enter the password. The device drops the current WiFi at once; if the new one doesn't work,
  it returns to the previous network after about 15 seconds. Since ESPMaster 5.0.11 a further switch
  works right away; before, it was refused until the device restarted if the result page couldn't
  reach the device any more (new network, new IP).
- **DNS name**: the device is also reachable as `http://<name>.local/` (mDNS), default
  `split-flap`. Since ESPMaster 5.0.7 this is also the name the router sees (before, every display
  reported itself as `Split-Flap`). Letters, digits and hyphens, 1-32 characters. **Every display
  on the network needs its own name.**
- **DNS name in the router** (optional): if your router gives the device a name (e.g.
  `split-flap.fritz.box`), enter it here. For security the device only answers requests addressed to
  its IP address, its DNS name (with or without `.local`) and this name. After changing the DNS name
  above, the router's name usually changes too - enter the new one here.
- **Hotspot password** for the setup hotspot `Split-Flap-AP`:
  - *Random, shown on the display* (default): a new 8-character password every time the hotspot
    opens, shown on the flaps (in parts if there are fewer than 8 units).
  - *Fixed password*: 8-63 characters; the display stays blank while the hotspot is open. A
    forgotten fixed password can only be read from the serial output when the hotspot opens.

## Time zone

![Time zone tab](images/system-time-zone.png)

Uses the names of the [TZ database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones),
e.g. `Europe/Berlin` or `America/New_York` (default `Europe/Berlin`). The device looks the zone up
online when you change it and keeps time via NTP; daylight saving time switches automatically.

## Quiet hours

![Quiet hours tab](images/system-quiet-hours.png)

Between **From** and **To** the display stays blank and the motors stop, whatever the mode. The
window may cross midnight (e.g. 22:00-07:00). Scheduled messages that fall into quiet hours are
shown when they end. In a [multi-device group](#multi-device-group) the primary's quiet hours apply
to every device; on an extension device the setting is greyed out.

Quiet hours only apply once the device knows the time (from an RTC module or the internet). Since
ESPMaster 5.0.10 a display without RTC no longer goes blank right after a restart.

## Crash log

![Crash log tab](images/system-crash-log.png)

**Show crash log** shows what the device saved before its last automatic restarts (since ESPMaster
5.0.8 with the firmware version and uptime, then exception type, addresses, stack). It survives reboots and is mainly useful when reporting a problem.

## Access control

![Access control tab](images/system-access-control.png)

- **Set new password:** at least 8 characters; needs the current password. Changing it logs out
  every browser.
- **Turn off password protection completely:** every function becomes reachable without a password,
  firmware updates and WiFi management included. Only do this in a network you fully trust.
- **Open single areas:** checked areas work without logging in even while a password is set - for
  example *Set display text* for a home automation that calls `/api/text`. Firmware updates,
  web UI uploads and these security settings always stay protected.

| Area | Covers |
| --- | --- |
| Set display text | `POST /api/text` |
| Device settings | Mode, speed, countdown, rotation, quiet hours, scheduled messages |
| Unit calibration | Offset, reset, rescan |
| WiFi management | Everything on the Network tab |
| Time zone | Reading and changing the time zone |
| Reboot / debug mode | Reboot, debug mode, crash log |

## MQTT

Only present if the firmware was built with `MQTT_ENABLE` (off by default). It connects the device
to an MQTT broker and registers it in Home Assistant via auto-discovery: a text entity for the
display text and a sensor for the free memory.

## Multi-device group

![Multi-device group tab](images/system-multi-device.png)

Several displays on the same WiFi can work as one. One device is the **primary**, up to four others
are **extension devices**. The primary decides what is shown; the extensions only show what it
sends them.

| Group type | Effect |
| --- | --- |
| **Extend** | The text runs across all devices: first the primary's units, then the extensions in list order. |
| **Mirror** | Every extension shows the same characters as the primary. With fewer units the text is cut off on the right, with more the remaining units stay blank. |

Setting up a group:

1. On every extension device: set **Role of this device** to *Extension device* and save.
2. On the primary: set the role to *Primary device*, choose the group type and save.
3. On the primary: enter the extensions by IP address or host name (e.g. `split-flap-2.local`) and
   **Save extension devices**. The status list shows whether each one is reachable.
4. On the primary: **Pair** each extension once with that extension's admin password (empty if it
   has none). From then on the primary signs every display update with a shared key; no password
   travels between the devices, and their passwords may differ.

Give every device its own [DNS name](#network). Each extension uses its own speed setting; the
animation runs across all devices as one.

An extension device takes its text only from the primary: since ESPMaster 5.0.10 it refuses
`/api/text` (HTTP 409) and MQTT texts. **Reset units** still works on it; afterwards it shows the
primary's last line again.

## Help

![Help tab](images/system-help.png)

A built-in API reference: every HTTP endpoint with a short description and `curl` examples. The
full reference is [`ESPMaster/API.md`](https://github.com/Tortoc/split-flap/blob/main/ESPMaster/API.md).
