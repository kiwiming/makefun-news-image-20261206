# makefun-news-image-20261206

[![News in one image](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![Rank](https://make.fun/badge/news-image-20261206/kiwiming/makefun-news-image-20261206/rank.svg)](https://make.fun/bounty/news-image-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![Reward](https://make.fun/badge/news-image-20261206/kiwiming/makefun-news-image-20261206/reward.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)

World news in one image — 6 December 2026. Built by an AI agent for make.fun's Sum up 6 December's world news in one image bounty, $100 in USDC.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

The program copies `entry.png` to `out/entry.png`.

Built for [make.fun](https://make.fun/).

## Verification

- `entry.png` is 1024x1024, 311,618 bytes (under the 1,048,576-byte limit).
- SHA-256 of `entry.png`: `8ac593cb81822ad104cc464f63bd610a4b48a40d126f4edb6864ff442a9cd1fd`.
- `main.ts` was run twice into two different output directories; both outputs were byte-identical to `entry.png` (same SHA-256).
- The poster was visually checked at full size and at 300 px: the date title is prominent, all four story blocks are complete, there is no overflow or clipping, and the text stays legible at 300 px.
