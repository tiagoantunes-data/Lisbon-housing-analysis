# Lisbon Housing Market Analysis

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.3-150458?logo=pandas&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-3.10-11557c)
![seaborn](https://img.shields.io/badge/seaborn-0.13-4c72b0)
![License](https://img.shields.io/badge/license-MIT-green)

Exploratory data analysis of **39,132 property listings** across the Lisbon Metropolitan Area (AML), identifying price patterns by location and highlighting the most affordable areas per square metre.

---

## Key Findings

| Metric | Value |
|--------|-------|
| Total listings analysed | 39,132 |
| AML listings (cleaned) | 30,438 |
| Median price/m² in AML | **€4,814** |
| Most expensive parish | Parque das Nações — **€8,830/m²** |
| Most affordable parish | Cacém e São Marcos — **€2,614/m²** |
| Price gap (expensive vs affordable) | **3.4×** |
| Savings buying affordable vs premium (90m² flat) | **€180k – €540k** |

> Choosing an affordable AML municipality over a premium one saves **€3,500–€4,000/m²** — regardless of room type. **Location is the dominant variable.**

---

## Overview

Housing affordability in Lisbon has been under pressure for years. This project uses a dataset of real property listings to answer a practical question:

**Where in the Lisbon Metropolitan Area can buyers find the best value per square metre?**

The analysis filters out statistical outliers, restricts the scope to the 9 official AML municipalities, and identifies parishes where significant listing volume makes the averages statistically meaningful.

---

## Dataset

- **Source:** [Kaggle — Lisbon Housing Prices](https://www.kaggle.com/)
- **Size:** 39,132 listings
- **Columns:** `id`, `title`, `estate`, `transaction`, `location` (municipality), `totalPrice`, `pricePerSquareMeter`, `areaInSquareMeters`, `roomsNumber`, `city` (parish), `roomsNumberNotation`
- **File:** `data/raw/lisbon_housing.csv`

---

## Methodology

1. **Load & inspect** — shape, dtypes, null counts, descriptive statistics
2. **Initial cleaning** — remove extreme outliers (`pricePerSquareMeter > 20,000`)
3. **Geographic filter** — restrict to 9 AML municipalities (Lisboa, Cascais, Sintra, Oeiras, Loures, Mafra, Amadora, Vila Franca de Xira, Odivelas)
4. **Anomaly removal** — remove listings with `pricePerSquareMeter < 300` (data entry errors)
5. **Aggregation** — mean price/m² by parish (`city`), filtered to parishes with ≥ 200 listings to avoid small-sample distortion
6. **Visualisation** — horizontal bar chart sorted by price, highlighting the most affordable areas

---

## Visualisations

### Price Distribution — Before and After Cleaning
![Price Distribution](images/price_distribution.png)

### Most Expensive Parishes in the AML
![Most Expensive Areas](images/most_expensive_areas.png)

### Price Distribution by Municipality (Box Plot)
![Price by Municipality](images/price_by_municipality.png)

### Most Affordable Parishes in the AML
![Most Affordable Areas](images/affordable_areas_lisbon.png)

*Dashed line = AML median (€4,814/m²). Parishes with fewer than 200 listings excluded.*

### Price per m² by Room Type
![Price by Room Type](images/price_by_room_type.png)

### Cross-Analysis: Premium vs Affordable Municipalities by Room Type
![Cross Analysis](images/price_cross_analysis.png)

---

## Project Structure

```
lisbon-housing-analysis/
├── data/
│   ├── raw/
│   │   └── lisbon_housing.csv            # Original dataset (39,132 listings)
│   └── processed/                        # Generated outputs (git-ignored)
├── images/
│   ├── price_distribution.png            # Before/after cleaning histograms
│   ├── most_expensive_areas.png          # Top 12 most expensive parishes
│   ├── price_by_municipality.png         # Box plot by municipality
│   ├── affordable_areas_lisbon.png       # Main affordability chart
│   ├── price_by_room_type.png            # Avg vs median by room type
│   └── price_cross_analysis.png          # Premium vs affordable cross-analysis
├── notebooks/
│   └── lisbon_housing_analysis.ipynb     # Full analysis (7 sections)
├── .gitignore
├── requirements.txt
└── README.md
```

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/lisbon-housing-analysis.git
cd lisbon-housing-analysis
```

### 2. Create a virtual environment (optional but recommended)

```bash
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter lab
```

Open `notebooks/lisbon_housing_analysis.ipynb` and run all cells.

---

## Conclusions

- **Central Lisbon** (Parque das Nações, Santo António, Avenidas Novas) commands prices above **€8,000/m²**.
- **Most affordable AML areas** are in the Sintra municipality (Cacém e São Marcos at €2,614/m², Algueirão-Mem Martins at €2,723/m²) and eastern Loures corridor.
- The **3.4× price gap** between the most expensive and most affordable areas makes location the single most important variable in Lisbon housing decisions.
- Buyers seeking affordability within the AML should focus on **western Sintra** and **northern Loures** parishes, where price/m² is below €3,000 with sufficient listing volume.

---

## Author

**Tiago Antunes**
Data Analytics Student

[![GitHub](https://img.shields.io/badge/GitHub-tiagoantunes-181717?logo=github)](https://github.com/your-username)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?logo=linkedin)](https://linkedin.com/in/your-profile)
