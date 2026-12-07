# Marketing Campaign Incrementality & Customer Targeting

## Executive summary

A randomized retail email experiment assigned 64,000 customers to a men's merchandise email, a women's merchandise email, or no email. The primary outcome was two-week spend per assigned customer, including zero spend.

| Campaign vs. no email | Incremental revenue per 1,000 assigned customers (95% CI) | Additional conversions per 1,000 (95% CI) | Break-even cost per customer at 40% margin (95% CI) |
|---|---:|---:|---:|
| Men's merchandise | $770 ($485–$1,055) | 6.81 (5.01–8.64) | 31¢ (19–42¢) |
| Women's merchandise | $424 ($169–$680) | 3.11 (1.50–4.75) | 17¢ (7–27¢) |

Both campaigns showed positive lift versus no email on revenue and conversion after Holm correction within each outcome. The reported intervals are pointwise. The men's email had the larger point estimate. A direct comparison would be needed to establish superiority.

**Recommendation.** Prioritize the men's email for a follow-up randomized send if actual expected cost is comfortably below its break-even threshold at the retailer's contribution margin. Keep a no-email holdout and measure actual contribution and campaign cost. Use the overall audience for planning. The omnibus recency interaction test (p = 0.396) and campaign-specific tests (Holm-adjusted p = 0.694 each) provided insufficient evidence for targeting by recency.

**Limitations.** The experiment measures outcomes over two weeks for prior customers of one retailer. The recency subgroup estimates are exploratory. Margin and cost scenarios are hypothetical, and the intervals describe sampling uncertainty conditional on a fixed margin. Realized profitability and longer-term effects are unknown.

## Reproduce the analysis

1. Install dependencies in a Python 3.12 environment with `python -m pip install -r requirements.txt`.
2. Download the [Hillstrom dataset mirror](https://hillstorm1.s3.us-east-2.amazonaws.com/hillstorm_no_indices.csv.gz), extract the CSV, and save it as `data/hillstorm_no_indices.csv`.
3. Launch `jupyter lab` from the repository root. Open each notebook and run all cells.

| Notebook | Contents |
|---|---|
| [01_data_validation.ipynb](01_data_validation.ipynb) | Schema, outcome consistency, assignment counts, baseline balance, and arm totals |
| [02_campaign_lift.ipynb](02_campaign_lift.ipynb) | Intention-to-treat revenue and conversion effects, Welch and Newcombe intervals, and Holm-adjusted inference |
| [03_recency_segment_lift.ipynb](03_recency_segment_lift.ipynb) | Same-band comparisons, pointwise intervals, HC3 joint interaction tests, and Holm-adjusted follow-up tests |
| [04_break_even_analysis.ipynb](04_break_even_analysis.ipynb) | Break-even campaign cost under 20%, 40%, and 60% assumed contribution margins |

Data credit goes to Kevin Hillstrom's [MineThatData Email Analytics and Data Mining Challenge](https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html). See the [field reference](https://www.uplift-modeling.com/en/latest/api/datasets/fetch_hillstrom.html#fields).
