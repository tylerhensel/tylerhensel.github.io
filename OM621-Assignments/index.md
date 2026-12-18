---
layout: default
---

# Transportation Cost Estimation and Forecasting at Hunter Industries

*Tyler Hensel, OM 621 Advanced Visual Analytics, MSBA at California State University San Marcos*

*Instructor: Dr. Majid Karimi*


[View the repository on GitHub](https://github.com/tylerhensel/OM621-Assignments)

## Executive Summary

For OM 621, I acted as an outside consultant for Hunter Industries in San Marcos, CA. My audience was the Director of Supply Chain, who owns the transportation budget for all of the divisions. The company ships products every day by truck, ocean, air and parcel, but it doesn't find out what a shipment costs until the invoice shows up, and for ocean freight that can take weeks or even months. Because of that, the budget is always looking backwards, divisions get charged in the wrong month, and when a pile of late invoices comes in at once it looks like Supply Chain went over budget even though nothing changed except the timing.

My Big Idea was that because invoices arrive weeks after freight moves, Hunter should estimate each shipment's cost on the day it ships so budgets and division reports reflect current spending, starting with a 90-day pilot.

I completed this in three assignments, and each one built on the last one:

1. In Assignment 1, I set up the context before looking at any data. This included the Who, What, and How, a 3-minute story, the Big Idea and an 8-panel storyboard.
2. In Assignment 2, I explored 208,799 shipments from 2022 to 2024 in a Python notebook with plotnine. I created a new delay feature and made a "before" and "after" refined visual for each question.
3. In Assignment 3, I built an interactive Power BI dashboard with ETL, a star schema data model, a DAX delay column, a delay analysis page and a 12-month forecast.

The data showed me a few things. First, the invoice delay can be predicted by the mode. Parcel shipments are always invoiced after 1 day, while less than container load (ocean) has a median of 60 days and can take up to 120 days. Each mode also has a hard maximum, which makes estimating the cost on the day of shipping realistic.

Second, ocean freight is where most of the problem is. Container shipments are only 29% of all shipments, but they make up 84% of the invoice dollars ($2.24B of $2.67B), and they take the longest to get invoiced. As of November 30, 2024, $172.4M of freight had shipped but still hadn't been invoiced.

Lastly, the costs have a clear trend and seasonality. Spend grew from $716M in 2022 to $890M in 2023 and $1,062M in 2024, while the number of shipments stayed about the same. Every year it climbs from January to November and then drops in December.

![Invoice delay by transportation mode](https://raw.githubusercontent.com/tylerhensel/OM621-Assignments/main/plots/q4_delay_by_mode.png)

![Dashboard overview page](https://raw.githubusercontent.com/tylerhensel/OM621-Assignments/main/pbi/screenshots/overview.png)

Because of what I found, the scope of my original pilot changed. Instead of starting with the irrigation division, the 90-day pilot should focus on less than container load ocean shipments, since that's where the longest delays and the most dollars are. The month-end estimate should also be built mode by mode, and the forecast needs to account for both the trend and the December drop.

## Folder Structure

The repository is set up with five folders.

The **data** folder has the shipment and invoice data (tr_data_22_24.csv), which I used in Assignments 2 and 3. It also has the site data (site_data.csv) and division data (division_data.csv) that we got for Assignment 3.

The **notebook** folder has my Assignment 2 notebook (assignment_2.ipynb).

The **plots** folder has the 14 refined visuals that I saved from my Assignment 2 notebook.

The **pbi** folder has my Assignment 3 Power BI dashboard (Hensel_OM621_Assignment_3.pbix), along with a **screenshots** folder that has a picture of each page of the dashboard.

The **docs** folder has my Assignment 1 report (Hensel_OM621_Assignment_1.pdf).

## How to Run

1. First, clone the repository and open it in VS Code.
2. Second, open assignment_2.ipynb in the notebook folder and run the cells from top to bottom. The notebook reads the data from "../data/" and saves the visuals to "../plots/", so the folder structure needs to stay the same.
3. Third, to view the dashboard, open Hensel_OM621_Assignment_3.pbix in the pbi folder with Power BI Desktop. If Power BI can't find the data, point it to the three CSV files in the data folder and refresh.
4. Lastly, the packages I used in the notebook are pandas and plotnine.

## Assignment 1: Context

Assignment 1 was all about setting up the context before getting any data. The full report is in the docs folder of the repository.

### Who, What, and How

**Who:** My audience is Hunter's Director of Supply Chain, who is responsible for the transportation budget across all divisions. What they care about is having a budget they can explain to Finance and making sure each division is charged fairly. The CFO and the division managers are secondary audiences.

**What:** I want the Director to understand that the problem is not that the costs are unknown, they just show up late. I want them to approve a 90-day pilot that estimates the cost of each shipment on the day it ships.

**How:** I would present this live, since that would give me the most control over what the Director sees. I would keep the slides simple and leave behind a separate document with the details instead of a "slidument."

### 3-Minute Story

Every day, Hunter Industries ships products out of San Marcos and Tijuana including irrigation parts to distributors in Texas, lighting fixtures to contractors in Florida, and containers of sprinklers to farms in Brazil and Spain. Each of those shipments has a cost the moment that it leaves. The problem is that Hunter Industries doesn't find out what that cost is until the invoice shows up, and for ocean and cross border freight, that can take weeks or even months.

That specific delay causes real problems for the company. The budget is constantly looking backwards. When you close out a month, you're mostly paying for freight that shipped months earlier, and the current month's costs haven't even shown up yet! Divisions also get charged in the wrong month. A big spring shipment for the irrigation division might not hit their numbers until summer, after the budget review where it mattered. It also hurts the Supply Chain's credibility with Finance. When a pile of late ocean invoices comes in at once, it looks like you went over budget even though nothing changed except the timing.

Hunter Industries already has what it needs to fix this. On the day something ships, we know the lane, the mode, the carrier, the weight and the contract rate. That is enough to estimate the cost right away instead of waiting for the bill. If we were to test this on last year's shipments, we expect the estimates to be very close for truck and parcel, and a little less exact for ocean, where fuel and port fees change more.

I would recommend three things. First, we should estimate every shipment's cost on the day it ships and assign it to the division which requested it. Second, when the invoice comes in, we should compare it to the estimate and make adjustments so that the estimates get better gradually over time. Lastly, we should use those estimates along with the sales and production plan to forecast transportation costs for the next two quarters.

Our direct ask today is approval for a 90-day pilot with the irrigation division, focused on the Tijuana and ocean shipments, plus access to the shipping and invoice data and one analyst. In 90 days, you'll be able to walk into a budget meeting with this month's freight costs, not costs from months ago.

### Big Idea

Because invoices arrive weeks after freight moves, Hunter Industries should estimate each shipment's cost on the day it ships so budgets and division reports reflect current spending, starting with a 90-day pilot.

### Storyboard

| | | | |
|---|---|---|---|
| **1. Hook:** share of last month's freight that isn't invoiced yet | **2. The Delay:** how long invoices take by shipping mode | **3. Why it matters:** booked costs vs. actual costs by month | **4. The fix:** estimate each shipment's cost when it ships |
| **5. Who benefits:** how much more accurate each division's costs would be | **6. Forecast:** next two quarters of transportation spend | **7. Budget changes:** what's driving next quarter's costs up or down | **8. Recommendation:** approve a 90-day pilot |

Some of these panels ended up getting filled in with real data in Assignments 2 and 3. The $172.4M that had shipped but wasn't invoiced yet answers panel 1, the delay by mode boxplot and the Delay Analysis page cover panel 2, and the 12-month forecast in Power BI covers panel 6.

## Assignment 2: Exploring the Data in Python

For Assignment 2, a data partner sent us 208,799 shipments from January 2022 to December 2024. I compared the data to what I asked for in Assignment 1, explored it with plotnine, and made a "before" and "after" visual for each question using the refinements we went over in class.

**Question 1, Data Expectation:** The data matched my expectations somewhat. It has the ship date, invoice date, invoice amount, mode, site, region and destination, but most of the cost drivers I asked for aren't there, like the carrier, weight, contract rate and a shipment ID. There are also missing values (4% of the shipments have no site and 11% have no division), and both date columns load as text. To deal with these, I would set up more interviews, send a second data request and clean the data carefully, while being ready for the scope of the pilot to change.

**Question 2, Basic Visuals:** Site US77 placed the most transportation tasks with 113,989 shipments, which is 57% of the shipments that have a site, and it stays on top in every region. Less than truck load is the most used mode, just ahead of full truck load.

![Shipments by site](https://raw.githubusercontent.com/tylerhensel/OM621-Assignments/main/plots/q2_1_shipments_by_site.png)

**Question 3, Delay Feature:** I converted both date columns and subtracted them to create a delay column. The delay ranges from 1 to 120 days, with a median of 12 days and a mean of about 21 days. Region doesn't change the delay at all, but the sites split into two groups. CH22, NL6F and TH2E wait longer since about half of their shipments are ocean freight. Delay and invoice amount look related overall, but when I split it by mode the relationship basically disappears, so the mode is what drives both the delay and the cost.

![Delay vs. invoice amount by mode](https://raw.githubusercontent.com/tylerhensel/OM621-Assignments/main/plots/q3_2d_delay_vs_invoice_by_mode.png)

**Question 4, Delay by Mode:** I used a boxplot sorted by the median so all nine modes could be compared on one axis. Parcel is always invoiced after exactly 1 day, and less than container load has a median of 60 days and goes up to 120 days. Each mode has a hard maximum, which looks like billing terms set by mode.

**Question 5, Invoice Time Series:** A line through every single invoice was unreadable, so I grouped the invoices by month. The monthly totals show the trend and the December drop. The small multiples by mode show that less than container load, which is 52% of all spend, has both a strong trend and seasonality, while full container load is seasonal with no trend.

![Monthly invoice total](https://raw.githubusercontent.com/tylerhensel/OM621-Assignments/main/plots/q5_1_monthly_invoice_total.png)

![Monthly invoice total by mode](https://raw.githubusercontent.com/tylerhensel/OM621-Assignments/main/plots/q5_2_monthly_invoice_by_mode.png)

## Assignment 3: Power BI Dashboard

For Assignment 3, I built an interactive Transportation Cost Estimation and Forecasting dashboard in Power BI. We used a similar dataset, but this time we also got data on each manufacturing site and division.

**ETL:** I saved the three CSV files in a stable folder, changed the mode entries in Power Query to better descriptions (for example "less_container_load" became "Less than Container Load"), and loaded all the tables with 0% errors.

**Data Model:** I connected the tables in a star schema with the shipment table in the middle linked to the site and division tables. I also used DAX to add a "Delay" column for the number of days between the shipping date and the invoice date.

**Overview Page:** This page shows the total transportation cost and average delay for each site city, a year slicer, and a clustered bar chart of invoice amounts by mode and region. Louisville makes up almost half of all the shipping costs ($1.24B). The three overseas sites (Chon Buri, Guangzhou and Rotterdam) wait about 27 days on average for an invoice, compared with about 19 days for Louisville and Cincinnati.

![Overview page](https://raw.githubusercontent.com/tylerhensel/OM621-Assignments/main/pbi/screenshots/overview.png)

**Delay Analysis Page:** This page shows the average delay by mode with error bars for one standard deviation, and histograms of the delay for each mode in 5-day bins. It also has slicers for the site city, division and year. Less than container load has the longest delays by far, and they are also the most spread out.

![Delay Analysis page](https://raw.githubusercontent.com/tylerhensel/OM621-Assignments/main/pbi/screenshots/delay_analysis.png)

**Forecasting by Mode Page:** This page shows the monthly transportation cost for all of the historical months with a 12-month forecast that uses a 12-month seasonality. I made the forecast line dashed and orange so it's easy to tell apart from the actual costs. The forecast follows the same pattern of climbing through the year and dropping in December.

![Forecasting by Mode page](https://raw.githubusercontent.com/tylerhensel/OM621-Assignments/main/pbi/screenshots/forecast_by_mode.png)

**Data, Terms and Definitions Page:** This page has an overview of the project, where the data came from, a glossary of the key terms and my contact information. It can be reached from the information button on the other three pages.

![Data, Terms and Definitions page](https://raw.githubusercontent.com/tylerhensel/OM621-Assignments/main/pbi/screenshots/data_terms_definitions.png)

## How the Assignments Connect

In Assignment 1, I wrote the story I wanted to tell before I had any data. Assignment 2 tested that story with the real data and changed the scope of the pilot, since it showed that the late invoice problem is mostly ocean freight and that the delay can be predicted by mode. Assignment 3 put those findings into a dashboard the Director could use every month, including the delay breakdown and the forecast from my storyboard. The next step would be the second data request for the carrier, weight and contract rate, so the estimate on the day of shipping can actually be built.

## References

Karimi, M. (2026). OSBA 621: Advanced Visual Analytics [Lecture slides and notebooks]. California State University San Marcos.

The full references for each assignment are included in the Assignment 1 report and at the end of the Assignment 2 notebook.

[Back to Home](../)
