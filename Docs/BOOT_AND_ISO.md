# Boot and ISO Status

## Current statement

**KapilOS is not currently a bootable operating system. No bootable KapilOS ISO has been verified or released.**

The current C++ program is a graphical desktop-shell application that runs after an existing Linux system has already booted. The host Linux system provides the kernel, initramfs, userspace, drivers, filesystem, and session environment.

## There are two different startup paths

### 1. Current native application path

```text
Existing Linux system boots
        |
User starts the KapilOS executable
        |
main.cpp
        |
Graphics::Initialize()
        |
SDL2 + SDL2_image + Dear ImGui
        |
Graphics::Run()
        |
UIManager draws the desktop shell
```

This is the current development target.

### 2. Desired future live-image path

```text
Firmware (UEFI / BIOS)
        |
Bootloader
        |
Linux kernel + initramfs
        |
Live root filesystem
        |
Init / system services
        |
User session
        |
KapilOS desktop session
```

This is a future architecture sketch, not an implemented or validated pipeline. Each stage needs configuration, integration, and tests.

## What the repository currently contains

### `Source/Boot/BootManager.cpp`

This file prints simulated messages about initializing a boot manager and loading a kernel. It does not load a kernel, interact with firmware, configure a bootloader, create an initramfs, or start userspace. It is not part of the current `KapilOS` CMake executable.

### `Scripts/build_iso.sh`

This is an experimental attempt to create an Ubuntu Noble live image using live-build. It:
- expects a previously built KapilOS executable;
- writes a live-build configuration and package list;
- copies the executable and assets into the image configuration;
- creates a live user and configures automatic graphical startup;
- invokes live-build and copies an output ISO if one is found.

The script has not been tested end-to-end in a clean environment. A generated `.iso` file is not proof that firmware can boot it or that the graphical session will start. The script's success banner has been changed to make this limitation explicit.

**Do not install or distribute an image from this script.** Its current hook removes the live user's password and grants sudo access. That is a development shortcut, not an acceptable security design for a public image.

## What must be solved before an image can be called bootable

1. Select a supported base distribution and exact release.
2. Define the target architecture and firmware modes (UEFI, and legacy BIOS only if needed).
3. Verify the live-build toolchain and package sources for that base release.
4. Include and validate the kernel, initramfs, bootloader, live root filesystem, and live-boot integration.
5. Ensure the KapilOS executable and all runtime libraries/assets are installed in stable paths.
6. Define safe account creation, authentication, permissions, and session startup.
7. Handle graphical-session failure and return to a login prompt/display manager.
8. Build from a clean, reproducible environment and retain logs, package manifest, and checksums.
9. Boot the image in QEMU/another VM and test keyboard, mouse, display, networking, shutdown, and reboot.
10. Record results and known limitations before attempting physical hardware.

A live image is not automatically an installer. Disk installation, partitioning, bootloader installation, upgrades, and recovery are separate projects.

## Recommended next decision

For the current project, the most practical route is to reuse an existing Linux distribution and make KapilOS a normal desktop session. Do not write a kernel or custom bootloader just to launch a custom desktop shell.

Choose the base distribution and session model only after the native desktop application has a reliable build and smoke-test record.

## References

- [Ubuntu image-build process](https://ubuntu.com/project/docs/processes/image-builds/)
- [Ubuntu live-boot documentation](https://manpages.ubuntu.com/manpages/noble/man7/live-boot.7.html)
- [Ubuntu live-build package information](https://packages.ubuntu.com/noble/live-build)

These references explain parts of the image-building ecosystem; they do not validate this repository's script.
