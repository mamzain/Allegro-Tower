# Allegro Tower

Scroll-driven presentation website for the Allegro residential tower.

Live site: https://allegro-tower.pages.dev

## What is in here

| Item | What it is |
|---|---|
| `index.html` | Front door. Sends phones held upright to the phone page, everyone else to the desktop page. |
| `Allegro Site/index.html` | Desktop page |
| `Allegro Site/Mobile.html` | Phone page |
| `Images/` | Still images (`Images/Mobile/` for phones) |
| `MP4/` | Videos and frame sequences (`MP4/Mobile/` for phones) |

The desktop and phone pages are separate. A change to one does not reach the other.

## Opening it

Open `index.html` in a browser. Nothing needs installing.

## Replacing phone pictures or videos

Phones keep the files in `Images/Mobile` and `MP4/Mobile` for a year (set in `_headers`). After replacing any of them, raise the number in `var MV=` and the three matching `?v=` in `Allegro Site/Mobile.html`, or returning visitors keep seeing the old ones.

## Rights

Copyright (c) 2026 Vanilla Studio. All rights reserved. See `LICENSE`.
