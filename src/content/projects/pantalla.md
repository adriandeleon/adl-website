---
title: "Pantalla"
summary: "A desktop app that controls a monitor's settings over DDC/CI — brightness, color, input, and the Gigabyte/AORUS gaming controls other tools can't reach — with profiles and undo, on Linux, Windows and macOS."
order: 9.5
status: "Active"
tech: ["Java 25", "JavaFX 27", "AtlantaFX", "FFM API", "DDC/CI"]
repo: "https://github.com/adriandeleon/Pantalla"
url: "https://adriandeleon.github.io/pantalla-website/"
year: "2026–"
---

*Pantalla* is Spanish for screen. Monitors speak DDC/CI, a small protocol
carried over the video cable, and almost everything in their on-screen menu
can be read and set through it. Pantalla puts those settings in a window, so
brightness, contrast, color, input and volume are a click away instead of four
presses deep in a joystick menu. Anything a monitor doesn't answer is greyed
out, and changes made with the monitor's own buttons show up within a few
seconds.

## Past the standard codes

The standard MCCS feature codes only cover the basics. Gigabyte's gaming and
color features — picture mode, Black Equalizer, overdrive, Aim Stabilizer, the
crosshair, gamma, 6 axis color, the KVM switch — live behind Gigabyte's own
two-byte codes, which ddcutil and Windows' monitor API can't send. Pantalla
speaks them, on an AORUS FI32U where they were decoded, and the full list of
codes is published as a reference with the scripts used to find them, so
owners of other Gigabyte models can check their own.

## Safe to experiment

Settings can be saved as named profiles ("Night", "Gaming") and applied in one
click. Everything is snapshotted when the app opens and before a profile,
factory reset or restore, so any change can be undone — including all of them
at once. A tray icon keeps presets, profiles and the KVM switch within reach,
and with a monitor shared between two computers, a keyboard shortcut brings
the picture back when the graphics card loses the signal.

## No helpers

Pantalla talks to the monitor itself, through Java's FFM API: raw I2C on
Linux, the Monitor Configuration API on Windows, and IOKit on Apple Silicon
Macs. Nothing else needs installing. Releases are signed installers that
bundle their own Java runtime — deb, rpm, msi, a notarized dmg, and a portable
zip for each platform — and on Debian and Ubuntu it installs from
[Vitrina](/projects/vitrina/).
