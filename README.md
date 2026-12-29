<div align="center">

# zed-setup

**A clean, fast [Zed](https://zed.dev) environment for C development**

![Editor](https://img.shields.io/badge/editor-Zed-0b2b26?style=flat-square)
![Language](https://img.shields.io/badge/language-C23-235347?style=flat-square)
![Build](https://img.shields.io/badge/build-CMake%20%2B%20Ninja-4fcf8e?style=flat-square)
![Theme](https://img.shields.io/badge/theme-Deep%20Forest-8eb69b?style=flat-square)

[Features](#-features) · [Requirements](#-requirements) · [Install](#-installation) · [Usage](#-usage) · [Theme](#-deep-forest)

</div>

---

## ✨ Features

- **One-step builds:** configure, compile and run from a single task.
- **Quiet output:** see your program, with build logs only on failure.
- **Smart editing:** clangd, clang-tidy and format on save (Google style fallback).
- **Privacy minded:** telemetry and edit prediction data collection turned off.
- **Custom theme:** a calm, dark green palette.

## 📦 Requirements

| Tool | Windows | Linux |
|---|---|---|
| C compiler | MSYS2 UCRT64 GCC | GCC or Clang |
| Build tools | CMake, Ninja | CMake, Ninja |
| Shell for tasks | PowerShell 7 | `sh` |
| Font | Cascadia Code | Cascadia Code |

CMake must be 3.21 or newer for C23. All tools need to be on your `PATH`.

## 🚀 Installation

> [!IMPORTANT]
> Back up your existing Zed files before copying these over them.

| File | Windows | Linux |
|---|---|---|
| `settings.json` | `%APPDATA%\Zed\` | `~/.config/zed/` |
| `tasks.json` | `%APPDATA%\Zed\` | `~/.config/zed/` |
| `themes/*.json` | `%APPDATA%\Zed\themes\` | `~/.config/zed/themes/` |

**Linux users:** in `tasks.json`, comment out the Windows tasks and uncomment the Linux ones. In `settings.json`, remove the terminal `shell` line to use your own shell.

## 🛠 Usage

Open your project folder in Zed, open the command palette and run `task: spawn`.

| Task | What it does |
|---|---|
| **CMake: Generate file** | Creates a starter `CMakeLists.txt` if none exists |
| **CMake: build and run** | Builds into `build/` and runs the program |
| **CMake: build clean** | Deletes `build/` and rebuilds from scratch |

After generating the file, uncomment the target and add your sources:

```cmake
add_executable(app src/main.c)
```

Keep the target name `app`, as the run task looks for it.

## 🌲 Deep Forest

| Role | Colour |
|---|---|
| Background | `#031314` |
| Keywords | `#4fcf8e` |
| Functions | `#6fb3d9` |
| Strings | `#a9cc85` |
| Numbers | `#e3a187` |

## 🗂 Structure

```text
zed-setup/
├── README.md
├── settings.json
├── tasks.json
└── themes/
    └── deep-forest.json
```

## 🧪 Status

Developed on Windows. Linux support is included but **not yet tested**.
