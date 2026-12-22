---
layout: page
title: "Guide: Badge Desk Console (CC14)"
permalink: /guides/desk-console-cc14/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

## What this is

The same desk console experience as the CC13 build, on CC14 hardware.

**Only flash this onto CC14 desk console hardware.** Don't flash it onto a
CC13 or CC15 unit. Use the matching guide for your hardware instead.

## How to flash it

Same no-auto-reset steps as the CC13 console:

1. Follow the [shared flashing guide](/guides/flashing/) up through picking
   **Badge Desk Console (CC14)** from the dropdown, but don't click Connect
   yet.
2. **Hold the BOOT button down. While still holding it, tap RESET, then let
   go of BOOT.**
3. Now click **Connect**, finish the rest of the shared guide as written.
4. When flashing finishes, **tap RESET once** to start the new firmware.

[UNTESTED: this page's steps are carried over from the CC13 console and have
not been confirmed on real CC14 hardware]

## Setting up Wi-Fi and pairing with your computer

Not yet written. Coming in a later guide.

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
first, then make sure you did the BOOT + RESET step above before clicking
Connect. Check that the On/Off switch is on, and that cells are fitted and
charged, or that USB power is connected, and that the cable carries data or
at least power (a charge-only cable may not be enough for the charger).
[NEEDS CARLA: any other badge-specific "won't start" symptom]
