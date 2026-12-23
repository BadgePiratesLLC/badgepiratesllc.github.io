---
layout: page
title: "Guide: WiFi Marauder (CC13 / BSidesKC25)"
permalink: /guides/wifi-marauder-cc13/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

## What this is

The same WiFi Marauder tool as the CC14 build, adjusted for CC13 /
BSidesKC25 hardware's different screen orientation.

**Only flash this onto CC13 / BSidesKC25 hardware.** If your badge is CC14 /
BSidesKC26 hardware, use the [plain WiFi Marauder guide](/guides/wifi-marauder/)
instead.

**This build is not fully tested.** The screen orientation fix is done, but
the touch-position fix that's supposed to go with it has not been confirmed
working on a real badge yet. WiFi, Bluetooth, and the physical buttons are
not affected either way. If you flash this and the touch doesn't line up
with what's on screen, that's the known issue, not something you did wrong.

## How to flash it

Follow the [shared flashing guide](/guides/flashing/) and pick **WiFi
Marauder (CC13 / BSidesKC25)** from the dropdown. No extra button presses
are known to be needed for this badge; it resets itself when the browser
asks it to. [UNTESTED: confirm on real hardware through this web flasher.
The screen and touch fix were checked on a real CC13 badge, but only
through a different, developer-only flashing method, not through this
page.] If it doesn't reset on its own, hold BOOT, tap RESET, then let go of
BOOT, and try Connect again.

## Going back to your event badge

Going back just means flashing your event firmware again from its own
guide page. A normal flash leaves your saved settings alone. If you pick
**Erase** on the flashing page instead of a normal flash, that wipes saved
Wi-Fi and pairing information, which is also the recovery step if WiFi
Marauder won't start right.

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
