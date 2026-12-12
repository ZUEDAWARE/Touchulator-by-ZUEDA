# Touchulator

![Window_Preview](https://github.com/ZUEDAWARE/Touchulator-by-ZUEDA/blob/main/Touchulator_Preview_Window.png?raw=true)

Turn your laptop touchpad into a touchscreen for drawing.

Touchulator maps what you do on a precision touchpad into real Windows touch input, so art programs that support touch or pen-style input can be used with the touchpad as a small drawing surface. No drivers, no installer: a single `.exe` with a glassy little window and a big button.

Made by **ZUEDAWARE**. Free software, share it around!

## Features

![Gestures_Preview](https://github.com/ZUEDAWARE/Touchulator-by-ZUEDA/blob/main/Touch_Input_Demo.gif)

- One-click touch mode: press the big button and the touchpad acts as a touchscreen. Press it again to turn it off.
- Block Windows gestures: while touch mode is on, the three and four finger swipes and taps are paused so they do not interrupt your drawing. Your own settings are saved first and put back when you turn touch mode off or close the program. If the program is ever closed abruptly, they are restored on the next start.
- Themes: a built-in theme editor with colors, patterns, icon shapes, button shapes and optional custom background images. Right-click a theme for more options.
- Languages: English, Spanish, and something else...

## Requirements

- Windows 10 or 11
- A laptop with a precision touchpad

## Download and run

Grab `Touchulator.exe` in the releases and run it. On first launch it creates these folders next to the `.exe`:

| Folder | Purpose |
|---|---|
| `Themes\` | One folder per theme |
| `Icons\` | Shapes shown on both sides of the status text |
| `Patterns\` | Decorations laid over the window background |

## Build from source

You need Python 3 for Windows.

```bat
build.bat
```

This installs PyInstaller and Pillow, then produces `dist\Touchulator.exe`.

To run without building:

```bat
py -m pip install pillow
py touchpad_gui.py
```

## Customizing

Drop your own PNG files into `Icons\` and `Patterns\` and they show up in the theme editor. See [CUSTOMIZING.txt](CUSTOMIZING.txt) for image sizes, transparency, and the `_color` naming trick for keeping your own colors.

## Languages

Use the **ENG** and **ESP** buttons at the bottom right of the window.

There is also another hidden language...

## Project layout

| File | What it does |
|---|---|
| `touchpad_gui.py` | Main window, About, Themes and the theme editor |
| `touchpad_touch.py` | Reads the touchpad and injects touch input |
| `gestures.py` | Pauses and restores Windows touchpad gestures |
| `themes.py` | Theme presets, saving and loading, settings |
| `zstyle.py` | Glassy buttons, slanted type, backgrounds and icons |
| `i18n.py` | All interface text |

## Credits

- Font: Orbitron by Matt McInerney, SIL Open Font License 1.1. See [FONT_CREDITS.txt](FONT_CREDITS.txt).
- PayPal glyph from Simple Icons (CC0). PayPal is a trademark of PayPal, Inc.

## Support

If Touchulator helped you make something nice, you can say thanks to us at [paypal.me/ZUEDA](https://paypal.me/ZUEDA).

## Disclaimer

This small program is harmless and only maps touchpad input to touch input. It is not responsible for damage caused during its use, accidental touch input outside compatible art software, or the sudden urge to create masterpieces at 3 AM.
