# Retail Sales Performance Dashboard | Power BI

I built a Power BI dashboard to track sales by region, product category,
customer type, and month. This portfolio project uses practice data and
shows how I validated the report totals and tested the effect of slicers
on DAX measures.

## Retail Sales Overview

![Retail sales dashboard with all filters cleared](retail-sales-performance-dashboard.png)

The report shows **14,200 in total sales across 12 transactions and
6 unique customers**. I used Sales, Customers, and Products tables
to build the report, with KPI cards and slicers for region and product
category.

## KPI Validation

![KPI validation page with Quebec selected](retail-kpi-validation.png)

I compared sales totals by customer type and product category. Both
breakdowns matched the overall total of **14,200** before filtering.

With **Quebec** selected, both tables showed **5,300 in sales**.
The cards showed **5 transactions** and an **average sale of 1,060**,
which I checked by dividing 5,300 by 5.

## DAX Example — Regional Sales Share

This example uses a separate practice dataset with **9 transactions**
and **37,400 in total sales**.

![Ontario filter showing original and corrected regional sales percentages](regional-sales-share-dax.png)

With **Ontario** selected, the original Quebec share showed **68.47%**
because it divided Quebec sales by the filtered Ontario total of
22,200. I used `REMOVEFILTERS` to clear the Region filter for the
denominator.

```dax
Overall Sales =
CALCULATE([Total Sales], REMOVEFILTERS(Sales[Region]))

Correct Quebec Sales % =
DIVIDE([Quebec Sales], [Overall Sales])
```

With Ontario still selected, the corrected shares were **59.36% for
Ontario** and **40.64% for Quebec**, both based on the all-region
total of 37,400.
