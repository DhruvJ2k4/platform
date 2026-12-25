<p><img src=".github/readme/banner.svg" width="100%" alt="Market data platform, with rows of prices being built up and locked in"></p>

Before you can test a trading idea on old prices, you need old prices you can trust. This builds that record for Indian shares: years of daily price files, cleaned the same way every time, and able to answer one question honestly. *What would I have known on that day?*

[Why that question matters](#why-that-question-matters) &nbsp; [How it works](#how-it-works) &nbsp; [Run the tests](#run-the-tests) &nbsp; [What's missing](#what-it-cant-do-yet)

**August 2026: paused at the data layer.** The trading engine that was meant to sit on top is designed and not built.

## Why that question matters

Say you test an idea on every company that's on the exchange today. It'll look great, because the companies that went bust aren't in your list. Or you use a stock split that was announced on Friday to make a decision on Tuesday. Both mistakes are easy to make, and both make a bad idea look like a good one.

So here every fact carries the date it became known. Ask for a day in the past, and you only get what was public by then, including companies that have since disappeared or changed their name.

## How it works

<p><img src=".github/readme/how.svg" width="100%" alt="Daily files in three formats are kept as they are, then parsed or stopped, then turned into seven checked tables. You ask what you could buy on a date. The trading engine is designed but not built"></p>

- **Raw files are never edited.** Everything else is rebuilt from them, so a mistake in the cleaning can always be undone.
- **It stops when it's unsure.** The exchange has changed its file format over the years. If a file doesn't match a known format exactly, the build fails and nothing is published.
- **All or nothing.** The seven tables are swapped in together, so you never read half of an update.

| Read first | What's in it |
|---|---|
| [`src/quant/curate/universe.py`](src/quant/curate/universe.py) | Which shares you could have bought on a given date, and why the others were left out |
| [`src/quant/curate/master.py`](src/quant/curate/master.py) | Following one company through name changes |
| [`docs/design`](docs/design/00-INDEX.md) | The full design, written before the code |

## Run the tests

You need [uv](https://docs.astral.sh/uv/). It fetches the right Python for you.

```bash
git clone https://github.com/DhruvJ2k4/platform.git
cd platform
uv sync
uv run pytest               # 466 tests, on small sample files in the repo
uv run platform --help      # the four commands
```

## What it can't do yet

- **There's no data in the repo.** The exchange's website terms don't allow automated downloads. Before you use the `ingest` command, make sure you have permission for wherever you point it.
- No backtests, no signals and no trades. Those folders are empty.
- It only knows end-of-day prices, and only for India's National Stock Exchange.

There's no licence file yet, so please ask before you reuse any of it.

---

More by dhruv: [Bias in loan models](https://github.com/DhruvJ2k4/Bias_Detection_Mitigation-ResearchPaper) is about models that look fair and aren't, and [ElectricGuitar101](https://github.com/DhruvJ2k4/electricguitar101) listens to a guitar.
