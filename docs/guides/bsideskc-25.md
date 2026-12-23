---
layout: page
title: "Guide: BSidesKC 25"
permalink: /guides/bsideskc-25/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

## What this is

The official badge for BSidesKC 2025.

## How to flash it

Follow the [shared flashing guide](/guides/flashing/) and pick **BSidesKC
25** from the dropdown. No extra button presses are known to be needed for
this badge; it resets itself when the browser asks it to.
[UNTESTED: confirm on real hardware] If it doesn't reset on its own, hold
BOOT, tap RESET, then let go of BOOT, and try Connect again.

## Charging and battery

This board takes two 14500 cells in a removable side bay. Charging is over
USB-C through an LTC4054 Li-ion charger, with a charge light and a power
light built in. An On/Off switch controls the battery, and a fuel gauge
chip tracks charge level. The battery cover can ship blank, so a unit may
arrive with no cells fitted. [UNTESTED: running on USB power alone with no
cells fitted, and what the charge light does with no cell, have not been
confirmed on a built unit.]

## If it won't start

Work through the [general "nothing happened" list](/guides/flashing/#if-nothing-happens)
first. Check that the On/Off switch is on, and that cells are fitted and
charged, or that USB power is connected, and that the cable carries data or
at least power (a charge-only cable may not be enough for the charger).
[NEEDS CARLA: any other badge-specific "won't start" symptom]

## Switching apps / going back

[Not yet written. Coming once we confirm this page against real hardware.]
