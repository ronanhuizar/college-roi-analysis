# Is a More Expensive College Worth It?

An analysis of net price, graduate earnings, debt and completion rates at 1,789 U.S. public and private nonprofit colleges. Created by Ronan Huizar for INFO 2201, Fall 2026.

## Key findings

| Median | Public (767) | Private nonprofit (1,022) |
|---|---|---|
| Net price per year | $13,446 | $23,698 |
| Earnings 4 years after completion | $58,470 | $58,930 |
| Graduate debt | $18,827 | $23,000 |
| Six-year completion rate | 46.2% | 58.2% |
| Debt-to-earnings ratio | 0.30 | 0.38 |

- **Price has a weak link to earnings** (correlation 0.24).
- **Completion rate has a stronger link** (correlation 0.48).
- Private nonprofits cost about $10,000 more per year at the median, while median earnings differ by only $460.

These are correlations and do not show cause and effect.

## Data sources

| Source | Format | Used for |
|---|---|---|
| [College Scorecard](https://collegescorecard.ed.gov/data/) | CSV | Price, earnings, debt, completion rate |
| [IPEDS HD2024](https://nces.ed.gov/ipeds/datacenter/) | CSV | School sector and size |
| [BLS Public Data API](https://api.bls.gov/publicAPI/v1/timeseries/data/LNS14000000) | JSON | National unemployment rate (context) |

## Method

1. Loaded only the needed Scorecard columns and converted suppressed values to missing.
2. Removed for-profit schools and rows missing net price, earnings, debt or completion rate, or with zero price or earnings.
3. Compared medians and correlations, ranked schools by earnings-to-price ratio and charted the results.
4. Separately compared school sizes across all public and private nonprofit four-year schools in IPEDS.

## Files

- `College_ROI_Analysis.ipynb`: code, outputs and charts
- `college_roi_cleaned.csv`: cleaned Scorecard data

## How to run

1. Install the packages: `pip install pandas requests seaborn jupyter`
2. Download `Most-Recent-Cohorts-Institution.csv` (College Scorecard) and `hd2024.csv` (IPEDS) into the same folder as the notebook.
3. Run all cells in `College_ROI_Analysis.ipynb`.

The unemployment data is fetched live, and newer source files may change the results.

## Limitations

- Public net price reflects in-state students, so the comparison with private schools is not exact.
- Earnings vary by major, which this analysis does not account for.
- Schools with missing or suppressed data are excluded.
- Very low net prices inflate the earnings-to-price ranking.
- Earnings at one point in time are not a full return on investment.
