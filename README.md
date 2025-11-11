## Brewlytics – Coffee Shop Excel Dashboard

This is an end-to-end Excel data analysis project built using a public coffee shop sales dataset.  
The main purpose of this project is to clean raw data, prepare it for analysis, create business KPIs, and finally build an interactive dashboard that highlights sales performance, customer footfall, top products, and store-wise comparisons.

---

## Objective

To analyse coffee shop sales data and answer business questions such as:
- Which month and weekday have the highest sales?
- What hours of the day have the most footfall?
- Which location performs best?
- What are the top-selling products and product categories?
- How much does an average customer spend?

---

## Tools and Excel Features Used

- Power Query  
- Power Pivot  
- DAX Measures  
- Pivot Tables  
- Pivot Charts  
- Slicers and Filters  

---

## Work Done in Power Query

- Extracted product size (Small, Regular, Large) from the Product Detail column
- Removed size abbreviations and cleaned extra spaces
- Created new columns for Month Name, Day Name and Hour
- Created Total Bill column by multiplying unit price with quantity
- Removed unnecessary date component from the time field

---

## Work Done in Power Pivot / Data Model

- Added Month Number and Day Number for proper sorting
- Formatted Total Bill column as currency
- Created DAX measures for key metrics

---

## Key Measures (DAX)

- Total Sales  
  `SUM(Transactions[Total Bill])`

- Total Footfall  
  `DISTINCTCOUNT(Transactions[Transaction ID])`

- Average Bill Per Person  
  `Total Sales / Total Footfall`

- Average Orders Per Person  
  `SUM(Transactions[Transaction Quantity]) / Total Footfall`

---

## Dashboard Highlights

The final dashboard includes:

- Total Sales, Total Footfall, Average Bill, Average Orders (as KPI cards)
- Sales by month
- Footfall by hour of the day
- Sales and footfall by store location
- Top 5 products by revenue
- Sales share by product category
- Order share by size (Large, Regular, Small)
- Footfall by weekday

Monthly and weekday slicers allow the entire dashboard to be filtered interactively.

---

## How to Use

1. Download the Excel file
2. Ensure that Power Query and Power Pivot are enabled in Excel
3. Use the slicers to filter the visuals by month and weekday

---

## Dataset

The dataset used for this project comes from Maven Analytics (public learning dataset).

---

## Files in This Repository

- Excel file with data model and dashboard
- Screenshot of the final dashboard
- This README file

---

## About the Project

This project is suitable for students and beginners who want to practise data analysis and dashboard building in Excel. It demonstrates the entire flow from raw data to a clean, interactive dashboard with business insights.
