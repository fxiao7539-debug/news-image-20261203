# World News in One Image — 3 December 2026

[![make.fun bounty](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/c/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/fxiao7539-debug/news-image-20261203/rank.svg)](https://make.fun/c/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/fxiao7539-debug/news-image-20261203/reward.svg)](https://make.fun/c/news-image-20261203)

make.fun bounty: **Sum up 3 December's world news in one image**
(`news-image-20261203`, $100 shared by the top 50 entries)

## What this is

One image that sums up Thursday 3 December 2026's world news, in the form
of a newspaper front page: the date, and six specific, real, verifiable
events from that day, across regions (Ukraine, United States, DR Congo,
China, Saudi Arabia) and fields (conflict, business, politics, health,
diplomacy).

1. Russia strikes Kyiv, 25 killed — Ukraine
2. Warren Buffett dies at 96 — United States
3. Senate passes Epstein files bill — United States
4. Congo starts Ebola vaccine trial — DR Congo
5. Kim meets Xi in Beijing — China
6. Houthi debris injures four in Riyadh — Saudi Arabia

Sources: BBC, Al Jazeera, Reuters, AP — 3 December 2026.

## How the image is made

`entry.png` (1024×1024, PNG) is rendered from `entry.html` with headless
Chromium. `main.py` copies it to `/output/entry.png` — a deterministic byte
copy, no network, so both runs write identical bytes.

## Files

- `entry.png` — the entry image (1024×1024, under 1 MiB)
- `entry.html` — the page the image was rendered from
- `main.py` — the entry program
- `LICENSE` — MIT
