# Enterprise Sales & Profit Dashboard

**[View Dashboard Preview](Dashboard-Preview.pdf)** · [Read the Full Report](Final-Business-Analytics-Report.pdf) · [Tableau Workbook](Enterprise-Sales-Profit-Dashboard.twbx)

The preview shows both dashboard pages. Open the workbook in Tableau to use the filters and what-if controls.

**Ranked #1 out of 405 students** in a university business analytics competition.

An interactive Tableau project by Alexander Rivera-Melgar that analyzes 9,994 retail transaction records to help leadership decide which products to promote, where to investigate profitability, and how to plan inventory around seasonal demand.

## Dashboard pages

| Page | What you can explore |
| --- | --- |
| Performance Overview | Year-over-year sales, profit, and quantity KPIs, product mix, sales trends, and geographic performance |
| Strategic Opportunities | Category and subcategory performance, monthly sales forecasting, and a discount what-if model |

Use the region, segment, and category filters to focus the analysis. The project also includes a sales Pareto chart, a product mix treemap, a state sales map, and a ZIP-code profitability map.

## Findings and recommendations

| Finding | Recommended action |
| --- | --- |
| Phones, Chairs, and Storage showed strong sales and profit. Tables and Bookcases had weaker or negative profitability. | Prioritize strong performers in marketing and review pricing or costs for weaker furniture lines. |
| The East and West led in sales, with strong performance in major metro areas. | Use the ZIP-code profit map alongside the sales map to identify where regional promotions are worth testing. |
| Increasing discounts reduced modeled profit for most subcategories, with some losing profit faster than others. | Test promotions by subcategory and monitor their impact on margins. |
| The monthly forecast pointed to growth with seasonal variation and a wide uncertainty range. | Plan inventory around seasonal demand and use the forecast range to test different stocking levels. |

## Data and methods

The course-provided `Store Dataset for Project.xlsx` contains 9,994 records and 17 fields, including order date, segment, product hierarchy, postal code, selling price, cost of goods sold, profit, and quantity. I joined tables, corrected data types, filtered invalid geographic values, and built calculated fields and parameters in Tableau. The discount model compares scenarios, and the sales forecast uses historical monthly patterns.

Created for CAI 3801: AI and Analytics for Organizations at the University of South Florida.
