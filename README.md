# Superstore Sales, Shipping, and Product Analysis

## Overview

This project analyzes sales, shipping performance, regional revenue patterns, customer behavior, and product category trends for a retail superstore. The project was completed for **BUDT704: Data Processing and Analysis in Python**.

The analysis uses the Kaggle Superstore dataset, which contains more than **9,800 orders** across customers, locations, products, shipping modes, and sales records.

The central business question is:

**How can the superstore improve customer experience and revenue by tuning shipping performance, product focus, and regional strategy?**

## Business Problem

As e-commerce and retail competition grow, superstores must make better decisions around shipping, inventory, product focus, and regional strategy. Customers increasingly expect faster delivery, reliable service, and consistent product availability.

The business problem identified in this project is that the superstore appears to use a reactive approach to operations. Without a clear understanding of time-based patterns, regional variation, customer behavior, and product performance, the company may miss opportunities to increase revenue and improve customer satisfaction.

## Project Objectives

The project focused on three major areas:

1. **Shipping Analytics**

   * Understand shipping duration patterns
   * Compare shipping performance across ship modes
   * Identify whether sales spikes affect delivery speed

2. **Geographic Analysis**

   * Identify top-performing regions, states, and cities
   * Compare regional revenue differences
   * Understand average order value patterns by state

3. **Categorical and Product Analysis**

   * Compare sales and order volume by category
   * Identify top products by category
   * Analyze repeat customer behavior
   * Cluster products based on sales and order volume

## Dataset

The project used the **Superstore Dataset** from Kaggle.

The dataset includes information about:

* Orders
* Customers
* Products
* Locations
* Shipping mode
* Order dates
* Ship dates
* Sales
* Product categories and sub-categories

The dataset contains over **9,800 recorded orders**.

## Data Cleaning

The cleaning process included:

* Checking data types and structure
* Identifying missing values
* Dropping 11 rows with missing postal codes
* Converting `Order Date` and `Ship Date` to datetime format
* Converting `Postal Code` from text to integer
* Removing unnecessary index columns
* Performing a final null-value and data-type check
* Exporting a cleaned dataset for analysis

Only 11 postal code values were missing, which represented roughly **0.01%** of the dataset, so those rows were removed instead of imputed.

## Data Preparation

After cleaning, additional features were created for analysis.

### Shipping Duration

A new column was created:

```text
Shipping Duration = Ship Date - Order Date
```

This measured the number of days between when an order was placed and when it was shipped.

Extreme shipping-duration outliers were clipped at the 95th percentile for visualization purposes so that unusually long deliveries would not distort the charts.

### Time-Based Features

The project extracted time-based features from `Order Date`:

```text
Order_Year
Order_Month
Order_Month_Name
```

These features supported analysis of yearly growth, monthly performance, and seasonal order patterns.

## Methodology

The project followed a Python-based data analysis workflow:

1. Data wrangling
2. Data cleaning
3. Feature engineering
4. Exploratory data analysis
5. Shipping performance analysis
6. Geographic sales analysis
7. Product and customer behavior analysis
8. K-means clustering
9. Business recommendations

## Analysis 1: Shipping Analytics

### Shipping Time Distribution

Most orders shipped within **2 to 5 days**, excluding extreme values. The most common shipping duration was **4 days**.

Shipping speed varied predictably by shipping mode:

* Same Day shipping was the fastest and had the least variation
* First Class was the next fastest
* Second Class was slower
* Standard Class had the longest average shipping duration

### Monthly Sales vs. Shipping Duration

The analysis found no strong relationship between monthly sales volume and average shipping duration. This suggests that the superstore’s shipping network is generally capable of handling demand spikes without major service-level breakdowns.

However, occasional spikes in shipping duration may indicate temporary bottlenecks such as:

* Staff shortages
* Seasonal demand pressure
* Supply disruptions
* Operational delays

### Shipping Duration by Mode Over Time

Shipping mode rankings remained stable over time:

1. Same Day
2. First Class
3. Second Class
4. Standard Class

This shows that the shipping system is predictable and reliable for customers.

### Shipping Duration by Region, Category, and Ship Mode

Shipping performance was consistent across regions and product categories. Product type and region did not meaningfully affect delivery speed. The selected shipping mode was the main driver of delivery time.

## Analysis 2: Geographic Performance

### Regional Revenue Performance

The West region generated the highest revenue:

```text
West: approximately $710,000
East: approximately $660,000
Central: approximately $492,000
South: approximately $389,151
```

The South region significantly underperformed compared with the other regions.

### Revenue by Region and Product Category

Technology products generated the highest revenue across regions. In the East region, technology contributed approximately **$262,000** in sales.

Furniture and Office Supplies were more stable across regions, while the South region underperformed across all three categories rather than only one product segment.

### Top States by Revenue

California generated the highest revenue at approximately **$446,000**, accounting for about **20% of total company revenue**.

The top three states were:

* California
* New York
* Texas

Together, these states generated approximately **$921,000**, or about one-third of company revenue.

The top five states generated nearly half of total revenue.

### City-Level Revenue Concentration

Some states showed heavy dependence on one major city:

* New York City accounted for about **82%** of New York state revenue
* Seattle accounted for about **86%** of Washington state revenue

California showed healthier diversification across multiple major cities, including Los Angeles, San Francisco, and San Diego.

### Average Order Value by State

