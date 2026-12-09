# Dependencies and Package Notes

This document separates dependencies for the current native application from packages mentioned by the experimental ISO script.

## Native application dependencies

These are visible in `Source/Core/CMakeLists.txt`:

| Dependency | Current role | Status |
|---|---|---|
| C++17 compiler | Builds the application | Required |
| CMake | Generates the native build | Required |
| SDL2 | Window, renderer, and event handling | Required |
| SDL2_image | Wallpaper and image loading | Required |
| Dear ImGui | Desktop UI and widgets | Vendored source compiled by CMake |
| ImGui SDL2/SDL_Renderer2 backends | Connect ImGui to SDL | Vendored source compiled by CMake |
| ImGuiColorTextEdit | Text editor component | Vendored source compiled by CMake |
| NanoSVG | SVG parsing/rasterization experiments | Present in repository; integration should be reviewed |

Ubuntu development package starting point:

```bash
sudo apt install build-essential cmake libsdl2-dev libsdl2-image-dev
```

Package names can vary by distribution. This list is for compiling the desktop application, not for producing a complete Linux system.

## Present in the repository but not proven to be active dependencies

- **CEF:** a large Chromium Embedded Framework source/vendor tree exists under `ThirdParty/CEF`. The current CMake target does not link it. The browser UI currently contains placeholder content. Decide whether to integrate CEF, use another engine, or remove the unused vendor tree after checking licensing and intended use.
- **NanoSVG:** SVG-related source and vendor files exist. Confirm which parts are compiled and tested before describing SVG support as complete.
- **ImGuiColorTextEdit:** its source is included in the current CMake target; the extent of user-facing integration should be tested.

## Experimental live-image package list

`Scripts/build_iso.sh` writes a package list for an attempted Ubuntu Noble live image. It includes a Linux kernel package, systemd, sudo, Xorg, SDL runtime libraries, Mesa, D-Bus, NetworkManager, and fonts.

This list is **not an approved KapilOS distribution manifest**. It has not been validated as a complete, secure, bootable runtime. Do not infer that every dependency needed for a real session, live boot, installer, or hardware support is present.

Before any future image is shared:
- establish the target base release and architecture;
- resolve exact package names and versions from that release;
- verify the live boot components and initramfs configuration;
- define user accounts, authentication, privileges, and session startup;
- review all packages and licenses;
- build and test in a disposable VM.

## Dependency maintenance

- Keep vendored libraries and their upstream licenses together.
- Record upstream project and version/commit for each vendored dependency.
- Prefer system packages where practical, but pin/document versions for reproducible builds.
- Remove unused third-party source only after confirming no code or future decision depends on it.
