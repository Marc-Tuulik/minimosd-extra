# Flashing & setup — EWG MinimOSD-Extra (MAVLink v2, m/s)

This is the EWG fork of `night-ghost/minimosd-extra`, built for **MAVLink v2** flight
controllers with speeds shown in **m/s**. It targets the classic **MinimOSD /
ATmega328 + MAX7456** board.

Release `ewg-v1.0` bundles everything you need:

```
firmware/
  MinimOsd_Extra-MAVLINK-APM.hex     firmware for ArduPilot / APM flight controllers
  MinimOsd_Extra-MAVLINKPX4.hex      firmware for PX4 flight controllers
charset/
  MinimOSD_2.4.1.6.mcm               the MAX7456 font this firmware REQUIRES
config-tool/
  OSD_Config.exe (+ .config/.manifest/lang)   Windows layout/settings configurator (m/s build)
layouts/
  default.osd                        stock layout
  ewg.osd                            EWG drone layout
font-updater/
  font_updater.ino, font_send.py     charset-flashing helper (used in step 1)
FLASHING.md                          this file
```

Pick the firmware that matches your flight controller: **MAVLINKPX4** for PX4,
**MAVLINK-APM** for ArduPilot/APM. They differ only in how flight-mode names are
decoded; everything else is identical.

---

## What you need

- A USB↔serial adapter (FTDI or CH340) wired to the OSD's programming header:
  `GND, VCC(5V), TX↔RX, RX↔TX`, and **DTR** to the board's reset (the auto-reset
  line — avrdude needs it to enter the bootloader).
- `avrdude` (comes with the Arduino IDE/CLI install).
- For the charset step: a Linux host (the flasher Pi is fine) with Python 3 — the
  helper uses `/dev/ttyUSBx`. On Windows you can instead push the font from
  `OSD_Config.exe` after step 2 (see "Charset from Windows" below).

Throughout, replace the port with yours:
- Linux: `/dev/ttyUSB0`
- Windows: `COM8` (whatever the adapter enumerates as)

Pick the bootloader baud for your board: **`-b 57600`** for a classic MinimOSD, or
**`-b 115200`** for an Optiboot/new-bootloader board. If one is rejected, try the other.

---

## Step 1 — Flash the charset (do this first, once per board)

This firmware needs **its own** `MinimOSD_2.4.1.6.mcm`. With the wrong/stale font the
artificial horizon renders as letter salad (KKK/MNT…), ILS bars as hexagons, and panel
icons as random letters.

```sh
# a) build and flash the tiny font-updater sketch
arduino-cli compile --fqbn arduino:avr:nano font-updater/
avrdude -p atmega328p -c arduino -P /dev/ttyUSB0 -b 115200 -D \
        -U flash:w:font-updater/build/*/font_updater.ino.hex:i

# b) stream the font (~8 s, 256 chars with per-char ack)
cp charset/MinimOSD_2.4.1.6.mcm /tmp/MinimOSD_2.4.1.6.mcm   # font_send.py reads this path
python3 font-updater/font_send.py                           # defaults to /dev/ttyUSB0 @ 57600
```

The font lives in the MAX7456's own NVM — it **survives** the firmware reflash in step 2,
so you only ever do this once per board (or when the charset changes).

---

## Step 2 — Flash the firmware

```sh
# PX4 flight controller:
avrdude -p atmega328p -c arduino -P /dev/ttyUSB0 -b 115200 -D \
        -U flash:w:firmware/MinimOsd_Extra-MAVLINKPX4.hex:i

# ArduPilot / APM flight controller:
avrdude -p atmega328p -c arduino -P /dev/ttyUSB0 -b 115200 -D \
        -U flash:w:firmware/MinimOsd_Extra-MAVLINK-APM.hex:i
```

On first boot a **blank EEPROM fails the config version check** → the board loops on the
logo and never talks. That's expected until step 3 writes a valid config.

The serial link seeds to **115200** baud (the FC telemetry port should match; the OSD
also auto-bauds). A screen reading `No input data! + baud` with no FC attached is normal
idle behaviour.

---

## Step 3 — Configure layout & settings

Use the bundled **`OSD_Config.exe`** (Windows, our m/s-patched build):

1. Run `config-tool/OSD_Config.exe`.
2. Set the serial **COM port**, tick **PAL** (unless your camera is NTSC — see note),
   and use **Options → MAVlink mode** to talk to the board.
3. **File → Open** a layout (`layouts/ewg.osd` for the EWG drone layout, or
   `layouts/default.osd`), tweak panels per screen tab, then **Save Current Tab to OSD**
   (saves only the visible Screen tab — repeat per screen you changed).

Config caveats worth knowing:
- The **"Show in km/h"** checkbox on speed panels is **inverted** in this m/s build —
  leave it unticked for m/s.
- Keep ~7 columns clear after the **COG** panel so heading digits don't collide with it.
- Keep critical panels **above row 13** — those rows only exist in PAL.

**Camera is NTSC?** Switch the layout to PAL in the tool, or NTSC (13 rows) will shove
panels on rows >6 upward by 3 and overlap them.

### Charset from Windows (alternative to step 1b)
If you can't run the Linux helper, flash the firmware first (step 2), then in
`OSD_Config.exe` use the font-update ('f') action over the MAVlink link to burn
`charset/MinimOSD_2.4.1.6.mcm`.

### Headless / scripted config
The `Tools/mavlink_config/` helpers in the repo (`build_eeprom.py`, `osd_config.py`)
write the EEPROM layout + settings over the MAVLink link with no GUI — handy on the
flasher Pi. `build_eeprom.py` takes model type (plane/copter) and video mode as args.

---

## Quick reference

| | |
|---|---|
| Firmware (PX4) | `firmware/MinimOsd_Extra-MAVLINKPX4.hex` — 30272 B (98% of a 328) |
| Firmware (APM) | `firmware/MinimOsd_Extra-MAVLINK-APM.hex` — 30320 B (98% of a 328) |
| Required charset | `charset/MinimOSD_2.4.1.6.mcm` |
| Programmer | `avrdude -c arduino`, DTR-reset serial adapter |
| Bootloader baud | `57600` (classic) or `115200` (Optiboot) |
| Link baud | 115200 (auto-bauds) |
| Order | charset → firmware → config |

Built from branch `feature/mavlink2-and-ms-speed`, `RELEASE_NUM 946`.
