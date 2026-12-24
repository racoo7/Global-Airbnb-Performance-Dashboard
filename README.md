# Global Airbnb Performance Dashboard | Power BI

## Project Overview

This project presents an interactive **Global Airbnb Performance Dashboard** developed using Microsoft Power BI.

The dashboard analyzes Airbnb's performance across 10 cities, covering listing growth, market share, property types, customer ratings, review behaviour, seasonality, and host trust metrics.

The project transforms large datasets into meaningful business insights through interactive visualizations and data-driven storytelling.

## Project Objectives

- Analyze Airbnb listings growth over time.
- Understand market share across different cities.
- Compare Superhost and Non-Superhost listings.
- Analyze average customer ratings across cities.
- Explore room-type pricing patterns.
- Understand customer review frequency and seasonality.
- Examine host profile picture and identity verification status.
- Identify historical business trends, including the impact of COVID-19.

## Dashboard Highlights

### 1. Introduction & Growth Analysis
- Total listings and review overview.
- City, host, and property type metrics.
- Historical listings growth.
- Business development phases:
  - Introduction
  - Growth
  - Maturity
  - Decline
  - Reinvention
  - COVID-19

### 2. Market Share & Ratings Analysis
- City-wise Airbnb market share.
- Superhost vs. Non-Superhost listings.
- Cumulative market share analysis.
- Average price comparison by room type.
- City-wise customer ratings.
- Interactive bookmark functionality:
  - Overall Ratings
  - Detailed Ratings

### 3. Review & Trust Analysis
- Customer review frequency.
- Review distribution by frequency.
- Monthly review seasonality.
- Host profile picture analysis.
- Identity verification analysis.

## Dataset Information

The project uses four CSV files:

| Dataset | Records | Description |
|---|---:|---|
| Listings | 279,712 | Main Airbnb listings dataset |
| Reviews | 5,373,143 | Main customer reviews dataset |
| Listings_data_dictionary | — | Data dictionary for Listings |
| Reviews_data_dictionary | — | Data dictionary for Reviews |

**Total records across the two main datasets: 5,652,855.**

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- CSV Datasets
- Data Visualization
- Interactive Bookmarks

## Design & Visualization

- Consistent colour palette inspired by Airbnb's brand identity.
- Logo colour as the primary colour with green accent elements.
- Interactive bookmark-based rating views.
- Clear KPI cards and analytical charts.
- Business-focused data storytelling.

## Project Structure

```text
Global-Airbnb-Performance-Dashboard/
│
├── Dashboard/
│   ├── Global_Airbnb_Performance_Dashboard.pbix
│
├── Data/
│   ├── Listings.csv
│   ├── Reviews.csv
│   └── Data_Dictionaries/
│       ├── Listings_data_dictionary.csv
│       └── Reviews_data_dictionary.csv
│
├── Screenshots/
│   ├── Global Airbnb Performance Dashboard_p1.png
│   ├── Global Airbnb Performance Dashboard_p2.png
│   └── Global Airbnb Performance Dashboard_p3.png
│
├── PDF/
│   ├── Global Airbnb Performance Dashboard.pdf
|
├── Logo/
│   ├── airbnb-logo-5-1.png
|
└── README.md
```
**All these files are in the zipped folder named "Dashboard Files".**

## Dashboard Preview

![Global Airbnb Performance Dashboard](Global%20Airbnb%20Performance%20Dashboard_p1.png)

![Global Airbnb Performance Dashboard](Global%20Airbnb%20Performance%20Dashboard_p2.png)

![Global Airbnb Performance Dashboard](Global%20Airbnb%20Performance%20Dashboard_p3.png)

## How to Use

1. Download or clone this repository.
2. Open the Power BI `.pbix` file using Microsoft Power BI Desktop.
3. If required, update the CSV file paths in Power Query.
4. Refresh the datasets.
5. Explore the dashboard and its interactive features.
6. Use the Ratings Chart bookmarks to switch between Overall Ratings and Detailed Ratings.

## Key Learnings

- Working with large datasets in Power BI.
- Data cleaning and transformation using Power Query.
- Building interactive reports using DAX and bookmarks.
- Designing business-focused dashboards.
- Analyzing customer reviews and marketplace performance.
- Creating consistent visualizations using brand-inspired colour palettes.

## Author

Rachit Rathore

* **GitHub:** [https://github.com/racoo7](https://github.com/racoo7)
* **LinkedIn:** [www.linkedin.com/in/racoo7](https://www.linkedin.com/in/racoo7/)
