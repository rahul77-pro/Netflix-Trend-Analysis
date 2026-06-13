# 📊 Netflix Data Analytics Project

> End-to-end data analytics pipeline — from raw dataset to interactive Power BI dashboard, written report, and Gamma presentation.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-MySQL-336791?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📌 Overview

This project demonstrates a complete data analytics workflow applied to the **Netflix Titles Dataset** (8,800+ movies and TV shows). The goal was to explore, clean, and analyze the data using industry-standard tools — then communicate findings through a Power BI dashboard, a written project report, and a Gamma-powered presentation.

The project covers every stage of a real-world analytics pipeline:

- Loading and exploring raw data in **Python**
- Cleaning and restructuring in **Excel** and **Python**
- Querying with **SQL** across relational databases
- Visualizing in **Power BI Desktop**
- Reporting in **Microsoft Word**
- Presenting with **Gamma**

---

## 📁 Dataset

| Attribute       | Detail                                      |
|----------------|----------------------------------------------|
| **Source**      | [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) |
| **File**        | `netflix_titles.csv`                         |
| **Records**     | ~8,800 titles                                |
| **Columns**     | show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description |
| **Content**     | Movies and TV Shows available on Netflix     |

---

## 🛠️ Tools & Technologies

| Category        | Tools Used                                              |
|----------------|----------------------------------------------------------|
| **Language**    | Python 3.10+                                             |
| **Libraries**   | pandas, numpy, matplotlib, seaborn, sqlalchemy, psycopg2 |
| **Database**    | PostgreSQL / MySQL / SQL Server                          |
| **BI Tool**     | Microsoft Power BI Desktop                              |
| **Reporting**   | Microsoft Word (python-docx)                            |
| **Presentation**| Gamma (AI-powered slides)                               |
| **Environment** | Jupyter Notebook / VS Code                              |

---

## 🔄 Project Steps

### Step 1 — Load Dataset in Python
```python
import pandas as pd

df = pd.read_csv('netflix_titles.csv')
print(df.shape)        # (8807, 12)
print(df.dtypes)
print(df.head())
```

### Step 2 — Exploratory Data Analysis (EDA)
- Checked shape, data types, null counts, and unique value distributions
- Visualized content type split (Movies vs TV Shows)
- Plotted top countries, ratings, and genre categories
- Analyzed content additions by year using time-series charts

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Content type distribution
df['type'].value_counts().plot(kind='bar', color=['#E50914','#B20710'])
plt.title('Movies vs TV Shows')
plt.show()

# Top 10 countries
df['country'].value_counts().head(10).plot(kind='barh')
plt.title('Top 10 Content-Producing Countries')
plt.show()
```

### Step 3 — Data Cleaning
- Replaced missing values with `NaN` / `NULL` markers
- Parsed `date_added` from text to datetime format
- Split multi-value columns (`cast`, `country`, `director`, `listed_in`) into separate normalized columns
- Removed leading/trailing whitespace using `str.strip()`
- Standardized `duration` column (separated minutes vs seasons)

```python
df['date_added'] = pd.to_datetime(df['date_added'].str.strip(), errors='coerce')
df.fillna('Unknown', inplace=True)

# Split listed_in into separate columns
df[['genre_1','genre_2','genre_3']] = df['listed_in'].str.split(',', n=2, expand=True)
```

### Step 4 — SQL Queries (PostgreSQL / MySQL / SQL Server)
Loaded the cleaned dataset into a relational database and ran analytical queries:

```sql
-- Total titles by type
SELECT type, COUNT(*) AS total
FROM netflix_titles
GROUP BY type
ORDER BY total DESC;

-- Top 10 countries by content count
SELECT country, COUNT(*) AS total
FROM countries_released
GROUP BY country
ORDER BY total DESC
LIMIT 10;

-- Most common rating
SELECT rating, COUNT(*) AS count
FROM netflix_titles
GROUP BY rating
ORDER BY count DESC;

-- Content added per year
SELECT YEAR(date_added) AS year_added, COUNT(*) AS titles_added
FROM netflix_titles
WHERE date_added IS NOT NULL
GROUP BY year_added
ORDER BY year_added;

