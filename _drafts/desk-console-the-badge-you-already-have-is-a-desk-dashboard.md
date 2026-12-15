---
layout: post
title: "The badge you already have is a desk dashboard now"
publish_on: 2026-12-16
categories: [hardware, badges, desk-console]
author: Kevin Bennett
---

If you've got one of our badges sitting in a drawer since the last con, pull it out. We built a
small open-source host app that turns it into a desk or TV-room dashboard, and it runs on the
badge you already have, in the stand you already have.

![The desk console showing weather, a world clock, a stock, crypto, an office temperature reading, and a Home Assistant light tile](/images/DeskConsole_Tiles_2026-11.jpg)

That's a real badge on my desk, six cards on screen at the time: Kansas City weather, a world
clock, AAPL, OpenAI's per-token cost, my office temperature, and a bookshelf light I can tap to
turn on and off. We've since widened the grid to 3x3, so a page holds eight cards now.

Here's what's actually running under those tiles:

- **Weather and world clocks.** Pick a city, get current conditions and the local time.
- **Stocks and crypto.** Up to three symbols, no API key required to start (we default to a free
  feed and fall back automatically; bring your own key later if you want more).
- **Scores.** Right now that's the Chiefs; live score when there's a game, next game when there
  isn't.
- **Home Assistant.** Lights and sensors, either through the host app or talking straight to Home
  Assistant from the badge itself. Tap a light tile, the light goes on. We've had it holding a
  connection, following toggles both ways, and reading a temperature sensor live in testing.

All of it runs on a little host app on your computer, a few megabytes, no account required, that
talks to the badge over the network. It's the same badge hardware we've been shipping for events.
We just gave it a second job.

## What's landed since the first draft of this post

A few things that were still in flight when we started writing this are done now:

- You can add your own tiles. Set up more than one stock, more than one city, more than one
  clock, right from the host app, no waiting on us.
- The multi-second tap lag is gone. There's still a small delay on some taps, which is its own
  smaller ticket, but the freeze this post was originally going to complain about is fixed.
- Getting to the second page of cards is a real tap target now, and the gear icon opens an actual
  settings screen instead of dropping you back into pairing.
- The code is public. `badge-console-host` and `badge-desk-console-firmware` are both up on
  GitHub under BadgePiratesLLC, MIT licensed.

[badge-console-host](https://github.com/BadgePiratesLLC/badge-console-host) ·
[badge-desk-console-firmware](https://github.com/BadgePiratesLLC/badge-desk-console-firmware)

If you want to poke at it or tell us what tile you want next, that's exactly the kind of feedback
we're asking for.

## What's next after that

We're also working on a dedicated desk case, something that holds the badge upright at a good
viewing angle instead of improvising with the con badge stand. It's early: this is a CAD concept
render, not a finished part, and the screen in it is a placeholder.

![Early CAD concept render of a wedge-shaped desk console case, screen angled at 60 degrees, placeholder display](/images/DeskConsole_CaseConcept_v1.png)

That case, plus more dashboard functions, is a next-month-or-two thing. The
dashboard itself works today, on the badge you already own.

Kevin
