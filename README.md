# 💼 Financial Data Analysis & Expense Tracking System

## 📌 Project Overview
An end-to-end financial data analysis project that analyzes company expenses 
across departments, tracks budget utilization, and forecasts future spending 
using Python and Power BI.

## 🛠️ Tools & Technologies
- **Python** — Pandas, Matplotlib, Seaborn, Statsmodels
- **Excel** — Raw data, Pivot summaries, Budget tracking
- **Power BI** — Interactive dashboard with KPIs and slicers

## 📊 Dataset
- 18 months of company expense data (Jan 2024 – Jun 2025)
- 550+ transactions across 7 departments and 7 expense categories
- Includes vendor, payment mode, approval status

## 🔍 Key Analysis
- Monthly expense trend with MoM growth
- Department-wise spend breakdown
- Category-wise analysis
- Budget vs Actual comparison
- 6-month expense forecasting (Holt-Winters model)

## 💡 Business Insights
- Total company spend: ₹14.54M over 18 months
- Highest spend department: Operations (17.52%)
- IT category has highest budget allocation
- Forecast shows stable expense trend for next 6 months

## 📁 Project Structure
| File | Description |
|---|---|
| `Company_Expense_Data.xlsx` | Raw dataset with 4 sheets |
| `Company_Expense_EDA.ipynb` | Python EDA + Forecasting notebook |
| `Company_Expense_Dashboard.pbix` | Power BI Dashboard |
| `*.png` | Exported charts from Python |

## 📸 Dashboard Preview
![Dashboard](monthly_trend.png)
