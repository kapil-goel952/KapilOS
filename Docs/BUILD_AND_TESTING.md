# Build and Testing Guide

This guide covers the native C++ desktop application only. It does not build a kernel, bootloader, live system, installer, or operating-system image.

## 1. Host requirements

The current CMake project expects:
- A C++17 compiler.
- CMake 3.10 or newer (as declared in the project).
- GNU Make or another supported CMake generator.
- SDL2 development headers and libraries.
- SDL2_image development headers and libraries.
- A graphical Linux session supported by SDL2 for runtime testing.

On Ubuntu, the likely starting point for the native dependencies is:

```bash
sudo apt update
sudo apt install -y build-essential cmake libsdl2-dev libsdl2-image-dev
```

This package list is derived from the current CMake target. It is not a complete package manifest for a future KapilOS Linux image.

## 2. Configure and compile

Run from the repository root:

```bash
cmake -S Source/Core -B Build/Core
cmake --build Build/Core --parallel
```

The configured executable target is named `KapilOS`. Build output should remain under `Build/`, not inside `Source/`.

If CMake cannot locate SDL2 or SDL2_image, check that the development packages are installed and that the host's CMake package metadata is available.

## 3. Launch the application

AssetManager currently constructs wallpaper and icon paths relative to the process working directory. The expected launch location is therefore the build directory:

```bash
cd Build/Core
./KapilOS
```

If the application opens but assets are missing, check the working directory and the relative paths returned by `Source/AssetManager/AssetManager.cpp`.

This path dependency is a known design limitation. A future change should resolve assets relative to an explicit application resource directory rather than relying on the current directory.

## 4. Manual smoke-test checklist

After a successful build, record the host and test each item:

- [ ] Application opens without an SDL initialization error.
- [ ] Main window and renderer are created.
- [ ] Wallpaper loads.
- [ ] Icons render where expected.
- [ ] Sidebar and dock controls respond.
- [ ] Each implemented application can open and close.
- [ ] Resizing does not break the layout.
- [ ] Missing assets fail visibly rather than crashing.
- [ ] Closing the window exits cleanly.
- [ ] Relaunching the application works.

Do not mark a test as passed unless it was actually run. Record failures, logs, OS release, compiler version, CMake version, SDL package versions, and screen resolution.

## 5. Current test limitations

- There is no automated test suite for the desktop UI in the current project tree.
- No CI workflow currently proves the native application builds.
- The documentation update does not claim a successful local build.
- A successful native application build does not prove that a live image boots.
- `Scripts/check_runtime.sh` is a diagnostic helper; it is not a complete test suite.

## 6. Build output and repository hygiene

Use `Build/` for local CMake output. Avoid generating build files under `Source/`.

The current repository contains generated CMake artifacts under `Source/UI/` (including a cache and generated make/build files). They should be reviewed and removed from version control after confirming no source files depend on them. Keep generated files out of future commits.

## 7. Troubleshooting

### CMake cannot find SDL2

Install the SDL2 development package for the host distribution, then remove the stale build directory and configure again:

```bash
rm -rf Build/Core
cmake -S Source/Core -B Build/Core
```

### The window opens but the wallpaper is missing

Launch from `Build/Core` as shown above. The current asset path helper uses a relative path that assumes this working directory.

### SDL cannot create a window

Confirm that a graphical session is available and that `DISPLAY` or `WAYLAND_DISPLAY` is set appropriately for the environment. In WSL, graphical application support must be configured separately.

### The build succeeds but an app is incomplete

Some application modules are scaffolding or placeholders. Consult [Components](Components.md) and [Project Status](PROJECT_STATUS.md) before treating an app as complete.
