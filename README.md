[![make.fun bounty](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/kahao84/news-image-20261127-v3/rank.svg)](https://make.fun/bounty/news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/kahao84/news-image-20261127-v3/reward.svg)](https://make.fun/bounty/news-image-20261127)

# The World in One Image — 27 November 2026 (v3)

Sum up Friday 27 November 2026's world news in one 1024×1024 image:
42 stories, 11 regions, 18 fields — every story verified against reporting
dated Friday 27 November 2026.

## What's on the page

- **13 numbered feature cards**, each with a drawn scene, a confidence
  label (OFFICIAL / CONFIRMED / REPORTED / ON RECORD), a two-line summary
  and a WHY IT MATTERS line: the US disabling an Iran blockade-runner,
  China's stock surge, New Zealand's 65–65 deadlock, Russia's 155-drone
  night, Germany's €556bn budget, the Mackenzie verdict, Canada's Bill 21
  ruling, the UN's 16 hunger hotspots, the MSF clinic strike in Gaza,
  India's bigger parliament, Malinin's skating record, Mexico's DEA
  protest and France slipping into recession.
- **THE DAY, HOUR BY HOUR** — a UTC timeline of the day.
- **THE DAY IN NUMBERS** — 155 drones, 65–65, 16 hotspots, €556bn,
  114.81, 123 counts.
- **DATE CHECK** — the stories deliberately left out because they belong
  to Thursday 26 November (or earlier), or have not happened yet.
- **WHERE IT HAPPENED** — a numbered dot world map (numbers only, so
  labels never collide).
- **ALSO ON FRIDAY** — 29 more stories, grouped by region.

## How it runs

`main.ts` (Node 22) decodes the single-line base64 `entry.b64` and writes
`/output/entry.png`. No network, no clock, deterministic: two runs produce
byte-identical output.
