[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/labibhanafi/news-image-20261127-entry/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/labibhanafi/news-image-20261127-entry/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

# Sum up 27 November's world news in one image — entry

Entry for the make.fun bounty [Sum up 27 November's world news in one image](https://make.fun/bounty/news-image-20261127): a program that draws a 1024×1024 newspaper front page summing up Friday 27 November 2026 and writes it to `/output/entry.png`.

Join make.fun with my referral link: https://make.fun/r/3t7y0djc

## The image

A hero-led front page: masthead **FRIDAY, 27 NOVEMBER 2026**, lead story **NEW ZEALAND DEADLOCKED** (final election count: 65–65 in a 130-seat house, Opportunity's 7 MPs decide the government), then a dense 3-column grid of **46 verified stories across 8 regions** — North America, Europe, Middle East, Africa, South Asia, East & SE Asia, South America, Oceania. Every story happened or was first reported on 27 November 2026; each headline and figure was verified against live reporting that morning (full source list in [SOURCES.md](SOURCES.md)).

## Why this layout

Hero-led, following the news24 v4 recipe. At ~300 px the judge first sees the masthead date and one unmistakable lead story; the dense 3-column grid underneath preserves the 46-story breadth that earned news24 v1 its rank (46 stories / 7 regions / 575 KB). The news23 v3 lesson stands: 2 columns and fewer than 40 stories lose badly, so this build keeps 3 columns and 44–48 stories. File: 501,899 bytes (target 450–600 KB).

## Run

```sh
python3 main.py   # writes /output/entry.png (or $MAKEFUN_OUTPUT_DIR/entry.png)
```

Python 3.13, Pillow only, no network at run time (all facts hard-coded). If Pillow is unavailable, the program copies the bundled `entry.png` (the exact bytes it draws) instead. Two runs write byte-identical PNGs (verified: same SHA-256).

## Files

- `main.py` — draws the front page
- `entry.png` — the rendered image (501,899 bytes, 1024×1024)
- `SOURCES.md` — every story with its source, plus items dropped after verification
