# QMK on the original Razer Orbweaver

The 2013 Razer Orbweaver (RZ07-0074, USB `1532:0113`) running [QMK](https://qmk.fm) on its **own controller board**: no hardware swap. Firmware updates go over USB through Razer's own bootloader, and a small keymap editor builds and flashes with one click on Windows or Linux.

![The keymap editor on Linux](images/linux-app.png)

**Code:** [ezeren76neptune/qmk_firmware, branch `razer-orbweaver`](https://github.com/ezeren76neptune/qmk_firmware/tree/razer-orbweaver/keyboards/razer/orbweaver). Its [readme](https://github.com/ezeren76neptune/qmk_firmware/blob/razer-orbweaver/keyboards/razer/orbweaver/readme.md) has the full technical reference.

![The Orbweaver's controller board](images/controller-board.jpg)

## Status

| | |
|---|---|
| All 26 keys (20 main keys and the thumb module), USB | working |
| Backlight (8 levels, with a breathing effect) | working |
| Keymap LEDs: show the active layer in binary (farthest = 1, middle = 2, closest = 4) | working |
| Updates over USB: one click (on Windows with a WinUSB driver for the bootloader); else FN + key 05, or hold key 01 while plugging in | working (Linux and Windows) |
| No disassembly: back up Razer's firmware, install QMK and go back to stock, all over USB | working (Linux and Windows, tested 2026-12-18) |
| Keymap editor as a desktop app, the same on Linux and Windows, as a ready-to-run download | working |
| Changing the keymap without a build or flash, and reading it back | working (Linux and Windows) |
| Live view in the editor: held keys light up and it follows the layer | working (Linux and Windows) |
| Application maps: keys change with the application in front, with sequences, typed text and commands | working (Linux with KDE Plasma) |

## What QMK gets you over the stock firmware

- Works the same on any computer with no Razer software, including Linux. Only the discontinued Synapse 2 supported this keypad.
- Hold/tap keys (tap for a key, hold for a layer or modifier), up to 7 layers (what the three LEDs can show), shortcut keys like Ctrl+C.
- Open firmware you can fix and change.

Trade-offs: QMK must fit in 16 KB (56 bytes are left), and application maps need Linux with KDE Plasma.

## How it was done

![Teardown](images/teardown.jpg)

1. **No firmware to download.** Razer never published firmware for this model, so the chip's flash was the only copy.
2. **Backup over the UART ISP pads.** The controller is an NXP LPC11U13 (24 KB flash, 4 KB RAM). Its boot ROM only programs over serial, through the labelled `RST` / `ISP` / `RXD` / `TXD` pads and the `ISP1` jumper. A 3.3 V USB-serial adapter read the full flash; it had no read protection.

   ![ISP pads and MCU](images/isp-pads-closeup.jpg)

3. **Pin map from Razer's firmware.** The key matrix, backlight and LED pins were read out of the backup's code (key table at 0x3BFA), cross-checked against OpenRazer's LED IDs.
4. **Porting QMK to the LPC11U13.** Two startup bugs had to be fixed: the pin setup ran before its clock was on, and ChibiOS's LPC timer driver only supports a periodic tick.
5. **Reusing Razer's USB bootloader.** Its update protocol (vendor control requests: erase, write 64 bytes, compare, status, finish) was read out of its code. QMK is linked at 0x1000 behind it and asks for it with Razer's own "update in progress" marker. A 3-byte patch makes key 01, held at plug-in, enter the bootloader.
6. **Editor and app.** A local web keymap editor (standard QMK `keymap.json`) in a desktop app window, the same on Linux and Windows. Windows passes no vendor requests to a keyboard, so the firmware also takes them through a HID feature report in a collection of its own. The downloads carry a prebuilt firmware and write the keymap into it, which gives the same bytes as a build.
7. **Reading the keymap back.** The bootloader has no read command, but it compares data with flash. Asking "is this byte X?" a few thousand times gets the whole keymap back in about 10 seconds, without erasing or changing the firmware.
8. **Saving a keymap in place.** Newer firmware reads and changes the keymap itself. The chip has no EEPROM and can only erase 4 KB at a time, so saved keymaps go into seven slots in the last, otherwise unused 4 KB, together with settings such as the backlight level. The newest slot with a correct checksum counts, and flashing a new firmware starts over with the keymap in it.
9. **Application maps.** A service on the computer tells the keypad which keys to leave to it, over the control endpoint the keypad already has, and types their actions on a virtual keyboard. Without the service the keypad goes back to its own keymap by itself.
10. **No opening needed any more.** The bootloader's compare also adds up the bytes it looks at, and tells that sum on request. Comparing one byte at a time and watching the sum reads Razer's whole firmware, and every block is compared again afterwards. Razer's firmware enters that bootloader on the command Synapse used for updates. So a stock keypad can be backed up, switched to QMK and put back to stock over USB alone, in a few minutes. Only the bootloader can't be read over USB, and USB flashing never touches it. The serial pads are now just a repair path.

## Using it

Everything is in the [code branch](https://github.com/ezeren76neptune/qmk_firmware/tree/razer-orbweaver):

**Over USB, without opening the keypad**, with the **Orbweaver Keymap** app. Download it from [Releases](https://github.com/ezeren76neptune/razer-orbweaver-qmk/releases/latest): the Linux and Windows downloads are the same app, with the firmware inside, and need nothing else installed.

   **Windows:** unzip `OrbweaverKeymap-windows-*.zip` and start `OrbweaverKeymap.exe`. Sending, reading and live view work as they are. Flashing a firmware (which includes putting QMK on for the first time) needs a WinUSB driver for the keypad's bootloader. If Razer Synapse 2 was ever installed, it is there already. Otherwise, once: plug the keypad in while holding thumb Space + Alt (Razer's own bootloader) or key 01 (if it was set up over the serial pads), use [Zadig](https://zadig.akeo.ie) to install WinUSB for "Razer Bootloader", then unplug the keypad and plug it back in. Without a driver the app says so and leaves the keypad as it is.

   **Linux:** unpack `OrbweaverKeymap-linux-*.tar.gz` and run `./install.sh` in it once. It adds the app to your application menu, asks for `sudo` once for the rules that let it talk to the keypad without root, and starts the service for application maps.

   **From the source** (for keycodes that need a build, with Docker or the QMK CLI):

   ```bash
   sudo dnf install python3-pyside6 python3-pyusb   # elsewhere: PySide6 with QtWebEngine, and pyusb
   git clone --depth 1 -b razer-orbweaver https://github.com/ezeren76neptune/qmk_firmware
   qmk_firmware/util/linux/install.sh
   ```

   The first time it flashes a keypad that still has Razer's firmware, the app keeps a copy of that firmware (a minute or two) in its settings folder, then puts QMK on. Nothing is erased before that copy is complete, also if you cancel or it is interrupted and you try again. **More → Put Razer's firmware back** returns the keypad to stock, with Razer's factory settings.

   **Command line:** `util/razer_orbweaver_stock.py backup|install|restore` does the same without the app. `util/razer_orbweaver_usb_flash.py` flashes a build, `util/razer_orbweaver_keymap.py` prints the keymap that is on the keypad, or with `--send` changes it.

Recovery: hold key 01 (with Razer's own bootloader: thumb Space + Alt) while plugging in to reach the bootloader. If the bootloader itself were ever damaged, the serial pads inside are the way back: `util/lpc_isp_backup.py`, `util/razer_orbweaver_image.py` and `util/lpc_isp_flash.py` (see the code branch's readme).

## Notes

- Razer's firmware is **not** included. The setup uses the backup you make of your own keypad.
- Flash endurance: NXP rates the LPC11U13 for at least 10,000 erase cycles; each update uses one.
- The code, the app and this write-up's text are GPL-2.0-or-later ([LICENSE](LICENSE)), like QMK. The downloads also contain ChibiOS, Qt and other libraries, so as a whole they are under GPL-3.0; `licenses/` in each has all the texts. The photos are not covered.
- Not affiliated with Razer; "Razer" and "Orbweaver" are Razer Inc. trademarks.
- Thanks to QMK, ChibiOS / ChibiOS-Contrib, and OpenRazer.
