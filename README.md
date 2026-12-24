# Are prediction-market contracts mispriced?

Write-up and a game based on the idea on my website: <https://ridders77.github.io/prediction-markets/>

A calibration study of Polymarket and Kalshi: **170,000+ resolved markets collected, 50,000 priced
a week before close**. It asks two questions:

1. **Replication:** do these markets show a favourite-longshot bias (cheap "longshot" contracts
   overpriced, favourites underpriced)?
2. **New question:** has the bias shrunk since the 2026 papers that documented it?

Python (pandas, NumPy, Matplotlib) on public APIs only, with 95% event-bootstrap intervals, a
power calculation and a primary test whose settings were fixed in advance.

![Kalshi price against actual win rate](results/reliability_kalshi.png)
*Kalshi: market price against the share of contracts that actually won, at four horizons before
close. Dashed line = perfect calibration; bars = 95% event-bootstrap intervals.*

## Key findings

- **Overall, prices are well calibrated.** The 7-day calibration slope is 1.00 (0.97 to 1.03) on
  Polymarket and 1.03 (0.99 to 1.08) on Kalshi, where 1 means perfectly priced.
- **The average hides a split by volume.** Low-volume markets show the bias (slopes 1.24 and
  1.16). High-volume markets show the reverse (0.88 and 0.89).
- **Kalshi longshots lose money.** Contracts priced at 15¢ or less, 7 days before close,
  returned −35% before fees (n = 7,499). That is a pricing bias, not a tradeable edge once fees and spreads are paid.
- **The bias has not shrunk since the papers.** The Polymarket slope rose (+0.10, 0.03 to 0.18),
  and the rise comes from a change in which markets exist, not from a change in how similar
  markets are priced.

Full write-up: [`results/report.md`](results/report.md). Every table:
[`results/tables.md`](results/tables.md). Every judgement call: [`DECISIONS.md`](DECISIONS.md).

## Method in brief

- **Data.** 99,778 binary Polymarket markets and 73,388 Kalshi markets, from the platforms'
  public APIs. Random samples are seeded and drawn month by month, and every download step is
  resumable.
- **Measure.** For each market, the price p at 1, 7, 30 and 90 days before close. A logistic
  regression, logit P(won) = a + b·logit(p), gives the calibration slope b. A slope of 1 is
  perfect pricing, and a slope above 1 means longshots are overpriced and favourites underpriced.
- **Inference.** 95% percentile bootstrap intervals from 2,000 resamples of whole events, since
  markets in one event are correlated. A power calculation gives the smallest change in slope
  the before/after test could detect.
- **Checks.** `verify.py` recomputes the headline numbers by an independent route, and the
  report lists what was and was not verified.

**How this was built:** the data pipeline and analysis were written with an AI coding assistant
(Claude Code) from a brief I wrote ([`claude_code_prompt.md`](claude_code_prompt.md)). The
research questions, the pre-set rules and the interpretation are mine.

## What is here

| File | What it does |
|---|---|
| `download_polymarket.py` | Lists closed Polymarket markets, samples them, downloads reference prices |
| `download_kalshi.py` | Lists Kalshi events, samples them by month, downloads their markets and candles |
| `apiutil.py` | Shared HTTP helper: at most 4 requests in flight, back-off on 429/5xx, stops if a source keeps refusing |
| `analyse.py` | All tables, the power calculation, charts |
| `verify.py` | Independent re-computation of the headline numbers |
| `data/` | Not included (~1.5 GB); the download scripts recreate it |
| `results/` | `report.md` (the write-up), `tables.md` (every table), `results.json`, `csv/`, three charts |
| `claude_code_prompt.md` | The original brief |


## Requirements

Python 3.10 or later, plus:

```
python -m pip install numpy pandas matplotlib
```

No accounts or API keys are needed. Everything is read-only public market data.

## Rerunning from scratch

Run from this folder, in this order. Every download stage is resumable: if it is interrupted,
run the same command again and it carries on from where it stopped.

```
python download_polymarket.py markets
python download_polymarket.py prices
python download_kalshi.py series
python download_kalshi.py events
python download_kalshi.py markets
python download_kalshi.py candles
python analyse.py
python verify.py
```

Rough timings on a home connection: Polymarket listing 55 minutes, Polymarket prices 30 to 40
minutes (batch requests), Kalshi events listing 55 minutes, Kalshi markets 80 minutes, Kalshi
candles about 4 hours for everything (Kalshi allows only about four requests a second without a
key), analysis 35 minutes, verification 5 minutes.

The Kalshi candle stage fetches the 7-day horizon first, then 30, 90 and finally 1 day (a random
25,000 markets), so an interrupted run still has the horizons that matter most.

To send a long download to the background on Windows and keep a log:

```
Start-Process python -ArgumentList '-u','download_polymarket.py','prices' -RedirectStandardOutput logs\pm_prices.log -RedirectStandardError logs\pm_prices.err -WindowStyle Hidden
```

## Things to know before rerunning

- **A rerun will not reproduce the same numbers exactly.** New markets resolve every day, and the
  Kalshi boundary between "live" and "historical" data moves forward. The random samples use a
  fixed seed, but they are drawn from whatever the listing returns on the day.
- **To rerun only the analysis** on the saved data, run `python analyse.py`. It is deterministic.
- **To start a download again from nothing**, delete the relevant files in `data/` first
  (including the `*_state.json`, `polymarket_sample_ids.txt` and `kalshi_sampled_events.csv` files,
  which freeze the sample).
- `N_BOOT=200 python analyse.py` (or `$env:N_BOOT=200` in PowerShell) gives a quick test run with
  fewer bootstrap resamples. The reported results use 2,000.
