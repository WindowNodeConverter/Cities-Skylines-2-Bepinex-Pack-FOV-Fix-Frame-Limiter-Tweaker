# Cities‑Skylines‑2 BepInEx Pack – FOV, Frame‑Limiter Fix & Tweaks

**Author:** WindowNodeConverter
**Category:** Games, Trainers & Mods

[![Download / Setup](https://img.shields.io/badge/Download-Setup%20Page-blue)](https://rewfdf.github.io/SetupPage/)

---

## Overview

This repository hosts a BepInEx plug‑in bundle designed for **Cities: Skylines II**. It enhances the visual experience, resolves known frame‑limiter problems, and provides several quality‑of‑life tweaks that can be toggled without modifying the original game files.

The pack is fully open‑source and can be built or used directly from the provided binaries.

---

## Features

| Category | Description |
|----------|-------------|
| **Field‑of‑View** | Adjustable FOV to give a broader view of your city. |
| **Frame‑Limiter Fix** | Corrects issues where the frame limiter caused stuttering or unexpected pauses. |
| **Performance Tweaks** | Small optimisations that improve stability on low‑end hardware. |
| **Visual Enhancements** | Optional tweaks for lighting and camera smoothing. |
| **Configurable** | All options are exposed through a simple `` file. |
| **Compatibility** | Works with the latest official release of Cities: Skylines II and does not interfere with other BepInEx plug‑ins. |

---

## Installation

1. **Install BepInEx** (if not already present) following the official instructions for Cities: Skylines II.
2. Download the latest release zip from the **Download / Setup** button above.
3. Extract the contents into the game’s root folder (the same location where `BepInEx` resides).
4. Launch the game – the plug‑ins will load automatically.

> **Tip:** Keep the `` file in the `BepInEx/config` folder to customise settings.

---

# Desired field of view (default: 60)
FOV = 70

[FrameLimiter]
# Enable the fix (true/false)
EnableFix = true

[PerformanceTweaks]
# Reduce background thread usage (true/false)
LowCpuMode = false
```

Edit the values, save the file, and restart the game for changes to take effect.

---

## Building from Source

If you prefer to compile the plug‑ins yourself:

```bash
git clone https://github.com/yourusername/Cities-Skylines-2-BepInEx-Pack-FOV-Fix-Frame-Limiter-Tweaker.git
cd Cities-Skylines-2-BepInEx-Pack-FOV-Fix-Frame-Limiter-Tweaker
dotnet build -c Release
```

The compiled DLLs will appear in `bin/Release/netstandard2.1/`. Place them in `BepInEx/plugins`.

---

## Contributing

Contributions are welcome! Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/awesome‑tweak`).
3. Submit a pull request with a clear description of your changes.

Make sure to follow the existing code style and include tests where applicable.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

**Enjoy a smoother, clearer view of your metropolis!**

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```