-- Top genres
SELECT category, COUNT(*) AS count
FROM netflix_listed_in
GROUP BY category
ORDER BY count DESC
LIMIT 10;
```

Normalized tables were created using `UNION` queries to convert wide-format columns into clean two-column dimension tables:

```sql
CREATE TABLE netflix_cast AS (
  SELECT show_id, cast_1 AS cast FROM cast_table UNION
  SELECT show_id, cast_2 AS cast FROM cast_table UNION
  -- ... through cast_50
  SELECT show_id, cast_50 AS cast FROM cast_table
) a WHERE cast IS NOT NULL;
```

### Step 5 — Power BI Dashboard
Connected Power BI Desktop to MySQL (`localhost → netflix_data`) and built a **Star Schema** data model:

- `netflix_titles` (Fact Table) linked via `show_id` to:
  - `netflix_cast`
  - `netflix_directors`
  - `countries_released`
  - `netflix_listed_in`

**Dashboard — Page 1 (Main Overview):**
| Visual | Type | Insight |
|--------|------|---------|
| Shows Added by Date | Area Chart | Peak content additions: 2019–2020 |
| Shows by Rating | Bar Chart | TV-MA dominates (~3,200 titles) |
| Top 10 Genres | Horizontal Bar | International Movies leads at 2.8K |
| Countries Available | Filled Map | 83+ countries represented |

**Dashboard — Page 2 (Single Title View):**
- Drillthrough page — select any title to see full details
- Displays: Rating · Release Year · Description · Director · Cast · Genre · Country Map

### Step 6 — Report (Microsoft Word)
A full written project report was generated covering:
- Dataset overview with actual Excel screenshots
- Step-by-step methodology with SQL code blocks
- Dashboard visual descriptions with figure captions
- Key findings and project conclusion

### Step 7 — Presentation (Gamma)
A recruiter-friendly slide deck was created using **Gamma**, covering:
- Project overview and motivation
- Data pipeline flow diagram
- Key dashboard screenshots
- Findings and business insights
- Tools & skills summary

---

## 📈 Dashboard Preview

### Page 1 — Main Overview
![Dashboard Page 1](screenshots/dashboard_page1.png)

> Area chart · Rating bar chart · Top 10 Genres · World Map

### Page 2 — Single Title View
![Dashboard Page 2](screenshots/dashboard_page2.png)

> Drillthrough detail view — showing title description, director, cast, genre, and country map

---

## 🔍 Key Findings

| Insight | Value |
|--------|-------|
| Total Titles | 8,807 |
| Movies | 6,131 (69%) |
| TV Shows | 2,676 (31%) |
| Peak Year | 2019 — most titles added |
| Top Rating | TV-MA — ~3,205 titles (36%) |
| Top Genre | International Movies — 2.8K titles |
| Countries | 83+ countries represented |
| Oldest Title | Content dating back to 1925 |

---

## 📂 Project Structure

```
netflix-data-analytics/
│
├── data/
│   ├── netflix_titles.csv          # Raw Kaggle dataset
│   ├── Cast.csv                    # Normalized cast dimension
│   ├── Directors.csv               # Normalized directors dimension
│   ├── Countries.csv               # Normalized countries dimension
│   └── Description.csv             # Show descriptions
│
├── notebooks/
│   ├── 01_data_loading.ipynb       # Load & initial inspection
│   ├── 02_eda.ipynb                # Exploratory data analysis
│   └── 03_data_cleaning.ipynb      # Cleaning & normalization
│
├── sql/
│   ├── create_tables.sql           # Schema & table creation
│   ├── union_queries.sql           # Normalization UNION queries
│   └── analysis_queries.sql        # Analytical SQL queries
│
├── powerbi/
│   ├── Netflix_Dashboard.pbix      # Final Power BI dashboard file
│   └── Netflix_Dashboard_v1.pbix   # Working version
│
├── report/
│   └── Netflix_PowerBI_Project_Report.docx
│
├── screenshots/
│   ├── dashboard_page1.png
│   ├── dashboard_page2.png
│   ├── excel_main_data.png
│   ├── excel_cast_sheet.png
│   ├── excel_directors_sheet.png
│   └── excel_countries_sheet.png
│
├── README.md
└── requirements.txt
```

---

## ▶️ How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/netflix-data-analytics.git
cd netflix-data-analytics
```

### 2. Install Python Dependencies
```bash
pip install -r requirements.txt
```

**requirements.txt**
```
pandas
numpy
matplotlib
seaborn
sqlalchemy
psycopg2-binary
python-docx
jupyter
```

### 3. Run the Notebooks
```bash
jupyter notebook
```
Open and run in order:
1. `notebooks/01_data_loading.ipynb`
2. `notebooks/02_eda.ipynb`
3. `notebooks/03_data_cleaning.ipynb`

### 4. Set Up the Database
```bash
# PostgreSQL example
psql -U postgres -c "CREATE DATABASE netflix_data;"
psql -U postgres -d netflix_data -f sql/create_tables.sql
psql -U postgres -d netflix_data -f sql/union_queries.sql
```

### 5. Open Power BI Dashboard
- Open `powerbi/Netflix_Dashboard.pbix` in **Power BI Desktop**
- Update the MySQL connection to point to your local database:
  - Server: `localhost`
  - Database: `netflix_data`
- Click **Refresh** to reload all visuals

---

## 👤 Author

**Rahul**
MS Information Systems — Texas Tech University, Rawls College of Business

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?logo=github&logoColor=white)](https://github.com/your-username)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

*Dataset sourced from [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows) — Netflix Movies and TV Shows by Shivam Bansal.*
