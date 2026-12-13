# Clickbox: custom 11-key macropad

A hand-wired macropad with 11 keys, a rotary encoder and 4 layers, built on an
Arduino Pro Micro (ATmega32U4). A browser-based configurator generates the
firmware, so you can change what every key does without writing code.

![Clickbox](docs/photos/finished-angle.jpg)

## Features

- 11 key switches in a 4x3 diode matrix, plus a rotary encoder (turn, press, hold)
- 4 layers, each with its own indicator LED:
  1. Numpad / calculator
  2. Ctrl shortcuts
  3. Windows shortcuts and media keys
  4. App Launch: one press opens an app
- Shows up as a standard USB keyboard, so no drivers are needed
- Web configurator: assign keys, save and load JSON, download the `.ino`

## Hardware

| Part | Qty |
|---|---|
| Arduino Pro Micro (Type-C) | 1 |
| Key switches and keycaps | 11 |
| 1N4148 diodes | 11 |
| Rotary encoder | 1 |
| LEDs | 4 |
| 330 ohm resistor | 1 |
| 3D-printed case, wire, USB cable | - |

Tools: soldering iron, pliers, snips, wire strippers, 3D printer.

## Pin map

| Function | Pins |
|---|---|
| Matrix rows | 6, 5, 21 (A3), 20 (A2) |
| Matrix columns | 7, 8, 9 |
| Encoder | SW 19 (A1), DT 2, CLK 3 |
| Layer LEDs (L1 to L4) | 15, 14, 16, 10 |

See [`docs/wiring-diagram.png`](docs/wiring-diagram.png) and
[`docs/pro-micro-pinout.jpg`](docs/pro-micro-pinout.jpg).

## Software

Arduino IDE with these libraries: **Keypad**, **Encoder**, **Bounce2**,
**HID-Project**.

## How to use

1. Open `configurator/index.html` in a browser.
2. Click a key and choose its action, or use **Import JSON** to load
   `config/macropad-config.json`.
3. Click **Download .ino** and open it in the Arduino IDE.
   A ready-made sketch is also in `firmware/clickbox/clickbox.ino`.
4. Select the board (Arduino Leonardo or Pro Micro 5V/16MHz) and upload.
5. If no keys register, change **Diode direction** in the configurator
   (or `DIODE_BAR_TO_ROW` in the sketch) and upload again.

## Layers at a glance

| Layer | Keys |
|---|---|
| 1 Numpad | Digits 0 to 9, plus; knob: volume |
| 2 Ctrl | Copy, paste, undo, select all, cut, tabs; knob: brightness |
| 3 Windows | File Explorer, clipboard, screenshot, lock, track skip, Alt+F4 |
| 4 App Launch | DeepSeek, VS Code, Task Manager, Brave, Obsidian, Claude, Helium Browser, WhatsApp, DaVinci Resolve, Shutdown; knob: play / pause |

App Launch keys send unique shortcuts (for example Ctrl+Shift+Alt+V); set up
the same shortcuts on your own PC to open your apps.

## Build

| | | |
|---|---|---|
| ![](docs/photos/sketch-1-layout.jpg) | ![](docs/photos/sketch-2-design.jpg) | ![](docs/photos/finished-top.jpg) |
| First layout sketch | Design sketch | Finished |

More build photos are in [`docs/photos`](docs/photos). The exhibition
presentation is in [`docs`](docs/Clickbox_Exhibition.pptx).

## Author

Suffiyan Ansari, I.T.S Engineering College

## License

MIT
