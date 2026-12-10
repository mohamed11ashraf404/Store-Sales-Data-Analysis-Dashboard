# 🛍️ Retail Store Sales & Customer Behavior Analysis Dashboard (Excel)

**Author:** Mohamed Ashraf  
**Role:** Data Analyst  
**Tools:** Microsoft Excel (Pivot Tables, Slicers, Data Cleaning, Interactive Charts)

---

## 📌 Project Overview
A comprehensive retail sales analysis of **31,047 customer orders** across multiple e-commerce channels and Indian states. This project transforms raw transactional logs into an interactive executive report to uncover top-performing demographics, sales channels, seasonal trends, and regional revenue drivers.

---

## 🧹 Data Processing & Feature Engineering
* **Standardization & Cleaning:** Validated order statuses, standardized categorical labels (`Gender`, `Category`, `Channel`), and formatted transactional dates and currencies (`INR`).
* **Derived Dimensions:** Engineered **`Month`** and **`Age Group`** (`Teenager`, `Adult`, `Senior`) columns from raw date and age fields to enable multi-dimensional Pivot Table slicing.

---

## 📊 Key Analytical Findings
* **Gender Purchasing Power:** **Women** generated **₹13,562,773** in total sales compared to **₹7,613,604** from **Men** (accounting for ~64% of total revenue).
* **Demographic Sweet Spot:** **Adult women** represent the single largest customer segment, driving **34.6%** of total order volume, followed by Adult men at **15.5%**.
* **Top Sales Channels:** **Amazon** leads order volume at **35.5%**, followed by **Flipkart** (**21.6%**) and **Myntra**.
* **Top Performing States:** **Maharashtra** (`₹2,990,221`), **Karnataka** (`₹2,646,358`), and **Uttar Pradesh** (`₹2,104,659`) are the top three revenue-generating states.
* **Order Fulfillment Health:** Out of 31,047 total orders, **28,641** were successfully delivered (**92.3%** fulfillment rate), alongside **844** cancellations and **517** refunds.

---

## 📂 Repository Contents
* **`Store Data Analysis.xlsx`**: Complete analytical workbook featuring the cleaned dataset (`Data`), Pivot Table breakdowns (`Sales Vs Orders`, `Men Vs Women`, `Order Status`, `Orders - Top States`, `Age n Gender`, `Channels`), and the executive visual dashboard (`Report`).
* **`Raw Data.xlsx`**: Original transactional dataset prior to cleaning and feature extraction.
