# Filament Motion Sensor for Elegoo Centauri Carbon

![Filament motion sensor add-on: ESP32-S3 board and motion sensor in a small printed case](images/cover.jpg)

The stock runout switch only knows whether filament is present. If the spool tangles or the filament snaps after the switch, the printer keeps printing in the air. This add-on puts a BIGTREETECH SFS V2.0 motion sensor in the filament path and an ESP32-S3 board next to it. The board watches the printer status over your network and pauses the print when the filament has not moved for a time you choose.

Remix of [cc_sfs](https://github.com/jrowny/cc_sfs) by Jonathan Rowny (jrowny), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Files of the original project that this guide mentions (PCB, firmware, code, drawings, pictures) are in `source/upstream/` of this repository, under the same folder names; the print files are in `print-files/`.

### How it works

The printer's own runout switch only tells it whether filament is present. The BIGTREETECH SFS V2.0 has a second output that toggles every time about 2.8 mm of filament passes through it. An ESP32-S3 board watches both outputs and, over your Wi-Fi network, follows the printer's status through its local websocket (port 3030, `src/ElegooCC.h` line 10). If the filament stops moving for longer than a timeout you set while a print is running, the board sends the printer a pause command (`src/ElegooCC.cpp`, `pausePrint()`). You then fix the tangle or the break and resume from the printer screen.

This guide uses the **stand-alone wiring**: the board and the sensor are powered from a USB-C cable, and nothing is wired into the printer. The upstream project also shows a version that taps the printer's runout connector; that changes the printer wiring and is not covered here.

### What you need

Everything in the Bill of Material. The ESP32-S3 board in the upstream drawing is an ESP32-S3-DevKitC-1 style board (N8R2: 8 MB flash, 2 MB PSRAM) with two USB-C ports. Other ESP32-S3 boards work if GPIO12 and GPIO13 are free, but the printed case is sized for the DevKitC-1 shape.

Tools: soldering iron (for the heat-set insert and, if you like, the wire joints), a small screwdriver, a computer with Chrome or Edge, and a USB-C power adapter or a free USB port near the printer.

### 1. Flash the firmware first

The easy path is the author's web installer, which writes both the firmware and the web interface files:

1. Open https://jonathanrowny.com/cc_sfs/ in Chrome or Edge on a computer.
2. Connect the ESP32-S3 board with a USB-C data cable. On a dual-USB board use the port marked USB or COM; either works with the installer. If no serial port appears, hold BOOT, tap RST, release BOOT and try again.
3. Click install and wait for it to finish.

From source instead: the firmware is a PlatformIO project (`platformio.ini`, default environment `esp32-s3-dev`, board `esp32-s3-devkitc-1`). Build the web UI first (`npm i` then `npm run build` in the web UI folder, which copies the files into `data/`), then run `pio run -e esp32-s3-dev -t upload` and `pio run -e esp32-s3-dev -t uploadfs`.

### 2. First network setup

1. Power the board. It starts its own Wi-Fi access point named `ElegooXBTTSFS20` with the default password `elegooccsfs20` (`src/main.cpp` line 88). These are the published setup defaults (upstream README, Firmware Installation step 2); the filesystem image the installer writes ships with access-point mode switched on (`data/user_settings.json`, `"ap_mode": true`). If you build from source, upload the filesystem image too, or the access point does not start.
2. Join that network and open http://192.168.4.1 in a browser.
3. Enter your Wi-Fi name and password and the printer's IP address (on the printer: network settings). Save. The board restarts and joins your network.
4. From then on, open http://ccxsfs20.local (`src/main.cpp` line 110), or the board's IP address from your router, to see the status page.

Give the printer a fixed IP address in your router so the board can always find it.

### 3. Wiring (stand-alone, 3.3 V)

The SFS V2.0 has two 3-pin JST-XH sockets: one for the runout switch and one for the motion sensor. Only two pins of each are used. Plug a JST-XH 3-pin pigtail into each socket and identify the pins from the SFS V2.0 manual or the labels on its board, not from wire colours: pigtail colours vary.

| SFS V2.0 | ESP32-S3 board | Firmware |
|---|---|---|
| Supply (V+) of the sensor | **3V3** | - |
| Ground (G) | GND | - |
| Runout switch signal | GPIO12 | `FILAMENT_RUNOUT_PIN 12`, `src/ElegooCC.h` lines 13-14 |
| Motion signal | GPIO13 | `MOVEMENT_SENSOR_PIN 13`, `src/ElegooCC.h` lines 17-18 |

Why 3V3: the ESP32-S3 pins are 3.3 V only. The SFS V2.0 accepts 3.3 V to 5 V, and powered from 3.3 V its outputs cannot exceed the board's pin voltage. The firmware turns on the internal pull-ups on both pins (`src/main.cpp` lines 246-247) and reads the runout switch as filament missing when the pin is low (`src/ElegooCC.cpp` line 333).

Join the wires to the board with Dupont jumpers or by soldering to the header pins, and insulate each joint with heat-shrink. Double-check with a multimeter that 3V3 and GND are not swapped before you plug in USB.

### 4. Print and assemble the case

- `case.stl`: holds the ESP32-S3 board and the SFS V2.0 together.
- `lid.stl`: optional snap-fit lid.

PLA is fine; PETG if the case sits close to the warm printer chamber.

1. Press one M3 brass heat-set insert into the boss of the case with a soldering iron. The case needs this single insert if you use both screws (`models/README.md`); the boss hole measures 3.75 mm in `case.stl`, which suits a 4 mm outer diameter insert.
2. Seat the SFS V2.0 and the ESP32-S3 board in the case and route the pigtails so they do not cross the filament path.
3. Fix the case with the two M3 x 8 mm screws. The length is our estimate: check it against your mounting point before tightening.
4. Clip the lid on, leaving the USB-C port reachable.

Place the sensor where the filament runs from the spool to the printer, so every bit of filament that feeds the extruder passes through the SFS. Keep the filament path smooth: a sharp bend at the sensor adds drag.

### 5. Set the timeout

The firmware cannot know how fast the filament should move, so it uses a timeout: if the motion output has not toggled for that long during a print, it pauses. The defaults are 4000 ms, 8000 ms on the first layer, and no pausing in the first 10000 ms of a print (`src/SettingsManager.cpp` lines 25-28).

1. Start with the default and print a test part with your usual speed and filament.
2. If it pauses while the filament is moving fine, raise the timeout in steps of 1 to 2 seconds.
3. If you deliberately hold the filament still above the sensor and it takes too long to pause, lower it.
4. Re-check after changing print speed, layer height or flow: slower flow needs a longer timeout.

### Known limits

- Prints with ironing or long travel-only sections can pause, because no filament moves for a while (upstream README, known issues).
- The board can only pause when it is connected to the printer over the network. Check the status page before long prints.
- This is a pause helper, not a safety device. Do not leave a printer unattended because this sensor is fitted.

### Troubleshooting

| Problem | What to check |
|---|---|
| No serial port in the web installer | Use a data USB-C cable; try the other USB-C port; hold BOOT while connecting |
| Access point does not appear | Power the board from a good USB supply; reflash with the web installer |
| Status page says not connected to the printer | Printer IP address in the settings; board and printer on the same network; fixed IP for the printer |
| Runout always shows filament missing | Runout signal on GPIO12 and ground connected; filament loaded through the SFS |
| Movement never detected | Motion signal on GPIO13; sensor supply on 3V3; filament actually passes the sensor wheel |
| Pauses during good prints | Raise the timeout; check for ironing or very slow layers |
| `ccxsfs20.local` does not open | Your network may block mDNS: use the IP address from your router |

### Files

- Model files: `case.stl`, `lid.stl` (Fusion 360 source `cc_sfs_adapter.f3d` in this repository (`source/upstream/`) under `models/`).
- Firmware and web interface: the PlatformIO project in this repository (`source/upstream/`), from the upstream repository at the pinned version.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-filament-motion-sensor-centauri/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=filament-motion-sensor-centauri)
- [Bill of Material (PDF)](docs/Filament%20Motion%20Sensor%20for%20Elegoo%20Centauri%20Carbon%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Filament%20Motion%20Sensor%20for%20Elegoo%20Centauri%20Carbon%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the case and snap-fit lid (STL), unchanged from the original.
- `source/upstream/` - the original cc_sfs repository at commit `bbe670f6`: PlatformIO firmware under `src/`, `include/` and `lib/`, the web interface under `webui/`, the case files (STL and Fusion 360) under `models/`, the wiring pictures, README and the MIT `LICENSE.MD`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, and the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Jonathan Rowny (jrowny), cc_sfs - https://github.com/jrowny/cc_sfs (commit `bbe670f6`).

Licensed under the MIT License - see `LICENSE.MD` (the upstream licence text, (c) 2025 Jonathan Rowny, also kept at `source/upstream/LICENSE.MD`).

Changes in this repository: a new build guide and Bill of Material, and the print files collected in `print-files/`. The firmware, web interface and model files are unchanged. Printer names are used only to say which printer this add-on works with.
