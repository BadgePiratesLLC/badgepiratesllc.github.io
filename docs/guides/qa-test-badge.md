---
layout: page
title: "Guide: QA Test Badge"
permalink: /guides/qa-test-badge/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

## What this is

Our current-generation hardware rig, sold/given as "QA Test Badge" on the
flashing site. Includes a LoRa range-test kit.

## How to flash it

This badge needs two extra steps, because it can't put itself into flashing
mode on its own:

1. Follow the [shared flashing guide](/guides/flashing/) up through picking
   **QA Test Badge** from the dropdown, but don't click Connect yet.
2. **Hold the BOOT button down. While still holding it, tap RESET, then let
   go of BOOT.**
3. Now click **Connect**, finish the rest of the shared guide as written.
4. When flashing finishes, **tap RESET once** to start the new firmware. It
   will not start on its own the way some other badges do.
   [UNTESTED: confirm on real hardware]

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
[NEEDS BUCKY/CARLA: any other badge-specific "won't start" symptom, e.g. a
light that should turn on]

## Switching apps / going back

[Not yet written. Coming once we confirm this page against real hardware.]
