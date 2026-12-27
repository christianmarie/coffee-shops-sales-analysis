# Coffee Made Well Sales Analysis 

## Executive Summary
Coffee Made Well is identifying opportunities to increase revenue for the next 6 months. Currently, the business has generated \$698,812.33, with month-over-month changes of 6.23%. The business needs clarity on which products are generating the most revenue, which days have the most sales and generate the most revenue, and, finally, where performance is lagging.

In the analysis, there are three revenue-generating opportunities that the business should immediately pursue. This includes:

1. Offer bundle deals
2. Host events on Saturdays
3. Expand product line to include wine and beer.

We proposed that Coffee Made Well invest in one additional analysis that includes cost, customer, and competitor data to help strengthen the recommendations. Although the recommendations would directly help with revenue generation, this alone does not include enough information to substantiate moving forward.

Once additional competitor and customer analyses are conducted, the overall proposal should outline additional limitations and opportunities that will help Coffee Made Well understand its revenue-generation opportunities, shifting the business to focus on maximizing profits.

## Business Context & Objective
Coffee Made Well has three store locations (Hell’s Kitchen, Lower Manhattan, and Astoria), and they need to understand what revenue they are generating, how they are performing day-to-day, and the opportunities they should consider to help drive more revenue in the second half of the year.

The company currently has 29 products available for sale, ranging from prepared beverages (coffee, teas, and hot chocolate) to retail items such as branded products and packaged beans.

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
The data source includes transaction history from January 2026 to June 2026. The variables were transaction ID, date, timestamps, product type and category, unit price, transaction quantity, and product descriptions.

Each column of text data was cleaned and trimmed before the analysis. Four new columns were created to generate additional insight. The first two were the Month and Day columns, which were created by pulling data from transaction_date. The next included the Hour column, which was created by pulling data from transaction_time. Finally, a revenue column was created by multiplying unit_price by transaction_qty.

Segmentation analysis was used to aggregate the data by month, day, hour, product type, and product category.

A trend analysis was performed to understand revenue and transaction totals by month and day and to assess increases and decreases.

A Percentage Change Analysis was used to understand price changes and to assess decreases and increases in purchasing behavior.

A time analysis was used to understand quantities purchased from open to close.

Correlation analysis was conducted to understand the relationship between unit price and revenue.

Lastly, a linear regression model in R was used to examine the relationship between unit price and revenue.

## Key Findings
1.  1. The top 10 products account for 78.96% of total revenue generated between January and June. There is an opportunity to eliminate products that are not generating revenue to reduce costs.

![Top 10 Product Types](visuals/top_10_product_types.png)

2. Coffee Made Well sells the most orders between 7 AM and 10 AM and experiences a significant drop-off at 11 AM. 11 AM - 2 PM is typically the lunch hour. However, we maintain a steady flow from 11 AM to 7 PM, then another significant drop at 8 PM.

![Quantities by Hour](visuals/total_quantities_sold_hour.png)

3. 1. There is a positive correlation between unit price and revenue (68.55%), and a positive linear relationship. For every \$1 spent, revenue increases by \$0.43. However, it should be noted that orders experience a significant drop when priced between \$7.60 and  \$34.03, compared to items priced between \$0.80 and  \$4.15. Items priced between \$10 and \$34 also experienced the most price changes over the time period. Collectively, this segment decreased in price by \$3.31.

![Regression Model](visuals/linearreg_rev_price.png)

## Strategic Recommendations
**1. Bundle Deals:** There is an opportunity to bundle the most popular beverage with the most popular bakery item. For the analysis, we used the average cost of a regular-sized Gourmet Brewed Coffee at \$2.75 and the average cost of all available scones at \$3.53. If ordered together, the total is \$6.28.

We recommend that the business offer the bundle at a 15% discount or \$5.30. Currently, an average of 6,072 customers purchase these items separately. We believe the bundle would appeal to both current and new customers. Marketing efforts should plan to attract at least 25% of new customers or 1,518 additional sales across all three locations. If successful, Coffee Made Well could generate about \$40,545.34  in additional revenue, a \$2,385.02  increase. 

**2. Saturday Events:** There is an opportunity to identify events on Saturday through partnerships to generate additional revenues and attract customers to store locations outside of the weekday time frame. Introducing book tours, live bands, or community events can attract new and existing customers, especially those in the area.

Hosting Book events will not require any additional expenses beyond operating costs, while community events may include a donation component that could factor into the total cost.

Hosting a live band for a minimum of 3 hours can cost a flat fee of \$150–600, which is 0.62% of the average Saturday revenue.

The baseline goal for this initiative is Sunday’s current revenue of  \$98,330.31, which is 1.5% (\$1,435.83) greater than Saturday’s current revenue.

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
Coffee Sales 