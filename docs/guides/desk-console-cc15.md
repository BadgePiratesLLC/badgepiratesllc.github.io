---
layout: page
title: "Guide: Badge Desk Console (CC15)"
permalink: /guides/desk-console-cc15/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

## What this is

The same desk console experience as the CC13 build, on CC15 hardware. CC15
has no Enter/Back navigation buttons. [NEEDS BUCKY/CARLA: whether the
touchscreen is populated and works on this board is not yet confirmed on a
built unit — leave this unstated until someone checks a real badge.]

**Only flash this onto CC15 desk console hardware.** Don't flash it onto a
CC13 or CC14 unit, or onto a QA Test Badge / LoRa bench unit built on the
same board. Use the matching guide for your hardware instead.

## How to flash it

Same no-auto-reset steps as the other desk console builds. On this board,
the two physical buttons are BOOT and RESET only, nothing else:

1. Follow the [shared flashing guide](/guides/flashing/) up through picking
   **Badge Desk Console (CC15)** from the dropdown, but don't click Connect
   yet.
2. **Hold the BOOT button down. While still holding it, tap RESET, then let
   go of BOOT.**
3. Now click **Connect**, finish the rest of the shared guide as written.
4. When flashing finishes, **tap RESET once** to start the new firmware.

[UNTESTED: this page's steps are carried over from the CC13 console and have
not been confirmed on real CC15 hardware]

## Navigating with no Enter/Back buttons

[NEEDS BUCKY/CARLA/DINESH: how an owner navigates on this board, once we
confirm whether the touchscreen is populated and working. Don't publish this
section until that's settled.]

## Setting up Wi-Fi and pairing with your computer

Not yet written. Coming in a later guide.

## Charging and battery

This badge's PCB title block calls out a "Lipo Charger / 14500 Battery x2 /
Fuel Gauge" design: an LTC4054ES5-4.2 Li-ion charger and a 14500 battery
footprint, the same battery family as the CC14 desk console. [UNTESTED: the
exact cell count and what the charge LED does have not been confirmed on a
built unit.]

## If it won't start

Work through the [general "nothing happened" list](/guides/flashing/#if-nothing-happens)
first, then make sure you did the BOOT + RESET step above before clicking
Connect. Check that any battery cells are fitted and charged, or that USB
power is connected, and that the charger cable carries data or at least
power (a charge-only cable may not be enough for the LTC4054 charger).
[NEEDS BUCKY/CARLA: any other badge-specific "won't start" symptom]
