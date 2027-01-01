# Blinkit Data Analysis: Power BI Dashboard

A single-page Power BI dashboard analysing sales, ratings and outlet performance for a grocery retail dataset labelled Blinkit.

**Created by:** Mahavir Arjun Rawal

**Quick links:** [Live dashboard (Power BI)](https://app.powerbi.com/view?r=eyJrIjoiZDcxNDEwYTQtZjU4ZC00OGRhLTkzZmItMDU2MDE2MDdkZDdjIiwidCI6IjYwNzlkNDA2LWMyMDgtNGJjNS1iMjY5LWI4MjgyNzUwZWMxZiJ9) · [Project report (PDF)](Blinkit_Data_Analysis_Report.pdf) · [Presentation (PDF)](Blinkit-Data-Analysis.pdf) · [Dashboard export (PDF)](Blinkit%20Data%20Analysis.pdf)

![Blinkit Data Analysis dashboard](Img_1.png)

## Project Overview

This project builds a Power BI dashboard on an Excel dataset of 8,523 records. It covers four KPIs (Total Sales, Average Sales, Number of Items and Average Rating) and breaks sales down by fat content, item type, outlet size, outlet location tier, outlet type and outlet establishment year. The dashboard is descriptive. It summarises what is in the data and does not forecast.

**Dataset disclosure:** The dataset is a public dataset. It is used here for analytical and portfolio purposes. This is not data from a client or employer, and nothing in this report describes actions taken by a real organisation. The figures describe this dataset only and should not be read as Blinkit's actual operating performance.

## Business Problem

The project brief asks for a comprehensive analysis of sales performance, customer satisfaction and inventory distribution, to identify insights and opportunities for optimisation using KPIs and visualisations in Power BI. In practice, the dashboard answers a few questions on one page: where sales come from, how outlet formats and locations compare, and how customers rate items.

## Project Objectives

- Report four KPIs: Total Sales, Average Sales, Number of Items, Average Rating.
- Show how sales vary by fat content, item type, outlet size, location tier, outlet type and establishment year.
- Provide slicers for exploring the data by location tier, outlet size and item type.
- Identify business insights and the data needed to act on them.

## Dataset Overview and Source

| Item | Detail |
|---|---|
| File | `BlinkIT Grocery Data.xlsx` (one worksheet). The file is not included in this repository |
| Size | 8,523 rows, 12 columns |
| Distinct items / outlets | 1,559 item identifiers, 10 outlets, 16 item types |
| Time coverage | No transaction dates. Outlet establishment years run from 2011 to 2022 |
| Source | Public dataset. |

Columns: Item Fat Content, Item Identifier, Item Type, Outlet Establishment Year, Outlet Identifier, Outlet Location Type, Outlet Size, Outlet Type, Item Visibility, Item Weight, Sales, Rating.

## Tools and Technologies

| Tool | Role |
|---|---|
| Microsoft Power BI Desktop | Dashboard design and development; the dashboard is published online (see the live link above) |
| Microsoft Excel | Source data format (`BlinkIT Grocery Data.xlsx`) |

## Project Workflow

The project brief lists eleven steps, from requirement gathering to insight generation. The project files give direct evidence of the following:

1. **Requirements:** four KPIs and seven views set out in the brief.
2. **Data:** the Excel file is the source for the dashboard.
3. **Dashboard:** KPI cards, slicers and seven views built on one page and published to Power BI.
4. **Review:** dashboard figures were recomputed from the Excel file. Everything matched except the average rating (see Key KPIs and Metrics).

## Data Quality Observations

- **Fat content labels:** `Item Fat Content` appears under five spellings in the raw file (Low Fat, low fat, LF, Regular, reg). The dashboard shows two categories, and its figures reconcile exactly with the dataset when the variants are merged.
- **Outlet size labels:** OUT010, OUT017 and OUT045 each appear with all three size labels (Small, Medium, High). Together they hold 2,410 records (28.3%) and about $338K of sales (28.1%). The other seven outlets each have one size label. Any view by outlet size, including the Outlet Size donut, should be read with this in mind.
- **Zero item visibility:** 526 rows (6.2%) have an Item Visibility of 0.

## Power BI Dashboard

One page, with a filter panel (Outlet Location Type, Outlet Size, Item Type) and these visuals:

| Visual | Shows |
|---|---|
| KPI cards | Total Sales, Avg Rating, Avg Sales, No of Items |
| Metric selector | Buttons for Total Sales, Avg Sales, No of Items, Avg Rating above the fat content and item type visuals |
| Fat Content donut | Low Fat vs Regular sales |
| Item Type bar chart | Sales for 16 categories |
| Fat by Outlet bar chart | Low Fat and Regular sales by location tier |
| Outlet Establishment line chart | Sales by establishment year |
| Outlet Size donut | Sales by High, Medium, Small |
| Outlet Location funnel | Sales by Tier 1, 2, 3 |
| Outlet Type matrix | Total Sales, No of Items, Avg Sales, Avg Rating, Item Visibility by outlet type |

## Key KPIs and Metrics

| KPI | Dashboard | Recalculated from the dataset |
|---|---|---|
| Total Sales | $1.20M | $1,201,681.49 (currency as displayed; the data has no currency field) |
| Average Sales | $141 | $140.99 per record |
| No of Items | 8,523 | 8,523 records (1,559 distinct item identifiers) |
| Average Rating | 3.9 | 3.97 |

The dashboard's Average Rating and the outlet-type ratings (3.91 to 3.93) sit about 0.04 to 0.06 below the values recalculated from the Excel file (3.95 to 3.99 by outlet type). The cause is unresolved. The insights below use the recalculated ratings.

## Key Business Insights

1. **Low Fat leads sales because the range is larger.** Low Fat is $776.32K (about 64.6%) against Regular at $425.36K. Low Fat also holds 64.7% of item records (5,517 of 8,523), and the average sale is almost identical ($140.71 vs $141.50), so the gap comes from the number of records, not the value of each.
2. **Two categories carry about 29% of sales.** Fruits and Vegetables ($178.1K) and Snack Foods ($175.4K). Seafood is the smallest at $9.1K.
3. **Supermarket Type1 produces about 65.5% of sales ($787.55K), across six of the ten outlets.** Each supermarket outlet earns about $129K to $133K, including the single Type2 ($131.48K) and Type3 ($130.71K) outlets, so Type1 leads on totals because of outlet count.
4. **Grocery Stores sell less because they hold fewer records.** OUT010 ($78.1K) and OUT019 ($73.8K) are roughly 40% below a typical supermarket outlet. They hold 555 and 528 item records against 926 to 935 at every other outlet, and their average sale per record is similar ($140 vs $141).
5. **Tier 3 leads on totals, but tiers are alike per outlet once Grocery Stores are set aside.** Tier 3 is $472.13K across four outlets, against $393.15K and $336.40K for Tiers 2 and 1 (three outlets each). Per outlet, Tier 2 is about $131K, Tier 3 about $118K and Tier 1 about $112K, but each of those two includes a Grocery Store. Without them, all three tiers are about $131K per outlet.
6. **The 2018 peak ($205K) reflects two outlets opening that year** (OUT019 and OUT027), not a sales trend by outlet age. Every other establishment year holds one outlet.
7. **Outlet size views are unreliable.** The Outlet Size donut (Medium $507.90K, Small $444.79K, High $248.99K) draws on records where three outlets carry all three size labels (28.3% of records).
8. **Ratings are tightly clustered.** Averages are 3.95 to 3.99 across outlet types, 39.2% of records are exactly 4.0, and rating shows no visible link with sales (correlation about 0.01).
9. **Grocery Stores have the highest average item visibility (about 0.10 vs about 0.06) and the lowest sales per outlet.** This is an observation, not a causal claim.

## Business Recommendations

These are proposals for consideration. None was implemented in this project.

| Recommendation | Supporting finding | Why it matters | Information needed first |
|---|---|---|---|
| Compare outlets and formats per outlet, not by total | Insights 3, 4, 5 | Totals mostly reflect outlet counts | Outlet costs, floor area, footfall |
| Review Low Fat and Regular range breadth against sales | Insight 1 | Sales share follows range share, not value per record | Product counts per group, margins |
| Check availability of leading categories and examine the smallest | Insight 2 | Two categories hold about 29% of sales | Margin, wastage, stock-out data |
| Investigate why Grocery Store outlets hold fewer records | Insights 4, 9 | They are the clearest difference between outlets | Range lists, store size, dated sales |
| Correct the outlet size field at source | Insight 7 | Size-based views are unreliable for 28.3% of records | An outlet master list |
| Document KPI definitions and resolve the rating difference | KPI table, Insight 8 | The dashboard and source disagree on rating, and No of Items counts records | Access to the data model |
| Add dated sales to future versions | Insight 6 | No date field means no trend analysis | Transaction dates by outlet |
| Review how ratings are collected | Insight 8 | Ratings barely vary, so they cannot separate outlets | Collection method, response counts |

## How the Dashboard Supports Decision-Making

A business using similar data could use this dashboard to monitor headline KPIs, compare outlet formats side by side, narrow the view to a segment with the slicers, and identify which questions need more data before action. It is descriptive and does not forecast.

## Assumptions and Limitations

- The dataset is public, and its named source is not recorded here, so results should not be read as Blinkit's actual performance.
- There are no transaction dates, so trends over time cannot be assessed.
- Sales are shown with a dollar sign on the dashboard. The unit of the Sales field is not documented.
- The dashboard Avg Rating (3.9) is lower than the value recalculated from the Excel file (3.97). The cause could not be traced because the Power BI data model was not available for inspection.
- Power Query steps and DAX formulas could not be inspected, so data preparation is described only where the files provide evidence.
- The No of Items KPI counts records, not distinct items.
- Outlet Size is inconsistent for three outlets, which affects every size-based view.
- Only ten outlets are present, so conclusions about Supermarket Type2, Supermarket Type3 and individual size groups rest on one or very few outlets.
- The analysis shows associations, not causes.

## Repository Structure

| File | Description |
|---|---|
| `Blinkit_Data_Analysis_README.md` | This file |
| `Blinkit_Data_Analysis_Report.pdf` | Written project report |
| `Blinkit-Data-Analysis.pdf` | Project presentation |
| `Blinkit Data Analysis.pdf` | PDF export of the dashboard page |
| `Img_1.png` | Dashboard screenshot |
| `BlinkIT Grocery Data.csv` | Source dataset |

## How to Explore the Project

1. Open the [live dashboard](https://app.powerbi.com/view?r=eyJrIjoiZDcxNDEwYTQtZjU4ZC00OGRhLTkzZmItMDU2MDE2MDdkZDdjIiwidCI6IjYwNzlkNDA2LWMyMDgtNGJjNS1iMjY5LWI4MjgyNzUwZWMxZiJ9) in a browser and use the slicers and metric buttons.
2. View `Blinkit Data Analysis.pdf` or `Img_1.png` for a static view of the dashboard.
3. Read `Blinkit_Data_Analysis_Report.pdf` for the full analysis and `Blinkit-Data-Analysis.pdf` for the summary presentation.

## Conclusion

The project turns an 8,523-record dataset into a one-page dashboard covering product mix, category concentration and outlet performance. Its main finding is that most differences in total sales between groups come from how many records or outlets each group has, rather than from the value of individual sales. Two data issues, the unexplained rating difference and the inconsistent outlet size labels, should be resolved before the dashboard is used for decisions. Dated sales and margin data would be the next additions.
