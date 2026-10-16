Pick a mode in the left sidebar, fill in its fields and press **Submit**. Until you submit, the
display keeps showing the previous mode. Alignment, speed and animation (top card) apply to every
mode, see [Web UI](Web-UI#settings-shared-by-every-mode).

## Text

![Text mode](images/mode-text.png)

- Up to 500 characters. The counter below the field shows the length against the characters per
  line (the units, plus those of extension devices when they extend the display) and how many lines
  the text needs.
- The text stays on the device: after a restart or power cut the display shows it again (since
  ESPMaster 5.0.7).
- **Longer than the display:** the text is split at word boundaries into lines that are shown one
  after another, each for about 3 seconds after the flaps have stopped. A word longer than the
  display is split with a hyphen.
- **+ Newline** inserts `\n`, which forces a line break at that point.
- A single line is shown exactly as typed, so leading or repeated spaces can be used to position
  text - as long as it fits and contains no `\n`. Otherwise the spaces at the ends and doubled
  spaces are dropped (before ESPMaster 5.0.10 a trailing `\n` showed as `?N` and the last character
  could get lost).

### Scheduling a message

![Scheduling a message](images/text-schedule.png)

Tick **Schedule message**, pick date and time and press **Submit**. The current mode keeps running
until then.

| Show indefinitely | At the scheduled time ... |
| --- | --- |
| off | the message is shown for 7.5 seconds, then the display returns to the mode that was active. |
| on | the display switches to Text mode with this message and stays there. |

- Up to 20 scheduled messages, together at most 4000 characters. A time in the past is refused.
- Dates up to 2037-12-31: the device counts time in 32-bit seconds, which end on 2038-01-19. Later
  dates are refused (since ESPMaster 5.0.10; before, they were silently changed). The same applies
  to Countdown, Countup and Rotation.
- During [quiet hours](System-Settings#quiet-hours) a due message waits until they end.
- If the display is narrower than usual when a message is due (no units detected, an extension
  device unreachable), the message waits instead of being dropped as too long (since ESPMaster
  5.0.11).
- Scheduled messages are kept across reboots.

The list **Scheduled messages** at the bottom of the page shows every pending message in every
mode; **Remove** deletes one.

## Clock

![Clock mode](images/mode-clock.png)

Shows the current time in the configured [time zone](System-Settings#time-zone).

## Date

![Date mode](images/mode-date.png)

Shows today's date.

### Format tokens (Clock and Date)

| Token | Meaning | Example |
| --- | --- | --- |
| `HH` / `H` | Hour, 24 h, with / without leading zero | `09` / `9` |
| `hh` / `h` | Hour, 12 h | `09` / `9` |
| `mm` | Minute | `05` |
| `ss` | Second | `07` |
| `dd` / `d` | Day of the month | `03` / `3` |
| `MM` / `M` | Month as a number | `07` / `7` |
| `MMM` / `MMMM` | Month name, short / long (English) | `JUL` / `JULY` |
| `EEE` / `EEEE` | Weekday, short / long (English) | `MON` / `MONDAY` |
| `yyyy` / `yy` | Year | `2026` / `26` |

Other characters such as `:` `.` `-` or spaces are shown as they are. Text in single quotes is shown
literally even if it contains token letters, e.g. `HH:mm 'UHR'` → `14:05 UHR` (`''` gives a quote
itself; before ESPMaster 5.0.8 letters outside the tokens could turn into numbers). Keep the result
within the number of units - the display only has as many characters as units.

## Countdown

![Countdown mode](images/mode-countdown.png)

Shows the number of days until the end date (rounded up, so the last day before the date shows `1`,
the date itself `0`). With a **prefix** and/or **suffix** the display shows e.g. `IN 12 DAYS`; if
that is longer than the display, only the number is shown.

## Countup

![Countup mode](images/mode-countup.png)

Shows the number of **full** days since the start date, with the same optional prefix and suffix
as Countdown.

## Rotation

![Rotation mode](images/mode-rotation.png)

Rotation cycles through a list of entries. Each entry is shown for its duration, then the next one
follows; after the last entry the list starts over.

- Up to 20 entries; all texts together at most 4000 characters.
- Drag an entry by its handle (⋮⋮) to change the order.
- **+ Add entry** appends one, **Remove** (inside an entry) deletes it.
- Changes take effect with **Submit**; the rotation then starts again at the first entry.

Click an entry to open it:

![Rotation entry opened](images/rotation-expanded.png)

| Field | Meaning |
| --- | --- |
| **Type** | Text, Time, Date, Countdown or Countup. |
| **Content** | Text: the text, at most as many characters as the display has. Time/Date: the [format](#format-tokens-clock-and-date). Countdown/Countup: date plus optional prefix and suffix. |
| **Duration** | Seconds the entry stays on the display. The time only starts once the flaps have stopped. |
| **Alignment**, **Animation** | Override the shared setting for this entry; empty means "use the shared setting". |

The collapsed row summarises the entry: type, content, its own alignment/animation (if any) and
the duration. A scheduled message that becomes due interrupts the rotation; afterwards the current
entry is shown again.
