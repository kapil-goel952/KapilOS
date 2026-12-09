# KapilOS Project Manifest

## Project identity

KapilOS is an experimental C++ desktop-shell project intended to run on top of an existing Linux system. It is not a kernel project and is not currently a complete or bootable operating system.

The near-term goal is to make the graphical shell reliable and understandable, then decide how it should integrate with a Linux desktop session.

## Scope

### Current scope
- SDL2-based window and renderer lifecycle.
- Dear ImGui desktop UI.
- Desktop, top bar, sidebar, dock, widgets, and application-window scaffolding.
- Theme, layout, and asset-management foundations.
- Experiments with desktop applications and SVG assets.

### Outside current scope
- Writing a kernel.
- Replacing Linux drivers, process management, memory management, or filesystems.
- A verified bootloader or boot chain.
- A tested installer or standalone ISO release.
- Production security, update, recovery, and hardware-support guarantees.

## Technology

- C++17
- SDL2 and SDL2_image
- Dear ImGui (docking branch)
- ImGuiColorTextEdit
- NanoSVG-related code
- CMake
- Ubuntu/WSL development environment (as currently described in repository configuration)

A CEF source tree is present under `ThirdParty/CEF`, but the current CMake target does not link it. Its presence should not be described as a functioning browser integration.

## Architecture

The native application flow is currently:

`main.cpp` → `Graphics::Initialize()` → SDL/ImGui setup → `Graphics::Run()` → `UIManager::Draw()` → desktop UI and application modules → SDL renderer.

The graphics module owns SDL window/renderer lifecycle. UIManager coordinates the persistent shell UI. AssetManager provides asset paths. LayoutManager and ThemeManager provide layout and styling foundations. ApplicationManager coordinates application modules.

## Current development priority

1. Reproduce a clean native build on a documented Linux host.
2. Launch and exit the desktop app reliably.
3. Fix asset path assumptions and resource cleanup.
4. Complete and test core navigation and application lifecycle.
5. Decide which app modules are real implementations and which remain placeholders.
6. Integrate KapilOS as a normal Linux graphical session.
7. Only after those steps, design and test a live image.

## Release policy

Until the relevant tests exist, describe the project as an experimental desktop prototype. Do not claim that KapilOS boots, installs, supports hardware, or is ready for daily use.

See [PROJECT_STATUS.md](PROJECT_STATUS.md) for the detailed status and [ROADMAP.md](ROADMAP.md) for the staged plan.
