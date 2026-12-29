# 🌍 Global Air Pollution Data Integration and Analysis

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)

An end-to-end data pipeline that collects **PM2.5 air pollution data** from CSV, HTML and JSON sources, cleans it into one dataset covering **200 countries from 1990 to 2023**, then explores the trends and predicts PM2.5 levels one year ahead.

Team project for the **Data Engineering** course (Ajman University).

## 🔍 Pipeline

1. **Extract:** 16,788 records from three sources
2. **Clean:** remove missing and invalid values, keep one consistent measurement type, and drop regional and income-group aggregates
3. **Resolve conflicts:** keep one record per country and year, preferring the World Bank API
4. **Transform:** add pollution bands, the previous year's value, yearly change and percentage change
5. **Load:** save 6,800 clean records to `air_pollution_data.csv`
6. **Analyse:** visualize the trends, then compare regression models before and after the transformation

## 🗃️ Data sources

| Format | Source | Records extracted |
|--------|--------|-------------------|
| JSON | [World Bank API](https://api.worldbank.org/v2/country/all/indicator/EN.ATM.PM25.MC.M3?format=json) | 8,296 |
| CSV | [DataHub](https://datahub.io/world-development-indicators/en.atm.pm25.mc.m3) | 7,688 |
| HTML | [Wikipedia](https://en.wikipedia.org/wiki/List_of_countries_by_air_pollution) | 804 |

The Wikipedia table uses a different measurement type, so it is filtered out during cleaning. The World Bank API covers every remaining country and year, so all records in the final dataset come from it.

## 📊 Key findings

- Average country-level PM2.5 fell from about **26.4 µg/m³ in 1990 to 21.7 µg/m³ in 2023**.
- **70.5%** of country-year measurements are above 15 µg/m³, the highest band used in the project.
- **Qatar** has the highest average PM2.5 over the period, followed by Bangladesh and Saudi Arabia.
- **Mongolia** and **Jordan** have the highest average yearly increase; **Estonia** and **Lithuania** have the largest average yearly decrease (about 3% a year).

![Average country-level PM2.5 from 1990 to 2023](images/pm25-trend.png)

![Top 10 countries by average PM2.5](images/top-10-countries.png)

## 🤖 Model results

Models were trained on earlier years and tested on 2017–2023, using country, year and the previous year's PM2.5 value.

| Model | MAE | RMSE | R² |
|-------|-----|------|----|
| **Ridge Regression** 🏆 | 1.520 | **2.298** | **0.978** |
| Random Forest | 1.666 | 2.450 | 0.975 |
| Linear Regression | 2.181 | 2.955 | 0.964 |
| Baseline (training mean) | 12.424 | 15.782 | -0.027 |

**What we learned**

- Before the transformation, with only the year as input, no model was useful (best R² -0.005).
- Most of the accuracy comes from the previous year's value. Simply repeating it scores almost the same as Ridge Regression (MAE 1.504, RMSE 2.324, R² 0.978).
- Without the previous year's value, Ridge Regression drops to an R² of 0.842.

**Limitations:** the models do not use weather, traffic, industry or policy data, and each prediction needs the actual reading from the year before.

## 📁 Contents

- [`Global_Air_Pollution_Data_Integration_and_Analysis.ipynb`](Global_Air_Pollution_Data_Integration_and_Analysis.ipynb): the full pipeline, charts and models

## ▶️ Running it

[Open the notebook in Google Colab](https://colab.research.google.com/github/okhkula/Global-Air-Pollution-Data-Integration-and-Analysis-/blob/main/Global_Air_Pollution_Data_Integration_and_Analysis.ipynb) and select **Runtime → Run all**. The data is downloaded automatically, so an internet connection is needed. Results may change if the sources are updated.

To run it in Jupyter instead, remove the `google.colab` download lines in the Data Loading section.

## 📄 License

The code is under the [MIT License](LICENSE). The data belongs to its original sources and follows their terms.
