---
layout: page
title: "How to flash your badge"
permalink: /guides/flashing/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

This is the one page every badge guide points back to. It covers the parts
that are the same for every badge. Your badge's own page covers the parts
that are different.

## What you need

- **A computer, not a phone or tablet.** The flashing page runs in the
  browser and talks to your badge over USB. Phones and tablets can't do
  that.
- **Chrome or Edge.** This does not work in Firefox or Safari. If the
  "Connect" button on the flashing page does nothing, this is the first
  thing to check.
- **A USB data cable**, not a charge-only cable. Charge-only cables (common
  with cheap power banks and some phone chargers) carry power but not data,
  so your computer can't talk to the badge at all. If your badge shows up as
  charging but the flashing page never finds it, try a different cable
  before anything else.

## Steps

1. Go to [firmware.badgepirates.com](https://firmware.badgepirates.com) in
   Chrome or Edge.
2. Pick your badge from the dropdown. Check your badge's own guide (linked
   from the [badge list](/guides/)) if you're not sure which entry is yours.
3. Plug your badge into your computer with a USB data cable.
4. Click **Connect** (shown as an install button after you pick your
   badge). Your browser will show a list of serial ports or devices, pick
   the one that showed up when you plugged in the badge.
5. Click **Install**. Don't unplug the badge or close the tab while this
   runs.
6. When it finishes, your badge should restart on its own running the new
   firmware. **Desk Console badges do not restart on their own.** See that
   badge's guide for the one extra button press needed.

## If nothing happens

Most of the time it's one of these three things, in this order:

1. **Wrong cable.** Try a different USB cable, one you know carries data
   (for example, the one that came with the badge).
2. **Wrong browser.** Firefox and Safari can't do this. Use Chrome or Edge.
3. **Badge needs to be put into flashing mode by hand.** A few badges don't
   reset themselves when the browser asks them to. If your badge's guide
   says to hold a button, do that before clicking Connect, not after.

If you've tried all three and it still doesn't work, email
admin@badgepirates.com. Tell us your badge's name, your computer's
operating system, which browser you used, and the exact message you saw, if
any.

## A message that says firmware is "too large" for this badge

If you see a red warning that a firmware file is larger than the badge's
flash space, stop. Don't try to flash it a different way. This means the
build itself has a problem, not your badge or your cable, and flashing it
anyway could leave the badge unable to start. We get an automatic heads up
when this happens; there's nothing on your end to fix.
