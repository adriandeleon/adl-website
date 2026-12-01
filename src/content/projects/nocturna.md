---
title: "Nocturna"
summary: "A bedside clock for Android: a big, dimmable clock for the nightstand while the phone charges, with gentle alarms and a sleep radio — and a cheerful desk clock, calendar page and sticky note by day."
order: 9.7
status: "Active"
tech: ["Kotlin", "Compose Multiplatform", "Media3", "Android"]
repo: "https://github.com/adriandeleon/Nocturna"
url: "https://github.com/adriandeleon/Nocturna"
year: "2026–"
---

*Nocturna* is Spanish for nocturnal. It turns a phone on its charger into a
bedside clock: big digits or an analog face in a colour you pick, brightness
that follows the room's light sensor, and a dim night red once the room goes
dark. Tap the dim clock and it brightens for a few seconds to peek, then fades
back. It starts on its own, as the Android screen saver or when a locked phone
is plugged in, and the clock drifts slowly around the screen so nothing burns
in.

## Waking up gently

Alarms ramp their volume, can wake you with a radio station, and come with a
sunrise: in the half hour before one, the screen warms from night red through
amber to a soft white. Stopping an alarm can take a tap, a few sums, or a
three-second hold; snooze is always one tap, or a wave of the hand over the
phone. A bedtime reminder, skipped rings on days off read from the calendar,
and priority-only Do Not Disturb at night round it out.

## A clock radio

Web radio found by name, genre, country or nearby through Radio Browser, with
presets on a tuner dial, Nocturna's own volume, and a sleep timer that fades
out. White, pink and brown noise, rain, surf and ambient music are made on the
phone, so they play offline and loop without a seam.

## Day mode

On a desk stand during the day, the clock becomes a navy desk clock beside a
spiral-bound calendar page and a sticky note with the day's events, to-dos and
a countdown to the next meeting, over a sunny scene that changes every month,
follows the time of day and the weather outside, and dresses up for holidays.
A Pomodoro focus timer, world clocks and stretch-and-water reminders live there
too.

## Under the hood

Kotlin and Compose, with everything that doesn't touch Android — the clock
faces, settings screens, Day mode, alarm rules, the sound generators — in a
Kotlin Multiplatform module, ready for an iOS app later. Weather comes from
Open-Meteo, with no API key, and the app is in English and Mexican Spanish.

Nocturna isn't on the Play Store yet; for now it builds from source.
