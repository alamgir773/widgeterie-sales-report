# Technical documentation

This document presents the details about: the data sources, the business inputs and rules, the data dictionary and structure, the issue log, the assumptions, and how each number is calculated behind the four decisions in the [README](README.md).

The full code is in the notebook in this repository.

## Data sources and grain

| File | Table name | One row is | Rows |
| --- | --- | --- | ---: |
| `supply_data_2020.xlsx` to `supply_data_2024.xlsx` (tabs Month_1 to Month_12) | `ORDER_LINES` | one part in one order | 396,978 |
| `stores.xlsx` | `WHOLESALERS` | one wholesaler | 275 |

One `Order_ID` can appear on several rows, because one order can contain several parts (60,000 orders in total).

## Business inputs and business rules

These numbers and rules come from the business, not from the data. They all sit in one cell of the notebook, so if one changes, the decisions update.

| Input | Value | Used in |
| --- | --- | --- |
| Margin | 30% of sales, for every part | Decisions 3 and 4 |
| First year of the bonus plan | 2022 | Decision 1 |
| Cost of the bonus plan | €250,000 a year | Decision 1 |
| Plant capacity | 190,000 units a month | Decision 2 |
| Savings if SKU-9325 is retired | €150,000 a year | Decision 3 |
| Wholesalers who would move their orders | Pichon, Bourgeois, De Sousa, Bruneau Coulon S.A. (4 of the 40 surveyed) | Decision 3 |
| Chance that Carpentier fails within a year | 25% | Decision 4 |
| Cost of the backup agreement with Payet | €15,000 a year | Decision 4 |
| Share of Carpentier's business kept if it fails | 30% without the agreement, 80% with it | Decision 4 |
| Stock plan (business rule) | Use the average of each month over the 5 years (the COO's rule) | Decision 2 |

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
| `Year` | Integer | Year of the order, added from the file name |
| `Month` | Integer | Month of the order, added from the tab name |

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
- One wholesaler can have many order lines: a one-to-many relationship.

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
| ORDER_LINES | Sales | Missing sales values | 6,541 of 396,978 (1.65%) | Yes, with an assumption | Filled using quantity × average price of that part that year | Avoided dropping approximately €2.08M of revenue |
| ORDER_LINES | SKU_Name | 60 spellings for 20 part codes | 11,835 | Yes, from the data | Removed incorrect prefixes and suffixes | Each part can now be analyzed consistently |
| ORDER_LINES | Quantity | Lines with quantity equal to 0 | 1,939 | No, needs business context | Kept them because their sales are also 0 | Avoided modifying records without enough evidence |
| ORDER_LINES | Location | No region on the order lines | 396,978 | Yes, from the data | Left join to `WHOLESALERS` on the wholesaler name | Every order line has a city and a region, needed for decision 4 |

## Assumption log

| Assumption | Why | Rows affected | What changes if it's wrong | How to check it |
| --- | --- | --- | --- | --- |
| The files contain every order from 2020 to 2024 | Every total depends on it | All 396,978 lines | Every total would be too low | Compare yearly totals with the company's sales reports |
| Missing sales are estimated as quantity × that part's average price that year | The average price per unit rises every year (€11.36 in 2020, €12.82 in 2024), so the same year's average is the closest price | 6,541 of 396,978 (1.65%) | The filled amount is €2.08M of €125.45M | Compare with invoices or the price list |
| Units sold stand for physical volume | The data has no size or weight per part | All | The stock plan could be off if bigger parts sell more at the peak | Get size and weight per part |
| Next year will look like 2024 (decisions 3 and 4 use 2024 only) | The last full year is the closest to next year | 2024 lines | Totals move with the year chosen | Rerun with another year |
| The four wholesalers move every order that includes SKU-9325, and only those | Their survey answer | Their 2024 orders with SKU-9325 | If more of the 36 others move, the margin lost grows; if fewer of the four move, it shrinks | Follow their orders after a price or catalogue change |

Limits: the data has wholesaler orders and revenue only. There is no end-customer demand, no costs, no stock levels and no delivery dates.

## Calculations

### Preparing the data for analysis

1. **Combine the files.** 5 yearly files × 12 monthly tabs = 60 tabs, read in one loop. Each line gets a Year (from the file name) and a Month (from the tab name). Result: one table of 396,978 order lines.
2. **Turn text into missing values.** Every text value in Sales ("missing", "manquante", "na", "no", "-", "_") becomes a missing value: 3,555 lines. With the 2,986 blank cells, 6,541 lines have no sales: 6,541 ÷ 396,978 = 1.65%.
3. **One code per part.** Remove "@" before and "_fr" after each code: 60 spellings become 20 part codes (11,835 lines changed).
4. **Fill the missing sales** (see the assumption log). For each line without sales: price per unit = average of (Sales ÷ Quantity) over the lines of the same part, in the same year, that have sales. Filled sales = price per unit × quantity of the line. 6,541 lines filled, €2.08M of the €125.45M total revenue.
5. **Add the region.** Left join of `ORDER_LINES` to `WHOLESALERS` on the wholesaler name (`Location` = `location`). Each line gets a city, coordinates and a region. 396,978 lines before and after the join, 0 lines without a region.
6. **The base measures used everywhere.** Revenue = sum of Sales. Units sold = sum of Quantity. Average price per unit = revenue ÷ units sold.

### The four decisions

**Decision 1. Bonus plan**

- Revenue, units sold and average price per unit, by year, with one pivot table.
- Change from 2020 to 2024, in %: revenue +12.0%, units sold −0.7%, price per unit +12.8% (€11.36 to €12.82).
- Units per year before the plan = average of 2020 and 2021 (2,088,694). With the plan = average of 2022 to 2024 (2,074,701). Difference: −13,994 units a year.
- Plan cost so far = €250,000 × 3 years = €750,000.

**Decision 2. Stock for the peak**

- Units per month = units sold in that month over the 5 years ÷ 5.
- Units above capacity = units per month − 190,000. Only November (+61,480) and December (+58,354) are above.
- Stock needed on the 1st of a month = stock needed on the 1st of the next month + that month's units − capacity, never below 0. The walk starts in December, with no stock needed after it.
- Results: 1 December 58,354 · 1 November 119,834 (= 61,480 + 58,354) · 1 October 98,665 · 1 September 77,888 · 1 August 19,897 · 1 July 0.
- The build starts in the last month that begins with no stock needed: July.

**Decision 3. Retire SKU-9325**

- Margin on the part = 30% × 2024 sales of SKU-9325 = €112,314.
- Margin on the orders that would move = 30% × 2024 sales of the other parts in orders that include SKU-9325, placed by the four wholesalers: €499,084 of sales (Pichon €376,198, De Sousa €44,222, Bruneau Coulon S.A. €40,459, Bourgeois €38,205), so €149,725 of margin.
- Margin lost = €112,314 + €149,725 = €262,039. Retire only if the €150,000 of savings is larger: it is not, by €112,039.

**Decision 4. Carpentier**

- Carpentier's share of 2024 revenue: 2.4% of the company, 37.6% of Bourgogne-Franche-Comté.
- Its share of the region's 2024 sales of each part: from 21.5% (SKU-5004) to 45.6% (SKU-2972), above 40% for 7 of the 20 parts.
- Margin at stake = 30% × Carpentier's 2024 sales.
- Expected cost without the agreement = 25% × margin at stake × (1 − 30%) = €33,227.
- Expected cost with it = €15,000 + 25% × margin at stake × (1 − 80%) = €24,494.
- Break-even chance of failure = €15,000 ÷ (margin at stake × (80% − 30%)) = 15.8%. Above it, the agreement saves more than it costs. Check: at 15.8%, both options cost €21,000.
