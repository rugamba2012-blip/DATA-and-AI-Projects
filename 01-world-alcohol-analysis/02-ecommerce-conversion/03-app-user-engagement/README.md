### 3. `03-dating-app-engagement/README.md`

```markdown
# Dating App User Engagement Analysis (`charts.png`)

![Banner](banner.png)

**Question:** How did monthly user volume and number-exchange conversion evolve from January 2020 through March 2022—and did traffic spikes dilute engagement quality?

**Short Answer:** Across 27 months, the platform logged **264,404 total user-months** and **75,024 number exchanges** (**28.37% weighted conversion**). High-traffic months like **April 2021** did *not* dilute quality—it achieved both the highest exchanges (**7,140**) and the peak conversion rate (**36.18%**).

## Dataset & Provenance
- **Source:** Instructional spreadsheet chart (`charts.png`) provided during coursework.
- **Shape:** 27 monthly records (`2020-01` through `2022-03`) with `Month`, `Dating App Users`, `Users with Number Exchange`, and `Percentage Users with Number Exchange`.

## Period-by-Period Summary

| Period | Total Users | Users w/ Exchange | Weighted Exchange Rate |
|---|---:|---:|---:|
| **2020** (12 mo) | 107,635 | 27,491 | **25.54%** |
| **2021** (12 mo) | 131,671 | 39,602 | **30.08%** |
| **Q1 2022** (3 mo) | 25,098 | 7,931 | **31.60%** |
| **Full Window** (27 mo) | **264,404** | **75,024** | **28.37%** |

## Key Inflection Points
- **April 2020 shock:** Users fell **−88.5%** month-over-month (10,295 → **1,183**; exchanges dropped to **279** at 23.58%).
- **May 2020 rebound:** Traffic recovered **10.6×** (1,183 → **12,498** users).
- **Lowest engagement rate:** **21.43%** in **July 2020** (2,777 of 12,956 users).
- **Peak traffic:** **21,623 users** in **January 2021** (6,455 exchanges, 29.85%).
- **Peak conversion & exchanges:** **7,140 exchanges** / **36.18%** in **April 2021** (19,733 users), nearly tied by **January 2022** at **36.08%** (5,257 of 14,571 users).

## Workflow & Files
- `notebook.ipynb` — Transcription of tabular metrics from `charts.png`, weighted vs. simple-average rate verification, anomaly annotation (Apr 2020 dip, Apr 2021 peak), and dual-axis visualization.
- `reference/charts.png` — Original spreadsheet reference table and plot.
- `figures/` — Clean Matplotlib re-visualization fixing dual-axis readability.

## Limitations
- Data is provided as an image (`charts.png`) rather than a raw CSV; metrics represent aggregated monthly totals without unique-user IDs, retention cohorts, or platform/geography breakdowns.

## How to Run
```bash
pip install pandas matplotlib jupyter
jupyter notebook notebook.ipynb
