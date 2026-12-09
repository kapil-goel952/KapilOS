# KapilOS Development Checklist

This is a practical task list for the current prototype. It is not a release checklist.

## First: prove the desktop application

- [ ] Choose one supported Ubuntu development environment.
- [ ] Install compiler, CMake, SDL2, and SDL2_image development packages.
- [ ] Build from a clean `Build/Core` directory.
- [ ] Record the exact build result and dependency versions.
- [ ] Launch from `Build/Core` and verify the wallpaper loads.
- [ ] Resize the window and test normal exit.
- [ ] Fix partial SDL/ImGui initialization cleanup.
- [ ] Fix asset paths so launching does not depend on the current directory.

## Next: make the shell dependable

- [ ] Test sidebar and dock launch callbacks.
- [ ] Decide what each navigation item should do.
- [ ] Implement application focus and close behaviour consistently.
- [ ] Verify file explorer errors and permission handling.
- [ ] Decide what the terminal app actually launches.
- [ ] Implement settings persistence or label controls as visual-only.
- [ ] Keep the browser marked as a placeholder until an engine is integrated.
- [ ] Add a small set of reproducible manual tests.

## Repository maintenance

- [ ] Remove generated CMake cache/build output from tracked source folders.
- [ ] Add/verify ignore rules for build directories and generated binaries.
- [ ] Inventory third-party libraries and their licenses.
- [ ] Decide whether the CEF source tree is needed; it is not currently linked by the CMake target.
- [ ] Separate archived/unused code from active source.

## Linux integration — after the desktop is stable

- [ ] Choose base distribution and release.
- [ ] Choose X11 or Wayland strategy.
- [ ] Define a proper desktop-session entry.
- [ ] Define session exit and crash recovery behaviour.
- [ ] Define safe user permissions and login behaviour.
- [ ] Test session integration in a disposable VM.

## Live image — much later

- [ ] Replace the experimental ISO script with a reproducible image configuration.
- [ ] Ensure the image includes a validated kernel, initramfs, live root filesystem, and bootloader.
- [ ] Remove passwordless autologin and password deletion.
- [ ] Build from a clean environment and keep logs.
- [ ] Boot in QEMU and record results.
- [ ] Test shutdown, reboot, networking, graphics, keyboard, and mouse.
- [ ] Do not call it bootable until the tests pass.

## Not current goals

- [ ] Do not write a custom kernel yet.
- [ ] Do not build an installer yet.
- [ ] Do not claim daily-driver or production readiness.
