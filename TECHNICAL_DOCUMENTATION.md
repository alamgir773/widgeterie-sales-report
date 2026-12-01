# Technical documentation

This document explains how the four decisions in the [README](README.md) and in the decision report were produced. It covers:

- the data sources and business inputs,
- the data dictionary and structure,
- the issue and assumption logs,
- the calculation behind every number,
- the outputs, including the Word decision report.

The full code is in the notebook in this repository: [`La_Widgeterie_Part_B_Reason_and_Decision.ipynb`](La_Widgeterie_Part_B_Reason_and_Decision.ipynb).

## Decisions at a glance

| Question | Decision | Main reason |
| --- | --- | --- |
| 1. Renew the sales bonus plan (Objectif Croissance)? | **Do not renew** | Average units per year fell 0.7% (2,088,694 → 2,074,701). The 12% revenue growth comes from price. |
| 2. When does the plant start building for the peak? | **Start in July** | 119,834 units must be in stock on 1 November to cover November and December. |
| 3. Retire SKU-9325? | **Keep** | Retiring loses €262,039 of margin for €150,000 of savings (net −€112,039). |
| 4. Sign the backup agreement for Carpentier? | **Sign** | At a 25% failure risk the expected net benefit is €8,734. Break-even risk is 15.8%. |

## Repository structure

| File | What it is |
| --- | --- |
| `La_Widgeterie_Part_B_Reason_and_Decision.ipynb` | Full pipeline: data preparation, the four decisions, charts and the Word report |
| `La_Widgeterie_Decision_Report.pdf` | The decision report for Sophie Mercier (6 pages) |
| `decision1_bonus_plan.png` … `decision4_carpentier.png` | One chart per decision, used in the report |
| `README.md` | Project summary and the four decisions |
| `TECHNICAL_DOCUMENTATION.md` | This document |

The source data (`supply_data_2020.xlsx` to `supply_data_2024.xlsx`, `stores.xlsx`) and `savila_logo.png` are course material from Savila Education. [Add them to the repository or state where to get them.]

## How to reproduce

1. Open the notebook in Google Colab or Jupyter.
2. Put the five `supply_data` files, `stores.xlsx` and `savila_logo.png` in the same folder as the notebook.
3. Run all cells. The notebook:
   - rebuilds the clean table,
   - prints every number in this document,
   - saves the four charts,
   - writes `La_Widgeterie_Decision_Report.docx`, which is exported to PDF for the repository.

Python packages: `pandas`, `numpy`, `matplotlib`, `openpyxl` and `python-docx` (installed automatically by the report cell if missing).

## Data sources and grain

| File | Table name | One row is | Rows |
| --- | --- | --- | ---: |
| `supply_data_2020.xlsx` to `supply_data_2024.xlsx` (tabs Month_1 to Month_12) | `ORDER_LINES` | one part in one order | 396,978 |
| `stores.xlsx` | `WHOLESALERS` | one wholesaler | 275 |

One `Order_ID` can appear on several rows, because one order can contain several parts (60,000 orders in total). The data covers 20 parts, 275 wholesalers and 11 regions of France.

## Business inputs and business rules

These numbers and rules come from the business, not from the data. Each one is defined once in the notebook, so if one changes, the decisions and the report update when the notebook is rerun.

