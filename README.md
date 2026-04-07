# 📊 Sales & Profit Analytics Dashboard (Tableau)

## 📌 Project Overview

This project presents an **interactive Tableau dashboard** built to analyze **sales performance, profitability, and customer insights**.

It enables data-driven decision-making by exploring:

* Revenue trends over time
* Profitability across categories
* Customer distribution
* Impact of discounts on profit

---

## 🛠️ Tools Used

* **Tableau** → Dashboard creation & visualization
* **Excel / CSV** → Data source
* **Calculated Fields** → KPI calculations

---

## 📈 Dashboards

### 🟦 1. Sales Summary Dashboard

Provides a high-level overview of sales performance.

#### Key Metrics:

* 📦 Total Orders: **3,122**
* 💰 Total Revenue: **~1.57M**
* 📊 Average Order Value (AOV): **~503**
* 📉 Total Quantity: **12,476**

#### Visualizations:

* Revenue by Category
* Product Revenue Comparison
* Revenue vs Running Total
* Sales by State (Map)

![Sales Dashboard](images/dashboard2.png)

---

### 🟩 2. Profit & Customer Insights Dashboard

Focuses on profitability and customer behavior.

#### Key Metrics:

* 💵 Total Profit: **~175K**
* 📊 Profit Margin: **~11%**
* 👥 Total Customers: **3,122**

#### Visualizations:

* Profit Over Time
* Profit vs Discount (Scatter Plot 🔥)
* Profit by Category
* Orders by Gender
* Quantity by Category

![Profit Dashboard](images/dashboard1.png)

---

## 🔥 Key Insights

### 📊 Business Insights

* 🟦 **Electronics** is the top-performing category (~639K revenue)
* 🟩 **Home Appliances** follows (~470K revenue)
* 👕 **Clothing** generates the lowest revenue (~235K)

---

### 📈 Profitability Insights

* High **discounts reduce profit significantly**
* Some transactions show **negative profit at higher discount levels**
* High sales volume does not always mean high profitability

---

### 👥 Customer Insights

* 👨‍🦱 Male Customers: **51.5%**
* 👩 Female Customers: **48.5%**

➡️ Customer base is **well balanced across genders**

---

### 📉 Trend Insights

* Revenue shows a **steady upward trend over time**
* Sales spikes indicate **seasonal demand or promotional periods**

---

### ⚠️ Key Observations

* Discount strategy directly impacts profitability
* Some categories sell more but earn less
* Opportunity to optimize pricing and promotions

---

## 💡 Recommendations

* Reduce excessive discounting on low-margin products
* Focus on high-performing categories like Electronics
* Optimize pricing strategies to improve profit margins
* Leverage seasonal trends for targeted promotions

---

## 📊 Key Calculations

**Profit Margin %**

```
Profit / Revenue
```

**Average Order Value (AOV)**

```
Revenue / Total Orders
```

**Running Total Revenue**

```
RUNNING_SUM(SUM(Revenue))
```

---

## 🎛️ Filters & Interactivity

The dashboard includes dynamic filters:

* Date range
* Category
* State
* Product
* Discount range

---

## 🧠 Skills Demonstrated

* Data Visualization (Tableau)
* Dashboard Design (UX/UI)
* Data Analysis & Business Insights
* KPI Development using Calculated Fields

---

## 📁 Project Structure

```
sales-profit-dashboard/
│── README.md
│── dashboard.twbx
│── dataset.csv
│── images/
│    ├── dashboard1.png
│    └── dashboard2.png
```

---

## 👩‍💻 Author

**Nouran Yasser Mohammed**
Data Analyst | Computer Science Student

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!

