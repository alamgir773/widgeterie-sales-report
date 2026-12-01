# Revenue grew 12%, but units sold stayed flat: four decisions from 60 messy Excel tabs

Python (pandas, matplotlib, python-docx) · 396,978 order lines from 60 Excel tabs, 2020 to 2024 · Fictional company, simulated data (Savila Education case study) · [Technical documentation](TECHNICAL_DOCUMENTATION.md)

## What's in this repository

| File | What it is |
| --- | --- |
| `README.md` | This page: the business case and the recommendations |
| [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) | The data, the business inputs, the issue and assumption logs, and how each number is calculated |
| [images/](images/) | The charts on this page: [chart 1](images/chart_1_revenue_units.png), [chart 2](images/chart_2_peak_stock.png), [chart 3](images/chart_3_retiring_sku.png), [chart 4](images/chart_4_backup_agreement.png) |

> **Executive summary**
>
> La Widgeterie makes 20 industrial parts and sells them to 275 wholesalers across France. Its managers faced four decisions:
>
> - whether to renew a sales bonus plan,
> - when to start building stock for the busiest months,
> - whether to drop one part,
> - whether to protect the company against a wholesaler at risk of failing.
>
> The answers were in five years of sales data spread across 60 messy Excel tabs. Taking the role of a supply chain analyst, I cleaned and combined the data in Python, applied the business rule for each decision, and generated a decision report from the results.
>
> **My main recommendation to the COO:** do not renew the €250K-a-year sales bonus plan, and do not raise it to €400K. Revenue grew 12% from 2020 to 2024, but units sold did not grow after the plan started in 2022: 2.09M units a year before the plan, 2.07M with it. The revenue growth came from price: every part's price rose 3% a year.
>
> **The other three decisions:**
>
> - **Start building stock in July,** so that 119,834 units are ready on 1 November.
> - **Keep SKU-9325.** Dropping it saves €150K a year but loses €262K of margin.
> - **Sign the €15K backup agreement with Payet,** another wholesaler in Carpentier's city. Carpentier is only 2.4% of company revenue but 37.6% of its region. At a 25% risk of failure, the agreement is worth €8,734 a year more than it costs.

## The four decisions

For each decision I asked one question:

1. Did we sell more units after the bonus plan started?
2. When must the plant start building stock?
3. What would we really lose by dropping SKU-9325?
4. How exposed are we if Carpentier fails?

### 1. Don't renew the sales bonus plan: units sold did not grow

![Units sold and revenue by year](images/chart_1_revenue_units.png)

The plan should not be renewed, and its budget should not rise to €400K. Since it started in 2022, La Widgeterie has sold slightly fewer units a year, not more: 2,074,701 on average from 2022 to 2024, against 2,088,694 in 2020 and 2021 (−0.7%). Over those three years, the plan cost €750,000.

The chart shows the gap. Revenue (orange line) rises every year, while units sold (bars) stay almost flat, and the average with the plan (blue dashed line) is below the average before it (grey dashed line). The units axis starts at 2.03M, so the bars exaggerate small differences: the change in units is less than 1% in either direction.

The 12% growth the head of sales points to is real in revenue, but units sold were 0.7% lower in 2024 than in 2020. The difference is price. The average price per unit rose 12.8%, from €11.36 to €12.82, mainly because every one of the 20 parts went up 3% each year.

If sales needs an incentive, it should be measured in units sold, because revenue rises with prices on its own. This data can't tell what volume would have been without the plan, for example if the market shrank.

### 2. Start building stock in July: 119,834 units ready by 1 November

![Average monthly demand against plant capacity](images/chart_2_peak_stock.png)

The plant can start building stock as late as July, and must have 119,834 units in the warehouse on 1 November. November and December are the only months above the plant's capacity of 190,000 units a month. On average, they need 61,480 and 58,354 units more than the plant can make.

Working back from October, the spare capacity of August to October covers 99,937 units. The remaining 19,897 units must be built in July:

| Month | Units to build | Stock at end of month |
| --- | ---: | ---: |
| July | 19,897 | 19,897 |
| August | 57,991 | 77,888 |
| September | 20,777 | 98,665 |
| October | 21,169 | 119,834 |

If any single past year repeated, the stock needed would range from 108,612 to 130,434 units, so a safety buffer is worth agreeing.

### 3. Keep SKU-9325: dropping it saves €150K a year but loses €262K of margin

![Margin lost compared with savings](images/chart_3_retiring_sku.png)

Keep SKU-9325. Dropping it would cost €112,039 more in margin each year than it saves.

