---
layout: post
title: "The badge you already have is a desk dashboard now"
publish_target: 2026-12-TBD
categories: [hardware, badges, desk-console]
author: Kevin Bennett
---

<!-- REVIEW COPY: every factual claim below has a source comment. Strip all HTML comments before publish_on is set. -->

If you've got one of our badges sitting in a drawer since the last con, pull it out. We built a
small open-source host app that turns it into a desk or TV-room dashboard, and it runs on the
badge you already have, in the stand you already have.

<!-- source: task description angle + Nexus task notes "existing badges", "existing badge stand" -->

![The desk console showing weather, a world clock, a stock, crypto, an office temperature reading, and a Home Assistant light tile](/images/DeskConsole_Tiles_2026-11.jpg)

That's a real badge on my desk, six cards on screen at the time: Kansas City weather, a world
clock, AAPL, OpenAI's per-token cost, my office temperature, and a bookshelf light I can tap to
turn on and off. We've since widened the grid to 3x3, so a page holds eight cards now.
<!-- source: photo itself, v231-tiles.jpg; HA bookshelf light + office temp confirmed in bulletin
     2026-11-26T00:30 (Gilfoyle, Nexus 64644fa0) and 2026-11-26T19:02 (Gilfoyle, Nexus f97e9709).
     Grid change per Nexus 474052c6: Kevin asked for the denser 3x3 (11-27 "i really liked the 3x3
     buttons"), shipped as firmware 2.4.2 (Nexus 474052c6, Gilfoyle closeout 2026-11-29): 3 cols x
     3 rows, center tile = clock/pairing status, 8 user cards/page, confirmed via CardApp.h:100
     TILES_PER_PAGE=8 and live device check. Six-cards-per-screen was never a regression -- 3x2/6
     was the original Kevin-approved design (Nexus 4ea60fad, 2026-11-25); not a 281ee5a2 issue,
     which only moves per-card placement, not tile count. -->

Here's what's actually running under those tiles:

- **Weather and world clocks.** Pick a city, get current conditions and the local time.
- **Stocks and crypto.** Up to three symbols, no API key required to start (we default to a free
  feed and fall back automatically; bring your own key later if you want more).
  <!-- source: Nexus c5941ef2, Dinesh 2026-11-26T03:07, badge-console-host v0.1.4, Stooq -> Yahoo
       fallback, Finnhub opt-in with your own key, up to 3 symbols -->
- **Scores.** Right now that's the Chiefs; live score when there's a game, next game when there
  isn't. <!-- source: bulletin 2026-11-26T17:33/17:18, Dinesh/Gilfoyle, Nexus 7175f3fc,
       badge-console-host v0.1.7, "sports.mjs returns title CHIEFS for KC" -->
- **Home Assistant.** Lights and sensors, either through the host app or talking straight to Home
  Assistant from the badge itself. Tap a light tile, the light goes on. We've had it holding a
  connection, following toggles both ways, and reading a temperature sensor live in testing.
  <!-- source: Nexus 06dd5936, firmware v2.3.4, Gilfoyle live-verify 2026-11-26T19:02, "the light
       tile followed HA toggles (off/on/off, restored off), and the temperature tile shows 68.1" -->

All of it runs on a little host app on your computer, a few megabytes, no account required, that
talks to the badge over the network. It's the same badge hardware we've been shipping for events.
We just gave it a second job.
<!-- source: task description; badge-console-host releases v0.1.4-v0.1.7, Dinesh bulletin posts -->

## What's coming before this actually ships

This post is going up before the feature is fully buttoned up, on purpose. A few things are still
in flight and need to land before we call this launched:

- An add-card screen, so you can set up your own tiles (more than one stock, more than one city,
  more than one clock) without us doing it for you.
  <!-- source: Nexus 281ee5a2, "In Progress" as of 2026-11-26 -->
- A tap-and-navigation fix. Right now a tap can take a couple seconds to register, which isn't
  good enough for something sitting on a desk.
  <!-- source: Nexus de310768, queued as of 2026-11-26, "Desk console UI freezes for seconds after
       a tap/back" -->
- An easier way to get to the second page of cards, and a real settings screen behind the gear
  icon instead of the pairing screen.
  <!-- source: Nexus b72414ab, queued as of 2026-11-26 -->
- The code going public. The host app and the on-badge firmware are both going open source, and
  we're cleaning up the repos first (README, license, a build-and-flash guide, and a pass to make
  sure nothing that shouldn't be public is sitting in the history).
  <!-- source: Nexus 129c50c9, queued as of 2026-11-26; repo links held until that ticket lands -->

We'll drop the repo links here once they're public. If you want to poke at it early or tell us
what tile you want next, that's exactly the kind of feedback we're asking for.

## What's next after that

We're also working on a dedicated desk case, something that holds the badge upright at a good
viewing angle instead of improvising with the con badge stand. It's early: this is a CAD concept
render, not a finished part, and the screen in it is a placeholder.

![Early CAD concept render of a wedge-shaped desk console case, screen angled at 60 degrees, placeholder display](/images/DeskConsole_CaseConcept_v1.png)

<!-- source: tmp/desk-case-v1/01_hero.png, caption in render "Desk console case v1 -- wedge, 60
     deg screen angle"; bulletin 2026-11-26T15:43 Bucky, "rebuilt for the wedge shape (Kevin GO
     2026-11-25)" -->

That case, plus more dashboard functions, is a next-month-or-two thing, for later badges. The
dashboard itself works today, on the badge you already own.

Kevin
