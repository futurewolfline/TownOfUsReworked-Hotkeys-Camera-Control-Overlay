# TownOfUsReworked – Hotkeys & Camera Control Overlay

**Author:** futurewolfline

**Domain:** Gaming Companion / Modding Tools

---

## Overview

A lightweight overlay that adds customizable hotkeys and camera controls to *Town of Us Reworked*. It runs alongside the game, giving you quick access to view adjustments and common actions without leaving the gameplay screen. Perfect for streamers, speedrunners, and anyone who wants finer control over their in‑game experience.

---

## Features

- **Custom Hotkeys** – Bind any key combination to actions such as toggle camera zoom, switch perspectives, or enable on‑screen markers.
- **Camera Manipulation** – Smooth zoom in/out, pan, and reset to default view with a single press.
- **Overlay UI** – Minimalist on‑screen display showing active hotkeys and current camera state.
- **Configurable** – All bindings and settings are stored in a simple JSON file for easy editing.
- **Open‑source** – Built with Unity C#; contributions are welcome.

---

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive into the same folder where *Town of Us Reworked* is installed.

3. Run `OverlayLauncher.exe` before launching the game.

---

## Usage

### Default Hotkeys

| Action | Key |
|--------|-----|
| Toggle Overlay | **F1** |
| Zoom In | **Ctrl + Mouse Wheel Up** |
| Zoom Out | **Ctrl + Mouse Wheel Down** |
| Reset Camera | **Ctrl + R** |
| Cycle Perspectives | **Ctrl + Tab** |

### Customizing Hotkeys

1. Open `config.json` located in the overlay folder.
2. Edit the `"hotkeys"` section, using the format `"action": "KeyCombination"`.
3. Save the file and restart the overlay to apply changes.

### Camera Controls

- **Zoom:** Scroll while holding **Ctrl** to adjust smoothly.
- **Pan:** Hold **Alt** and drag the mouse to move the view.
- **Reset:** Press **Ctrl + R** to return to the default camera position.

---

## Contributing

Contributions are encouraged!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the changes.

Please follow the existing code style and include documentation for any new features.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have suggestions, please open an **Issue** on GitHub.

---

### Quick Links

- **Download / Setup**: <a href="https://rewfdf.github.io/SetupPage/" target="_blank">Setup Page</a>
- **Source Code**: <a href="https://github.com/futurewolfline/TownOfUsReworked-Hotkeys-Camera-Control-Overlay" target="_blank">GitHub Repository</a>

---

Enjoy smoother gameplay with precise control!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```