| Input | Value | Used in |
| --- | --- | --- |
| Margin | 30% of sales, for every part | Decisions 3 and 4 |
| First year of the bonus plan | 2022 | Decision 1 |
| Cost of the bonus plan | €250,000 a year | Decision 1 |
| Bonus plan rule | Renew only if average units per year went up | Decision 1 |
| Plant capacity | 190,000 units a month | Decision 2 |
| Stock plan rule | Use the average of each month over the 5 years (the COO's rule), and build stock as late as possible | Decision 2 |
| Savings if SKU-9325 is retired | €150,000 a year | Decision 3 |
| Wholesalers who would move their orders | Pichon, Bourgeois, De Sousa, Bruneau Coulon S.A. (4 of the 40 surveyed) | Decision 3 |
| Chance that Carpentier fails within a year | 25% | Decision 4 |
| Cost of the backup agreement with Payet | €15,000 a year | Decision 4 |
| Share of Carpentier's business kept if it fails | 30% without the agreement, 80% with it | Decision 4 |

## Data dictionary

**ORDER_LINES** (`supply_data` files)

| Column | Type | Description |
| --- | --- | --- |
| `Date` | Date | Order date, from 2020-01-01 to 2024-12-30 |
| `Order_ID` | String | Order identifier. Repeats for every line belonging to the same order |
| `SKU_Name` | String | Part code, for example `SKU-6682` |
| `Quantity` | Integer | Units of this part in this order |
| `Sales` | Float | Revenue of the order line in € |
| `Location` | String | Wholesaler name. Used to connect to `WHOLESALERS` |

**Columns added during preparation**

| Column | Type | Description |
| --- | --- | --- |
| `Year` | Integer | Year of the order, from the file name |
| `Month` | Integer | Month of the order, from the tab name |
| `Sales_imputed` | Boolean | `True` when `Sales` was missing and has been estimated (6,541 lines). Lets the estimated revenue be reviewed separately |
| `city`, `lat`, `lng`, `region` | String / Float | Added from `WHOLESALERS` by the join |

**WHOLESALERS** (`stores.xlsx`)

| Column | Type | Description |
| --- | --- | --- |
| `location` | String | Wholesaler name, unique |
| `city` | String | City of the wholesaler |
| `lat` | Float | Latitude |
| `lng` | Float | Longitude |
| `region` | String | Region of France |

## Data structure and ERD

- `WHOLESALERS.location` is the Primary Key: each wholesaler appears once in `stores.xlsx`.
- `ORDER_LINES.Location` is the Foreign Key: it tells us which wholesaler each order line belongs to.
- One wholesaler can have many order lines: a one-to-many relationship. The notebook checks this with `validate='many_to_one'` when it joins the tables.

```mermaid
erDiagram

    WHOLESALERS ||--o{ ORDER_LINES : "has order lines"

    ORDER_LINES {
        date Date
        string Order_ID
        string SKU_Name
        int Quantity
        float Sales
        string Location FK
    }

    WHOLESALERS {
        string location PK
        string city
        float lat
        float lng
        string region
    }
```

## Issue log

| Table | Column | Issue | Row count | Solvable? | Resolution | Impact |
| --- | --- | --- | ---: | --- | --- | --- |
| ORDER_LINES | all | Data spread over 5 files and 60 monthly tabs | 396,978 | Yes, from the data | Read all tabs in one loop and added Year and Month | Created one analysis-ready table |
| ORDER_LINES | Sales | Missing values typed as text in several different ways | 3,555 | Yes, from the data | Converted the text placeholders into missing values | `Sales` can now be treated as numeric |
| ORDER_LINES | Sales | Missing sales values | 6,541 of 396,978 (1.65%) | Yes, with an assumption | Filled using quantity × average price of that part that year, and flagged in `Sales_imputed` | Avoided dropping approximately €2.08M of revenue |
| ORDER_LINES | SKU_Name | 60 spellings for 20 part codes | 11,835 | Yes, from the data | Removed incorrect prefixes and suffixes | Each part can now be analyzed consistently |
| ORDER_LINES | Quantity | Lines with quantity equal to 0 | 1,939 | No, needs business context | Kept them because their sales are also 0, and left them out of the price-per-unit average | Avoided modifying records without enough evidence |
| ORDER_LINES | Location | No region on the order lines | 396,978 | Yes, from the data | Left join to `WHOLESALERS` on the wholesaler name | Every order line has a city and a region, needed for decision 4 |

## Assumption log

| Assumption | Why | Rows affected | What changes if it's wrong | How to check it |
| --- | --- | --- | --- | --- |
| The files contain every order from 2020 to 2024 | Every total depends on it | All 396,978 lines | Every total would be too low | Compare yearly totals with the company's sales reports |
| Missing sales are estimated as quantity × that part's average price that year | The average price per unit rises every year (€11.36 in 2020, €12.82 in 2024), so the same year's average is the closest price | 6,541 of 396,978 (1.65%) | The filled amount is €2.08M of €125.45M | Compare with invoices or the price list |
| Sales stand for demand | The data has orders, not requests | All | Orders lost when the plant was full are missing, so the real peak may be higher than in decision 2 | Compare with order backlog or lost-order records |
| Units sold stand for physical volume | The data has no size or weight per part | All | The stock plan could be off if bigger parts sell more at the peak | Get size and weight per part |
| No stock is on hand before the build starts | No stock data is available | Decision 2 | Less needs to be built, so the start can be later | Check warehouse stock in June |
| Next year will look like 2024 (decisions 3 and 4 use 2024 only) | The last full year is the closest to next year | 2024 lines | Totals move with the year chosen | Rerun with another year. For decision 3, the notebook already shows that every year from 2020 to 2024 gives the same decision |
| The four wholesalers move every order that includes SKU-9325, and only those | Their survey answer | Their 2024 orders with SKU-9325 | If more of the 36 others move, the margin lost grows. If fewer of the four move, it shrinks | Follow their orders after a price or catalogue change |
| The 25% failure chance and the 30% / 80% retention rates are right | They are estimates from the business, not data | Decision 4 | The decision changes if the failure chance is below 15.8% | Review with the credit or risk team |

Limits: the data has wholesaler orders and revenue only. There is no end-customer demand, no costs, no stock levels and no delivery dates.

## Calculations

### Preparing the data for analysis

1. **Combine the files.** 5 yearly files × 12 monthly tabs = 60 tabs, read in one loop. Each line gets a Year (from the file name) and a Month (from the tab name). Result: one table of 396,978 order lines.
2. **Turn text into missing values.** Every text value in Sales ("missing", "manquante", "na", "no", "-", "_") becomes a missing value: 3,555 lines. Adding the 2,986 blank cells, 6,541 lines have no sales: 6,541 ÷ 396,978 = 1.65%.
3. **One code per part.** Remove "@" before and "_fr" after each code: 60 spellings become 20 part codes (11,835 lines changed).
4. **Fill the missing sales** (see the assumption log):
   - For each line without sales, price per unit = average of (Sales ÷ Quantity) over the lines of the same part, in the same year, that have sales. Lines with quantity 0 are left out of this average.
   - Filled sales = price per unit × quantity of the line.
   - Result: 6,541 lines filled, €2.08M of the €125.45M total revenue. Each filled line is flagged in `Sales_imputed`.
5. **Add the region.** Left join of `ORDER_LINES` to `WHOLESALERS` on the wholesaler name (`Location` = `location`). Each line gets a city, coordinates and a region. 396,978 lines before and after the join, 0 lines without a region.
6. **The base measures used everywhere.** Revenue = sum of Sales. Units sold = sum of Quantity. Average price per unit = revenue ÷ units sold. Total revenue 2020–2024: €125,454,591.

### The four decisions

**Decision 1. Bonus plan: do not renew**

- Revenue, units sold and average price per unit, by year:

  | Year | Units | Revenue | Avg price per unit | Period |
  | --- | ---: | ---: | ---: | --- |
  | 2020 | 2,096,207 | €23,807,082 | €11.36 | Before plan |
  | 2021 | 2,081,182 | €24,302,411 | €11.68 | Before plan |
  | 2022 | 2,070,976 | €24,957,792 | €12.05 | With plan |
  | 2023 | 2,072,158 | €25,718,376 | €12.41 | With plan |
  | 2024 | 2,080,969 | €26,668,930 | €12.82 | With plan |

- Change from 2020 to 2024: revenue +12.0%, units sold −0.7%, price per unit +12.8% (€11.36 to €12.82).
- Price check by part: price per unit = revenue ÷ units, per part and year. Every one of the 20 parts went up by exactly 3.0% each year.
- Units per year before the plan = average of 2020 and 2021 = 2,088,694. With the plan = average of 2022 to 2024 = 2,074,701. Difference: −13,994 units a year (−0.7%).
- Plan cost so far = €250,000 × 3 years = €750,000.
- Rule: units did not go up, so the plan is not renewed. The 12% revenue growth used to justify it is a price effect.

**Decision 2. Stock for the peak: start building in July**

- Average demand per month = units sold in that month over the 5 years ÷ 5.
- Units above capacity = average demand − 190,000. Only November (+61,480) and December (+58,354) are above.
- Stock needed on 1 November = 61,480 + 58,354 = 119,834 units.
- Stock needed on the 1st of a month = stock needed on the 1st of the next month + that month's units − capacity, never below 0. The walk starts in December, with no stock needed after it.
- Results:
  - 1 December: 58,354
  - 1 November: 119,834
  - 1 October: 98,665
  - 1 September: 77,888
  - 1 August: 19,897
  - 1 July: 0
- The build starts in the last month that begins with no stock needed: July.
- Build plan (as late as possible, using all spare capacity from October backwards):

  | Month | Units to build | Stock at end of month |
  | --- | ---: | ---: |
  | July | 19,897 | 19,897 |
  | August | 57,991 | 77,888 |
  | September | 20,777 | 98,665 |
  | October | 21,169 | 119,834 |

- July only needs 19,897 units, so the exact start date depends on the weekly production schedule.
- Sensitivity: if one past year repeated exactly, the stock needed on 1 November would range from 108,612 to 130,434 units. A safety buffer is worth discussing.

**Decision 3. Retire SKU-9325: keep it**

- Margin on the part = 30% × 2024 sales of SKU-9325 (€374,379) = €112,314.
- Margin on the orders that would move:
  - The orders are the four wholesalers' orders that include SKU-9325, matched on year, wholesaler and order ID.
  - Their other parts had €499,084 of 2024 sales:

    | Wholesaler | Other parts' 2024 sales |
    | --- | ---: |
    | Pichon | €376,198 |
    | De Sousa | €44,222 |
    | Bruneau Coulon S.A. | €40,459 |
    | Bourgeois | €38,205 |

  - 30% of €499,084 = €149,725 of margin.
- Margin lost = €112,314 + €149,725 = €262,039. Retire only if the €150,000 of savings is larger. It is not: retiring would reduce margin by €112,039 a year.
- The four wholesalers are 1.5% of wholesalers but 3.5% of 2024 revenue. 600 of their orders (2020–2024) include SKU-9325.
- Same result in every year:

  | Year | SKU-9325 sales | Other parts in at-risk orders | Margin lost (30%) | Net effect of retiring |
  | --- | ---: | ---: | ---: | ---: |
  | 2020 | €347,425 | €511,195 | €257,586 | −€107,586 |
  | 2021 | €356,131 | €463,312 | €245,833 | −€95,833 |
  | 2022 | €363,545 | €473,404 | €251,085 | −€101,085 |
  | 2023 | €366,587 | €443,453 | €243,012 | −€93,012 |
  | 2024 | €374,379 | €499,084 | €262,039 | −€112,039 |

- Break-even: (€150,000 − €112,314) ÷ €149,725 = 25.2%. Retiring only pays off if less than 25.2% of the other-parts margin is lost.

**Decision 4. Carpentier: sign the backup agreement with Payet**

- Carpentier (Dijon) sold €632,903 in 2024: 2.4% of the company's revenue, but 37.6% of Bourgogne-Franche-Comté (11 wholesalers in the region).
- Its share of the region's 2024 sales of each part ranges from 21.5% (SKU-5004) to 45.6% (SKU-2972), and is above 40% for 7 of the 20 parts. Top 5:

  | SKU | Carpentier sales | Share of SKU (France) | Share of SKU (region) |
  | --- | ---: | ---: | ---: |
  | SKU-2972 | €31,921 | 3.2% | 45.6% |
  | SKU-6682 | €66,453 | 2.9% | 42.2% |
  | SKU-7394 | €29,005 | 2.4% | 41.7% |
  | SKU-7899 | €42,805 | 2.4% | 41.5% |
  | SKU-7661 | €53,902 | 2.7% | 41.1% |

- Margin at stake = 30% × €632,903 = €189,871.
- If Carpentier fails, the margin kept is €56,961 without the agreement (30%) and €151,897 with it (80%). The agreement saves €94,935.
- Expected margin saved = 25% × €94,935 = €23,734. After the €15,000 cost, the expected net benefit is €8,734.
- The same result as expected costs:
  - Without the agreement: 25% × €189,871 × (1 − 30%) = €33,227.
  - With it: €15,000 + 25% × €189,871 × (1 − 80%) = €24,494.
  - The difference is €8,734 (€8,733 from the rounded figures).
- Break-even chance of failure = €15,000 ÷ (€189,871 × (80% − 30%)) = 15.8%. Above it, the agreement saves more than it costs. Check: at 15.8%, both options cost about €21,000.
- Before signing, confirm that Payet can absorb the extra volume.

## Outputs

| Output | Content |
| --- | --- |
| `decision1_bonus_plan.png` | Units per year (bars) and revenue (line), with the before and after averages |
| `decision2_peak_build.png` | Average monthly demand, the 190,000 capacity line and the stock built from July to October |
| `decision3_sku9325.png` | 2024 margin lost if SKU-9325 is retired, compared with the €150,000 savings |
| `decision4_carpentier.png` | Expected margin saved at each failure probability, compared with the €15,000 cost |
| `La_Widgeterie_Decision_Report.docx` / `.pdf` | 6-page report for Sophie Mercier: logo and title, executive summary, data used, one page per decision (rule, decision, reasons, key numbers, chart) and next steps |

The report is generated by the last cell of the notebook with `python-docx`. All numbers and decisions in it come from the notebook results, so rerunning the notebook with new data updates the report.

## Next steps

- **Bonus plan:** do not renew. Any future plan should be measured on units against a benchmark.
- **Plant:** confirm the July start with the weekly schedule, and agree a safety buffer for the peak.
- **SKU-9325:** keep it. Review its price before reconsidering.
- **Carpentier:** sign the Payet agreement after checking Payet's capacity, and monitor Carpentier's payments.
