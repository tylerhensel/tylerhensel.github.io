---
layout: default
---

# Calculating Safety Stock by SKU for Finished Goods

*Group 3: Fernando Green, Tyler Hensel, Jacob Ramer, Elise Wallace*


[View the repository on GitHub](https://github.com/tylerhensel/OM620-Assignments)

## Overview

This page covers our group work for OM 620 (Tools and Technologies for Analytics) at CSUSM. Our goal was to calculate the safety stock by SKU, where the inventory type is a finished good (FG) and the stocking type is made to stock (MTS). Safety stock is the extra inventory a company keeps so it doesn't run out when demand goes up or a shipment takes longer than expected.

The formula for safety stock is below:

SS = z × σd × √LT

We worked through this in 12 steps in one notebook, starting with the raw transaction data and ending with the safety stock for each SKU.

## Folder Structure

The repository is set up with two folders.

The **data** folder has the transaction dataset (transaction_data.csv), the metadata that describes each of the columns (meta_data.csv), and an image that we used in the notebook (images.jpeg).

The **notebooks** folder has our notebook (OM620_Safety_Stock_Group3.ipynb).

## Data

The transaction dataset has 711,662 transactions and 9 columns, which are sku_number, inventory_type, stocking_type, lead_time, unit_price, manufacturing_site, division_code, transaction_date, and order_quantity. The metadata file describes each of these 9 features.

## How to Run the Notebook

1. First, clone the repository and open it in VS Code.
2. Second, open OM620_Safety_Stock_Group3.ipynb in the notebooks folder.
3. Third, run the cells from top to bottom. The notebook reads the data from "../data/", so the folder structure needs to stay the same.
4. Lastly, the packages we used are pandas, numpy, plotnine, and scipy.

## Steps

### Step 1: Importing Packages and Data

First, we imported pandas and numpy and loaded the transaction data and the metadata.

### Step 2: Formatting the Column Names

We renamed the column names in the transaction data so they matched the metadata. This way we knew we were working with the right features for the rest of the notebook.

### Step 3: Finding and Correcting Anomalies

Then we used the describe function to look for anything odd in the data. This was important since the order quantity is our demand and the lead time goes right into the formula. We found and removed 36,437 transactions with a negative order quantity, 4,148 transactions with an order quantity of 0, and 10 transactions with a negative unit price. We also removed 10 transactions where the lead time was more than 3 standard deviations from the mean. These lead times were between 1,400 and 2,800 days, which is not realistic.

### Step 4: Handling Missing Values

Next, we counted the NaN values in each column. We removed the 298 rows that were missing a SKU number, since we can't calculate safety stock without knowing the SKU. We kept the NaN values for inventory type and stocking type, since there was no accurate way to fill them in. We also kept the NaN values for manufacturing site and division code, since those features are not needed to calculate safety stock. After all of the cleaning, we were left with 670,759 transactions.

### Step 5: Adding a Country Column

We added a new country column by taking the first two letters of the manufacturing site (CA, JP, PL, and US) and mapping them to the country name.

### Step 6: Exploring the FG and MTS Transactions

Then we filtered the data down to just the FG and MTS transactions, since those are the products we need the safety stock for. We found that there are 375 unique SKUs, 19 unique manufacturing sites (20 if including NaN), and 54 unique divisions (55 if including NaN). We also found the top and bottom 10 transactions by order quantity and by total sales value, which we calculated by multiplying the order quantity by the unit price.

### Step 7: Reloading and Cleaning the Data for Safety Stock

The cleaning in Steps 3 and 4 removed more than 40,000 transactions. Since safety stock depends on how much the demand varies, we wanted to keep as much of the demand as we could for the calculation. So we went back to the raw data and cleaned it a little differently, by fixing the rows instead of removing them. We divided the outlier lead times by 100, took the absolute value of the negative order quantities and unit prices, dropped the order quantities of 0, and filled in the NaN values with "Unknown". After filtering for MTS, we had 442,022 transactions.

### Step 8: Aggregating Demand by SKU

Since safety stock is calculated for each SKU, we grouped the data by SKU and aggregated the order quantity (min, max, mean, median, variance, and standard deviation) along with the average lead time.

### Step 9: Checking the Distribution for Each SKU

Before using the formula, we checked if each SKU's demand was normally distributed. We used the coefficient of variation (CV) and the variance to mean ratio to check what type of distribution each SKU had. Only 100 of the 497 SKUs had a CV of 0.3 or less, so they used the normal distribution safety stock formula. The other 397 SKUs had a negative binomial distribution.

### Step 10: Calculating Safety Stock at 75%, 90%, and 95%

We calculated the safety stock at the 75%, 90%, and 95% service levels and rounded up to whole units. Then we combined the normal and negative binomial results into one final safety stock column.

### Step 11: Comparing Safety Stock Across SKUs

Looking at the 95% service level for all 497 SKUs, SKU AC3ADABF has the largest safety stock at 370 units, and SKU 58F77D5E has the smallest at 30 units. The average safety stock is about 123 units. If we only used the normal formula, the average would be about 120 units, and if we only used the negative binomial, it would be about 124 units.

### Step 12: Nonparametric (Quantile) Safety Stock

Lastly, we also calculated a nonparametric (quantile) safety stock that doesn't assume any distribution. It gave a lower average of about 114 units, so it may be a better option if the company wants to be more conservative with how much safety stock they hold.

## Results

Most of the SKUs did not have normally distributed demand, so using the normal formula for every SKU would not have been accurate. At the 95% service level, the safety stock ranges from 30 to 370 units, with an average of about 123 units, or about 114 units with the nonparametric method.

## References

The references are listed at the end of the notebook in the repository.

[Back to Home](../)
