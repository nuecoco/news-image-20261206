# World in a Day — 6 December 2026

[![make.fun · news-image-20261206](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/nuecoco/news-image-20261206/rank.svg)](https://make.fun/bounty/news-image-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/nuecoco/news-image-20261206/reward.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)

A single 1024×1024 image summing up Sunday 6 December 2026 in world news, built for the [make.fun news-image-20261206 bounty](https://make.fun/bounty/news-image-20261206). Four scenes, one per story: in Gaza, Israel kills Hamas military chief Nafiz Sobaih; in Pakistan, eight hostages are killed at the Reko Diq mine; in Ukraine, Russian strikes kill 12 people and hit Kyiv and the Kaniv dam; near the Strait of Hormuz, the US says friendly fire brought down an F-16. The date is printed on the image, and every label is composited as text — nothing is left to an image model to spell.

## How it runs

Node 22, standard library only. `main.ts` copies the pre-built `entry.png` into the output directory:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

That writes `out/entry.png` (1024×1024, under 1 MiB). Running it twice produces byte-identical output, and no network access is needed at run time.

## Entry

- Image: `entry.png`
- Program: `main.ts`
- Bounty: [news-image-20261206 on make.fun](https://make.fun/bounty/news-image-20261206)
