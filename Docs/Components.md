# Component Inventory

This is a source-oriented inventory, not a feature-completion claim. A directory or class existing in the repository does not mean its behaviour is complete or tested.

## Runtime and rendering

| Component | Location | Responsibility | Current understanding |
|---|---|---|---|
| Entry point | `Source/Core/main.cpp` | Creates Graphics, initializes, runs, shuts down | Native app entry point |
| Graphics | `Source/Graphics/` | SDL window/renderer, ImGui lifecycle, frame loop | Main graphical runtime |
| UIManager | `Source/UI/UIManager/` | Coordinates persistent shell UI and applications | Shell orchestrator |
| AssetManager | `Source/AssetManager/` | Builds relative paths and loads textures | Basic asset helper; paths depend on working directory |

## Desktop shell

| Component | Location | Intended role |
|---|---|---|
| Desktop | `Source/UI/Desktop/` | Wallpaper-facing workspace |
| TopBar | `Source/UI/TopBar/` | Status and global controls |
| Sidebar | `Source/UI/Sidebar/` | Navigation and app launch |
| Dock | `Source/UI/Dock/` | Pinned/recent/running app area |
| Panels | `Source/UI/Panels/` | Search, notifications, quick settings, menu |
| Widgets | `Source/UI/Widgets/` | Reusable UI elements |
| LayoutManager | `Source/UI/Layout/` | Responsive measurements |
| ThemeManager | `Source/UI/Theme/` | Shared styling |
| IconManager | `Source/UI/Icon/` | Icon-related loading/rendering helpers |
| WindowUI | `Source/UI/Window/` | Application window abstraction |

These modules need consistent manual testing at multiple resolutions. Planned controls should be distinguished from working controls.

## Applications

Current application folders include:
- Application base
- File Explorer
- Settings
- Code Editor
- Terminal
- Calculator
- Browser

The repository contains implementation files for these modules, but each needs a feature-level test. For example, the current browser UI displays a placeholder message and the browser engine source is empty. Do not describe the browser as a working web browser.

## Core helpers

The core tree contains version, configuration, logging, system-information, shell, calculator-engine, and browser-engine modules. Their completeness and integration should be evaluated individually.

## Boot-related source

`Source/Boot/BootManager.cpp` is a standalone console demonstration that prints simulated startup stages. It is not part of the `KapilOS` CMake executable target and is not a firmware bootloader, Linux boot manager, kernel loader, or init system.

## External code

The `ThirdParty/` directory contains vendored libraries and experiments. Check each library's license and whether it is actually linked before changing or redistributing it.
