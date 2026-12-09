# KapilOS Architecture

## 1. Current scope

KapilOS is an experimental C++ desktop-shell application intended to run on an existing Linux system. This document describes the current application architecture and the intended future integration points.

It does **not** describe a completed operating system. The repository does not currently implement its own kernel, bootloader, initramfs, userspace, or installer.

## 2. Current application layers

### Host Linux layer

The existing Linux installation provides:
- kernel and hardware drivers;
- process and memory management;
- filesystem and networking;
- init and system services;
- graphical session and permissions.

KapilOS currently runs as an application inside this environment.

### KapilOS native application

The CMake target in `Source/Core/CMakeLists.txt` builds a C++17 executable named `KapilOS`. It compiles the core, graphics, UI, application modules, and selected vendored ImGui sources. It links SDL2 and SDL2_image.

### Graphics layer

`Source/Graphics/Graphics.cpp` owns the SDL window and renderer lifecycle, initializes ImGui and its SDL backends, runs the event/render loop, and performs shutdown.

### UI layer

`Source/UI/` contains:
- Desktop
- TopBar
- Sidebar
- Dock
- UIManager
- Panels and widgets
- LayoutManager
- ThemeManager
- IconManager
- Window UI

UIManager coordinates the persistent desktop interface and application drawing.

### Application layer

`Source/ApplicationManager/` coordinates desktop application modules under `Source/Applications/`. The presence of a module does not mean its functionality is complete; see [Components](Components.md).

### Asset layer

`Source/AssetManager/` centralizes basic asset-path construction and texture loading. Current paths are relative to the process working directory. This is a known limitation to remove before packaging.

## 3. Current runtime flow

```text
Source/Core/main.cpp
        |
Graphics::Initialize()
        |
SDL2 / SDL2_image / ImGui initialization
        |
Graphics::Run()
        |
SDL event polling
        |
ImGui frame creation
        |
UIManager::Draw()
        |
Desktop / TopBar / Sidebar / Dock / Widgets / Applications
        |
ImGui render + SDL_RenderPresent
        |
Graphics::Shutdown()
```

The expected current launch directory is `Build/Core`, because AssetManager currently resolves wallpaper and icon paths relative to that directory. See [Build and Testing](BUILD_AND_TESTING.md).

## 4. Boot-related code is separate

`Source/Boot/BootManager.cpp` is a console demonstration that prints simulated startup messages. It is not included in the current `KapilOS` CMake target and does not participate in the host Linux boot process.

The experimental live-image script is separate from the native application build. See [Boot and ISO Status](BOOT_AND_ISO.md).

## 5. Responsibility boundaries

| Module | Owns |
|---|---|
| Graphics | SDL window/renderer, event loop, ImGui lifecycle |
| UIManager | Composition and drawing order of the desktop shell |
| AssetManager | Asset path and loading entry points |
| LayoutManager | Shared responsive measurements |
| ThemeManager | Shared visual styling |
| ApplicationManager | Application instances and lifecycle |
| Application modules | App-specific state, UI, and behaviour |

Keep SDL lifecycle out of application modules. Keep theme and layout decisions centralized. Avoid scattering resource paths throughout the UI.

## 6. Future Linux session integration

If KapilOS becomes a desktop session, the system boundary should look like:

```text
Existing Linux distribution
  ├── Linux kernel and drivers
  ├── init and system services
  ├── login/display manager
  ├── user account and permissions
  └── KapilOS session
        └── KapilOS graphical application
```

The session entry, display-server choice, user permissions, startup, exit, and crash recovery are not yet implemented or validated.

## 7. Design principles

- Prefer mature system components for kernel, drivers, services, and packaging.
- Keep the custom work focused on the desktop experience.
- Make UI layout responsive and centralized.
- Keep application modules independently understandable.
- Make asset paths independent of the current working directory.
- Record tests before calling features complete.
- Do not let an experimental ISO script imply operating-system readiness.
