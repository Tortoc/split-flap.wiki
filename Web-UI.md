Open the device's address in a browser, e.g. `http://192.168.1.50/` or `http://split-flap.local/`
(the `.local` name needs mDNS on your network, see [System Settings](System-Settings#network)).

## Logging in

![Login dialog](images/login.png)

While a password is set, the page asks for it once. The login is kept in the browser as a session
cookie and stays valid until 90 days after its last use; **☰ Menu > Log out** ends it.

- The factory password is `splitflap`. It is publicly known - change it in
  [Access control](System-Settings#access-control) if the display is reachable by people you
  don't trust.
- After a wrong password the device waits 2 seconds before it accepts the next attempt from the
  same address.
- The ESP8266 has no HTTPS: password and session cookie travel unencrypted. Keep the display in a
  network you trust.

## Layout

![Main view](images/mode-text.png)

- **Left sidebar:** the six [display modes](Display-Modes) (Text, Clock, Date, Countdown, Countup,
  Rotation). Picking one only switches the form; the display changes when you press **Submit**.
- **Status** (bottom left): number of detected units and the WiFi connection with signal strength.
- **☰ Menu** (bottom left): the admin dialogs and actions.

![Menu](images/menu.png)

| Menu entry | What it does |
| --- | --- |
| System | [System Settings](System-Settings): network, time zone, quiet hours, crash log, access control, multiple displays, API help |
| Units | [Units](Units): status and calibration of every unit |
| Firmware update | [Update ESPMaster and units from the browser](Flashing#updates-from-the-browser) |
| Reboot | Restarts the ESPMaster after a confirmation |
| Log out | Ends this browser's login (only shown while logged in) |

## Settings shared by every mode

The top card applies to whatever mode is active and is saved together with **Submit**.

| Setting | Meaning |
| --- | --- |
| **Alignment** | Left, center or right - where text shorter than the display sits. |
| **Speed** | Flap speed in percent (1-100). |
| **Animation** | How the units start when the text changes: all at once, left → right, right → left, outside → in, inside → out. |
| **Delay** (number field below the animation buttons) | Milliseconds between two units starting in a directional animation (0-1000 ms). 0 starts all units together. |

Rotation entries can override alignment and animation per entry, see
[Rotation](Display-Modes#rotation).

## Characters

The flaps carry a blank, `A-Z`, `Ä Ö Ü`, `0-9` and `: . - ? !`. Lower-case letters are shown in
upper case. Any other character is shown as `?`. (In the API and in stored data the umlaut flaps are
written as `$`, `&` and `#`; the web interface converts them for you.)

## Phones

The page works in mobile browsers, but the layout is made for wider screens: on a phone the sidebar
takes part of the width and the content has to be scrolled sideways.
