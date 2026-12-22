---
layout: page
title: "Badge guides: every badge we've made"
permalink: /guides/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

This page lists every badge we know about, old and new, and whether there is
a guide for it yet.

Right now the only way to update a badge is to plug it into a computer and
flash it by hand from [firmware.badgepirates.com](https://firmware.badgepirates.com).
There is no Wi-Fi setup and no over-the-air update yet for any badge on this
list. If that changes for a badge, this page and that badge's own page will
say so.

Start here: **[How to flash your badge](/guides/flashing/)**

## Badges you can flash from the site today

| Badge | Event / generation | Guide |
|---|---|---|
| QA Test Badge | Current-generation QA rig (CC15 hardware) | [Guide](/guides/qa-test-badge/) |
| BSidesKC 26 | BSidesKC 2026 | [Guide](/guides/bsideskc-26/) |
| BSidesKC 25 | BSidesKC 2025 | [Guide](/guides/bsideskc-25/) |
| 2025 Basic QA Code | QA base board, 2025 | [Guide](/guides/2025-basic-qa-code/) |
| CactusCon 2025 | CactusCon 2025 | [Guide](/guides/cactuscon-2025/) |
| WiFi Marauder (CC14 / BSidesKC26) | WiFi/BLE scanning build for CC14 hardware | [Guide](/guides/wifi-marauder/) |
| WiFi Marauder (CC13 / BSidesKC25) | Same tool, ported to CC13 hardware. The touch fix on this port is untested on a real badge | [Guide](/guides/wifi-marauder-cc13/) |
| Badge Desk Console (CC13) | Desk console, CC13 board | [Guide](/guides/desk-console-cc13/) |
| Badge Desk Console (CC14) | Desk console, CC14 board | [Guide](/guides/desk-console-cc14/) |
| Badge Desk Console (CC15) | Desk console, CC15 board, touchscreen only (no Enter/Back buttons) | [Guide](/guides/desk-console-cc15/) |

## Older badges, no guide yet

These exist and we know where their files live, but they are not on the
flashing site today and we have not written a guide for them.

| Badge | What we know | Status |
|---|---|---|
| OzSec | A folder was reserved for this badge but no firmware was ever uploaded to it. | Not on the flasher. No firmware to flash. |
| Earlier QA conference badges ("QA-N16R2") | Received updates over the air before the current QA Test Badge line, frozen on an older firmware version. | Not on the flasher. OTA-only path, no web-flash files on record. |
| BSidesKC 2025 (original upload, before the "BSidesKC 25" entry above existed) | Same event badge, an earlier upload under a different folder name. | Superseded by the BSidesKC 25 entry above. No separate guide needed. |

If you own one of these and need help, say so and we will add it here.

## Things we don't cover yet on purpose

- **Wi-Fi setup.** No shipped badge sets up Wi-Fi through a guided flow yet.
  We will add this once it exists and is confirmed working.
- **Over-the-air (OTA) updates.** A few badges can receive updates without a
  cable once they're set up, but there's no owner-facing instructions for
  that yet either. Coming later.
- **Marauder and community-app version updates**, and "how to switch to a
  different app on your badge and go back," beyond what's already in each
  badge's own guide above.

## Open items (not Ogilvy's to answer)

- **Bucky:** confirm, per badge above, whether it has a battery, what
  charging looks like, and what a dead/won't-turn-on badge looks like versus
  one that's just unplugged. None of the per-badge guides have this yet.
- **Dinesh:** confirm hardware generation (CC13/CC14/CC15/other) for
  "2025 Basic QA Code" and "CactusCon 2025" — not stated anywhere we found in
  code or comments.
- **Carla:** walk each guide on the real hardware listed and mark it tested
  or leave the "untested" flag in place.
