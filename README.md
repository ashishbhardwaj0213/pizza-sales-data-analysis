# 🍕 Pizza Sales Analysis | Python & Power BI

## 📌 Project Overview
This project analyzes pizza sales data using **Python (EDA & feature engineering)** and **Power BI (interactive dashboard)**.  
The objective is to understand sales performance, customer ordering behavior, revenue trends, and product popularity across time, categories, and sizes.

---

## 🧰 Tools & Technologies
- **Python** (Pandas, Matplotlib)
- **Power BI**
- **Jupyter Notebook**
- **SQLAlchemy**
- **Excel Dataset**

---

## 📂 Dataset Description
The dataset contains **48,620 pizza sales records** with the following information:

- Pizza ID
- Order ID
- Pizza Name & Category
- Pizza Size
- Quantity
- Order Date & Time
- Unit Price
- Total Price
- Ingredients

---

## 🐍 Python: Data Cleaning & Feature Engineering

### 1️⃣ Data Loading & Inspection
- Loaded Excel dataset using Pandas
- Reviewed dataset structure, data types, and memory usage
- Generated descriptive statistics for numerical columns

---

### 2️⃣ Date & Time Processing
- Converted `order_time` to datetime format
- Extracted **hour** from order time
- Extracted **year** and **month** from order date
- Created **day of week** feature

---

### 3️⃣ Feature Engineering
New calculated columns were created:
- **Order Total** (total price per order)
- **Revenue** = quantity × unit price
- **Daily Sales** (total revenue per day)
- **Month Name** mapping from month number

---

### 4️⃣ Revenue & Sales Analysis
Using Pandas groupby operations, the following analyses were performed:

- Revenue by pizza category
- Revenue by pizza size
- Top 10 pizzas by revenue
- Top 10 pizzas by quantity sold
- Monthly revenue trend
- Hourly revenue (peak ordering hours)
- Revenue by day of week
- Average order value by weekday
- Daily revenue trend
- Yearly revenue

---

### 5️⃣ Data Visualization (Matplotlib)
The following plots were created:
- Pie chart: Revenue by pizza category
- Bar charts:  
  - Revenue by pizza size  
  - Revenue by day of week  
  - Revenue by hour  
- Line chart: Monthly revenue trend
- Scatter plot: Daily revenue distribution

---

## 🗄 Data Export
- Final processed dataset was written to **MySQL** using SQLAlchemy
- Verified table creation by reading data back from database

---

## 📊 Power BI Dashboard

An interactive Power BI dashboard was built on top of the cleaned dataset.

### Dashboard KPIs
- **Total Revenue**
- **Total Orders**
- **Average Order Value**
- **Average Monthly Revenue**
- **Total Quantity Sold**

### Dashboard Visuals
- Revenue by month
- Revenue by pizza category
- Revenue by pizza size
- Revenue by day of week
- Top 10 pizzas by revenue
- Footfall by order time
- Month and weekday slicers for filtering

📸 **Dashboard Preview:**  
![Pizza Sales Dashboard](Pizza%20sales%20dashboard.jpg)

---

## 📁 Project Structure
Pizza-Sales-Analysis
│   
├── pizza_sales.ipynb
├── pizza_sales.xlsx
├── Pizza sales dashboard.jpg
├── README.md
