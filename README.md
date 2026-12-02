# Customer Shopping Behavior Analysis

End-to-end analysis of 3,900 retail purchases: data cleaning in **Python**, business questions answered in **PostgreSQL**, and an interactive **Power BI** dashboard.

**Main finding:** subscription status, discounts, shipping type, gender and age group show **no statistically significant difference in spend per purchase** (all around $59-$60). Programs built on the assumption that they lift spend are not supported by this data.

![Power BI Dashboard](images/dashboard.png)

## Business questions

1. Do subscribers spend more than non-subscribers?
2. Do discounts change how much customers spend?
3. Does shipping type affect purchase amount?
4. Which customer groups and product categories drive revenue?
5. Which products are top-rated, most ordered, and most discount-dependent?

## Dataset

- **Source:** https://github.com/amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI/blob/main/customer_shopping_behavior.csv
- **Size:** 3,900 rows, 18 columns (customer demographics, purchase details, shopping behavior)
- **Note:** the data appears synthetic (for example, previous purchases are spread evenly from 1 to 50), so results show the analysis method more than real-world customer behavior.

## Tools

| Tool | Used for |
|---|---|
| Python (Pandas, NumPy, Matplotlib, Seaborn) | Cleaning, feature engineering, EDA |
| PostgreSQL | 10 business queries (aggregations, CTEs, window functions, CASE) |
| Power BI | Interactive dashboard with KPIs and slicers |
| Jupyter Notebook | Analysis environment |

## What I did

**1. Cleaning and preparation (Python)**
- Imputed 37 missing `review_rating` values using the median rating of each product category
- Standardized column names to snake_case
- Created `age_group` (quartiles: 18-31, 32-44, 45-57, 58-70) and `purchase_frequency_days`
- Confirmed `promo_code_used` was identical to `discount_applied` and dropped it

**2. SQL analysis (PostgreSQL)** - queries are in [`analysis_sql_queries.sql`](analysis_sql_queries.sql)
- Revenue by gender, age group and subscription status
- Average spend by shipping type
- Top-rated products, top 3 products per category (window function)
- Discount-dependent products
- Customer segments (New / Returning / Loyal) using a CTE

**3. Dashboard (Power BI)** - [`customer_behaviour_dashboard.pbix`](dashboard/customer_behaviour_dashboard.pbix)
- KPI cards: customers, average purchase amount, average rating
- Revenue and sales by category and age group, subscription split, slicers for gender, category, subscription and shipping type

## Key findings

| Question | Result |
|---|---|
| Average purchase | $59.76 across 3,900 purchases ($233,081 total) |
| Subscribers vs non-subscribers | $59.49 vs $59.87 per purchase (p = 0.66, no real difference). Subscribers are 27% of customers |
| Discount vs no discount | $59.28 vs $60.13 (p = 0.27). Discounts were used in 43% of purchases |
| Shipping type | $58.46 (Standard) to $60.73 (2-Day), p = 0.35 |
| Gender | Men bring 68% of revenue, but only because they are 68% of customers (2,652 vs 1,248). Average spend is $59.54 vs $60.25 (p = 0.38) |
| Age group | Revenue by group ranges from $55.8K to $62.1K, with average spend between $59 and $60.5. No group stands out |
| Revenue by category | Clothing 44.7%, Accessories 31.8%, Footwear 15.5%, Outerwear 7.9% |
| Subscription among repeat buyers | Customers with more than 5 previous purchases subscribe at 27.6% vs 22.4% for others (p = 0.03, a small difference) |

Significance was checked with Welch's t-test (two groups), one-way ANOVA (shipping type) and a chi-square test (repeat buyers vs subscription).

## Recommendations

- **Question the subscription and discount programs.** Neither raises spend per purchase here, so measure their cost against any retention or volume benefit before expanding them.
- **Focus on category mix.** Clothing and Accessories bring about three quarters of revenue.
- **Grow the customer count, not just spend per customer.** Spend per purchase is flat across every group, so revenue differences come from how many customers a group has.
- **Look at repeat buyers.** They subscribe slightly more often, which makes them a reasonable group to test retention offers on.

## Limitations

- Synthetic-looking data: flat results are expected, and the findings should not be read as real customer behavior.
- No time dimension (no purchase dates), so trends and seasonality cannot be analyzed.
- Segment cutoffs (New = 1 previous purchase, Returning = 2-10, Loyal = 11+) are my own choice, and 80% of customers fall in "Loyal" because previous purchases range up to 50.
- Only 37 ratings were imputed, but the median fill slightly narrows the rating spread.

## Repository structure

```text
customer_behaviour_analysis/
├── dashboard/
│   └── customer_behaviour_dashboard.pbix
├── images/
│   └── dashboard.png
├── reports/
│   ├── Customer_Shopping_Behavior_Report.pdf
│   └── Customer_Shopping_Behavior_Presentation.pdf
├── analysis_sql_queries.sql
├── customer_shopping_behavior.csv
├── customer_shopping_behaviour_analysis.ipynb
├── requirements.txt
└── README.md
```

## How to run

1. Clone the repo and install dependencies:
   ```bash
   git clone https://github.com/samarthpatel03/customer_behaviour_analysis.git
   cd customer_behaviour_analysis
   pip install -r requirements.txt
   ```
2. Open `customer_shopping_behaviour_analysis.ipynb` and run the cells in order.
3. To load the cleaned data into PostgreSQL, create a database named `customer_behaviour`, then set your connection details( username and password). The notebook creates the `customer` table.
4. Run the queries in `analysis_sql_queries.sql` in any PostgreSQL client.
5. Open the `.pbix` file in Power BI Desktop (Windows) to explore the dashboard.

## Author

**Samarth Patel** - B.Tech CSE (2026), Kanpur Institute of Technology
Data Analytics | Python | SQL | Power BI
