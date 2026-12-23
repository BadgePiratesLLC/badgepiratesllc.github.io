---
layout: page
title: "Guide: CactusCon 2025"
permalink: /guides/cactuscon-2025/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

## What this is

The official badge for CactusCon 2025, built on an ESP32-S3.

## How to flash it

Follow the [shared flashing guide](/guides/flashing/) and pick **CactusCon
2025** from the dropdown. No extra button presses are known to be needed for
this badge; it resets itself when the browser asks it to.
[UNTESTED: confirm on real hardware] If it doesn't reset on its own, hold
BOOT, tap RESET, then let go of BOOT, and try Connect again.

If you see a red warning that the firmware is too large for this badge,
that's a known issue with this specific build, not your cable or computer.
See the [shared guide's note on that message](/guides/flashing/#a-message-that-says-firmware-is-too-large-for-this-badge).

## Charging and battery

Bucky has no schematic or bill of materials for this specific badge, so we
can't state its battery setup or exact hardware generation yet. The
firmware only tells us it's an ESP32-S3 with an optional MAX17048 fuel
gauge chip. [NEEDS BUCKY/DINESH/KEVIN: battery and charging details, and
which board generation (CC13/CC14/CC15/other) this is.]

## If it won't start

Work through the [general "nothing happened" list](/guides/flashing/#if-nothing-happens)
first. [NEEDS BUCKY: any badge-specific "won't start" symptom]

## Switching apps / going back

[Not yet written. Coming once we confirm this page against real hardware.]
