# Global CO₂ & GDP Dynamics Analysis (1960–2022)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ahmed2sameh/co2-gdp-dynamics-analysis/blob/main/co2_gdp_dynamics_analysis.ipynb)

> Exploratory data analysis of the relationship between global CO₂ emissions and GDP from 1960 to 2022 across countries and income groups.

## 📌 Overview
How does economic growth relate to carbon emissions? This project dives into 60+ years of global data to uncover trends, correlations, and regional patterns between GDP and CO₂ emissions — exploring the environmental cost of economic development.

## 🧰 Technologies Used
- **Python 3**
- **Pandas** — Data loading, cleaning, and grouping
- **Matplotlib / Seaborn** — Statistical visualizations
- **Plotly** — Interactive charts
- **Kaggle Hub** — Dataset access

## 📊 Dataset
- **Source:** [Kaggle — Global GDP and CO2 Emissions Dataset (1960–2022)](https://www.kaggle.com/datasets/mackness/global-gdp-and-co-emissions-dataset-19602022)
- Covers 190+ countries over 60 years
- Key columns: `Country Name`, `Year`, `CO2`, `GDP USD`, `GDP Per Capita`, `Per Capita CO2 (kg)`, `CO2 Per GDP`

## 🔍 Analysis Highlights
| Analysis | Insight |
|----------|---------|
| **Global CO₂ trend** | Emissions grew steadily from 1960, with dips during recessions |
| **GDP vs CO₂ (log-log)** | Strong positive correlation across countries |
| **Correlation heatmap** | GDP Per Capita correlates with Per Capita CO₂ |
| **Country spotlight** | Egypt and China GDP/CO₂ trends over time |
| **Emissions intensity** | CO₂ per GDP decreases as countries develop (decoupling effect) |

## 🚀 How to Run
1. Click **Open in Colab** above
2. Run all cells — dataset is downloaded via Kaggle Hub automatically
3. Alternatively upload `gdp_co2_by_country_v2.csv` manually if prompted

## 📂 Project Structure
```
├── co2_gdp_dynamics_analysis.ipynb   # Full EDA notebook
└── README.md
```

## 👤 Author
Ahmed Sameh — [GitHub](https://github.com/Ahmed2sameh)
