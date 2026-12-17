# Supermart Grocery Sales Dashboard

**Student:** Tathagata Bhowmick  
**Tool Used:** Microsoft Excel  
**Project Type:** Data Analytics

## 1. Project Summary

The Supermart Grocery Sales Dashboard is a data analytics project designed to understand the sales and profitability of a grocery retail business. The main objective is to help management identify top-performing product categories, evaluate profit and discount patterns, and understand geographic sales performance.

Using Microsoft Excel, the sales data was analysed through PivotTables, formulas and charts to convert raw records into meaningful business insights. The dashboard helps management make better decisions regarding product performance, pricing, discounts and business growth.

## 2. Dataset Overview

The project uses the Supermart Grocery Sales – Retail Analytics Dataset.

- **Total Records:** 9,994
- **Total Columns:** 12
- **Date Range:** January 2015 – December 2018
- **State Covered:** Tamil Nadu
- **Cities Covered:** 24
- **Product Categories:** 7

**Important dataset fields:**
- Order ID
- Customer Name
- Category
- Sub Category
- City
- Order Date
- Region
- Sales
- Discount
- Profit
- State
- Year

## 3. Data Preparation

The dataset was checked and prepared before performing the analysis.

- Checked for missing values: No missing values were found.
- Checked for duplicate records: No duplicate records were found.
- Verified data types for dates, numerical values and categorical fields.
- Used the existing Year column for yearly analysis.
- Created a Discount Range column to group discounts into percentage ranges.
- Used Profit Margin to compare profitability across categories and locations.

**Calculated Field:**

Profit Margin = (Total Profit / Total Sales) × 100

The dataset does not contain return or cancellation status fields, so return and cancellation analysis was not included.

## 4. KPI Definitions

- **Total Sales:** Sum of all sales transactions.
- **Total Profit:** Sum of profit earned from all transactions.
- **Total Orders:** Count of unique Order IDs.
- **Profit Margin:** (Total Profit / Total Sales) × 100.
- **Average Discount:** Average discount percentage across transactions.

## 5. Dashboard Preview

The dashboard presents important business metrics and visualizations for analysing grocery sales performance.

![Supermart Grocery Sales Dashboard](screenshots/dashboard.png)

## 6. Key Findings

1. **Overall Performance:** The business generated total sales of ₹1,49,56,982 and total profit of ₹37,47,121.20, with an overall profit margin of approximately 25.05%.

2. **Product Performance:** Eggs, Meat & Fish generated the highest category-wise sales of ₹22,67,401, while Snacks generated the highest category-wise profit of approximately ₹5,68,179.

3. **Sub-category Performance:** Health Drinks generated the highest sub-category sales of ₹10,51,439. Spices had a comparatively low profit margin of approximately 23.82%.

4. **Regional Profitability:** West generated the highest regional sales and profit, with sales of ₹47,98,743 and profit of approximately ₹11,92,005.

5. **Discount Analysis:** The correlation between discount and profit is approximately zero. This indicates no meaningful linear relationship between the two variables in the dataset.

6. **Geographic Performance:** Tamil Nadu is the only state in the dataset. Kanyakumari recorded the highest city-wise sales of ₹7,06,764.

7. **Location Profitability:** Kanyakumari, Salem and Tenkasi generated substantial sales but had comparatively lower profit margins than the overall business margin.

## 7. Recommendations

1. **Improve Product Profitability:** Management should review the pricing and purchasing costs of lower-margin sub-categories such as Spices and Masalas to improve profitability.

2. **Focus on High-Performing Categories:** Maintain the performance of Snacks and Eggs, Meat & Fish through effective inventory management and product availability.

3. **Monitor Discount Strategies:** Discounts should be evaluated alongside profit margins and product costs rather than assuming that higher discounts automatically increase or decrease profit.

4. **Strengthen Regional Performance:** West is the strongest region in terms of sales and profit. Management should study its performance and identify practices that can be applied to other regions.

5. **Improve City-Level Profitability:** Review pricing, operating costs and product mix in Kanyakumari, Salem and Tenkasi to improve their profit margins.

## 8. How to Use the Dashboard

The dashboard can be used to explore business performance through its charts, filters and interactive elements.

Users can apply available slicers and filters to analyse:
- Year-wise sales and profit.
- Category-wise performance.
- Regional sales and profitability.
- City-wise sales performance.
- Discount ranges and their relationship with profit.

Selecting different filters allows management to compare business performance across different dimensions.

## 9. Project Limitations

- The dataset covers only Tamil Nadu, so state-level comparisons are not possible.
- The North region contains only one transaction, making its performance unsuitable for meaningful regional comparison.
- Individual product names are unavailable; product performance is analysed using sub-categories.
- Return and cancellation information is not available.
- The discount and profit correlation measures only linear association and does not establish causation.

---

## Conclusion

The Supermart Grocery Sales Dashboard converts raw grocery sales data into useful business information. The analysis highlights the categories, sub-categories, regions and cities contributing to sales and profitability.

The findings can help management identify areas requiring improvement, monitor discount strategies and make more informed business decisions. Overall, this project demonstrates how Microsoft Excel can be used for data cleaning, analysis and interactive business reporting.
