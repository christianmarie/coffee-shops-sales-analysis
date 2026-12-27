# Coffee Made Well Sales Analysis 

## Executive Summary
Coffee Made Well is identifying opportunities to increase revenue for the next 6 months. Currently, the business has generated \$698,812.33, with month-over-month changes of 6.23%. The business needs clarity into the products that are generating the most revenue, what days has the most sales and generates the most revenue, and finally, where is performance lagging. 

In the analysis, there are three revenue generating opportunities that the business should immediately take. This includes: 

1. Offer bundle deals
2. Host events on Saturdays
3. Expand product line to include wine and beer 

We proposed that Coffee Made Well invest in one additional analysis that includes cost, customer and competitor data to help strengthen the recommendations. Although the recommendations would directly help with revenue generation, this alone does not include enough information to substantiate moving forward. 

Once additional competitor and customer analysis are conducted, the overall proposal should revenue additional limitations and opportunities, that would allow Coffee Made Well to understand its opportunities for revenue generation, which will shift the business to focus on maximizing profits. 

## Business Context & Objective
Coffee Made Well has three store locations (Hell's Kitchen, Lower Manhattan, and Astoria) and they need to understand what they are generating in revenue, how they are performing day-to-day, and opportunities they should consider to help drive more revenue in the second half of the year.

The company currently has 29 products that are available for sales, ranging from prepared beverages (coffee, teas, and hot chocolate) to retail items such as branded products and packaged beans. 

**Objectives:**

1. Determine what products are generating the most revenue for the business. 
2. Identify products that are purchased the least and determine possible reasons. 
3. Understand the time and days in which customers visit and make purchases. 
4. Determine revenue generating opportunities to increase revenue. 

## Business Questions

1. What are the peak operating times during the day? 
2. What is the monthly revenue? Is there an increase or decrease month over month?
3. What is the average revenue by location? 
4. What are the top 10 products and how much do they contribute to the total revenue? 
5. What is the highest priced item and the lowest priced item? How do they compare to total transactions and what is its percentage to total revenue? 
6. What is the average price of an item that is sold? How many items on average do people purchase? 
7. What is the percentage change in total revenue month-over-month? 
8. What are the busiest days? 
9. Could we bundle products to sell more items and generate more revenue. 

## Data & Methodology
The data source includes transaction history from January 2026 to June 2026. The variables were transaction ID, date, time stamps, product type and category, unit price, transaction quantity, and product descriptions.  

Each column with a text data type was cleaned and trim before the analysis. Four new columns were created to generate additional insight. The first two were the Month and Day columns which was created by pulling data from transaction_date. The next, included the Hour column which was created by pulling data from transaction_time. Finally, a revenue column was created by multiplying the unit_price column with the transaction_qty column. 

Segmentation analysis was used to aggregate the data by month, day, hour, product type, and product category.

A trend analysis was performed to understand revenue and transaction totals by month and day and to assess increases and decreases. 

A Percentage Change Analysis was used to understand changes in prices, and to assess decreases and increases on purchasing behavior. 

A time analysis was used to understand quantities purchased from open to close. 

Correlation analysis was conducted to understand the relationship between unit price and revenue. 

Last, a linear regression model using R Programming was used to understand the linear relationship between unit price and revenue. 


## Key Findings
1.  The top 10 products contribute to 78.96% of the total revenue generated between January and June. There is an opportunity to reduce or remove products that are not generating revenue to reduce costs. 

![Top 10 Product Types](visuals/top_10_product_types.png)

2. Coffee Made Well sell the most orders between the hours of 7 AM and 10AM, and experience a significant drop off at 11 AM. 11AM - 2PM are typically lunch hours. However, we maintain a steady flow from 11 AM to 7PM before having another significant drop at 8PM. 

![Quantities by Hour](visuals/total_quantities_sold_hour.png)

3. There is a positive correlation between unit price and revenue (68.55%) and there is also a positive linear relationship. For every \$1 spent, revenue increases by \$0.43. However, it should be noted that orders experience a significant drop when priced between \$7.60 and  \$34.03, compared to items priced between \$0.80 and  \$4.15. Items priced between \$10 and \$34 also experienced the most price changes throughout the timeperiod. Collectively, this segment decreased in price by \$3.31. 

![Regression Model](visuals/linearreg_rev_price.png)

## Strategic Recommendations
**1. Bundle Deals:** There is an opportunity to bundle the most popular beverage with the most popular bakery item. For the analysis, we used the average of a regular sized Gourmet Brewed Coffee at \$2.75 and the average cost of all avaialble scones at $3.53. If ordered together the total is \$6.28. 

We recommended that the business offers the bundle at a 15% discount or \$5.30. Currently, an average of 6,072 customers purchase these items separately. We believe the bundle would appeal both to current and new customers. Marketing efforts should plan to attract at least 25% of new customers or 1,518 additional sells across all three locations. If successful, Coffee Made Well could generate about \$40,545.34  in additional revenue, a \$2,385.02  increase.  

**2. Saturday Events:** There is an opportunity to identify events on Saturday through partnerships to generate additional revenues and attract customers to store locations outside of the weekday time frame. Introducing book tours, live bands, or community events can bring in new and existing customers, especially those who are in close proximity to the location. 

Hosting Book events will not require any additional expenses outside of operating costs, while community events may have a donation component that may factor into the total cost. 

Hosting a live band for a minimum of 3 hours can cost a flat fee of $150 - 600, which is 0.62% of the total revenue that is generated on average for Saturdays. 

The baseline goal for this initiative is Sunday's current revenue of  \$98,330.31, which is 1.5% (\$1,435.83) greater than Saturday's current revenue.

**3. Artisan Beer & Wine Product Expansion:** The business generates the most sells between 7AM and 10AM, and serve on average 8,503 customers between 11AM and 7:00PM daily. Expanding the product line to include artisan wine and beer could help the business generate additional revenue during the hours of 4:00PM and 8:00PM. Additionally, this would help the business attract a new customer segment that may favor to work or study at later hours, or want to socialize in a location similar to coffee shops. 

Obtaining a liquor license to support all days of operation (Monday - Sunday) will require an On-Premise Beer & Wine Permit, which averages around \$2,500 up front (\$300 filing + \$2,200 2-year permit). The annual insurance for low-alcohol cafe where alcohol is <20% of sales and the location closes by 8PM is \$1,000 – $3,500. 

## Limitations & Next Steps
This data source only included revenue insight, so there are assumptions around costs that are not understood that may impact this analysis. Therefore, the focus is solely on revenue generation and not profit. Information about fixed and variable costs, can help ensure predictions actually allow the business to be profitable. 

There is no information about the customer in terms of age, salary, frequency of purchasing which will impact the validity of the analysis. It cannot be assumed that all transaction IDs are unique customers, and without that data it is challenging to understand frequency of repeat customers and their purchasing trends. This would help determine product recommendations. 

Finally, there is no information about the exact location of a businesses, which would help inform about competitors and businesses in the general area. This would help with pricing and making predictions that would help with revenue generation opportunities. 

**Next Steps**
1. Gain access to fix and variable cost data to understand profitability.  
2. Access customer data to understand aga, demographics, and purchasing history.
3. Get exact location information to understand competitors and their pricing. 


## Project Resources & Attribution
Coffee Sales 