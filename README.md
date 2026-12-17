# ESP-GenUI for the Arduino IDE

The [ESP-GenUI](https://espgenui.com) designer inside the **Arduino IDE 2**.
Design your ESP32's screen, web page and phone app, and **Save** writes the
generated sketch straight into the sketch you have open. The IDE's own Verify,
Upload and Serial Monitor do the rest.

This repository only hosts the releases. The Arduino IDE has no extension
marketplace, so the extension is installed by hand.

**[Download espgenui.vsix (latest)](https://github.com/g9six/espgenui-arduino-ide/releases/latest/download/espgenui.vsix)**

## Install

Full steps for macOS, Windows and Linux: **[espgenui.com/arduino-ide](https://espgenui.com/arduino-ide)**

In short:
1. Quit the Arduino IDE.
2. Put `espgenui.vsix` in the `plugins` folder, making the folder if needed:
   - macOS / Linux: `~/.arduinoIDE/plugins/`
   - Windows: `%USERPROFILE%\.arduinoIDE\plugins\`
3. Start the IDE, open the command palette (⇧⌘P / Ctrl+Shift+P) and run
   **ESP-GenUI: Open Designer**.

## Supported versions

- **Arduino IDE 2.3.5 or later** (tested on 2.3.11).
- 2.3.4 and earlier, and the classic 1.8.x IDE, can't load it.
- It needs the esp32 boards package 3.3.x and an ESP-GenUI account (the free
  plan works).

VS Code users: install it from the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=g9six.espgenui)
instead.

## Support

Questions and problems: [espgenui.com/contact](https://espgenui.com/contact).

Copyright © 2026 G9Six, LLC. All rights reserved. See [LICENSE.md](LICENSE.md).
