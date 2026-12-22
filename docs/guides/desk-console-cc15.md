---
layout: page
title: "Guide: Badge Desk Console (CC15)"
permalink: /guides/desk-console-cc15/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

## What this is

The same desk console experience as the CC13 build, on CC15 hardware. CC15
has no Enter/Back navigation buttons: the touchscreen is the only way to
navigate once it's running.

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

Everything after setup is touchscreen-only on this board. [NEEDS DINESH/BUCKY:
anything an owner should know here beyond "use the touchscreen"]

## Setting up Wi-Fi and pairing with your computer

Not yet written. Coming in a later guide.

## Charging and battery

[NEEDS BUCKY: does this badge have a battery, and if so what does charging
look like]

## If it won't start

Work through the [general "nothing happened" list](/guides/flashing/#if-nothing-happens)
first, then make sure you did the BOOT + RESET step above before clicking
Connect. [NEEDS BUCKY: any badge-specific "won't start" symptom]
