---
layout: page
title: "Guide: Badge Desk Console (CC13)"
permalink: /guides/desk-console-cc13/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

## What this is

A small screen for your desk, CC13 board. Pairs with free host software on
your computer to show live cards you choose: AI usage and spend, stock
prices, weather, sports scores, smart-home status, and more.

**Only flash this onto CC13 desk console hardware.** Don't flash it onto a
CC14 or CC15 desk console, or onto a QA Test Badge, even though some of
those share a circuit board underneath. Use the matching guide for your
hardware instead.

## How to flash it

This badge needs two extra steps that most of our other badges don't,
because it can't put itself into flashing mode on its own:

1. Follow the [shared flashing guide](/guides/flashing/) up through picking
   **Badge Desk Console (CC13)** from the dropdown, but don't click Connect
   yet.
2. **Hold the BOOT button down. While still holding it, tap RESET, then let
   go of BOOT.**
3. Now click **Connect**, finish the rest of the shared guide as written.
4. When flashing finishes, **tap RESET once** to start the new firmware. It
   will not start on its own the way other badges do.

If an older desk console still shows its old version after you've flashed
it, flash it again and choose **Erase** when the tool asks. This clears
saved Wi-Fi and pairing information along with the old firmware.

## Setting up Wi-Fi and pairing with your computer

This badge has a guided Wi-Fi setup flow and checks for its own updates. We
haven't written the owner-facing steps for that yet; they're coming in a
later guide.

## Charging and battery

[NEEDS BUCKY: does this badge have a battery, and if so what does charging
look like]

## If it won't start

Work through the [general "nothing happened" list](/guides/flashing/#if-nothing-happens)
first, then make sure you did the BOOT + RESET step above before clicking
Connect. [NEEDS BUCKY: any badge-specific "won't start" symptom]
