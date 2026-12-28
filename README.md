# 3×3 Macropad — ZMK config

XIAO-size nRF52840 clone (built as `seeeduino_xiao_ble`), 9 direct-wired switches sending `F13`–`F21`.
Key 1 + Key 3 together = `&bt BT_CLR`.

**Controller:** [Seeed Studio XIAO nRF52840](https://www.seeedstudio.com/Seeed-XIAO-BLE-nRF52840-p-5201.html)
([pinout and docs](https://wiki.seeedstudio.com/XIAO_BLE/)). This build was made on a XIAO-size clone; the original uses the same pin positions.
Get the version without pre-soldered pins if you use the printed case.

## Wiring

One leg of every switch goes to **GND**. The other leg goes to this pad (top view, USB-C at the top; this clone labels pads by GPIO number):

| Key | Silkscreen | XIAO pin | nRF GPIO | Sends |
|---|---|---|---|---|
| 1 | 028 | D2 | P0.28 | F13 |
| 2 | 029 | D3 | P0.29 | F14 |
| 3 | 004 | D4 | P0.04 | F15 |
| 4 | 005 | D5 | P0.05 | F16 |
| 5 | 111 | D6 | P1.11 | F17 |
| 6 | 112 | D7 | P1.12 | F18 |
| 7 | 113 | D8 | P1.13 | F19 |
| 8 | 114 | D9 | P1.14 | F20 |
| 9 | 115 | D10 | P1.15 | F21 |

Left edge, top to bottom: `002 003 028 029 004 005 111`. Right edge: `5V GND 3V3 115 114 113 112`.
Leave `002`, `003`, `5V` and `3V3` unconnected. Never short **5V** or **3V3** to GND: they sit right next to it.

![Wiring schematic: 9 switches, shared GND and the optional battery](docs/wiring.svg)

On an original Seeed XIAO nRF52840, use the `D2`–`D10` labels instead of the clone's GPIO numbers.
When you solder from the back, the key order is mirrored: Key 1 is at the top right.

Built by GitHub Actions on **ZMK v0.3 (Zephyr 3.5.0)**. See `config/west.yml` and `.github/workflows/build.yml`.

## 3D-printed case

> **Not test-printed yet.** The fit and strength are only calculated, so have someone qualified
> check the design before you use it, especially around the battery.

| File | What it is |
|---|---|
| `case/macropad_case_502540.3mf` | Case and battery cover together, laid out for a Bambu P2S |
| `case/macropad_502540_case.stl` | Case only (86 × 86 × 34 mm) |
| `case/macropad_502540_cover.stl` | Battery cover only (47.4 × 45.1 × 8.4 mm) |

- Made for a 502540 LiPo battery (40 × 25 × 5 mm) and a XIAO-size board.
- The cover is held by four M3×8 screws.
- The 80 × 80 × 1.5 mm switch plate and the keycaps are not included here.

## Firmware files (Actions → latest run → `firmware` artifact)

| File | Use |
|---|---|
| `macropad-seeeduino_xiao_ble-zmk.uf2` | Normal firmware |
| `macropad-seeeduino_xiao_ble-usb-logging.uf2` | Same firmware plus a USB serial log console, for debugging |
| `settings_reset-seeeduino_xiao_ble-zmk.uf2` | Wipes stored settings and BLE bonds |

## Flashing

1. Double-tap RST. A drive appears.
2. **Bootloader:** the board runs the **Seeed XIAO nRF52840** bootloader
   (`INFO_UF2.TXT` → `Board-ID: Seeed_XIAO_nRF52840_Sense`, SoftDevice S140 7.3.0), which starts
   the app at `0x27000`. The `seeeduino_xiao_ble` board already links there. Firmware built for
   `nice_nano_v2` targets `0x26000` and silently never runs on this board.
   `config/seeeduino_xiao_ble.*` sets the internal RC clock and turns off the QSPI flash driver,
   since a clone may not have that chip.
3. First time, or after any other firmware: flash `settings_reset…uf2`. Wait about 5 s, then
   double-tap RST again.
4. Drag the firmware `.uf2` onto the drive. The drive ejects itself; macOS may warn
   "Disk not ejected properly". That is normal.

## Verifying on macOS

### USB

```bash
system_profiler SPUSBHostDataType | grep -B2 -A10 -i macropad   # SPUSBDataType is empty on recent macOS
```

You should see `Macropad 3x3`, Vendor ID `0x1d50`, Product ID `0x615e`, Manufacturer `ZMK Project`.
macOS may open the **Keyboard Setup Assistant** ("identify your keyboard"). Close it, or press
any key and pick ANSI.

Live keypress check (F13–F21 have no default action on macOS, so nothing visible happens):
open **Karabiner-EventViewer** and press each key. You should see `f13` … `f21`.

### USB logging build (if nothing shows up)

Flash `macropad-seeeduino_xiao_ble-usb-logging.uf2`, then:

```bash
ls /dev/tty.usbmodem*
screen /dev/tty.usbmodem* 115200   # quit: Ctrl-A then K
```

- A serial port appears and logs stream: the firmware boots. Read the log for errors.
- Nothing appears at all: the firmware never reaches USB init. Suspect the bootloader or
  SoftDevice (step 2 above), or a hardware short on one of the key GPIOs.

### Bluetooth

1. With no bonds stored, the board advertises as **Macropad 3x3**. If it was paired before,
   press Key 1 + Key 3 together to clear bonds.
2. **System Settings → Bluetooth** → "Nearby Devices" → *Macropad 3x3* → Connect.
3. Unplug USB, or remember that ZMK sends keys over USB while USB is connected.
   Note: with no LiPo connected, BLE only works while USB power is present.
4. If macOS says "Connection failed" after a re-flash, remove the device in Bluetooth settings,
   press Key 1 + Key 3, then pair again.
