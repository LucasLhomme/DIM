# 🦀 DIM — Disney Infinity Modding

> **Central umbrella repository uniting all public Disney Infinity 3.0 (PC) modding projects, tools, and extensions created and maintained by [Lucas Lhomme (Crabe)](https://github.com/LucasLhomme).**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Submodules](https://img.shields.io/badge/Git-Submodules-orange.svg)](#project-structure)
[![Platform](https://img.shields.io/badge/Platform-Disney%20Infinity%203.0%20(PC)-purple.svg)](https://github.com/LucasLhomme/DIM)

---

## 📂 Project Structure

All public projects are organized by role and responsibility:

```text
DIM/
├── core/
│   └── CrabeLoader/                    # C++/Octane Engine modloader for DI 3.0
├── multiplayer/
│   └── DisneyInfinity-SplitScreenMods/ # 2-player local split-screen mod (PC)
├── tools/
│   └── DisneyInfinityCreator/          # Modding SDK, asset generator & build tools
└── mods/
    ├── CrabeMenu/                      # In-game overlay menu loaded via CrabeLoader
    ├── DisneyInfinityPortal/           # Physical portal emulator & figure progression
    └── DisneyInfinityComplete/         # Content, character & skill tree unlocker
```

---

## 📦 Included Submodules

| Category | Repository | Description |
| :--- | :--- | :--- |
| **Core** | [`core/CrabeLoader`](https://github.com/LucasLhomme/CrabeLoader) | Open-source C++ modloader leveraging the Octane Engine to dynamically load custom code, hooks, and mods. |
| **Multiplayer** | [`multiplayer/DisneyInfinity-SplitScreenMods`](https://github.com/LucasLhomme/DisneyInfinity-SplitScreenMods) | Enables 2-player split-screen gameplay on Disney Infinity 3.0 (PC). |
| **Tools** | [`tools/DisneyInfinityCreator`](https://github.com/LucasLhomme/DisneyInfinityCreator) | Automation scripts, packaging utilities, and development toolchain for creating mods. |
| **Mods** | [`mods/CrabeMenu`](https://github.com/LucasLhomme/CrabeMenu) | Real-time in-game overlay menu to toggle mods, tweaks, and dev features. |
| **Mods** | [`mods/DisneyInfinityPortal`](https://github.com/LucasLhomme/DisneyInfinityPortal) | Software emulation and state tracking for the physical Disney Infinity Portal and character figures. |
| **Mods** | [`mods/DisneyInfinityComplete`](https://github.com/LucasLhomme/DisneyInfinityComplete) | Mod unlocking all characters, costumes, items, and skill trees. |

---

## 🚀 Getting Started

### 1. Clone the Hub with All Submodules

To clone this umbrella repository along with all nested projects and their full sources:

```bash
git clone --recurse-submodules https://github.com/LucasLhomme/DIM.git
cd DIM
```

*(If you already cloned without `--recurse-submodules`, initialize them with `git submodule update --init --recursive`)*.

### 2. Fast-Forward All Submodules to Latest `main`

Every submodule tracks its own remote `main` branch. To fetch and fast-forward all submodules to their latest commit:

```bash
git submodule update --remote --merge
```

### 3. Working Inside a Submodule

Each subdirectory is a complete standalone Git repository:

```bash
cd core/CrabeLoader
git checkout main
# You are now on the working branch of CrabeLoader
```

---

## 🔄 Automated Submodule Sync

This repository includes a scheduled [GitHub Action](.github/workflows/update-submodules.yml) running daily (and dispatchable manually) that checks upstream changes on each submodule's `main` branch and commits pointer updates automatically.

---

## 📜 License & Attribution

All projects hosted under this umbrella repository are **open-source** and freely usable under the **MIT License with mandatory attribution**.

> **Attribution Requirement:**  
> You are free to use, inspect, modify, and redistribute these projects, provided that you **retain explicit author credit to Lucas Lhomme (Crabe)** in your documentation, derivative works, and mod credits.

See the [`LICENSE`](LICENSE) file for the full legal text.
