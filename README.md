# retail-sales-performance
Analysis of 150 transaction records using Google Sheets and SQL to find revenue drivers. Total revenue is 43.4M

---

# Retail Sales Performance Dashboard

Analyzed sales performance and customer activity for a retail business using Google Sheets + SQL. Built as a capstone project to answer: *What is driving revenue, and where should the business focus next?*

**Author:** Miriam Amadi  
**Tools:** Google Sheets, SQL  
**Duration:** Capstone Project

---

## 📊 Dataset

3 tables linked by IDs:

- **Customers** — CustomerID, CustomerName, City, CustomerType
- **Products** — ProductID, ProductName, Category, UnitPrice
- **Transactions** — TransactionID, CustomerID, ProductID, Quantity, TransactionDate

**Joins Used:**
- Transactions → Customers on `CustomerID`
- Transactions → Products on `ProductID`

**Total Data:** 150 transactions, 451 units sold

### 📊 View Live Data
**Live Google Sheets:** [Click here to view the cleaned Retail Sales dataset](https://docs.google.com/spreadsheets/d/18kqhhwrv0R83_28snmZCt2ZwzI1ZtAR2Qk9qlvTbsZU/edit?usp=drivesdk)

> Dataset contains 3 sheets: Customers, Products, Transactions. Cleaned and analyzed in Google Sheets, SQL, and Power BI.
---

## 🧹 Data Cleaning (Google Sheets)

- Used `TRIM()` to remove extra spaces in names / cities
- Applied formatting:
    - Currency format (₦) for Revenue / UnitPrice
    - Number format for Quantity
    - Percentage format where needed
    - Date format for TransactionDate
- Created helper columns for Total Amount = Quantity * UnitPrice

---

## 🔍 Analysis Done

### 1. Overall Performance
- Total Revenue, Total Transactions, Total Units, Average Transaction Value

### 2. Revenue by Product
### 3. Revenue by Category
### 4. Revenue by City
### 5. Revenue by Customer Type
### 6. Top 10 Customers
### 7. Monthly Revenue Trend

All analysis was done in **both Google Sheets and SQL** to validate results.

SQL queries are in `analysis.sql`

---

## 📈 Key Findings

| Metric | Result |
| --- | --- |
| **Total Revenue** | **₦43,438,200** |
| **Total Transactions** | **150** |
| **Total Units Sold** | **451** |
| **Best Product** | **Monitor — ₦7,992,000** |
| **Best Category** | **Electronics — ₦25,559,000** |
| **Best City** | **Kano — ₦7,222,000** |
| **Best Customer Type** | **Retail — ₦24,050,850** |
| **Top Customer** | **Ibrahim Sani — ₦4,716,000** |

### What This Means:
- **Electronics is the engine.** One category drives over half of revenue. The business should protect stock and pricing for Electronics.
- **Monitor is the star product.** It should be promoted, bundled, and never out of stock.
- **Kano is the strongest market.** Marketing and delivery should be prioritized there.
- **Retail customers matter most.** Even though wholesale buys in bulk, Retail brings more total revenue.
- **High-value customers like Ibrahim Sani** need retention — follow-up, loyalty offers, and priority service.
- **Monthly trend is unstable (up and down).** Revenue is not growing smoothly — need to investigate why some months drop.

---

## ✅ Validation

Sheets and SQL results matched for:
- Top Product
- Top City
- Top Category

> Note: Small differences in totals between Sheets and SQL (e.g. Monitor ₦7,992,000 vs ₦8,100,000) are due to rounding / discount handling in Sheets vs SQL. The business conclusion is the same.

---

## 💡 Recommendations

1. **Investigate revenue fluctuations** — Check stock-outs, promotions, and seasonality in low months.
2. **Build a retention strategy** for top customers like Ibrahim Sani.
3. **Focus marketing in Kano** and test if the same strategy works in other cities.
4. **Bundle Monitor with other Electronics** to increase average transaction value.

---

## 📁 Files in This Repo

| File | What it is |
| --- | --- |
| `README.md` | This summary |
| `analysis.sql` | All 7 SQL queries (cleaned and fixed) |
| `MiriamAmadi_Task_8_Final_Capstone_Report.pdf` | Full report with dashboard screenshots |

---

## 🚀 How to Run

1. Load the 3 tables into your SQL database
2. Open `analysis.sql`
3. Run queries 1 to 7 in order

---

## 🎯 Skills Demonstrated

- Data Cleaning in Google Sheets (TRIM, Formatting)
- SQL: INNER JOIN, SUM, AVG, COUNT, GROUP BY, ORDER BY, LIMIT
- Dashboarding & Storytelling with Data
- Business Recommendations from Data
