# Airbnb Market & Pricing Analysis (Tableau)

## Project Overview

This project analyses Airbnb listings data to uncover insights around **pricing, demand, host behavior and listing quality** across global cities.
The goal is to simulate a **real-world business analytics use case** using public Airbnb-style data and deliver recruiter-ready dashboards.

The project is built end-to-end:

* Data cleaning & preparation in **Python**
* Interactive dashboards built in **Tableau**
* Business-focused insights for pricing and market strategy

---

## Tools & Technologies

* **Python**: pandas, numpy
* **Visualisation**: Tableau Desktop / Tableau Public
* **Environment**: VS Code, Jupyter Notebook

---

## Dataset

* Source: Kaggle (Airbnb Listings & Reviews)
* Scope:

  * Listings: location, price, room type, capacity, host attributes
  * Reviews: engagement and quality signals

---

## Data Cleaning

Performed in Python:

* Column selection & standardisation
* Data type corrections
* Removal of invalid price and rating values
* Exported cleaned dataset for Tableau consumption

Notebook:

* `notebooks/01_data_cleaning.ipynb`

---

## Dashboards (Tableau)

### Dashboard 1 — Market Overview

![Dashboard 1](dashboards/Dashboard%201.png)

* Global map of listings & average price
* Listings by room type
* Average price by property type
* Superhost vs Non-Superhost distribution

---

### Dashboard 2 — Pricing & Demand Analysis

![Dashboard 2](dashboards/Dashboard%202.png)

* Average price by city (Top 10)
* Price distribution (binned)
* Accommodates vs price relationship
* Minimum nights impact on pricing

---

### Dashboard 3 — Quality & Booking Behavior

![Dashboard 3](dashboards/Dashboard%203.png)

* Review score distribution
* Price vs review score analysis
* Superhost impact on ratings
* Instant bookable vs non-bookable listings

---

## Key Business Insights

* Entire homes dominate listings and command higher prices
* Superhosts consistently achieve higher review ratings
* Price increases non-linearly with capacity
* Instant bookable listings form a significant portion of supply
* High ratings do not always imply higher pricing

---

## Project Structure

```
Airbnb_Project/
├── dashboards/
│   ├── Airbnb_Market_Analysis.twbx
│   ├── Dashboard 1.png
│   ├── Dashboard 2.png
│   └── Dashboard 3.png
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── requirements.txt
└── README.md
```

---

## Author

**Ishita Nadar**
Data & Business Analytics
GitHub: [https://github.com/Ishitanadar](https://github.com/Ishitanadar)
