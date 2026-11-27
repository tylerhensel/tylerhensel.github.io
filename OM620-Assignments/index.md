---
layout: default
---

# OM 620 Group Assignments

*Group 3: Fernando Green, Tyler Hensel, Jacob Ramer, Elise Wallace*

[View the repository on GitHub](https://github.com/tylerhensel/OM620-Assignments)

## Overview

This page covers our group work for OM 620 (Tools and Technologies for Analytics) at CSUSM. We combined our Assignment 1 and Assignment 2 notebooks into one single notebook. Both assignments had the same overall goal, which was to calculate the safety stock by SKU, where the inventory type is a finished good (FG) and the stocking type is made to stock (MTS).

The formula for safety stock is below:

SS = z × σd × √LT

## Folder Structure

The repository is set up with two folders.

The **data** folder has the transaction dataset (transaction_data.csv), the metadata that describes each of the columns (meta_data.csv), and an image that we used in the notebook (images.jpeg).

The **notebooks** folder has our combined notebook for Assignments 1 and 2 (OM620_Assignments_Group3.ipynb).

## Data

The transaction dataset has 711,662 transactions and 9 columns, which are sku_number, inventory_type, stocking_type, lead_time, unit_price, manufacturing_site, division_code, transaction_date, and order_quantity. The metadata file describes each of these 9 features.

## How to Run the Notebook

1. First, clone the repository and open it in VS Code.
2. Second, open the OM620_Assignments_Group3.ipynb in the notebooks folder.
3. Third, run the cells from top to bottom. The notebook reads the data from "../data/", so the folder structure needs to stay the same.
4. Lastly, the packages we used are pandas, numpy, plotnine, and scipy.

## Assignment 1: Data Cleaning

In Assignment 1, we cleaned the transaction data and then looked at only the FG and MTS transactions.

First, we renamed the column names in the transaction data so they matched the metadata. Then we used the describe function to look for anything odd in the data. We found and removed 36,437 transactions with a negative order quantity, 4,148 transactions with an order quantity of 0, and 10 transactions with a negative unit price. We also removed 10 transactions where the lead time was more than 3 standard deviations from the mean. These lead times were between 1,400 and 2,800 days, which is not realistic.

Next, we counted the NaN values in each column. We removed the 298 rows that were missing a SKU number. We kept the NaN values for inventory type and stocking type, since there was no accurate way to fill them in. We also kept the NaN values for manufacturing site and division code, since those features are not needed to calculate safety stock. After all of the cleaning, we were left with 670,759 transactions.

We also added a new country column by taking the first two letters of the manufacturing site (CA, JP, PL, and US) and mapping them to the country name.

For the FG and MTS transactions, we found that there are 375 unique SKUs, 19 unique manufacturing sites (20 if including NaN), and 54 unique divisions (55 if including NaN). We also found the top and bottom 10 transactions by order quantity and by total sales value, which we calculated by multiplying the order quantity by the unit price.

## Assignment 2: Safety Stock

In Assignment 2, we used the data to calculate the safety stock for each SKU.

This time we cleaned the data a little differently than in Assignment 1, so that we would keep more of the transactions. We divided the outlier lead times by 100, took the absolute value of the negative order quantities and unit prices, dropped the order quantities of 0, and filled in the NaN values with "Unknown". After filtering for MTS, we had 442,022 transactions.

Then we grouped the data by SKU and aggregated the order quantity (min, max, mean, median, variance, and standard deviation) along with the average lead time. We used the coefficient of variation (CV) and the variance to mean ratio to check what type of distribution each SKU had. SKUs with a CV of 0.3 or less used the normal distribution safety stock formula, and the rest of the SKUs had a negative binomial distribution. We calculated the safety stock at the 75%, 90%, and 95% service levels and rounded up to whole units. We also did the suggested side quest of calculating a nonparametric (quantile) safety stock.

Looking at the 95% service level for all 497 SKUs, SKU AC3ADABF has the largest safety stock at 370 units, and SKU 58F77D5E has the smallest at 30 units. The average safety stock is about 123 units. If we only used the normal formula, the average would be about 120 units, and if we only used the negative binomial, it would be about 124 units. The nonparametric method gave a lower average of about 114 units, so it may be a better option if the company wants to be more conservative with how much safety stock they hold.

## References

The references for each assignment are listed at the end of each part of the notebook in the repository.

Anthropic. (2026). Claude (Opus 5.5) [Large language model]. https://claude.ai

Used to help format this page.

[Back to Home](../)
