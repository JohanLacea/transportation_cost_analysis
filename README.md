# Transportation Cost Analysis

## Executive Summary
Transportation costs can be difficult to track when invoices arrive after shipments have already occurred. This project examines transportation activity, recorded costs, and the time between shipping and invoicing to help explain that gap.

The work brings together three assignments. A three-minute story and storyboard identifies the business problem and establishes how best to communicate it. A Python notebook explores shipment activity, invoice delays, and cost trends. A Power BI report presents the analysis through interactive chart, filters, and a forecast view.

The sections below connect the original story with the analysis and report demonstrations. Supporting data, code, charts, and Power BI report file are included in this repository. Monthly recorded costs show repeated rises and drops across several shipping methods. These patterns provide starting points for investigation, while invoice delay analysis helps assess the timing of cost visibility.

## Step 1: Define the Business Problem
The starting question was how to give decision-makers a clearer picture of transportation costs when invoices arrive after shipping. The three-minute story explains why this matters, while the storyboard organizes the message into a sequence that guides the analysis and presentation.

### Three-Minute Story
ResMed moves products and materials through a large transportation network, but transportation cost is not always visible right away. A shipment may leave a facility today, while the final invoice from the carrier may not arrive for several weeks.

This creates a gap between what has already happened and what the company can currently see in its transportation spending. For example, a monthly report may show $4 million in transportation costs, even though additional shipments have already taken place and simply have not been invoiced yet.

The good news is that ResMed already knows a lot about those shipments before the invoice arrives. Information such as origin, destination, carrier, transportation, mode, weight, service level, and past shipment costs can be used to estimate what the shipment is likely to cost.

Instead of showing only invoices that have already arrived, the Director of Supply could see three things together: actual invoiced costs, estimated costs for shipments that have already happened but have not been invoiced, and expected costs for shipments that are still planned.

This visibility would give ResMed a more complete view of transportation spending earlier and help the company identify potential budget issues before the final invoices arrive. 

### Storyboard
![Storyboard outlining the transportation-cost story](plots/storyboard.png)
*Figure 1. The storyboard developed for Assignment 1 to organize the business problem and planned presentation.*

## Step 2: Prepare the Data for Analysis

Prepare the transportation records by checking missing categories, numeric values, and date fields. In Python, convert shipping and invoice dates into a format that supports calculating invoice delay.

For the Power BI report, prepare the transportation, site, and division tables and establish the relationships needed for filtering and comparison. The Python and Power BI assignments use separate datasets, which are stored in their corresponding data folders.

## Step 3: Examine Invoice Delays and Cost Trends
The Python notebook examines transportation activity across sites, regions, and shipping methods. It also calculates the time between shipping and invoicing and explores how recorded costs change over time.

### Invoice Delay
![Python chart examining distribution of delays by region](plots/histogram_delay_region.png)
*Figure 2. Invoice delay measures the number of days between the shipping date and invoice date. This plots the distribution grouped by region.*

### Transportation Cost Trends
Monthly recorded costs show repeating rises and drops across several shipping methods. Each panel uses its own dollar scale, so the chart is best used to compare patterns over time rather than the apparent heights of the lines.
![Monthly transportation costs by shipping method](plots/monthly_invoice_mode.png)
*Figure 3. Recorded invoice amounts totaled by shipping month and shipping method. Each panel uses a separate dollar scale.*

The Python analysis establishes how invoice delays and recorded costs vary across the data. The Power BI report extends this exploration through interactive views that let users filter the records and investigate particular years and shipping methods.

## Step 4: Build and Interactive Report
The Power BI report lets users explore transportation costs and invoice delays through interactive charts and filters. Its pages provide an overview, examine invoice delays, and display cost forecasts by shipping method.

### Overview
![Transportation report overview](plots/powerbi_overview.png)
*Figure 4. The overview page brings the main transportation measures together and allows users to filter the report by year.*

### Invoice Delay Analysis
![Invoice delay analysis page](plots/powerbi_delay_analysis.png)
*Figure 5. The delay analysis groups records by the number of days between shipping and invoicing.*

### Forecast by Shipping Method
![Transportation cost forecast by shipping method](plots/powerbi_forecast.png)
*Figure 6. The forecast page displays historical costs and projected values for the selected shipping method. Forecasts are estimates based on historical patterns.*

### Exploring a Selection
![Power BI report with a filter applied](plots/powerbi_filtered.png)
*Figure 7. A filtered view demonstrates how users can narrow the report to investigate a particular selection.*

## Step 5: Interpret the Results and Next Steps

The analysis connects invoice timing with the visibility of transportation spending. Costs grouped by shipping month describe when the related activity occurred, while invoice delays explain how long it took for those costs to become available.

The report supports exploring historical spending and forecasts by shipping method. The broader proposal described in the story combining invoiced costs, estimates for uninvoiced shipments, and planned shipment costs—would require additional development and validation.

## Project Files
The repository contains the source data, Python notebooks, exported charts, and Power BI report. 

The transportation datasets for Assignments 2 and 3 share the name `tr_data_22_24.csv`, but contain different data. They are stored in separate folders to keep each analysis connected to its correct source files.

[Browse the Python notebook](notebook/)

[Browse the Power BI report files](pbi/)

[Browse the supporting datasets](data/)

## Explore My Portfolio

[Professional Portfolio](https://johanlacea.github.io/)

[How I Built My E-Portfolio](https://johanlacea.github.io/building-my-eportfolio/)

[Inventory and Safety Stock Analysis](https://johanlacea.github.io/inventory_safety_stock/)
