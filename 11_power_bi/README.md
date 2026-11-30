## Power BI Dashboard

A four-page interactive dashboard built on the same retail dataset as the Excel version. Each page answers one business question, with a KPI row (trend + year-over-year), cross-filtering charts, and a written key insight.
**File:** [`retail_sales_dashboard_final.pbix`](retail_sales_dashboard_final.pbix)

> Open in Power BI Desktop. Navigation buttons follow with **Ctrl + Click** in Desktop (a normal click works in Power BI Service).

### Headline finding

Net Sales reached **TZS 1,035.3M in 2025 (+21.3% YoY)** but finished **1.8% below budget (98.2%)**.
The whole gap traces to one location: the **Tanga store closed in December 2024, yet its TZS 19M budget stayed in the 2025 plan.** Excluding Tanga, budget achievement was **100.1%** and sales growth was **+24.5%**.

### Pages

| Page | Question it answers | Highlights |
|---|---|---|
| **Overview** | How are we doing against budget? | Net Sales vs Budget by month, variance by category, regional sales |
| **Sales** | Where do our sales come from? | Category, channel, payment method, trend vs last year |
| **Regions** | Where do we perform best? | Variance by region, top 10 stores, sales vs last year by region |
| **Team** | Who drives our sales? | Top and bottom 5 reps, managers' growth and variance vs budget |

### Key insights

- **Electronics** beat budget by **7.5%**; **Home Appliances** missed by **10.6%**.
- **In-store** drives about **67%** of sales; **Online** is only **11%**.
- **Dar es Salaam** leads with TZS 370M (36% of sales). **Morogoro** grew from TZS 18M to 72M and beat budget by 10.3%.
- **Mbeya** is 22.5% below budget and needs review.
- **Kariakoo** (manager Juma Mwakyusa) fell from TZS 125M to 115M.

### Recommendations

1. Reallocate or remove budget for closed locations so variance reflects real performance.
2. Investigate Mbeya and Home Appliances, the largest negative variances.
3. Study what drove Morogoro Road's 4x growth and test it in other regions.
4. Grow the online channel, which is only 11% of sales.

### Techniques used

- DAX measures: YTD and prior-year YTD (`DATESYTD`, `SAMEPERIODLASTYEAR`), variance %, budget achievement, return and discount rates
- KPI visuals with trend axis, target (year-over-year) and direction (low-is-good colouring for return and discount rates)
- Cross-filtering with Year, Category, Region and Month slicers, plus a "Reset Filters" bookmark
- Page navigator, Top N filters, conditional colours (red/blue variance), custom dark theme

### Dashboard preview
| | |
|---|---|
| ![Overview](page1_overview.png) | ![Sales](page2_sales.png) |
| ![Regions](page3_regions.png) | ![Team](page4_team.png) |
### Data note

The Tanga region has a 2025 budget allocation but no recorded 2025 sales, because its only store closed in December 2024.
