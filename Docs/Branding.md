# KapilOS Branding Notes

## Identity

KapilOS is the project name for an experimental desktop-shell project. The name and visual identity are being explored; they do not imply that a complete operating system or bootable distribution exists.

## Current visual direction

The repository contains:
- KapilOS-labelled desktop UI elements;
- wallpaper assets under `Assets/Wallpapers/`;
- PNG and SVG icon collections under `Assets/Icons/`;
- a dark UI theme foundation in the source.

The visual system should remain consistent across the desktop, panels, dock, widgets, and application windows.

## Branding principles

- Keep the UI recognizably KapilOS without copying another desktop environment wholesale.
- Prefer a consistent icon family and avoid mixing unrelated visual styles.
- Keep typography, spacing, corner radii, and colours centralized where possible.
- Use real assets rather than emoji as permanent system icons.
- Make visual controls match their actual behaviour; do not style placeholder actions as finished features.
- Keep the project status honest in screenshots and public descriptions.

## Asset housekeeping

Before release packaging:
- record sources and licenses for wallpapers, icons, fonts, and sounds;
- choose one canonical wallpaper format and document fallbacks;
- remove duplicate assets only after checking references;
- centralize runtime asset paths;
- add a small set of approved screenshots once the application is reproducibly runnable.

## Release wording

Until a bootable image is validated, describe KapilOS as an **experimental Linux desktop-shell prototype**. Avoid "complete OS", "ready to boot", "daily driver", or "installer" claims.
