# Blinkit Grocery Sales Analysis Dashboard

## Project Overview

This project analyzes grocery sales data from Blinkit, an Indian quick-commerce platform. The dashboard was created using Power BI to explore sales performance across product categories, outlet types, outlet sizes, and outlet locations.

The goal is to turn raw sales data into clear business insights that can support inventory planning, product decisions, and outlet performance improvement.

## Project Objectives

* Analyze overall sales performance.
* Identify product categories with high and low sales.
* Compare sales across outlet types, sizes, and locations.
* Understand how item count, average sales, and customer ratings vary.
* Present the findings through an interactive Power BI dashboard.

## Dataset

The project uses a Blinkit grocery sales dataset containing 8,523 records and 12 columns.

The dataset includes information such as:

* Item identifier and item weight
* Item fat content and item type
* Item visibility and item MRP
* Outlet identifier and establishment year
* Outlet size, location type, and outlet type
* Item outlet sales

The data supports comparisons between products and outlet characteristics.

## Tools and Technologies

* Microsoft Excel: Initial data inspection
* Power Query: Data preparation and transformation
* Power BI: Data modeling, calculations, and dashboard development

## Data Preparation

Before creating the dashboard, the dataset was inspected and prepared for analysis.

The preparation process included:

* Checking column names and data types
* Reviewing missing values
* Checking category names for inconsistencies
* Preparing the data for use in Power BI

Some item weight values are missing in the source dataset. These values should not be treated as zero or replaced with assumed values without a clear business reason.

## Dashboard Features

The dashboard includes four main KPI cards:

* Total Sales: Overall sales value
* Average Sales: Average sales value per record
* Number of Items: Number of records represented in the dataset
* Average Rating: Average customer rating

The dashboard also includes visuals for:

* Sales by outlet establishment year
* Sales by item fat content
* Fat content sales across outlet tiers
* Sales by item type
* Sales by outlet size
* Sales by outlet location type
* Performance comparison by outlet type

Interactive metric buttons allow users to view Total Sales, Average Sales, Number of Items, and Average Rating across selected charts. Slicers allow users to filter the dashboard by outlet location type, outlet size, and item type.

## Key Business Insights

### Product Performance

Fruits & Vegetables and Snack Foods contribute the highest total sales, with Household products also performing strongly.

Household, Dairy, Starchy Foods, and Snack Foods have average sales above the overall average of around 140. This shows that some categories have a higher average sales value per record, even when their total sales ranking is different.

### Item Count

Fruits & Vegetables, Snack Foods, and Household products have a high number of records. Their item-count pattern is similar to the total-sales pattern.

### Fat Content

Low Fat products contribute around 65% of sales, while Regular products contribute around 35%.

### Outlet Performance

Supermarket Type 1 has the highest total sales and number of items. Average sales and customer ratings are relatively similar across outlet types.

Tier 3 outlets contribute the highest total sales among the location tiers. Medium-sized outlets contribute the largest share of sales by outlet size.

## Action Plan

* Maintain sufficient stock of high-selling categories such as Fruits & Vegetables and Snack Foods.
* Review low-performing categories and consider suitable ways to improve demand.
* Monitor the availability of Low Fat products while continuing to track demand for Regular products.
* Study the performance of Tier 3 outlets and identify practices that may help other locations.
* Maintain the performance of Supermarket Type 1 while reviewing opportunities to improve other outlet types.
* Continue monitoring customer ratings and address areas where customer experience may be improved.

## Conclusion

This dashboard provides a clear view of sales across products and outlets. It helps identify strong-performing categories and outlet groups, while highlighting areas for further review. The insights can support better inventory planning, outlet-level decisions, and continued business improvement.

## How to Use

1. Open the Power BI report file included in this repository.
2. Use the metric buttons to switch between Total Sales, Average Sales, Number of Items, and Average Rating.
3. Apply the available slicers to filter the dashboard.
4. Compare the visuals to explore differences across product categories and outlet groups.

## Project Note

This project is intended for learning and portfolio demonstration. The findings describe patterns in the dataset and do not establish the causes behind those patterns. Further analysis would be needed before making operational or expansion decisions.
