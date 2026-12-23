---
layout: page
title: "Guide: Badge Desk Console (CC13/CC15)"
permalink: /guides/desk-console/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

## What this is

A small screen for your desk. Pairs with free host software on your
computer to show live cards you choose: AI usage and spend, stock prices,
weather, sports scores, smart-home status, and more.

**This guide is confirmed for CC13 desk console hardware.** CC15 support is
still being checked; if your desk console is CC15 hardware, some of these
steps may not match yours yet.

**Only flash this onto desk console hardware.** Don't flash it onto a QA
Test Badge, even though some of those share a circuit board underneath. Use
the matching guide for your hardware instead.

## How to flash it

This badge needs two extra steps that most of our other badges don't,
because it can't put itself into flashing mode on its own:

1. Follow the [shared flashing guide](/guides/flashing/) up through picking
   **Badge Desk Console (CC13/CC15)** from the dropdown, but don't click
   Connect yet.
2. **Hold the BOOT button down. While still holding it, tap RESET, then let
   go of BOOT.**
3. Now click **Connect**, finish the rest of the shared guide as written.
4. When flashing finishes, **tap RESET once** to start the new firmware. It
   will not start on its own the way other badges do.

If an older desk console still shows its old version after you've flashed
it, flash it again and choose **Erase** when the tool asks. This clears
saved Wi-Fi and pairing information along with the old firmware.

## Setting up Wi-Fi

[UNTESTED: these are the steps the screen shows; nobody has walked them end
to end on a built unit yet]

1. On your phone, join the Wi-Fi network the screen shows
   (**BadgeConsole-Setup**).
2. A setup page should open on its own. If it doesn't, open a browser and
   go to the address shown on the screen.
3. Enter your home or event Wi-Fi name and password.
4. The console restarts and connects to that network.

## Getting updates

[UNTESTED: nobody has walked an update end to end on a built unit yet]

The screen shows one of four things: **Checking for updates**, **Update
available**, **Update now**, or **Up to date**. Choose **Update now** when
it's offered.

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
charged, or that USB power is connected. A charge-only cable can power the
badge but can't be used to flash it.
