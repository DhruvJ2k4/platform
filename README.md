# What did the market know on Tuesday?

A split announced on Wednesday should never influence a Tuesday decision. I built a point-in-time data platform for Indian equities to keep those two views of history separate.

[![Illustrative prices with future observations excluded](.github/readme/ledger.svg)](https://dhruvj2k4.github.io/work/market-data/)

**[Move the market close](https://dhruvj2k4.github.io/work/market-data/)** · [Inspect the golden test](tests/golden/test_golden_universe.py) · [Run the fixtures](#run-the-tests)

## One event, two dates

| As of close | Information available in this example |
|---|---|
| Tuesday | No public announcement of a split |
| Wednesday | A two-for-one split has been announced |
| Friday | The split takes effect and prices need a consistent share basis |

The example uses fictional data. The pipeline keeps the publication date alongside the event date and reports exclusion reasons when building a historical universe.

## Pipeline guarantees

<p><img src=".github/readme/how.svg" width="100%" alt="Daily files in three formats are kept as they are, then parsed or stopped, then turned into seven checked tables. You ask what you could buy on a date. The output explains which shares qualify and why others are excluded"></p>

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
uv sync --locked --all-extras --dev
uv run pytest               # unit, property, golden and integration tests on local fixtures
uv run platform --help      # the four commands
```

## Source data and scope

The release covers end-of-day data for India’s National Stock Exchange, from ingestion through historical queries. Fixtures are included. Supply authorized historical files for real datasets. The exchange restricts automated downloads, so check source permissions before running ingestion.

Backtesting, signal generation and trading sit outside the current data layer. See the [design index](docs/design/00-INDEX.md) for the broader architecture.

Please ask before reusing this code.
