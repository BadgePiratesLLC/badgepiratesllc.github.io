---
layout: page
title: "Badge guides: every badge we've made"
permalink: /guides/
---

DRAFT: not yet approved. Untested steps are marked. Do not publish.

This page lists every badge we know about, old and new, and whether there is
a guide for it yet.

Right now the only way to update most badges is to plug them into a
computer and flash them by hand from
[firmware.badgepirates.com](https://firmware.badgepirates.com). The one
exception is the Badge Desk Console, which has its own Wi-Fi setup and
over-the-air update screens. See that badge's own guide. If Wi-Fi setup or
over-the-air updates come to another badge, this page and that badge's own
page will say so.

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
| Badge Desk Console (CC13/CC15) | Desk console. Confirmed on CC13 hardware; CC15 support is still being checked | [Guide](/guides/desk-console/) |

## Older badges, no guide yet

These exist and we know where their files live, but they are not on the
flashing site today and we have not written a guide for them.

| Badge | What we know | Status |
|---|---|---|
| OzSec | A folder was reserved for this badge but no firmware was ever uploaded to it. | Not on the flasher. No firmware to flash. |
| Earlier QA conference badges ("QA-N16R2") | Received updates over the air before the current QA Test Badge line, frozen on an older firmware version. | Not on the flasher. OTA-only path, no web-flash files on record. |
| BSidesKC 2025 (original upload, before the "BSidesKC 25" entry above existed) | Same event badge, an earlier upload under a different folder name. | Superseded by the BSidesKC 25 entry above. No separate guide needed. |
| Badge Desk Console (CC14) | Same desk console software, CC14 board. | Not on the flasher. No firmware published for this board yet. |
| Badge Desk Console (CC15, standalone) | Covered in the combined CC13/CC15 guide above once CC15 support is confirmed. | No separate firmware published for CC15 alone yet. |

If you own one of these and need help, say so and we will add it here.

## Things we don't cover yet on purpose

- **Wi-Fi setup and over-the-air (OTA) updates for other badges.** Only the
  Badge Desk Console has these today. We will add this to other badges once
  it exists on them and is confirmed working.
- **Marauder and community-app version updates**, and "how to switch to a
  different app on your badge and go back," beyond what's already in each
  badge's own guide above.
