---
layout: page
title: "Guide: WiFi Marauder (CC14 / BSidesKC26)"
permalink: /guides/wifi-marauder/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

## What this is

A port of the WiFi Marauder tool (WiFi/BLE scanning) for our CC14 /
BSidesKC26 hardware. This is a different app you can put on that badge, not
a separate piece of hardware.

**Only flash this onto CC14 / BSidesKC26 hardware.** If your badge is CC13 /
BSidesKC25 hardware, use the [WiFi Marauder (CC13 / BSidesKC25)
guide](/guides/wifi-marauder-cc13/) instead, or the screen will come up
upside down and touch will be mirrored.

## How to flash it

Follow the [shared flashing guide](/guides/flashing/) and pick **WiFi
Marauder (CC14 / BSidesKC26)** from the dropdown. No extra button presses
are known to be needed for this badge; it resets itself when the browser
asks it to. [UNTESTED: confirm on real hardware]

## Going back to your event badge

[NEEDS DINESH: does going back to the event firmware just mean flashing it
again from its own guide page, or is there anything else an owner needs to
know, like losing saved settings]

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
