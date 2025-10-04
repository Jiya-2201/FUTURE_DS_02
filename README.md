# FUTURE_DS_02 - Marketing Campaign Analysis Dashboard

## 📖 Project Overview
This is **Task 2** of my internship at **Future Interns**, where I analyzed a simulated social media advertising dataset to understand campaign performance.  
The goal was to:
- Analyze campaign performance metrics.
- Build an interactive dashboard in Power BI to answer:
  - How well did the ad campaign perform?
  - Which ads had the highest engagement?
  - What was the ROI?
  - What can be improved for the next campaign?

---

## 🛠 Tools Used
- **Python** (pandas) — Data cleaning and transformation  
- **Power BI** — Data visualization and dashboard creation  
- **Git & GitHub** — Version control and portfolio hosting  
- **VS Code** — Development environment

---

## 📂 Folder Structure
FUTURE_DS_02/
│
├── data/
│ ├── raw/
│ │ └── Advertising_Data.csv
│ ├── processed/
│ │ ├── Advertising_Data_Cleaned.csv
│ │ └── Advertising_Data_Long.csv
│
├── notebooks/
│ └── 03_analysis.ipynb
│
├── .gitignore
├── README.md

yaml
Copy code

---

## 📊 Dashboard Highlights
The Power BI dashboard includes:
- **KPI Cards** — Total Spend, Total Revenue, Average ROI, Sales per Spend
- **Bar Chart** — Average Spend per Channel
- **Bar Chart** — Channel Efficiency
- **Scatter Chart** — ROI vs Total Spend
- **Interactive Filters/Slicers** — By channel and metrics

<img width="1315" height="743" alt="Screenshot 2025-10-04 132427" src="https://github.com/user-attachments/assets/d3f8c322-ab69-408b-a6fc-119bb221d20e" />
  

---

## 💡 Key Insights from the Dashboard
- **Top-performing channels:** Affiliate Marketing, Billboards, Social Media  
- **Average ROI across campaigns:** ~2266.28%  
- **Average Sales per $1 spent:** ~2.37  
- Channels with higher spend are not always the most efficient.  
- Insights help businesses optimize marketing budgets for better ROI.

---

## 🚀 How to Run
1. Clone the repository:
```bash
git clone https://github.com/<your-username>/FUTURE_DS_02.git
Install dependencies:

bash
Copy code
pip install pandas
Run the Jupyter Notebook:

bash
Copy code
notebooks/03_analysis.ipynb
Open Advertising_Data_Long.csv in Power BI to build/view the dashboard.

📌 Repository Contents
Data cleaning notebook: notebooks/03_analysis.ipynb

Raw dataset: data/raw/Advertising_Data.csv

Processed datasets:

Advertising_Data_Cleaned.csv

Advertising_Data_Long.csv

Power BI dashboard file: (if available, .pbix file)

README.md — Project details and documentation
