# KapilOS Project Status

Last reviewed: 2026-12-09

This document is the source of truth for the project's maturity. It separates code that exists from work that is only planned or attempted.

## Overall status

**Early desktop-shell prototype. Not a complete OS. Not ready to boot as a standalone system.**

KapilOS currently contains a C++ graphical application built around SDL2, SDL2_image, and Dear ImGui. It is intended to run inside an existing Linux environment. The repository does not contain a custom Linux kernel or a verified end-to-end boot chain.

## Verified from repository structure and source

| Area | What is present | What this does not prove |
|---|---|---|
| Native application | CMake target `KapilOS` in `Source/Core/CMakeLists.txt` | A successful build on every host |
| Graphics | SDL initialization, window/renderer setup, ImGui frame loop | Robust graphics-driver compatibility |
| Desktop UI | Desktop, top bar, sidebar, dock, widgets and UI manager modules | Complete desktop-session behaviour |
| Assets | Wallpaper and icon files; path helpers | A complete, relocatable resource system |
| Applications | File explorer, settings, terminal, calculator, code-editor and browser modules | Every app is fully functional |
| Boot experiment | A console program that prints simulated startup messages | Kernel loading, bootloader execution, or real system startup |
| ISO experiment | A script that assembles a live-build configuration | A successful, bootable, installable, or safe ISO |

## Explicitly not completed or verified

- No KapilOS-owned kernel.
- No validated bootloader-to-kernel-to-userspace sequence.
- No verified initramfs/root-filesystem startup for a KapilOS release.
- No verified login/session manager configuration for a dedicated KapilOS desktop session.
- No installer or disk-installation workflow.
- No bootable ISO release.
- No persistence, upgrade, recovery, or release-signing process.
- No systematic VM or physical-hardware compatibility results.
- No security review of the experimental live-image hook.

## Important implementation notes

### The main executable is a desktop application

`Source/Core/CMakeLists.txt` defines the `KapilOS` executable from the core, graphics, UI, and application sources. It links SDL2 and SDL2_image. It does not compile `Source/Boot/BootManager.cpp` as part of this target.

### The current BootManager is a simulation

`Source/Boot/BootManager.cpp` prints progress messages such as initializing a boot manager and loading a kernel. It does not interact with firmware, GRUB, a kernel image, initramfs, or a root filesystem. Treat it as a learning/demo program only.

### The ISO script is experimental

`Scripts/build_iso.sh` attempts to assemble an Ubuntu Noble live image, copy the desktop executable and assets into it, and configure an automatic graphical launch. The script has not been validated end-to-end. Its existence, package list, or success message must not be interpreted as evidence of a bootable KapilOS image.

The script also configures an autologin user and removes that user's password inside the image. This is unsuitable for distribution without a deliberate security design and review. Do not install or distribute an image produced by this experiment.

### Some application modules are placeholders

For example, `BrowserApp.cpp` currently draws a browser-shaped UI with a placeholder message, while `BrowserEngine.cpp` is empty in the current tree. A vendored CEF directory exists, but the current CMake target does not link it.

## What should be considered "done"

A milestone should only be marked complete when there is reproducible evidence:

- **Buildable:** clean configure and compile from documented commands on a clean host.
- **Runnable:** application launches, renders, handles input, and exits cleanly.
- **Usable shell:** core navigation and application lifecycle work without crashes.
- **Linux session:** a documented user session can start KapilOS and recover to a login/session manager on failure.
- **Live image:** image boots in a VM, starts the expected session, and passes basic smoke tests.
- **Hardware test:** tested on named hardware with results recorded.
- **Installable:** installer, partitioning, bootloader installation, first boot, and recovery are tested. This is a much later milestone.

## Next decision

Do not start by writing a kernel. First make the current desktop application reliable. Then choose one explicit direction:

1. **Linux-based desktop environment (recommended near-term):** use an existing distribution/kernel/userspace and integrate KapilOS as a session.
2. **Custom Linux distribution:** own package selection, image configuration, defaults, updates, and release testing while reusing the Linux kernel and existing system components.
3. **Kernel/OS from scratch:** a separate, much larger educational project requiring boot protocol, memory management, interrupts, drivers, scheduler, filesystem, userspace, and hardware support.

These directions have very different scopes. The current code is closest to option 1.
