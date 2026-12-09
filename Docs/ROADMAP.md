# KapilOS Roadmap

Last reviewed: 2026-12-09

This roadmap is deliberately staged. The current deliverable is a native desktop-shell prototype, not a complete operating system. Do not begin ISO work until the desktop application is reproducible and the Linux integration direction is chosen.

## Guiding decision

**Recommended direction:** build KapilOS as a desktop environment/session on top of an existing Linux distribution. Reuse its kernel, drivers, init system, display stack, package manager, and security updates. Concentrate custom work on the desktop shell and the experience.

Writing a kernel from scratch is not required to create a distinct Linux-based desktop environment.

## Phase 0 — Establish a trustworthy baseline

**Goal:** know exactly what currently builds and runs.

- [ ] Choose and document one supported development host (Ubuntu release and architecture).
- [ ] Install and document the exact SDL2, SDL2_image, CMake, and compiler dependencies.
- [ ] Perform a clean configure and build in a fresh `Build/` directory.
- [ ] Record compiler, CMake, SDL versions, build command, and result.
- [ ] Launch the executable from the expected working directory.
- [ ] Confirm wallpaper and icon assets load.
- [ ] Test resize, close, repeated launch, and clean shutdown.
- [ ] Capture a baseline screenshot and add a short test record.
- [ ] Keep generated CMake output out of source folders and Git.

**Exit criteria:** a new checkout can be built and launched using only the documented instructions, with the result recorded.

## Phase 1 — Stabilize the desktop shell

**Goal:** turn the current UI into a dependable Linux application.

- [ ] Fix partial-initialization cleanup in `Graphics::Initialize()` and shutdown paths.
- [ ] Report SDL and SDL_image errors with useful diagnostics.
- [ ] Make asset paths independent of the current working directory.
- [ ] Centralize texture ownership and avoid duplicate resource loads.
- [ ] Verify UI layout at 1366×768, 1920×1080, and a small window size.
- [ ] Verify keyboard, mouse, focus, and window-close behaviour.
- [ ] Define clear application open/close/minimize/focus behaviour.
- [ ] Make navigation actions work consistently from the sidebar and dock.
- [ ] Add basic tests for non-UI logic where practical.

**Exit criteria:** the shell can run for an extended session without obvious crashes, broken navigation, or missing core assets.

## Phase 2 — Make the applications honest and useful

**Goal:** finish a small number of useful apps instead of adding many placeholders.

Suggested order:
1. Settings: persist a small set of real application preferences.
2. File Explorer: safe navigation, error handling, and basic file operations.
3. Terminal: decide whether to embed a real PTY or launch the host terminal; do not fake command execution.
4. Calculator: implement and test expression handling.
5. Code Editor: define editing, file I/O, and syntax-highlighting scope.
6. Browser: choose an embedded engine and integrate it properly, or keep the browser marked as a placeholder.

- [ ] Create a feature checklist for each application.
- [ ] Mark placeholder controls visibly in the code/docs.
- [ ] Avoid presenting mock buttons as working system controls.

**Exit criteria:** each app labelled "implemented" has a reproducible manual test.

## Phase 3 — Define the Linux desktop-session integration

**Goal:** launch KapilOS as a normal user session on an existing Linux installation.

- [ ] Choose the base distribution and supported release.
- [ ] Choose the display server strategy (Wayland/X11) based on SDL support and the intended session.
- [ ] Decide whether KapilOS is a full desktop shell or an application inside another desktop.
- [ ] Define session startup and exit behaviour.
- [ ] Define how to return to the display manager if KapilOS crashes.
- [ ] Define user permissions and system settings boundaries.
- [ ] Do not use passwordless autologin or password deletion in a distributable image.
- [ ] Package the app and assets in predictable system paths.
- [ ] Test install/uninstall on a disposable VM.

**Exit criteria:** a user can select a KapilOS session, launch it, exit it, and recover to the login screen safely.

## Phase 4 — Prototype a live image (not an installer)

**Goal:** create a test-only live image after Phase 3 is complete.

- [ ] Choose one image-building system and one base release.
- [ ] Write down the package manifest and system configuration.
- [ ] Add a real live boot stack and validate kernel/initramfs/rootfs integration.
- [ ] Add the KapilOS session package and assets.
- [ ] Add a safe user/session model.
- [ ] Build from a clean environment and preserve logs and checksums.
- [ ] Boot in QEMU with a documented configuration.
- [ ] Test shutdown, reboot, networking, display, keyboard, mouse, and storage visibility.
- [ ] Record known limitations and test results.

**Exit criteria:** the image boots in a VM and reaches the KapilOS session repeatedly. This is still not an installer or production release.

## Phase 5 — Installer and hardware validation (later)

- [ ] Decide whether an installer is necessary; a live environment can be useful without one.
- [ ] Design partitioning, bootloader installation, and rollback/recovery.
- [ ] Test installation only in disposable virtual disks first.
- [ ] Test UEFI and, if required, legacy BIOS.
- [ ] Test on a small, named set of physical devices.
- [ ] Review security, updates, licensing, accessibility, and release process.
- [ ] Publish checksums, release notes, and a clear support statement.

**Exit criteria:** installation, first boot, updates, recovery, and hardware limitations are documented and tested.

## Current blockers and risks

- The native build has not been verified in this documentation pass.
- Asset paths currently assume a particular working directory.
- Some app modules are incomplete or placeholders.
- The CEF vendor tree is not linked by the current CMake target.
- Build output and generated CMake files appear in tracked source paths.
- The ISO script is experimental and has not been validated end-to-end.
- The ISO script's live user setup removes a user's password; this must be redesigned before any image is shared.

## What not to do yet

- Do not call the project a complete OS.
- Do not advertise a bootable ISO.
- Do not attempt installation on a daily-use machine.
- Do not start a custom kernel before deciding that a Linux-based session is insufficient.
- Do not add more UI modules while basic build, launch, input, and cleanup remain unverified.