Dropping it would save €150,000 a year, but the company would lose €262,039 of margin:

- €112,314 on SKU-9325 itself,
- €149,725 on other parts that four wholesalers would move to a competitor.

SKU-9325 alone is only 1.4% of revenue, so dropping it looks like a cheap cut. But four wholesalers buy it in the same orders as other parts, and they said they would move every order that includes it. Those orders hold €499,084 of sales of other parts.

The margin lost is larger than the savings in every year from 2020 to 2024. Dropping the part would only pay off if fewer than 25.2% of those other-part sales were really lost.

### 4. Sign the backup agreement with Payet: Carpentier is 37.6% of its region

![Expected margin saved by the agreement at each failure probability](images/chart_4_backup_agreement.png)

The backup agreement with Payet, another wholesaler in Carpentier's city, is worth its €15,000 a year.

Carpentier is only 2.4% of La Widgeterie's revenue, but 37.6% of Bourgogne-Franche-Comté. In that region, it buys more than 40% of the sales of 7 of the 20 parts, up to 45.6% for SKU-2972.

Carpentier's yearly margin is €189,871. If it fails, the agreement keeps 80% of that business instead of 30%, which saves €94,935 of margin. With a 25% chance of failure within a year, the expected margin saved is €23,734, so the agreement is worth €8,734 a year more than its cost. It stays worth signing as long as the chance of failure is above 15.8%.

## Recommendations

| Priority | Action | Expected impact | Metric to track | Owner |
| --- | --- | --- | --- | --- |
| 1 | Don't renew the sales bonus plan, and don't raise it to €400K | Saves €250,000 a year (€400,000 with the budget the head of sales asked for), on a plan with no increase in units sold | Units sold per year, against 2,088,694 (the average before the plan) | COO, with the head of sales |
| 2 | Sign the €15,000 backup agreement with Payet now, after confirming Payet can absorb the extra volume | €8,734 a year of expected net benefit, and 80% of Carpentier's business kept if it fails | Carpentier's payment delays, and the insurer's failure estimate: below 15.8%, the agreement is no longer worth renewing | CFO, with the head of sales |
| 3 | Build 19,897 units in July, then run the plant at full capacity from August to October | 119,834 units in stock on 1 November, so November and December orders are delivered on time, with no stock held before July | Stock against plan on the 1st of each month, and late deliveries in November and December | Plant manager |
| 4 | Reject the proposal to retire SKU-9325, and review its price instead | Keeps €262,039 of margin a year, €112,039 more than the cut would save, and the four wholesalers' €499,084 of other orders | Orders and margin from the four wholesalers | CFO, with the head of sales |

## Assumptions, limits and what needs further investigation

**Business inputs**

- The margin is 30% of sales for every part (the company's figure).
- The stock plan uses the average of each month over the five years (the COO's rule), with no stock on hand before July.
- The savings, the plant capacity, the chance of failure, the retention rates and the survey answers come from the business, not from the data.

**Assumptions**

- The order files contain every order from 2020 to 2024.
- Next year will look like 2024, the last full year, which decisions 3 and 4 use.
- The 1.65% of missing sales are estimated as quantity × that part's average price that year.

**Limits**

- These are orders from wholesalers, not what end customers buy.
- Sales are not true demand. Orders lost when the plant was full are missing, so the real peak may be higher.

**What needs further investigation**

- What did the bonus plan reward (targets, products, customers), and how did the market move? This would show whether units would have fallen without it.
- Why has volume not grown in five years?
- Would the four wholesalers really move their orders if SKU-9325 were dropped?
- Can SKU-9325's handling cost be cut without dropping the part? The €150,000 of savings would still be worth having.
- Which other wholesalers are, like Carpentier, small for the company but large in their region?

## About the data

The 396,978 order lines came from 60 monthly Excel tabs with typos and gaps. 6,541 sales were missing (1.65%), and the 20 part codes were written 60 different ways.

- **Missing sales:** I filled them with each part's average price that year, and flagged them so they can be reviewed separately.
- **Regions:** I checked that no order line was lost when the regions were added.
- **Automation:** the notebook rebuilds every number, chart and the Word decision report from the raw files, so the analysis can be rerun when new data arrives.

The data work and the formulas are in the [technical documentation](TECHNICAL_DOCUMENTATION.md), and the full analysis is in the [notebook](La_Widgeterie_Part_B_Reason_and_Decision.ipynb).

**Contact:** Alamgir Hossan Patwary · [LinkedIn](https://www.linkedin.com/in/mohammad-alamgir-hossan-patwary)
