# Pizza Place Sales Dashboard (Excel + Power Query)

An interactive Excel dashboard built from raw sales data of a pizza restaurant. The data is cleaned and combined with **Power Query**, then analyzed with **PivotTables**, **PivotCharts** and a month **Slicer**. After the data changes, **Refresh All** updates every number and chart.

![Dashboard](images/Pizza_Dashboard.png)

## Business Questions

1. How much revenue did the restaurant make, and how does it change across the year?
2. Which pizzas bring the most revenue?
3. Which days of the week and hours of the day are the busiest?

## Key Numbers

| Metric | Value |
|---|---|
| Total revenue | $817,860 |
| Pizzas sold | 49,574 |
| Total orders | 21,350 |
| Average order value | $38.31 |

## Key Insights

- **July** is the best month ($72.6K). **October** is the weakest ($64.0K).
- **Friday** is the strongest day, about 37% above Sunday.
- Lunch time (12:00-13:00) brings about 27% of total revenue. A second peak appears at 17:00-18:00.
- Three of the top five pizzas are chicken pizzas. **Thai Chicken** is first with $43.4K.

## Recommendations

- Put extra staff and prepare more stock on Fridays, especially at lunch.
- Run promotions on Sundays and in the weakest months (September and October) to lift low-demand periods.
- Feature the chicken pizzas in the menu and offers, since they lead revenue.

## How It Was Built

1. **Load**: imported four CSV files into Power Query (`orders`, `order_details`, `pizzas`, `pizza_types`).
2. **Clean**: fixed column types, promoted headers in `pizza_types`, checked data quality (valid / error / empty) for every column.
3. **Model**: joined the tables with three **Merge Queries** steps (Left Outer):
   - `order_details` + `orders` on `order_id` to get the date and time of each sale.
   - `pizzas` + `pizza_types` on `pizza_type_id` to build a `Products` table (name, category, size, price).
   - `Sales` + `Products` on `pizza_id` to get the price and name for each sale.
4. **Calculate**: added custom columns for `Revenue` (price x quantity), `Month Name`, `Month Number`, `Weekday` and `Hour`.
5. **Validate**: checked that the grand totals match the raw data (revenue 817,860 and 49,574 pizzas).
6. **Report**: built PivotTables and PivotCharts for monthly revenue, top 5 pizzas, revenue by weekday and revenue by hour.
7. **Dashboard**: designed the layout, added KPI cards linked to the PivotTables, and a month Slicer connected to the charts.

## Tools and Skills

Excel, Power Query (Merge Queries, custom columns, data types), data modeling (joining related tables), PivotTables, PivotCharts, Slicers, dashboard design, data validation.

## Repository Structure

```
data/      the four raw CSV files
excel/     Pizza_Dashboard.xlsx
images/    dashboard screenshot
docs/      Pizza_Dashboard.pdf
```

## How to Use

1. Download the repository.
2. Open `excel/Pizza_Dashboard.xlsx`.
3. If Excel asks for the data files, point the queries to the CSV files in the `data` folder (Data > Queries & Connections > Edit).
4. Click **Data > Refresh All** to update everything.

## Credits

- Dataset: [Pizza Place Sales](https://mavenanalytics.io/data-playground/pizza-place-sales) from Maven Analytics.
- Icons: [Flaticon](https://www.flaticon.com).
