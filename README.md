# Controller Tray

A Windows system tray application that maps game controller joystick input to mouse cursor movement. Supports both XInput (Xbox) and DirectInput devices, including configurations with dual detached controllers.

Originally created for the Lenovo Legion Go, where one or both controllers can be detached from the main unit.

## Demo

![Settings window demo: toggling axis options, adjusting sensitivity and deadzone, switching to dual DirectInput mode, and resetting](docs/demo.gif)

## Features

- **XInput support** - Works with Xbox controllers and compatible devices
- **DirectInput support** - Works with generic game controllers
  - Single device mode
  - Dual device mode (two separate joysticks controlling the same cursor)
- **Dual stick priority modes** - When using two controllers:
  - Stick 1 Priority - Use first stick, fallback to second
  - Stick 2 Priority - Use second stick, fallback to first
  - Largest Movement - Use whichever stick has more deflection
  - Combine Additive - Sum both stick inputs together
- **Configurable sensitivity and deadzone**
- **Axis options** - Invert X, invert Y, or swap X/Y axes
- **System tray integration** - Runs quietly in the background, with a one-tap Enable/Disable switch in the tray menu
- **Touch-friendly UI** - Large tray menu and Settings window for handheld screens (can be turned off)
- **Live settings** - Changes apply instantly; Confirm keeps them, Cancel discards them, Reset reverts without closing
- **Persistent settings** - Configuration saved to `config.toml`

### Specific Use Case:
Allows Legion Go controllers to work when detached from device (both or single controller detached).

## Installation

1. Download `ControllerTray.zip` from the releases
⬇ **[Download ControllerTray (Windows)](https://github.com/JuicedCooky/controller-to-mouse/releases/latest)**

2. Extract the zip to a folder of your choice
3. Run `ControllerTray.exe`

The tray icon is built into the exe, so `ControllerTray.exe` can be moved or run from anywhere on its own.

## Usage

1. Run `ControllerTray.exe` - it will appear in the system tray
2. Click or tap the tray icon (left or right click) to open the menu:
   - **Enable / Disable** - Turn joystick-to-mouse mapping on or off
   - **Settings...** - Open the configuration window
   - **Exit** - Close the application

Hover over the tray icon to see whether mapping is currently enabled or disabled.

With **Large (touch) UI** on, the tray menu and the Settings window use bigger, finger-sized controls.

### Settings

| Setting | Description |
|---------|-------------|
| Enabled | Toggle joystick-to-mouse mapping on/off |
| Large (touch) UI | Bigger, touch-friendly tray menu and Settings window |
| Invert X/Y | Reverse the axis direction |
| Swap X/Y | Exchange horizontal and vertical axes |
| Input Type | Choose between XInput, DirectInput Single, or DirectInput Dual |
| Dual Stick Priority | How to handle input when two controllers are connected |
| Sensitivity | Mouse movement speed multiplier (0.01 - 2.0) |
| Deadzone | Ignore small stick movements (0.0 - 0.5) |

Changes take effect as soon as you make them. The buttons at the bottom decide what happens when you're done:

| Button | Action |
|--------|--------|
| Confirm | Keep the changes and close |
| Cancel | Restore the settings from when the window opened and close (closing with the X does the same) |
| Reset | Restore the settings from when the window opened, but keep the window open |

### Command Line

```
ControllerTray.exe              # Run in tray mode (default)
ControllerTray.exe --settings   # Open settings window directly
```

## Configuration

Settings are stored in:
```
%APPDATA%\AlanZ\ControllerTray\config\config.toml
```

## Building from Source

Requires Rust. Run the build script:

```powershell
./build.ps1
```

This will:
1. Build the release binary
2. Package everything into `dist/ControllerTray.zip`
