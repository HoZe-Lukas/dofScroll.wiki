# dofscroll

**dofscroll turns a 6DoF 3D mouse (such as a 3Dconnexion SpaceMouse) into smooth scrolling, zooming and key/button actions** - with per-application and per-device profiles and pluggable *modes* that you write as plain text files.

It reads the mouse through the vendor-independent HID path (on Linux through `spacenavd`), so no vendor SDK is needed. The project is free software, licensed **GPL-3.0-or-later**.

> **Status: pre-release.** Linux is the platform that is tested. The Windows and macOS ports exist and build in CI, but have **not** been run on real hardware yet.

## What it does

- Scroll vertically and horizontally and zoom with the cap, with adjustable mix, sensitivity, dead zone, curve and smoothing for each channel.
- **Modes**: one active mode decides what each axis and button does (for example a timeline mode for video editing). Modes are small `.conf` files you can copy, edit and share. Built-in modes: `normal`, `off`, `timeline`.
- **Profiles** per program and per device: a program or device can select its own mode and override settings.
- Button bindings (mouse buttons, keys, `mode:next` to cycle modes), limited to the button count of your device model.
- A tray icon and settings window, available in English and German.

## Tested on

| | Status |
|---|---|
| RHEL 9, X11, KDE Plasma | **Tested** with SpaceMouse Pro and SpaceM
| Other Linux distributions, Wayland | Not tested |
| Windows, macOS | In development, not tested on hardware |
| Other SpaceMouse models | Not tested (button counts come from vendo

## Get started

1. **[Installation](Installation)** - RPM, DEB and tarball from the G from source with CMake.
2. **[Quick start](Quick-start)** - the first five minutes.
3. **[Modes](Modes)** and **[Configuration](Configuration-reference)*u want.
4. **[Troubleshooting](Troubleshooting)** and the **[FAQ](FAQ)** if s

More: [Profiles](Profiles) - [Buttons and devices](Buttons-and-deviceArchitecture](Architecture) - [Development](Development) -[Roadmap](Roadmap-and-status)

## Links

- Source code and releases: https://github.com/HoZe-Lukas/dofScroll
- Report a bug or ask for a feature: https://github.com/HoZe-Lukas/do
- Report a security problem privately: see the repository's *Security* tab

*dofscroll is an independent project and is not endorsed by or affilinexion" and "SpaceMouse" are trademarks of their respective owners andare used here only to name the supported hardware.*