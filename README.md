# PowerBI Delivery vs Waste Analysis Dashboard (Flink & Edeka)
Power BI dashboard analysing real operational data from Beets &amp; Roots to identify delivery efficiency and product waste patterns across Flink and Edeka. Includes Excel-based data cleaning, Power Query transformations, DAX measures, and interactive visual insights.

##  Project Overview

The dashboard focuses on key business metrics such as:
- **Total Quantity, Total Delivery, and Total Waste**
- **Waste Percentage per Product and per Store**
- **Best and Worst Performing Products**
- **Best and Worst Performing Weekdays**
- **Monthly Delivery vs Waste Comparison**

It provides a complete view of waste distribution patterns, helping identify inefficiencies and improvement opportunities across stores and product lines.

---

##  Key Insights

-  **Best Performing Product:** *Caesar Chicken Wrap* (lowest waste % – 15.44%)  
-  **Worst Performing Product:** *Mexican Wrap* (highest waste % – 75%)  
-  **Highest Waste Location:** *Oudenarder Straße 16* (61.67%)  
-  **Best Performing Weekday:** *Wednesday* (lowest waste %)  
-  **Worst Performing Weekday:** *Saturday* (highest waste and delivery inefficiency)  
-  **Monthly Trend:** Waste percentage spikes notably in *March* and *October*, indicating seasonal or operational inefficiencies.  

---

##  Tools & Technologies Used

| Tool | Purpose |
|------|----------|
| **Microsoft Excel** | Data validation, cleaning, and initial outlier removal |
| **Power BI Desktop** | Data modelling, report design, and KPI visualization |
| **Power Query** | Data transformation and ETL processing |
| **DAX (Data Analysis Expressions)** | Calculations for KPIs such as Total Waste %, Average Delivery, and Product-wise metrics |
| **Excel to Power BI Integration** | Seamless pipeline for dynamic refresh and data modelling |

---

##  Data Processing Workflow

1. **Data Cleaning & Validation in Excel**
   - Removed missing values and invalid quantity entries  
   - Standardised product and location names  
   - Verified delivery vs waste totals

2. **Power Query Transformation**
   - Merged datasets from Flink and Edeka  
   - Filtered irrelevant rows  
   - Created calculated columns for waste % and performance ranking

3. **DAX Calculations**
   - Dynamic KPIs:  
     - `Total Waste % = (Total Waste / Total Delivery) * 100`  
     - `Best/Worst Product by Waste %`  
     - `Weekly & Monthly Waste Averages`
   - Implemented *time intelligence functions* for weekday and monthly analysis

4. **Dashboard Design**
   - Used card visuals for KPIs (Qty, Delivery, Waste, Waste %)  
   - Bar and TreeMap visuals for product comparison  
   - Line chart for delivery vs waste over time  
   - Interactive filters for store, date, product, and market

---

##  Dashboard Pages Overview



### 1 **Delivery vs Waste Analysis (Flink & Edeka)**
- Visualises total quantity, deliveries, waste, and overall waste %  
- Highlights best and worst performing products  
- Store-wise waste % breakdown with conditional colour indicators  
<img width="1268" height="757" alt="image" src="https://github.com/user-attachments/assets/3a00fc55-eb41-4ae7-ac4e-d9199395184b" />

-----------------------------------------------------------------------------------------------------------------------------------

### 2 **Weekday Waste % and Delivery Insights**
- Compares weekday-wise waste and delivery performance  
- Identifies most efficient and least efficient delivery days  
- Highlights product behaviour patterns by weekday
<img width="1268" height="714" alt="image" src="https://github.com/user-attachments/assets/6237007a-33dd-4d75-aa93-2c557ff884ca" />

-----------------------------------------------------------------------------------------------------------------------------------

### 3 **Product Waste and Delivery Insights**
- Trendline analysis showing total deliveries vs total waste over time  
- Multi-select filters for weekday, product, and store  
- Insights into long-term product performance
<img width="1269" height="715" alt="image" src="https://github.com/user-attachments/assets/6f211c5c-7a9d-44e8-baa5-71c31906a8a6" />


---

##  Purpose & Outcome

This project was built as part of my **interview portfolio** to demonstrate:
- My practical knowledge of **Power BI** and **data storytelling**  
- Proficiency in **data cleaning, validation, and analysis**  
- Real-world experience working with **operational supply chain data**  
- Ability to turn business data into actionable insights  

---
## Future Improvements
- Automate data refresh using Power BI Service and scheduled pipelines  
- Integrate external sales/forecasting data for predictive analysis  
- Include cost-per-waste metrics for deeper financial impact tracking 

###  Author
**Anish Sharma**  
 Berlin, Germany  
 MBA&E – Global Procurement

 
- Automate data refresh using Power BI Service and scheduled pipelines  
- Integrate external sales/forecasting data for predictive analysis  
- Include cost-per-waste metrics for deeper financial impact tracking 
