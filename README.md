# Coffee Made Well Sales Analysis 
Dashboard View #1: 
![Dashboard View #1](visuals/Dashboard_view_1.png)

Dashboard View #2: 
![Dashboard View #1](visuals/Dashboard_view_2.png)
## Executive Summary
Coffee Made Well is evaluating opportunities to increase revenue during the second half of the year. Across its three New York City locations, the business generated approximately \$698,812 in revenue during the six-month period analyzed.

The analysis identified three potential revenue-generating opportunities based on product performance, purchasing patterns, and periods of lower demand:

1. Introduce product bundles to encourage cross-selling and increase purchasing volume.
2. Pilot Saturday events through community and commercial partnerships to stimulate customer demand.
3. Assess the feasibility of introducing artisan beer and wine to diversify revenue and attract new customer segments during evening hours.

While the findings support further exploration of these opportunities, additional cost, customer, and competitor data is necessary to evaluate their financial viability. The next phase should prioritize assessing profitability, validating demand, and determining the resources required for implementation.

## Business Context & Objective
Coffee Made Well has three store locations (Hell’s Kitchen, Lower Manhattan, and Astoria), and they need to understand their revenue, day-to-day performance, and the opportunities to drive more revenue in the second half of the year.

The company currently has 80 products available for sale, ranging from prepared beverages (coffee, tea, and hot chocolate) to retail items, including branded products and packaged beans.

**Objectives:**

1. Determine which products generate the most revenue for the business.
2. Identify products that are purchased the least and determine possible reasons.
3. Understand the time and days in which customers visit and make purchases.
4. Determine revenue-generating opportunities to increase revenue.

## Business Questions

1. What are the peak operating times during the day?
2. What is the monthly revenue? Is there an increase or decrease month over month?
3. What is the average revenue by location?
4. What are the top 10 products and how much do they contribute to the total revenue?
5. What are the highest-priced and lowest-priced items? How do they compare to total transactions, and what percentage of total revenue do they represent?
6. What is the average price of an item that is sold? How many items do people, on average, purchase?
7. What is the percentage change in total revenue month-over-month?
8. What are the busiest days?
9. Could we bundle products to sell more items and generate more revenue?

## Data & Methodology

### Data Source 

The dataset contains sales transaction records from January through June 2023 across three Coffee Made Well locations. Key variables include transaction ID, transaction date and time, store location, product type, product category, product description, unit price, and transaction quantity.

### Data Preparation

Before conducting the analysis, text fields were cleaned and trimmed to improve data consistency. Four calculated fields were created to support deeper analysis:

| Calculated Field | Derivation | Purpose |
| :--- | :--- | :--- |
| Month | Transaction Date | Assess monthly performance and revenue trends |
| Day of Week | Transaction Date  | Identify purchasing patterns throughout the week |
| Hour | Transaction Time | Identify peak and off-peak purchasing periods | 
| Revenue | Unit price x transaction quantity | Measure commercial performance | 

### Analytical Methodology

Several analytical techniques were applied using Microsoft Excel and R to evaluate commercial performance and identify potential revenue-generating opportunities.

* **Data Aggregation & Segmentation:** Grouped transaction data by month, day, hour, store location, product type, and category to compare performance across business segments.

* **Time Series & Trend Analysis:** Examined monthly and daily revenue and transaction volumes to identify growth trends, fluctuations, and periods of underperformance.

* **Period-over-Period Analysis:** Calculated percentage changes in revenue, observed selling prices, and purchasing volumes to assess changes in commercial performance over time.

* **Temporal Demand Analysis:** Evaluated hourly purchasing volumes to identify peak demand periods and opportunities to increase sales during periods of lower activity.

Collectively, these methods supported the identification of commercial growth opportunities, purchasing patterns, and potential strategies for revenue diversification.


## Key Findings

1.  1. The top 10 products account for 78.96% of total revenue generated between January and June. There is an opportunity to eliminate products that are not generating revenue to reduce costs.


![Top 10 Product Types](visuals/top_10_product_types.png)


2. 1. Coffee Made Well receives the most orders between 7 AM and 10 AM, then experiences a significant drop-off at 11 AM. 11 AM - 2 PM is typically the lunch hour. However, we maintain a steady flow from 11 AM to 7 PM, then another significant drop at 8 PM.

![Quantities by Hour](visuals/total_quantities_sold_hour.png)

## Strategic Recommendations

**1. Bundle Deals:** There is an opportunity to bundle the most popular beverage with the most popular bakery item. For the analysis, we used the average cost of a regular-sized Gourmet Brewed Coffee at \$2.75 and the average cost of all available scones at \$3.53. If ordered together, the total is \$6.28.

We recommend that the business offer the bundle at a 15% discount or \$5.30. Currently, an average of 6,072 customers purchase these items separately. We believe the bundle would appeal to both current and new customers. Marketing efforts should plan to attract at least 25% of new customers or 1,518 additional sales across all three locations. If successful, Coffee Made Well could generate about \$40,545.34  in additional revenue, a \$2,385.02  increase. 

**2. Saturday Events:** There is an opportunity to identify events on Saturday through partnerships to generate additional revenues and attract customers to store locations outside of the weekday time frame. Introducing book tours, live bands, or community events can attract new and existing customers, especially those in the area.

Hosting Book events will not require any additional expenses beyond operating costs, whereas community events may include a donation component that could affect the total cost.

Hosting a live band for at least 1 day each month, for a minimum of 3 hours, can cost a flat fee of \$150–\$ 600. If assessing the cumulative average of revenue generated on Saturdays across all locations, the total is \$5,383.03. However, if only assessing June, the average increases to \$7,605.70. The cost at the maximum when hosting a band is 8% of daily revenue, excluding any additional new sales.

The baseline goal for this initiative is the average daily revenue for the weekday in the month of June which is  \$7,955.63 Saturday's current daily average revenue for June is \$7,309.55. 

**3. Artisan Beer & Wine Product Expansion:** The business generates the most sales between 7 AM and 10 AM, and serves an average of 8,503 customers between 11 AM and 7 PM daily. Expanding the product line to include artisan wine and beer could help the business generate additional revenue during the 4 PM to 8 PM hours. Additionally, this would help the business attract a new customer segment that may prefer to work or study late or want to socialize in a setting similar to coffee shops.

Obtaining a liquor license to support all days of operation (Monday - Sunday) will require an On-Premise Beer & Wine Permit, which averages around \$2,500 upfront (\$300 filing fee + \$2,200 2-year permit). The annual insurance for a low-alcohol cafe where alcohol accounts for <20% of sales and the location closes by 8 PM is \$1,000–\$3,500.

## Limitations & Next Steps
This data source only included revenue insights, so there are cost assumptions that are not understood and may impact this analysis. Therefore, the focus is solely on revenue generation and not profit. Information about fixed and variable costs can help ensure predictions actually allow the business to be profitable.

There is no information about the customer, such as age, salary, or purchase frequency, which will affect the validity of the analysis. It cannot be assumed that all transaction IDs correspond to unique customers. Without that data, it is challenging to understand the frequency of repeat customers and their purchasing trends. This would help determine product recommendations.

Finally, there is no information about the exact location of a business, which would help identify competitors and other businesses in the general area. This would help with pricing and making predictions to support revenue-generation opportunities.

**Next Steps**
1. Gain access to fixed and variable cost data to understand profitability.
2. Access customer data to understand age, demographics, and purchasing history.
3. Get exact location information to understand competitors and their pricing.


## Project Resources & Attribution
- [Excel Analysis Workbook](analysis/Coffee_Made_Well_Analysis.xlsx)
- [Source Dataset](data/Coffee%20Shop%20Sales.xlsx)
- [Original Maven Analytics Dataset](https://mavenanalytics.io/data-playground/coffee-shop-sales)
- [Guided Tutorial](https://www.youtube.com/watch?v=OMFlZ6PI6Sk)
