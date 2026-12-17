# 3×3 Macropad — ZMK config

SuperMini nRF52840 (built as `nice_nano_v2`), 9 direct-wired switches sending `F13`–`F21`.
Key 1 + Key 3 together = `&bt BT_CLR`.

Built by GitHub Actions on **ZMK v0.3 (Zephyr 3.5.0)**. See `config/west.yml` and `.github/workflows/build.yml`.

## Firmware files (Actions → latest run → `firmware` artifact)

| File | Use |
|---|---|
| `macropad-nice_nano_v2-zmk.uf2` | Normal firmware |
| `macropad-nice_nano_v2-usb-logging.uf2` | Same firmware plus a USB serial log console, for debugging |
| `settings_reset-nice_nano_v2-zmk.uf2` | Wipes stored settings and BLE bonds |

## Flashing

1. Double-tap RST. A drive appears (often `NICENANO`).
2. **Bootloader:** this board shipped with the **Seeed XIAO nRF52840** bootloader
   (`INFO_UF2.TXT` → `Board-ID: Seeed_XIAO_nRF52840_Sense`, SoftDevice S140 7.3.0), which starts
   the app at `0x27000`. Stock `nice_nano_v2` firmware targets `0x26000` (nice!nano bootloader,
   S140 6.1.1) and silently never runs on it. `config/nice_nano_v2.overlay` moves the app to
   `0x27000`, so every build in this repo matches this bootloader. If you ever put the nice!nano
   bootloader on the board, delete that file.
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

Flash `macropad-nice_nano_v2-usb-logging.uf2`, then:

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
