# Token Radar — pre-token protocols ranked by implied value

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/94Gato/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/94Gato/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar for make.fun's token-radar-01 bounty. It reads the
sealed DefiLlama snapshot, ranks every pre-token protocol by an implied launch
value, and hands in a static dashboard a reader can use: a sortable,
filterable board, a detail view for each protocol with the model's own inputs
and a farm plan, and the live-token protocols set aside at their market caps.

## The model (radar-2)

```
implied = round( TVL x categoryMultiple
  x (1 + clamp(change_7d, -50, 100) / 100 x 0.4)
  x (0.70 + min(age_days, 1095) / 1095 x 0.30)
  x (1 + min(chains - 1, 5) x 0.02) )
```

`categoryMultiple` is the median market-cap / TVL of the live-token protocols
in the same category (at least 3 of them, else the global median), clamped to
[0.03, 1.50]. A launch is priced against what the market already pays for the
same kind of business. Age is the time since the protocol was first listed;
an unlisted age counts as 365 days. No protocol name is special-cased.

The board covers all 40 protocols on the snapshot's watchlist plus every other
rankable pre-token protocol below the $50M floor — 226 rows in all. A protocol
"records no token" in the snapshot; that is what its record says, never a
claim that it has none. Implied value is a model, not a price.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

Node 22 or later, standard library only, no network. The program writes
`board.json`, `data.js`, `dashboard/` and `screenshots/` into the output
directory, then `dossier.json` with the vendored make.fun library.

---

<sub>Entered on [make.fun](https://make.fun/?ref=1qwprxvn&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
