# 👥 HR Dashboard — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

A fully interactive **Human Resources Executive Dashboard** built in Power BI, designed to give HR teams and leadership a comprehensive view of workforce data across headcount, hiring, terminations, demographics, and location.

---

## 📊 Dashboard Pages

### 1. HR | Executive Summary
High-level KPIs and visual breakdowns including:
- **Current Headcount** with period-over-period comparison
- **HQ vs Remote** workforce split
- **Location Summary** — States and Cities breakdown with map
- **Gender & Age Summary** — donut chart + age group bar chart
- **Hires & Terms in Current Period** with evolution trend
- **Headcount by Department & Job Title**
- **Headcount by Race**
- **Headcount by Gender & Age Mix** matrix

### 2. HR | Employee Records
Detailed employee-level data table for drill-down analysis.

---

## 🗂️ Dataset Columns

| Column | Description |
|---|---|
| `id` | Unique employee ID |
| `first_name` / `last_name` | Employee name |
| `birthdate` | Date of birth |
| `gender` | Male / Female / Non-Conforming |
| `race` | Racial/ethnic background |
| `department` | Department name |
| `jobtitle` | Job title |
| `location` | Headquarters or Remote |
| `hire_date` | Date of hire |
| `termdate` | Termination date (if applicable) |
| `location_city` | City |
| `location_state` | State |

> ⚠️ **Note:** This report uses a synthetic sample dataset. No real employee data is included.

---

## ✨ Key Features

- 📅 **Year slicer** — filter entire dashboard by year
- 🔗 **Cross-filtering** — click any visual to filter all others
- 🧭 **Navigation panel** — switch pages via sidebar icons
- 📐 **DAX measures** — custom calculations for headcount, hires, terms, period comparisons
- 🗺️ **Map visual** — geographic distribution of workforce

---

## 🛠️ Tools Used

- **Power BI Desktop**
- **DAX** (Data Analysis Expressions)
- **Power Query (M language)** for data transformation

---

## 🚀 How to Use

1. Clone or download this repository
2. Open `HR_Dashboard_in_Power_BI_final.pbix` in **Power BI Desktop**
3. If prompted, load the included sample dataset (`HR_Sample_Data.xlsx`)
4. Interact with the dashboard using slicers and filters

---

## 📁 Files

```
powerbi-projects/
│
├── HR_Dashboard_in_Power_BI_final.pbix   # Main Power BI report
├── HR_Sample_Data.xlsx                   # Sample dataset (synthetic)
└── README.md                             # This file
```

---

## 👤 Author

**Acnalroj**  
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Acnalroj)
