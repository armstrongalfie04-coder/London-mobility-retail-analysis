# London Retail Activity & Mobility Analysis

**Author:** Alfie Armstrong  
**Project Type:** End-to-End Data Analytics (Python, SQL, Power BI)  

---

## Overview

This project analyses retail activity across London boroughs using real-world mobility and population datasets.  
The goal is to explore how retail activity changed over time, identify which boroughs were most affected, and see if population density influenced retail performance.

---

## Datasets

1. **Google Mobility Data** – CSV from London Datastore  
2. **Population & Density Data** – CSV from London Datastore  

All raw data is in the `data/raw/` folder. Cleaned and analysed CSVs are in `data/analysis outputs/`.

---

## Workflow

1. **Data Cleaning (Python / Pandas)**  
   - Standardized column names  
   - Handled missing values  
   - Extracted year from date for joins  

2. **Database Integration (SQLite)**  
   - Loaded cleaned CSVs into a SQLite database  
   - Performed JOINs to combine mobility and population data  
   - Created views for easier analysis

3. **Analysis & Outputs**  
   - Calculated average retail change per borough  
   - Explored population density vs retail impact  
   - Created time trend analysis of London retail activity  

4. **Visualization (Power BI)**  
   - Line chart: London retail trends over time  
   - Bar chart: Average retail change by borough  
   - Scatter plot: Population density vs retail change  

---

## Key Insights

- Retail activity dropped significantly during periods of high restrictions.  
- Certain boroughs (e.g., [example]) were disproportionately affected.  
- Population density shows a [weak/strong/no] correlation with retail decline.  

---

## Files & Folder Structure


london-mobility-retail-analysis/
├── data/
│ ├── raw/ # Raw datasets
│ └── analysis_outputs/ # Cleaned & analysed CSVs
├── notebooks/ # Python notebooks
├── pbix/ # Power BI dashboard
└── README.md


---

## How to Run

1. Open the Jupyter notebooks to reproduce data cleaning and analysis.  
2. Open the PBIX file in Power BI to interact with the dashboard.  
3. Use CSVs in `data/analysis_outputs/` for further analysis or replication.  

---

## Screenshots

**Line chart – London Retail Activity Over Time**  
![line_chart](screenshots/line_chart.png)  

**Bar chart – Average Retail Change by Borough**  
![bar_chart](screenshots/bar_chart.png)  

**Scatter plot – Population Density vs Retail Change**  
![scatter_plot](screenshots/scatter_plot.png)

