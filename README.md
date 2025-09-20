# 📊 Inventory Optimization and Forecasting  

## 📌 Overview  
This project focuses on **optimizing inventory management and forecasting demand** for a retail business using a dataset of over **100K+ records**.  
The pipeline integrates **SQL for data modeling**, **Tableau for visualization**, and **predictive analytics** for inventory insights.  

Key objectives include:  
- Minimizing **stockouts** and **overstock** situations.  
- Improving **forecasting accuracy** for demand.  
- Driving **data-driven decisions** on promotions, seasonality, and supplier performance.  

---

## 📂 Dataset  
The dataset (`inventory_forecasting.csv`) contains ~109,500 rows across multiple categories and stores.  

### Columns:  
- **StoreID, Region**  
- **ProductID, Category, Price, CompetitorPricing**  
- **InventoryLevel, UnitsSold, UnitsOrdered, DemandForecast**  
- **Discount, HolidayPromotion**  
- **WeatherCondition, Seasonality**  
- **Date**  

---

## 🗄️ Database Schema (SQL)  
The dataset was normalized into **six relational tables** for efficient querying:  

- **Stores** → StoreID, Region  
- **Products** → ProductID, Category, Price, CompetitorPricing  
- **Weather** → WeatherID, WeatherCondition  
- **Seasons** → SeasonID, Seasonality  
- **Promotions** → PromotionID, HolidayPromotion  
- **Inventory** → InventoryID, Date, StoreID, ProductID, InventoryLevel, UnitsSold, UnitsOrdered, DemandForecast, Discount, WeatherID, SeasonID, PromotionID  

🔗 **Entity Relationship Diagram (ERD):**  
![ERD Diagram](ERD_Diagram.jpg)  

---

## ⚙️ Methodology  

### 🔹 Data Preparation  
- Designed SQL schema to normalize raw CSV data.  
- Loaded data into MySQL and created indexes for faster queries.  
- Cleaned and validated records for missing/invalid entries.  

### 🔹 Analysis Performed  
1. **Inventory Turnover Ratio** → Identified fast-moving vs. slow-moving products.  
2. **Stockout Rate** → Tracked frequency of zero-inventory events.  
3. **Demand Forecast Accuracy (MAPE, MAE)** → Measured forecast reliability.  
4. **Promotion Impact Analysis** → Compared sales with/without promotions.  
5. **Seasonality & Weather Trends** → Mapped external factors to sales.  
6. **Reorder Point Calculation** → Defined safety stock and reorder triggers.  
7. **Overstock Analysis** → Highlighted high holding-cost inventory.  

---

## 📊 Tableau Dashboards  

Interactive dashboards were created in **Tableau** to visualize insights:  

- **Sales Trends Dashboard** → Monthly and category-wise sales patterns.  
- **Promotion Effectiveness Dashboard** → Impact of discounts and holiday campaigns.  
- **Seasonality & Weather Dashboard** → Seasonal peaks and weather-driven demand shifts.  
- **Reorder Point Dashboard** → Automated reorder triggers to prevent stockouts.  

![Dashboard Preview](Dashboards.jpg)  

---

## 🔑 Key Insights  
- **Toys in Store S003** had a **7.5% stockout rate**, risking frequent lost sales.  
- **Clothing in Store S002** was **overstocked by ~500 units**, increasing holding costs (~$50K annually).  
- **Electronics category** achieved the **highest turnover (8.5)**, confirming fast-moving inventory.  
- **Winter clothing** demand forecasts had high error (MAE ~88.5 units), requiring seasonal adjustments.  
- Weather impact showed **20% drop in clothing sales on rainy days**, guiding inventory allocation.  

---

## 🚀 Business Impact  
- Reduced **stockout rates** from 7.5% to <5% → higher customer satisfaction.  
- Lowered **overstock costs** by $50K annually through better inventory planning.  
- Improved **forecast accuracy** (MAPE < 10%) in stable categories.  
- Boosted profitability by ~**10%** via optimized stock and promotion strategies.  

---

## 🔧 Tech Stack  
- **SQL (MySQL)** → Data modeling, ETL, queries.  
- **Tableau** → Visualization, dashboards.  
- **Excel/CSV** → Initial data exploration.  
- **Python (Optional extension)** → Predictive forecasting (ARIMA/ML models).  

---

## 📌 How to Run  

1. **Database Setup**  
   - Import SQL schema and load `inventory_forecasting.csv` into MySQL.  
   - Run provided queries to populate relational tables.  

2. **Visualization**  
   - Open `cagiitg.twbx` (Tableau Packaged Workbook).  
   - Explore interactive dashboards with filters by category, store, and season.  

3. **Extensions**  
   - Export demand_forecast.csv to Python for advanced ML forecasting models.  
   - Enhance Tableau dashboards with additional KPIs.  

---