The analysis revealed that total revenue and average order value do not always move together.

Texas ranked high in total revenue but had the lowest average order value among the top five states, at approximately **$173**. This suggests that Texas is a high-volume but lower-value market.

Three market tiers emerged:

1. Premium markets with AOV above $300
2. Mid-tier markets with AOV between $200 and $280
3. Value markets below $180

## Analysis 3: Category and Product Performance

### Category Sales vs. Order Volume

Office Supplies had the highest order volume, with approximately **36,000 orders**, while Technology had the fewest orders.

However, Technology generated the highest revenue at approximately **$800,000**, while Office Supplies generated the lowest revenue at approximately **$700,000**.

This suggests:

* Office Supplies are purchased frequently but at lower prices
* Technology products have fewer orders but higher revenue per order
* Furniture sits between the two categories

### Top Products by Category

Office Supplies showed the most concentrated order volume among top products. The top three Office Supplies products had more than double the orders of the fourth and fifth most popular products.

For Furniture and Technology, top product order counts were more evenly distributed.

### Monthly Product Distribution

Across categories, January started low and order counts increased through the year. September showed a spike, likely related to back-to-school and end-of-summer shopping. Orders also rose again in November and December, likely reflecting holiday-season demand.

Technology revenue showed spikes in February and March that were not reflected in order volume, suggesting higher-priced technology purchases during those months.

### Repeat Customer Trends

Office Supplies had the strongest repeat customer base, with close to **750 returning customers**.

Technology had the weakest repeat behavior, with around **500 returning customers**.

This suggests that Office Supplies are more likely to generate recurring purchases, while Technology relies more on higher-value but less frequent purchases.

## Product Clustering

The project used **K-means clustering** to group products based on:

* Number of orders
* Total sales

The clustering results helped identify product groups with different business strategies.

### Cluster-Based Insights

Products with **high order volume and moderate sales** should maintain higher inventory levels to avoid stockouts.

Products with **low order count but high revenue** should be marketed as premium products and targeted to high-value customers.

Products with **low sales and low volume** should be reviewed for pricing changes, promotions, or possible discontinuation.

Mid-range products could benefit from improved visibility, recommendations, and targeted offers.

## Key Findings

* Shipping times are reliable and mostly determined by shipping mode.
* Product category and region have little impact on delivery speed.
* The West and East regions are the strongest revenue contributors.
* The South region underperforms across all product categories.
* California, New York, and Texas are the strongest revenue states.
* Some states depend heavily on one city for revenue, creating concentration risk.
* Texas has high revenue but low average order value.
* Technology generates the highest revenue despite fewer orders.
* Office Supplies generate the most repeat customers and order volume.
* Seasonal demand increases in September, November, and December.
* K-means clustering helps identify inventory and marketing strategies by product group.

## Recommendations

### 1. Prioritize High-Impact Regions

Regions and states with higher revenue and order count should receive priority for:

* Inventory positioning
* Faster shipping options
* Targeted promotions
* Customer retention campaigns

For Texas, the company should focus on increasing average order value by promoting higher-priced products or bundling complementary items.

### 2. Improve South Region Performance

The South region underperforms across all major product categories. The company should investigate whether this is caused by:

* Low market penetration
* Weak marketing
* Limited product availability
* Regional customer preferences
* Poor brand awareness

A focused regional growth strategy could help close the revenue gap.

### 3. Prioritize High-Revenue and High-Volume Products

Popular products with both strong revenue and order volume should receive priority inventory placement to reduce stockout risk.

Seasonal products should receive targeted promotions during high-demand months such as September, November, and December.

### 4. Strengthen Repeat Customer Strategy

Office Supplies customers show strong repeat behavior. The company should use this segment for:

* Loyalty offers
* Reorder reminders
* Subscription-style promotions
* Discounts when order frequency drops
* Cross-selling similar products

### 5. Use Product Clusters for Inventory Decisions

The company should use clustering outputs to guide product strategy:

* Keep high-volume products well stocked
* Promote premium low-volume, high-revenue products
* Reevaluate low-volume, low-sales products
* Test pricing changes for mid-range products

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Data cleaning
* Feature engineering
* Exploratory data analysis
* Time-series analysis
* Geographic analysis
* K-means clustering
* Data visualization
* Kaggle dataset


## Limitations

The dataset had several limitations:

* Profit data was not included.
* Shipping origin information was not available.
* Quantity of products sold per order was not available.
* State population data was not included.
* Regional performance could not be normalized by population density.
* Store-level data was not available for more targeted recommendations.
* Shipping duration measured order-to-ship timing, not full delivery-to-customer time.

## Future Improvements

Future analysis could include:

* Profit margin analysis
* Store-level performance analysis
* Population-adjusted regional revenue metrics
* Shipping origin and warehouse analysis
* Customer segmentation
* Product-level profitability analysis
* Demand forecasting
* Seasonal inventory planning
* Recommendation system for repeat customers
* Dashboard development in Tableau or Power BI

## Conclusion

This project shows that the superstore has a generally reliable shipping system, with shipping mode being the main driver of delivery speed. Regional revenue is strongest in the West and East, while the South region presents an opportunity for growth. Product analysis shows that Technology generates the highest revenue, while Office Supplies drive repeat purchases and order volume.

By prioritizing strong regions, improving South region performance, using product clusters for inventory planning, and targeting repeat customers, the superstore can improve both revenue and customer experience.
