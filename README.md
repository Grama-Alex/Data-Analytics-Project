# Data Analytics Portfolio Project

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau%20Public-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![R](https://img.shields.io/badge/RStudio-276DC3?style=for-the-badge&logo=r&logoColor=white)

> **Project Status:** Originally built in **December 2024** | **Documentation Revamp:** Updated to clearly document business objectives, analytical insights, impact, and retrospective takeaways.

A hands-on Data Analytics portfolio demonstrating the end-to-end analytical workflow — from **data cleaning and transformation** in Excel, MySQL, and R to **CSV export pipelines, statistical testing, and interactive dashboards** in Excel and Tableau Public.

---

## Table of Contents

- [Portfolio Overview](#portfolio-overview)
- [1. Car Sales Interactive Dashboard (Excel)](#1-car-sales-interactive-dashboard-excel)
- [2. Global Shark Attacks (MySQL to Tableau)](#2-global-shark-attacks-mysql-to-tableau)
- [3. Video Game Sales Analysis (R)](#3-video-game-sales-analysis-r)
- [Repository Files and External Resources](#repository-files-and-external-resources)
- [Retrospective and Engineering Takeaways](#retrospective-and-engineering-takeaways)

---

## Portfolio Overview

| # | Project | Tools | Objective | Primary Deliverable |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Car Sales Dashboard** | Excel (Lookups, Nested `IF`, Pivot Tables, Slicers) | Understand brand demand, vehicle condition tiers, transmission mix, and monthly sales trends | [Excel Dashboard](./Excel%20Dashboard.png) & [Drive Files](https://drive.google.com/drive/folders/1_6Mq3ApDWzaHQvygdVvlPebiaj-6l71a) |
| **2** | **Shark Attacks Cleaning & EDA** | MySQL (CTEs, Window Functions, `REGEXP`, `CASE`) | Clean messy historical incident records and extract risk patterns ready for BI export | [Cleaning SQL](./Shark%20Attacks%20-%20Data%20Cleaning.sql) & [Exploration SQL](./Shark%20Attacks%20-%20Data%20Exploration.sql) |
| **3** | **Shark Attacks Visual Dashboard** | Tableau Public (CSV pipeline from MySQL) | Visualize geographic hotspots, species risk, injury patterns, and peak danger hours | [Live Tableau Dashboard](https://public.tableau.com/app/profile/alex.stefan.grama/viz/SharkAttacksAnalysis_17331584084850/Dashboard1) |
| **4** | **Video Game Sales 2024** | R (`dplyr`, `tidyr`, `ggplot2`, Hypothesis Tests) | Analyze top titles, console specialization, regional gaps, and validate them statistically | [R Script](./Video%20Games%20Charts%202024.R) & 4 Visual Charts |

```mermaid
flowchart LR
    A["Excel<br/>Vehicle Sales<br/>Cleaning, Pivots & Slicers"]
    B["MySQL<br/>Shark Attacks<br/>Cleaning & EDA"] -->|"CSV Export"| C["Tableau Public<br/>Interactive Risk<br/>Dashboard"]
    D["R / RStudio<br/>VGChartz 2024<br/>EDA & Hypothesis Tests"] -->|"CSV Export"| E["5 Processed<br/>CSV Outputs"]
```

---

## 1. Car Sales Interactive Dashboard (Excel)

**Dataset:** [Vehicle Sales Data (Kaggle)](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data) | **Workbook Files:** [Google Drive Folder](https://drive.google.com/drive/folders/1_6Mq3ApDWzaHQvygdVvlPebiaj-6l71a)

### Objective
Analyze used-vehicle transaction data to uncover **which car brands, vehicle conditions, transmission types, sellers, and time periods** drive the highest sales volume, and present the findings in a self-service dashboard.

### What I Did
- **Data Cleaning & Filtering:** Removed blanks and misspelled entries, applied lookup functions (`VLOOKUP` / `XLOOKUP`) during data preparation, and standardized `saledate` to `dd/mm/yyyy`.
- **Feature Engineering:** Converted raw numeric condition scores into human-readable quality tiers using a nested `IF` formula (e.g., mapping score brackets up to 50 into `Poor` → `Excellent`).
- **Aggregations & Dashboarding:** Built Pivot Tables and PivotCharts across brand (`make`/`model`), `condition`, `transmission`, `seller` & selling price, and monthly periods, connected to interactive **Slicers** (`transmission` and `condition`) for dynamic slicing.

![Car Sales Dashboard](./Excel%20Dashboard.png)

### Key Insights
- **Top Brands:** **Ford** leads sales volume by a wide margin (~82k+ units), followed by **Chevrolet** (~56k), **Nissan** (~45k), and **Toyota** (~36k).
- **Transmission Mix:** **96%** of sold vehicles are **automatic**, while only **4%** are **manual**.
- **Sales by Condition:** Lower-tier vehicles dominate transaction volume — **Very Poor (31%)** and **Poor (29%)** make up **60%** of total sales, compared to **Fair (20%)**, **Excellent (12%)**, and **Good (8%)**.
- **Peak Sales Period:** Monthly volume surges sharply in **February 2015** and **January 2015**, with a secondary peak in **June 2015**.

### Impact & Conclusion
By turning raw sales logs into an interactive slicer-driven dashboard, dealership or inventory teams can quickly evaluate demand without editing formulas. The results indicate that the secondary market is overwhelmingly driven by **automatic, budget/lower-condition domestic and Japanese brands**, with strong **Q1 seasonality** — key signals for inventory stocking and promotional timing.

---

## 2. Global Shark Attacks (MySQL to Tableau)

**Dataset:** [Global Shark Attacks (Maven Analytics)](https://mavenanalytics.io/data-playground?accessType=open&dataStructure=Single%20table&order=number_of_records%2Cdesc&page=4) | **Interactive BI:** [**View Live Dashboard on Tableau Public**](https://public.tableau.com/app/profile/alex.stefan.grama/viz/SharkAttacksAnalysis_17331584084850/Dashboard1)

### Objective
Transform a heavily inconsistent historical incident dataset into an analysis-ready SQL table, investigate **when, where, and how shark attacks occur**, and export the cleaned datasets as **CSV** files to build an executive visual dashboard in Tableau.

### What I Did

**Phase 1 — Data Cleaning ([`Shark Attacks - Data Cleaning.sql`](./Shark%20Attacks%20-%20Data%20Cleaning.sql))**
1. **Safe Staging:** Backed up the raw imported CSV into staging tables (`shark_attacks1` → `shark_attacks2`) and renamed space-separated columns with underscores.
2. **Deduplication:** Built a CTE with `ROW_NUMBER() OVER (PARTITION BY ...)` across all columns to isolate and delete duplicate records.
3. **Date, Age & Time Standardization:** Stripped concatenated `"Reported "` prefixes with `SUBSTRING` and `TRIM`, parsed mixed date strings via `CASE` + `STR_TO_DATE` into `dd/mm/yyyy`, and validated `standardized_date`, `Age`, and `Time` formats using `REGEXP` (e.g., `^[0-3][0-9]/[0-1][0-9]/[0-9]{4}$`, `^[0-9]{2}$`, `^[0-9]{2}h[0-9]{2}$`).
4. **Categorical Normalization & Pruning:** Standardized `Type`, `Country`, `Area`, `Location`, `Sex`, `Fatal_(Y/N)`, `Injury` (grouped into 9 body-part categories), and `Species` (mapped into major shark species) using `CASE` logic, then dropped 12 non-analytical columns.

**Phase 2 — Exploratory Data Analysis & CSV Export ([`Shark Attacks - Data Exploration.sql`](./Shark%20Attacks%20-%20Data%20Exploration.sql))**
- Answered 8 core analytical questions using CTEs, `JOIN`s, `RANK() OVER (PARTITION BY ...)`, and conditional aggregations: attacks over time, top 10 countries/areas/locations, most injured body parts, unprovoked attacks by time of day, most frequent species, fatal vs. non-fatal breakdown by species and age, and fatalities by sex.
- Exported the cleaned outputs to **CSV** to power the Tableau Public dashboard.

<details>
<summary>Preview MySQL Exploratory Query (CTE + Window Function Ranking)</summary>

![MySQL Exploratory Query](./MySQL.png)

</details>

**Phase 3 — Interactive Visual Analysis (Tableau Public)**

[![Shark Attacks Tableau Dashboard](./Tableau.jpeg.png)](https://public.tableau.com/app/profile/alex.stefan.grama/viz/SharkAttacksAnalysis_17331584084850/Dashboard1)

### Key Insights
- **Geographic Hotspots:** Recorded incidents cluster predominantly along the coasts of the **USA, Australia, South Africa, Brazil, the Bahamas, and New Zealand**.
- **High-Risk Species:** Among identified species, **Tiger Sharks** and **Bull Sharks** lead in both non-fatal and fatal incidents.
- **Injury Distribution:** **Legs (35.70%)**, **Feet (25.64%)**, and **Arms (18.95%)** account for **over 80%** of recorded injuries.
- **Peak Hours:** Unprovoked attacks peak during late morning and mid-afternoon — **11h00 (104)**, **12h00 (93)**, **15h00 (89)**, **16h00 (88)**, and **14h00 (75)**.
- **Demographics:** Incidents concentrate heavily among teenagers and young adults (**ages 15–20**, peaking at **17**), with **1,280 male fatalities** vs. **121 female fatalities**.

### Impact & Conclusion
Cleaning the raw data in SQL before visualizing in Tableau eliminated duplicate counting, typo-split regions, and malformed timestamps that would otherwise distort geographic and temporal trends. The combined SQL → CSV → Tableau workflow reveals that **risk is highly concentrated by location, midday recreational hours, and younger male water-sport demographics** — insights directly useful for coastal safety signage, lifeguard scheduling, and public awareness campaigns.

---

## 3. Video Game Sales Analysis (R)

**Dataset:** [VGChartz 2024 (Maven Analytics)](https://mavenanalytics.io/data-playground?accessType=open&dataStructure=Single%20table&order=date_added%2Cdesc) | **Script:** [`Video Games Charts 2024.R`](./Video%20Games%20Charts%202024.R) | **Project Files:** [Google Drive Folder](https://drive.google.com/drive/folders/1RtHwHwga3bUgX90FrlWSNQDqPDtDPY7F?usp=sharing)

### Objective
Identify the **highest-selling video game titles, peak release eras, console genre specializations, and regional market differences** — and validate whether observed regional disparities are statistically significant.

### What I Did
- **Cleaning & Transformation (`dplyr`, `tidyr`, `lubridate`):** Loaded `64,016` raw rows, removed unused columns (`img`, `last_update`), filtered missing values down to `1,210` complete observations, extracted `release_year`, and reshaped regional columns with `pivot_longer`.
- **Visualization & Statistical Testing (`ggplot2` + base R stats):** Generated 4 publication-ready charts, ran **Welch's t-test**, **Chi-square test**, and **proportion tests (`prop.test`)**, and exported 5 summary CSV datasets (`cleaned_data.csv`, `sum_titles.csv`, `sum_titles_worldwide.csv`, `highest_year_sales.csv`, `console_genres.csv`).

| Top 10 Titles by Total Sales | Top 10 Titles by Regional Sales |
| :---: | :---: |
| ![Top 10 Titles by Total Sales](./Top%2010%20Titles%20by%20Total%20Sales.jpeg) | ![Top 10 Titles by Regional Sales](./Top%2010%20Titles%20by%20Regional%20Sales.jpeg) |
| **Total Sales by Release Year** | **Top Consoles by Most Popular Genres** |
| ![Total Sales by Release Year](./Total%20Sales%20by%20Release%20Year.jpeg) | ![Top Consoles by Most Popular Genres](./Top%20Consoles%20by%20Most%20Popular%20Genres.jpeg) |

<details>
<summary>Preview RStudio Workspace & Environment</summary>

![RStudio Environment](./R.png)

</details>

### Key Insights
- **Market Leaders:** **Grand Theft Auto V** ranks #1 (**48.43M** total sales in the cleaned dataset), while the **Call of Duty** franchise holds **7 of the top 10** positions alongside *GTA IV* and *The Elder Scrolls V: Skyrim*.
- **Peak Release Era:** Cumulative sales peaked between **2007 and 2011**, reaching their highest mark in **2011**.
- **Console Specialization:** **Xbox 360** and **PS3** are heavily dominated by **Shooters**, **DS / 3DS / PS** skew toward **Role-Playing**, and **PS2** splits evenly across **Action** and **Role-Playing**.
- **Statistically Significant Regional Gap:** Western markets (**NA** & **PAL**) drive the vast majority of top-title sales compared to Japan (`jp_sales`):
  - Two-sample **t-test** (`na_sales` vs. `jp_sales`): `p < 2.2e-16` → statistically significant difference.
  - Regional **proportion tests** (`prop.test`): NA (`p = 0.0008`), JP (`p < 2.2e-16`), PAL (`p < 2.2e-16`).
  - **Chi-square test** (console vs. top genre): `p = 0.8998` → insufficient evidence on the top-genre summary table alone.

### Impact & Conclusion
Combining exploratory plotting with hypothesis testing confirms that blockbuster console demand is **not uniform globally** — publishers releasing Western-leaning shooter/action franchises achieve overwhelmingly higher ROI in North America and PAL regions, whereas handheld and Japanese-centric platforms favor RPG catalogs.

---

## Repository Files and External Resources

| Component | Repository Files | External Resources |
| :--- | :--- | :--- |
| **Excel — Car Sales** | [`Excel Dashboard.png`](./Excel%20Dashboard.png) | [Google Drive](https://drive.google.com/drive/folders/1_6Mq3ApDWzaHQvygdVvlPebiaj-6l71a) · [Kaggle Dataset](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data) |
| **MySQL — Shark Attacks** | [`Shark Attacks - Data Cleaning.sql`](./Shark%20Attacks%20-%20Data%20Cleaning.sql)<br>[`Shark Attacks - Data Exploration.sql`](./Shark%20Attacks%20-%20Data%20Exploration.sql)<br>[`MySQL.png`](./MySQL.png) | [SQL & Tableau Drive](https://drive.google.com/drive/folders/1bjOLflJotxf7aFrv1WpunOhC-MhOapx8?usp=sharing) · [Cleaned CSV Drive](https://drive.google.com/drive/folders/1t3Kq4tRtaQJJtpmp1R_c81sbtt0LT61v?usp=sharing) · [Maven Dataset](https://mavenanalytics.io/data-playground?accessType=open&dataStructure=Single%20table&order=number_of_records%2Cdesc&page=4) |
| **Tableau — Shark Attacks** | [`Tableau.jpeg.png`](./Tableau.jpeg.png) | [Live Tableau Public Dashboard](https://public.tableau.com/app/profile/alex.stefan.grama/viz/SharkAttacksAnalysis_17331584084850/Dashboard1) |
| **R — Video Games 2024** | [`Video Games Charts 2024.R`](./Video%20Games%20Charts%202024.R)<br>[`R.png`](./R.png) + 4 `.jpeg` charts | [Google Drive](https://drive.google.com/drive/folders/1RtHwHwga3bUgX90FrlWSNQDqPDtDPY7F?usp=sharing) · [Maven Dataset](https://mavenanalytics.io/data-playground?accessType=open&dataStructure=Single%20table&order=date_added%2Cdesc) |

---

## Retrospective and Engineering Takeaways

Revisiting these 2024 projects during this documentation revamp highlighted several practices I now apply systematically in newer analytics work:

- **SQL Filter Precision & Edge Cases:** Adding explicit parentheses around `AND` / `OR` filters (or using `NOT IN ('Not_Specified', 'UNKNOWN')`) and broadening regex patterns (e.g., allowing 1-digit ages `^[0-9]{1,2}$`) ensures cleaner, bug-free filtering at scale.
- **Reproducible Paths & Folder Hygiene:** Replacing hardcoded local file paths (such as `D:/...` in R) with project-relative paths and grouping assets into dedicated subfolders (`sql/`, `r/`, `images/`) makes repositories immediately runnable by other analysts.
- **Storytelling First:** Pairing technical cleaning pipelines with clear business questions, quantified insights, and live BI links dramatically increases the real-world value of an analysis.

---

*Author: **Grama Alex Ștefan** · Built as a core Data Analytics portfolio covering Excel, MySQL, Tableau, and R.*
