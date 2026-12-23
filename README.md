# DATA-and-AI-Projects
# Python & pandas Data Analytics Portfolio

A curated collection of five end-to-end data analysis, data cleaning, and relational-modeling case studies built with **Python** and **pandas**. Each project focuses on reproducible workflows, explicit data-quality checks, and clear analytical takeaways.

![Portfolio Banner](assets/portfolio-banner.png)

## Tech Stack
- **Language:** Python 3
- **Libraries:** pandas, NumPy, Matplotlib (Jupyter Notebooks)
- **Skills:** Data cleaning, missing-value auditing, multi-table joins, pivot tables, time-series funnel tracking, and boolean filtering

## Projects

| # | Case Study | Focus | Key Dataset Notes |
|---|---|---|---|
| 01 | [World Alcohol Analysis](./01-world-alcohol-analysis/) | Exploratory analysis, `groupby` & `pivot_table` | 1984–1989 WHO regional and beverage-type consumption (`world_alcohol.csv`), including missing-value audits (`Display Value`) |
| 02 | [E-Commerce Conversion](./02-ecommerce-conversion/) | Funnel metrics & MoM tracking | Amazon monthly funnel (`2020-01` to `2022-03`): purchase rate climbs from **30.47%** (Jan 2020) to a peak of **69.82%** (Jan 2022) and **68.48%** (Mar 2022). Flags a `2022-11` chronological date typo sitting between `2021-10` and `2021-12` |
| 03 | [App User Engagement](./03-app-user-engagement/) | Retention & conversion tracking | Dating app user insights (`2020-01` to `2022-03`), measuring total users and number-exchange rates |
| 04 | [Relational Data Suite](./04-relational-data-suite/) | Multi-table merges & joins | Relational analysis across `orders`, `customer`, `salesman`, `emp_department`, and `clients` tables |
| 05 | [Data Cleaning & Filtering Labs](./05-data-cleaning-filtering-labs/) | Dirty-data remediation & boolean masks | Bar-tab cleaning (`table2`: `"Sundat"` typo, `"10.00 euro"` price strings, embedded commas in dates, and sequential years `2022–2033`) plus Pokémon filtering exercises |

## Repository Structure

```text
pandas-data-portfolio/
├── README.md
├── assets/
├── 01-world-alcohol-analysis/
├── 02-ecommerce-conversion/
├── 03-app-user-engagement/
├── 04-relational-data-suite/
└── 05-data-cleaning-filtering-labs/
