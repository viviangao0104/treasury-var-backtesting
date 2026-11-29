# Treasury VaR Backtesting

This project tests how assumptions about yield-curve movements affect one-day Value at Risk forecasts for a 2-year Treasury exposure hedged with a 10-year Treasury short. It compares three historical-simulation specifications across hedge ratios and estimation windows, then investigates where the forecasts underestimate losses.

Developed for the FINA 6492 Team 5 group project. The repository contains the implemented modeling and backtesting workflow, source data, executed notebook, and analysis outputs for team review.

![Model comparison at the 500-observation window](outputs/figures/02_model_comparison.png)

## Research design

| Setting | Specification |
| --- | --- |
| Data | FRED DGS2 and DGS10 daily Treasury yields, 2015–2025 |
| Portfolio | Fixed 2-year long DV01 of $1,000 per basis point, offset by a 10-year short |
| Hedge ratios | 0%, 50%, and 90% of parallel DV01 |
| Forecast | One-day 99% upper loss quantile |
| Estimation windows | 250 and 500 common yield-change observations |
| Common evaluation period | January 3, 2017 through December 31, 2025 |
| Evaluation size | 2,249 dates per configuration, 18 configurations, 40,482 forecasts |

For hedge ratio h, hypothetical daily loss is computed as

```text
loss = 1,000 × change_in_2Y_yield_bp − h × 1,000 × change_in_10Y_yield_bp
```

Positive values represent losses. The hedge ratio measures the share of parallel rate sensitivity offset by the short position.

## Models

1. **Parallel shift** applies each historical 10-year yield change to both maturity exposures.
2. **Calibrated single factor** estimates an OLS regression of 2-year yield changes on 10-year changes, including an intercept, and uses the fitted short-end changes to construct scenarios.
3. **Two maturity points** uses paired historical changes in both yields from the same observation dates.

The calibrated single-factor specification omits regression residuals from simulated scenarios. Its performance measures the consequences of this specific modeling choice. Residual standard deviation is recorded for diagnostics. Adding a residual distribution would require a separate benchmark specification.

Every forecast uses observations strictly before its evaluation date. The two estimation windows share the same out-of-sample dates. The notebook checks unit conversions, component loss reconciliation, date alignment, and forecast independence from future shocks.

## Selected results

For the 90% hedge and 500-observation window, the saved run produced the following results.

| Model | Exceptions | Exception rate | Mean quantile loss in USD |
| --- | ---: | ---: | ---: |
| Parallel shift | 778 | 34.59% | 794.18 |
| Calibrated single factor | 502 | 22.32% | 540.40 |
| Two maturity points | 31 | 1.38% | 111.66 |

The nominal exception target is 1%. Retaining both maturity shocks substantially improves coverage and quantile loss in this hedge configuration. These are results for the fixed-exposure design and saved historical sample. Model adequacy also depends on stress behavior and the assumptions described below.

Evaluation includes exception frequencies, average VaR, mean pinball loss, exact binomial coverage diagnostics, sensitivity to the window length, and analysis of March 2020 and calendar 2022.

## Run the notebook

Use Python 3.10 or later. Local execution was verified with Python 3.12. The notebook includes saved outputs for immediate review.

```bash
git clone https://github.com/viviangao0104/treasury-var-backtesting.git
cd treasury-var-backtesting
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab Team5_Treasury_VaR.ipynb
```

On Windows, activate the environment with `.venv\Scripts\activate`. Access to this private repository requires an authorized GitHub account.

Select the environment's Python kernel and run all cells in order. The configuration cell controls the sample dates, confidence level, hedge ratios, and windows. Keep the notebook's working directory at the repository root.

The supplied raw snapshot supports offline data reproduction once dependencies are installed. Setting `REFRESH_DATA=True` downloads a new snapshot. Regenerating results overwrites generated files in `outputs`. FRED revisions can change results after a refresh.

## Repository contents

```text
Team5_Treasury_VaR.ipynb   Executed analysis and explanatory notes
requirements.txt          Python runtime dependencies
START_HERE.txt            Running instructions and team handoff
data/                     Raw FRED snapshot and source provenance
outputs/                  CSV results and run metadata
outputs/figures/          Five exported PNG charts
```

The primary outputs are

| File in outputs | Purpose |
| --- | --- |
| `daily_backtest.csv` | Daily forecasts, component losses, exception flags, and quantile scores |
| `model_summary.csv` | Metrics for all 18 model, hedge, and window combinations |
| `stress_summary.csv` | Evaluation in the preselected stress periods |
| `largest_loss_case.csv` | Largest-loss day for the 90% hedge and the preceding forecasts |
| `portfolio_exposures.csv` | DV01 assumptions for each portfolio |
| `data_dictionary.csv` | Definitions of the daily output fields |
| `run_manifest.json` | Run settings, source hash, and recorded package versions |

CSV tables open in Excel. Rates are stored as fractions, so `0.01` means 1%.

## Assumptions and interpretation

Fixed DV01 gives a linear approximation to a constant-exposure position. Maintaining that exposure implicitly requires rebalancing. The design omits convexity, carry, financing, transaction costs, and security-specific valuation. The maturity-point exposure representation approximates curve risk.

The historical snapshot may contain revised data. The code aligns common observation dates, records missing observations, and audits long calendar gaps. Exact binomial coverage calculations assume independent exceptions, while volatility clustering can create dependence. Treat the p-values as diagnostics and inspect the timing of losses. Comparisons of quantile scores are descriptive and should be made within the same hedge setting.

## Data sources

* Federal Reserve Board, H.15 via FRED, [2-year constant-maturity Treasury yield](https://fred.stlouisfed.org/series/DGS2).
* Federal Reserve Board, H.15 via FRED, [10-year constant-maturity Treasury yield](https://fred.stlouisfed.org/series/DGS10).
* Basel Committee on Banking Supervision (1996), [Supervisory framework for backtesting](https://www.bis.org/publ/bcbs22.htm), for historical methodological context.

The source JSON in `data` records the actual download URL, retrieval timestamp, and SHA-256 checksum. The download endpoint returned a longer raw history, which the notebook explicitly filters to the requested sample.
