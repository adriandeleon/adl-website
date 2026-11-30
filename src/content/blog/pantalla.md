---
title: "Pantalla: my monitor's menu, in a window"
description: "Why I built a desktop app that talks to my monitor over DDC/CI, and what it took to reach the Gigabyte gaming settings no other tool could."
date: 2026-11-29
tags: [pantalla, java, javafx, ddc-ci, linux]
draft: false
---

My monitor is an AORUS FI32U, and every setting it has lives behind a small
joystick on the back. Turning the brightness down at night means pressing in,
pushing left, scrolling to the right page, nudging a slider one step at a time,
and backing out again. Switching picture modes for a game is worse. I wanted
all of it in a window on my desktop, so I built **Pantalla**. *Pantalla* is
Spanish for screen.

![The Pantalla Gaming page for an AORUS FI32U: picture-mode buttons, then Black Equalizer, overdrive, Aim Stabilizer, Super Resolution and Low Blue Light](./pantalla/gaming.png)

## Monitors already have an API

Almost every monitor made in the last twenty years speaks **DDC/CI**, a small
protocol carried over the video cable itself — HDMI, DisplayPort or USB-C. The
computer sends "set feature `0x10` (brightness) to 40", and the monitor does
it. The VESA MCCS standard defines the common feature codes: brightness,
contrast, color preset, RGB gain, input source, volume, and so on.

Pantalla reads and writes those on any DDC/CI monitor. Monitors implement
different subsets, so anything yours doesn't answer is greyed out. And when
you change something with the monitor's own buttons, the app notices: the
monitor raises a "something changed" flag, and Pantalla picks up the new value
within a few seconds.

## The settings nobody could reach

The standard codes only get you so far. On a Gigabyte monitor, the things I
actually change — picture mode, Black Equalizer, overdrive, the crosshair,
gamma, color vibrance — aren't standard MCCS features at all. They sit behind
Gigabyte's own **two-byte** codes: `0xE0` plus a sub-code, so `0xE002` is Black
Equalizer. ddcutil and Windows' monitor API only send one-byte codes, so
they can't reach any of them.

Others had already mapped part of this: kelvie's notes and `gbmonctl` first
documented the `0xE0xx` scheme for Gigabyte's OSD Sidekick, and a few people
had worked out codes for the M27Q. I built on that, and on the FI32U's manual,
to decode the rest — reading every code, changing a setting with the
joystick, reading again and diffing. Some of what turned up:

- Each picture mode keeps its own settings, so after a mode change Pantalla
  re-reads everything.
- Color temperature is read-only over DDC/CI; it follows the color preset.
- Display Mode is the standard scaling code, but it only takes two values.
- The monitor raises the same "changed" flag for its own buttons and for
  Pantalla's writes, so Pantalla treats a flag as its own if it wrote anything
  since the last check.

All of it is written up in the
[FI32U DDC/CI code reference](https://adriandeleon.github.io/pantalla-website/fi32u-codes/),
confirmed codes and still-unknown ones, along with the Python scripts I used.
Other Gigabyte models in the same family (M27Q, M32U, …) use the same scheme,
so if you have one, you can check your own and send what you find.

![The Pantalla Color page: color temperature with user red, green and blue levels, gamma, color vibrance, and 6 axis color sliders](./pantalla/color.png)

## A KVM switch you can click

The FI32U has a built-in KVM: two computers on two USB ports, one keyboard and
mouse. Pantalla can flip it, which moves the screen, keyboard and mouse to
the other machine. The monitor only takes that command from the computer it's
showing, so switching back is a press on its buttons.

Sharing a monitor turned up one annoyance: switching back to Linux could leave
the screen black with "no signal" until the graphics card resynced. Pantalla
has a **Bring the picture back** action for that, and since you can't see a
window when the screen is black, it also runs from a keyboard shortcut with
`pantalla --wake`.

## Safe to play with

A monitor menu full of settings you don't understand is an invitation to
break your picture, so Pantalla keeps a history. Your settings are
snapshotted when the app opens, before a profile is applied, before a factory
reset and before a restore. "Back to when the app opened" undoes the whole
session, and any snapshot can be restored or saved as a named profile.
Profiles like "Night" and "Gaming" apply in one click, from the window or from
the tray icon, and risky actions such as factory resets ask first, with a red
button that says what it will do.

## No ddcutil required

On Linux, the usual way to talk DDC/CI is ddcutil. Pantalla doesn't need it,
or any other helper: it talks to the monitor directly through Java's FFM API
(`java.lang.foreign`), calling into each OS from plain Java:

| OS | How |
|---|---|
| Linux | DDC/CI packets over `/dev/i2c-N`, finding monitors by reading the EDID on each GPU bus |
| Windows | The Monitor Configuration API in `dxva2.dll` |
| macOS (Apple Silicon) | IOKit's `IOAVService` I2C, the same route MonitorControl and m1ddc take |

The Linux path is the one I use every day, on an NVIDIA card. The Windows and
macOS paths are written and build in CI on both systems, but I haven't run
them against a real monitor yet. If you try one, I'd like to hear how it goes. One known limit on
Macs: the built-in HDMI port on M1 and base M2 machines doesn't pass DDC/CI
through, but USB-C, Thunderbolt and DisplayPort do.

The UI is JavaFX with AtlantaFX, in light and dark. The tray icon uses the
StatusNotifierItem D-Bus protocol on Linux, so it works on KDE and on GNOME
with the AppIndicator extension, and Pantalla can start at login behind it.

## Try it

Installers bundle their own Java runtime: `.deb` and `.rpm` for Linux, `.msi`
for Windows, a notarized `.dmg` for Apple Silicon Macs, and a portable `.zip`
for each, all signed. On Debian and Ubuntu, Pantalla is also in
[Vitrina](/blog/vitrina/), so once that's set up it's:

```bash
sudo apt install pantalla
```

On Linux, your user needs access to `/dev/i2c-*`: install ddcutil (which sets
that up), or add yourself to the `i2c` group and log in again.

Features, downloads and the code reference are on the
[Pantalla website](https://adriandeleon.github.io/pantalla-website/), and the
code is on [GitHub](https://github.com/adriandeleon/Pantalla).
