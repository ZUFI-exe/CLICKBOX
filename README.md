# Clickbox: custom 11-key macropad

A hand-wired macropad with 11 keys, a rotary encoder and 4 layers, built on an
Arduino Pro Micro (ATmega32U4). A browser-based configurator generates the
firmware, so you can change what every key does without writing code.

<p align="center">
  <img src="docs/photos/finished-angle.jpg" height="420" alt="Clickbox finished, angled view">
  &nbsp;
  <img src="docs/photos/finished-top.jpg" height="420" alt="Clickbox finished, top view">
</p>

## Features

- 11 key switches in a 4x3 diode matrix, plus a rotary encoder (turn, press, hold)
- 4 layers, each with its own indicator LED:
  1. Numpad / calculator
  2. Ctrl shortcuts
  3. Windows shortcuts and media keys
  4. App Launch: one press opens an app
- Any layer can launch apps (see [App launch setup](#app-launch-setup-with-powertoys))
- Shows up as a standard USB keyboard, so no drivers are needed
- Web configurator: assign keys, save and load JSON, download the `.ino`
- 3D-printed case

## From sketch to product

<table>
  <tr>
    <td align="center"><img src="docs/photos/sketch-1-layout.jpg" height="300" alt="First layout sketch"></td>
    <td align="center"><img src="docs/photos/sketch-2-design.jpg" height="300" alt="Design sketch with parts"></td>
    <td align="center"><img src="docs/photos/finished-closed.jpg" height="300" alt="Finished Clickbox"></td>
  </tr>
  <tr>
    <td align="center">First layout sketch</td>
    <td align="center">Design sketch with parts</td>
    <td align="center">Finished</td>
  </tr>
</table>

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

## Wiring and pin map

| Function | Pins |
|---|---|
| Matrix rows | 6, 5, 21 (A3), 20 (A2) |
| Matrix columns | 7, 8, 9 |
| Encoder | SW 19 (A1), DT 2, CLK 3 |
| Layer LEDs (L1 to L4) | 15, 14, 16, 10 |

<p align="center">
  <img src="docs/wiring-diagram.png" width="480" alt="Wiring diagram">
  &nbsp;
  <img src="docs/pro-micro-pinout.jpg" width="480" alt="Pro Micro pinout">
</p>

## How it was built

<table>
  <tr>
    <td align="center"><img src="docs/photos/build-1-3d-printing.jpg" height="220"><br>3D print the case</td>
    <td align="center"><img src="docs/photos/build-2-switches.jpg" height="220"><br>Fit the switches</td>
    <td align="center"><img src="docs/photos/build-3-diodes.jpg" height="220"><br>Solder the diodes</td>
    <td align="center"><img src="docs/photos/build-4-matrix.jpg" height="220"><br>Wire rows and columns</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/photos/build-5-wiring.jpg" height="220"><br>Run wires to the board</td>
    <td align="center"><img src="docs/photos/build-6-pro-micro.jpg" height="220"><br>Solder the Pro Micro</td>
    <td align="center"><img src="docs/photos/build-7-inside-case.jpg" height="220"><br>Fit inside the case</td>
    <td align="center"><img src="docs/photos/finished-with-parts.jpg" height="220"><br>Done, with the layer LED lit</td>
  </tr>
</table>

## Software

Arduino IDE with these libraries: **Keypad**, **Encoder**, **Bounce2**,
**HID-Project**.

### How to flash it

1. Open `configurator/index.html` in a browser.
2. Click a key and choose its action, or use **Import JSON** to load
   `config/macropad-config.json`.
3. Click **Download .ino** and open it in the Arduino IDE.
   A ready-made sketch is also in `firmware/clickbox/clickbox.ino`.
4. Select the board (Arduino Leonardo or Pro Micro 5V/16MHz) and upload.
5. If no keys register, change **Diode direction** in the configurator
   (or `DIODE_BAR_TO_ROW` in the sketch) and upload again.

### The configurator

<table>
  <tr>
    <td align="center"><img src="docs/photos/configurator-layer1-numpad.png" width="450"><br>Layer 1: Numpad</td>
    <td align="center"><img src="docs/photos/configurator-layer2-ctrl.png" width="450"><br>Layer 2: Ctrl shortcuts</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/photos/configurator-layer3-win.png" width="450"><br>Layer 3: Windows shortcuts</td>
    <td align="center"><img src="docs/photos/configurator-layer4-app-launch.png" width="450"><br>Layer 4: App Launch</td>
  </tr>
</table>

## Layers at a glance

| Layer | Keys |
|---|---|
| 1 Numpad | Digits 0 to 9, plus; knob: volume |
| 2 Ctrl | Copy, paste, undo, select all, cut, tabs; knob: brightness |
| 3 Windows | File Explorer, clipboard, screenshot, lock, track skip, Alt+F4 |
| 4 App Launch | DeepSeek, VS Code, Task Manager, Brave, Obsidian, Claude, Helium Browser, WhatsApp, DaVinci Resolve, Shutdown; knob: play / pause |

## App launch setup (with PowerToys)

The Clickbox does not open apps by itself. It is a USB keyboard, so each key
only *types a shortcut*. To make a key open an app, give that key a **unique
shortcut** that no other program uses, then tell Windows to launch the app when
it sees that shortcut. Microsoft PowerToys does this with **Keyboard Manager**.

This works on **any layer**, not only layer 4. Layer 4 is just the example
used in this project. If you build your own Clickbox, you can put app-launch
keys on layer 1, 2 or 3 as well, or mix them with normal shortcuts.

### Step 1: Give each app key a unique shortcut

In the configurator, assign each key a combination that is easy to press by
machine but never used by hand, for example `Ctrl+Shift+Alt+<letter>`. Use a
different letter for every app. Layer 4 in this project uses:

| Key | Shortcut sent | Opens |
|---|---|---|
| 1 | Ctrl+Shift+Alt+H | Helium Browser |
| 2 | Ctrl+Shift+Alt+W | WhatsApp |
| 3 | Ctrl+Shift+Alt+D | DaVinci Resolve |
| 4 | Ctrl+Shift+Alt+B | Brave |
| 5 | Ctrl+Shift+Alt+O | Obsidian |
| 6 | Ctrl+Shift+Alt+C | Claude |
| 7 | Ctrl+Shift+Alt+A | DeepSeek |
| 8 | Ctrl+Shift+Alt+V | VS Code |
| 9 | Ctrl+Shift+Esc | Task Manager (built into Windows, no setup needed) |
| - | Ctrl+Shift+Alt+S | Shutdown |

Upload the sketch after changing any key. Pick your own letters if you like,
but keep them unique across all layers.

### Step 2: Install PowerToys

Install **Microsoft PowerToys** from the Microsoft Store, from winget
(`winget install Microsoft.PowerToys`) or from the
[PowerToys GitHub releases](https://github.com/microsoft/PowerToys/releases).
Use a version from 0.79 onwards, which added the "start an app" action.

### Step 3: Map each shortcut to an app

1. Open **PowerToys** and choose **Keyboard Manager** in the left sidebar.
2. Turn on **Enable Keyboard Manager**.
3. Click **Remap a shortcut**, then **Add shortcut remapping**.
4. Under **Shortcut**, click the pencil icon and press the key on the Clickbox,
   for example the one that sends `Ctrl+Shift+Alt+V`. Click **OK**.
5. Under **Action**, choose **Run Program** (some versions call it
   **Start App**).
6. Next to **App**, click **Select Program** and pick the app's `.exe`, or type
   the full path.
7. Leave **Args** and **Start in** empty unless the app needs them.
8. Set **If running** to what you want when the app is already open
   (for example **Show Window** to bring it to the front).
9. Click **OK**. The mapping is active straight away.

Repeat for every app key.

You can also leave the target app field of the remap empty so the mapping works
everywhere on Windows.

### Finding the path of an app

| App type | How to get the path |
|---|---|
| Normal installed apps | Right-click the app in Start, choose **Open file location**, right-click the shortcut, **Properties**, copy **Target** |
| Microsoft Store apps | In PowerShell run `Get-StartApps`, copy the app's ID, then set **App** to `explorer.exe` and **Args** to `shell:AppsFolder\<AppID>` |
| Websites or web apps | Use the **Open URI** action and enter the web address |
| Apps with a URI scheme | Use **Open URI**, for example `whatsapp:` opens the WhatsApp desktop app if it is installed |

PowerToys expands environment variables, so a path such as
`%LOCALAPPDATA%\Programs\Microsoft VS Code\Code.exe` works across user accounts.
The exact path depends on how you installed each app, so check yours.

### Shutdown key (use with care)

A shutdown key can be pressed by accident. Map it like this so you have time to
cancel:

- **App:** `shutdown.exe`
- **Args:** `/s /t 10`

Windows then shuts down after 10 seconds. To cancel, run `shutdown /a` in a
terminal or the Run box.

### Tips and troubleshooting

- **PowerToys must be running** for the shortcuts to work. In PowerToys
  **General** settings, turn on **Run at startup**.
- Keyboard Manager does not work on the Windows lock or password screen.
- If a shortcut does nothing in an app running **as administrator**, run
  PowerToys as administrator too.
- If a shortcut is already used by another program, change the letter in the
  configurator and in PowerToys so they match.
- The knob hold on layer 4 is unassigned in this repository. Assign your own
  action in the configurator.

## Repository layout

```
clickbox-macropad/
├── README.md
├── LICENSE
├── firmware/clickbox/clickbox.ino
├── configurator/index.html
├── config/macropad-config.json
└── docs/
    ├── wiring-diagram.png
    ├── pro-micro-pinout.jpg
    ├── Clickbox_Exhibition.pptx
    └── photos/
```

## Author

Suffiyan Ansari, I.T.S Engineering College

## License

MIT