# KapilOS

> An experimental C++ desktop-shell project built on Linux — **not a complete operating system and not currently bootable as a standalone OS**.

KapilOS is a learning and development project exploring what it takes to build a branded desktop environment. The current work is focused on a graphical shell prototype: desktop UI, panels, reusable widgets, application windows, assets, and the code that draws them.

The project is still at an exploratory stage. There is no verified bootable KapilOS image, installer, or complete operating-system stack yet.

---

## Project status

<details>
<summary><strong>Current status: early desktop prototype</strong></summary>

- The main C++ application is structured around SDL2, SDL2_image, and Dear ImGui.
- The UI code includes a desktop, top bar, sidebar, dock, widgets, and application-window scaffolding.
- CMake defines a native desktop application target named `KapilOS`.
- Some application areas are placeholders or incomplete (for example, the browser UI currently shows a placeholder state).
- A separate `Source/Boot/BootManager.cpp` file prints simulated boot messages; it does not boot a kernel.
- `Scripts/build_iso.sh` is an experimental image-building attempt. It has not been verified end-to-end and must not be treated as a working ISO builder.
- No standalone bootable ISO or installation workflow is currently released or validated.

</details>

**Please do not use this repository as an installable operating system.** It is not ready for installation on a PC or for replacing an existing operating system.
<h4> Preview of KapilOS </h4>
<img width="1295" height="752" alt="image" src="https://github.com/user-attachments/assets/6a9ed69b-26f9-4355-892b-ce592ad1a1b4" />

## What KapilOS is — and is not

| It is | It is not (yet) |
|---|---|
| A C++ desktop-shell prototype | A complete operating system |
| A graphical application designed to run on Linux | Its own kernel |
| An experiment in desktop UI architecture | A verified bootloader or initramfs |
| A place to explore system integration and packaging | A bootable or installable ISO |
| A work in progress | Production-ready software |

KapilOS currently relies on an existing Linux environment for the kernel, drivers, process management, filesystems, and hardware support. The long-term idea is to launch the KapilOS shell as a desktop session on a Linux base rather than writing a kernel from scratch.

## Current technology

- **C++17** — application and UI code
- **SDL2 / SDL2_image** — window, rendering, and image loading
- **Dear ImGui (docking branch)** — immediate-mode UI
- **ImGuiColorTextEdit** — bundled text-editor component
- **NanoSVG** — SVG-related experiments and helper code
- **CMake** — native application build configuration
- **Ubuntu / WSL** — development environment described by the project configuration

The repository also contains a vendored CEF tree. Its presence does not mean the browser application is integrated or working; the current CMake target does not link the CEF distribution.

## What exists in the codebase

- SDL window and renderer initialization
- ImGui context and frame loop
- Desktop, top bar, sidebar, and dock UI modules
- Theme and responsive-layout foundations
- Asset-path helpers and wallpaper/icon assets
- Application-manager and application-window scaffolding
- Early file explorer, settings, terminal, calculator, code-editor, and browser UI modules

These are implementation areas, not a claim that every feature is complete or production-ready. See [the current status](Docs/PROJECT_STATUS.md) for what has and has not been verified.

## Repository layout

```text
KapilOS/
├── Apps/                 # Small project utilities
├── Assets/               # Wallpapers and icon assets
├── Docs/                 # Architecture, status, plans, and guides
├── Scripts/              # Development and experimental build scripts
├── Source/
│   ├── Applications/     # Desktop application modules
│   ├── ApplicationManager/
│   ├── AssetManager/
│   ├── Boot/              # Early boot-message experiment (not a bootloader)
│   ├── Core/              # CMake target and core helpers
│   ├── Graphics/          # SDL graphics lifecycle
│   └── UI/                # Desktop shell and reusable UI
└── ThirdParty/            # Vendored dependencies and experiments
```

## Build the desktop prototype

This builds the **native graphical application only**. It does not build an operating system or an ISO.

### Requirements

On an Ubuntu-based development machine, install the basic build tools and SDL development packages:

```bash
sudo apt update
sudo apt install -y build-essential cmake libsdl2-dev libsdl2-image-dev
```

### Configure and compile

Run these commands from the repository root:

```bash
cmake -S Source/Core -B Build/Core
cmake --build Build/Core --parallel
```

### Run

The current asset helper uses paths relative to the build directory, so launch from `Build/Core`:

```bash
cd Build/Core
./KapilOS
```

A working graphical display session is required. Build and runtime success can vary with the host environment and dependencies. These commands are the intended development path, not a claim that every machine has been tested.

For more detail, see [Build and Testing](Docs/BUILD_AND_TESTING.md).

## Where development should go next

The next work should reduce uncertainty before adding more features:

1. **Make the desktop app reproducibly build and run** on a documented Linux host.
2. **Clean the repository** by removing tracked generated build output and clarifying vendored dependencies.
3. **Stabilize the shell**: input handling, resizing, resource cleanup, and application lifecycle.
4. **Decide the browser direction**: integrate CEF properly, choose another embedded engine, or keep the browser module as a placeholder.
5. **Define the Linux integration model**: session startup, display manager, user session, system services, and permissions.
6. **Only then design and validate a live image** in a VM, followed by hardware testing.

The [roadmap](Docs/ROADMAP.md) turns these into staged tasks. The [boot and ISO notes](Docs/BOOT_AND_ISO.md) explain why the current image script is not proof of a bootable release.

## Documentation

- [Project status](Docs/PROJECT_STATUS.md)
- [Architecture](Docs/ARCHITECTURE.md)
- [Roadmap and next steps](Docs/ROADMAP.md)
- [Build and testing](Docs/BUILD_AND_TESTING.md)
- [Boot and ISO status](Docs/BOOT_AND_ISO.md)
- [Developer guide](Docs/DEVELOPER_GUIDE.md)
- [File structure](Docs/FILE_STRUCTURE.md)
- [Packages and dependencies](Docs/Packages.md)
- [Components](Docs/Components.md)
- [Branding](Docs/Branding.md)
- [Changelog](Docs/CHANGELOG.md)

## Project principle

Build the desktop experience first, prove it works as a Linux application, then decide how to package and launch it as a session. Do not confuse a graphical shell prototype, a live image build attempt, and a complete operating system.

---

**Status:** experimental / in development  
**Bootable KapilOS ISO:** not available or verified  
**Installation:** not supported
