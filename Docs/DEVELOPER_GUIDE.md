# KapilOS Developer Guide

## Purpose

This guide is for developing the current KapilOS desktop-shell prototype. It is not a guide to building or installing a complete operating system.

Start with:
- [Project Status](PROJECT_STATUS.md)
- [Build and Testing](BUILD_AND_TESTING.md)
- [Architecture](ARCHITECTURE.md)
- [Components](Components.md)
- [Roadmap](ROADMAP.md)

## Development workflow

1. Start from the latest `main` branch.
2. Make a focused change in the module that owns the behaviour.
3. Build into `Build/`, not into a source directory.
4. Run the desktop application from `Build/Core` so current relative asset paths resolve.
5. Test the changed behaviour manually.
6. Record any untested areas and limitations in the relevant documentation.
7. Keep generated files, local binaries, and build caches out of commits.

## Responsibility boundaries

- **Graphics:** SDL window/renderer lifecycle, ImGui startup/shutdown, and frame loop.
- **UIManager:** coordinates persistent desktop UI and application drawing.
- **AssetManager:** central asset-path and loading entry point.
- **LayoutManager:** responsive measurements and shared layout values.
- **ThemeManager:** common colours and visual styling.
- **ApplicationManager:** application instances and lifecycle.
- **Applications:** app-specific UI and behaviour.

Avoid moving renderer lifecycle into application modules or scattering asset paths and theme values throughout the UI.

## Current limitations to remember

- KapilOS is a native Linux application, not a standalone operating system.
- The current asset paths depend on the working directory.
- Some app modules are placeholders or incomplete.
- CEF is present in the repository but is not linked by the current CMake target.
- The console BootManager is a simulation.
- The ISO builder is experimental and unverified.

## Change discipline

Prefer small changes with clear outcomes. Avoid large refactors until a clean baseline build and smoke test have been recorded. Never describe a feature as complete based only on a class, file, button, or planned document existing.
