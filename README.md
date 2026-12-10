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

## Excel campaign decision model

The workbook translates the experiment's revenue estimates into a repeatable decision about a proposed send. Choose a campaign and enter the planned number of assigned customers, contribution margin, and campaign cost per assigned customer. The model shows estimated net incremental contribution and the break-even cost per assigned customer under three lift scenarios. A sensitivity grid shows how net contribution changes as campaign cost and contribution margin vary.

| Model component | Calculation or purpose |
|---|---|
| Experiment Inputs | Two campaign rows with the estimated revenue lift and its lower and upper confidence bounds in dollars per assigned customer |
| Campaign Decision | Uses `XLOOKUP` to select the campaign's lift estimates and applies the planned audience, margin, and campaign cost |
| Sensitivity | Varies campaign cost and contribution margin at base-case lift and highlights estimated losses |

Break-even campaign cost per assigned customer equals **revenue lift per assigned customer × contribution margin**. Estimated net incremental contribution equals **planned assigned customers × (break-even cost per assigned customer − campaign cost per assigned customer)**.

At 1,000 assigned customers, a 40% margin, and a $0.25 campaign cost per assigned customer, the model returns **+$57.93** in the base case and **−$55.94** in the conservative case for the men's email. The women's email returns **−$80.24** in the base case. These examples reconcile the workbook's calculations with the Python estimates. The scenarios use the point estimate and the bounds of its pointwise 95% confidence interval. They assume the historical two-week lift applies to a comparable future audience and use the same entered margin and cost in each scenario.

## PowerPoint executive briefing

The seven-slide briefing frames a simulated decision for a retail marketing director. It explains the no-email comparison in plain language, summarizes revenue and targeting findings, and recommends a follow-up randomized send. The decision before scaling is whether the send generates positive net contribution after actual campaign costs. Technical detail and uncertainty estimates are in the speaker notes.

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

### Export the Excel model inputs

After running the revenue-lift section of [02_campaign_lift.ipynb](02_campaign_lift.ipynb) from the repository root, run the following in a new cell to export the two campaign rows. The workbook uses these values at full precision and applies rounding only for display.

```python
from pathlib import Path

model_columns = {
    "email_arm": "campaign",
    "lift_per_assigned_customer_$": "revenue_lift_per_customer",
    "ci_95_low_per_customer_$": "revenue_lift_ci_low",
    "ci_95_high_per_customer_$": "revenue_lift_ci_high",
}
export_path = Path("outputs/campaign_model_inputs.csv")
export_path.parent.mkdir(exist_ok=True)
revenue_results[list(model_columns)].rename(columns=model_columns).to_csv(
    export_path, index=False
)
```
