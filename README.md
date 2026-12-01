Blinkit Grocery Data Analysis Dashboard

Project type: Data Analytics Internship Project (Sapphire IQ)
Tool used: Microsoft Excel (Pivot Tables, Pivot Charts, Slicers, Formulas)
Prepared by: Vaibhavi Mishra



 1. Project Overview

A supermarket company holds its sales data in a single raw dataset, which makes it hard to see which products sell best, how outlets compare, and what drives sales. This project cleans that data and turns it into a one-page, interactive Excel dashboard that management can use to review overall sales, compare product categories and outlets, explore the link between product visibility and sales, and understand the statistical pattern of sales.

2. Objectives

1. Overall sales performance:** total sales, average sales per record and average item visibility.
2. Category and outlet comparison:** share of the top four categories, highest and lowest categories, and sales by outlet type.
3. Outlet performance and relationships:** Low Fat vs Regular sales across outlets, the visibility–sales relationship, and category contribution across outlet types.
4. Statistical analysis:** average, median, minimum, maximum, variation, unusual values, and average sales by category, outlet type and location.

3. Dataset

| Item | Detail |
|---|---|
| Source file | Supermarket_Sales_Analysis_Dashboard_V.2.xlsx (sheet: *BlinkIT Grocery Data*) |
| Records | 8,523 |
| Columns | 12 |
| Outlets | 10 outlets, 4 outlet types (Grocery Store, Supermarket Type1, Type2, Type3) |
| Product categories | 16 |
| Location tiers | Tier 1, Tier 2, Tier 3 |

Columns: Item Fat Content, Item Identifier, Item Type, Outlet Establishment Year, Outlet Identifier, Outlet Location Type, Outlet Size, Outlet Type, Item Visibility, Item Weight, Sales, Rating.

4. Data Cleaning and Preparation

| Issue found | Action taken |
|---|---|
| Item Fat Content had five spellings of two values (Low Fat, LF, low fat, Regular, reg) | Standardised to two values, **Low Fat** (5,517 records) and **Regular** (3,006 records), using a helper column: `=IF(OR(LOWER(A2)="lf",LOWER(A2)="low fat"),"Low Fat","Regular")` |
| Item Weight had 1,463 blank values (the only column with missing data) | Imputed with the known weight of the same Item Identifier from its other rows (covers 1,459 records); the remaining 4 records use the overall average weight. Formula: `=IF(J2<>"",J2,IFERROR(AVERAGEIFS($J$2:$J$8524,$B$2:$B$8524,B2),AVERAGE($J$2:$J$8524)))` |
| Duplicate records | Checked, none found |
| Item Visibility has 526 records equal to 0 | Noted and left unchanged, as the brief analyses visibility as given |

The original columns were kept; cleaned values were added as new columns.

5. Dashboard Components

Key metric cards
- Total Sales
- Average Sales per Record
- Average Item Visibility
- Median Sales

Charts
1. Average Sales per Record by Category and Outlet Type (clustered column)
2. Low Fat vs Regular Sales by Outlet (column)
3. Sales vs Item Visibility (line, visibility grouped into bands of 0.04)
4. Top 4 Categories vs Others (pie)

Slicers (interactive filters): Item Type and Outlet Location. They are connected to all pivot tables, so one selection updates the whole dashboard.

6. Key Results

| Metric | Value |
|---|---|
| Total sales | 1,201,681 (about 1.20 M) |
| Average sales per record | 140.99 |
| Median sales | 143.01 |
| Minimum / Maximum sales | 31.29 / 266.89 |
| Standard deviation | 62.28 (coefficient of variation about 44%) |
| Average item visibility | 0.0661 |
| Top 4 categories' share of sales | 50.6% |
| Highest category | Fruits and Vegetables (178,124) |
| Lowest category | Seafood (9,078) |

Sales by outlet type:** Supermarket Type1 65.5%, Grocery Store 12.6%, Supermarket Type2 10.9%, Supermarket Type3 10.9%.

 7. Insights

1. Category and outlet type: Average sales per record are similar across categories and outlet types (about 126–152), so no single category clearly dominates in any outlet format. Household has the highest overall average (about 149) and Baking Goods the lowest (about 126).
2. Low Fat vs Regular: Low Fat contributes about 65% of sales in every outlet type. This is because there are more Low Fat records (5,517 vs 3,006), not because each record sells more (average 140.7 vs 141.5).
3. Visibility vs sales: There is no relationship (correlation −0.001). Average sales stay near 140 in every visibility band, so greater visibility does not raise sales. The movement in the highest bands comes from very few records and should not be treated as a trend.
4. Top 4 categories: Four of the 16 categories (Fruits and Vegetables, Snack Foods, Household, Frozen Foods) generate 51% of total sales.
5. Distribution and unusual values: Sales are close to symmetric (mean 140.99, median 143.01). No record falls outside the IQR outlier limits (Q1 93.83, Q3 185.64), so there are no statistical outliers. Only 14 records lie more than two standard deviations above the mean and none lie below.
6. Averages by dimension: Average sales per record are almost identical across outlet types (about 140–142), location tiers (about 141) and outlet sizes (about 140–142).

8. Answers to the Project Questions

| Question | Answer |
|---|---|
| Total sales revenue | 1,201,681 |
| Average sales per record | 140.99 |
| Average visibility | 0.0661 |
| Share of top 4 categories vs the rest | 50.6% vs 49.4% |
| Highest / lowest category | Fruits and Vegetables / Seafood |
| Sales across outlet types | Type1 is the largest (65.5%); Types 2 and 3 are about 11% each |
| Low Fat vs Regular across outlets | Low Fat is about 65% of sales in every outlet type |
| Visibility vs sales | No relationship (r = −0.001) |
| Category contribution across outlet types | Similar across all outlet types; see chart 1 |
| Average, median, min, max | 140.99, 143.01, 31.29, 266.89 |
| Variation | Standard deviation 62.28 |
| Unusual values | No IQR outliers; 14 records above mean + 2 standard deviations |
| Averages by category, outlet type, location | Nearly equal (about 126–152 by category; 140–142 by outlet type and location) |

9. Conclusion and Recommendations

Sales are driven by outlet format and a small group of categories, not by shelf visibility or fat content. Average sales per record are nearly the same everywhere, so growth is more likely to come from selling more records in the biggest categories and outlets (especially Supermarket Type1) than from changes in item placement. Management may also review the weakest categories, such as Seafood and Breakfast, which have both low total sales and few records.

10. How to Use the Dashboard

1. Open Supermarket Sales Analysis Dashboard (V.2).xlsx and go to the Dashboard sheet.
2. Click a button in the Item Type or Outlet Location slicer to filter all charts at once.
3. Use the clear-filter icon at the top right of a slicer to reset it.
4. The supporting pivot tables are on the other sheets of the workbook.

 11. Limitations

- The data has no sales date column (only the outlet establishment year), so sales trends over time cannot be analysed.
- The data has no currency, so sales values are shown as plain numbers.
- Visibility values of 0 may represent missing data; they were kept as supplied.
