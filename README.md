# Business Sales Performance Analytics

**Future Interns | Data Science & Analytics | Task 1**

## Problem Statement
A retail business wants to know which products, categories and regions drive revenue and profit, how sales change over time, and where to focus to grow faster.

## Dataset
- Superstore Sales Dataset (Kaggle), 9,994 order lines from 2014 to 2017
- Fields used: Order Date, Region, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit

## Tools Used
- Power BI Desktop (Power Query for cleaning, DAX for measures)

## Data Cleaning
- Removed duplicate rows
- Fixed data types (dates, numbers, text, postal code as text)
- Checked all columns for errors and empty values
- Created Month, Year and YearMonth columns for trend analysis

## Overall KPIs
- Total Revenue: 2.30M
- Total Profit: 286.40K
- Profit Margin: 12.47%
- Total Orders: 5,009

## Dashboard
![Dashboard](Dashboard.png)

Visuals: KPI cards, monthly revenue trend, top 10 products, category performance, region performance, sub-category profit, and Year and Region slicers.

## Key Insights
1. **Steady growth:** Revenue grew about 51%, from 484K in 2014 to 733K in 2017.
2. **Profit grew faster than revenue:** Profit rose from 49.5K to 93.4K (about 89%), and margin improved from 10.2% to 12.7%.
3. **Technology is the strongest category:** 836K revenue and 145K profit at a 17.4% margin, well above the 12.47% average. Technology stays above 17% margin in both the West and Central regions.
4. **Some Furniture lines lose money:** Tables lose 17.7K (margin -8.6%) and Bookcases lose 3.5K (margin -3.0%), even though Tables bring in 207K in revenue.
5. **West leads, Central lags:** West earns 725K revenue and 108K profit at a 14.9% margin. Central earns 501K revenue but only 39.7K profit, a 7.9% margin.
6. **Seasonality and top product:** Revenue climbs towards the Sep to Dec period and is lowest in Jan to Feb. The top product is the Canon imageCLASS 2200 Advanced Copier (61.6K revenue, 25.2K profit, 40.9% margin).

## Recommendations
1. **Fix loss-making products:** Review pricing and discounts on Tables and Bookcases so they stop losing money.
2. **Plan for the peak season:** Build stock and run campaigns before September to December, when demand is highest.
3. **Back what works:** Push Technology across all regions and protect the West. Investigate discounting and costs in Central, especially on Furniture and Office Supplies, to lift its 7.9% margin.

## Files in this Repository
- `Superstore_Sales_Dashboard.pbix` : Power BI dashboard file
- `Sample - Superstore.csv` : dataset
- `Dashboard.png` : dashboard screenshot

## Author
P Sheba Evangeline Charlet

*Completed as part of the Future Interns Data Science & Analytics Internship.*
