
---

### 2. `02-ecommerce-conversion-analysis/README.md`

```markdown
# E-Commerce Conversion & MoM Trend Analysis (`report`)

![Banner](banner.png)

**Question:** Between January 2020 and March 2022, did buyer growth come from acquiring more traffic or from converting existing visitors at a higher rate?

**Short Answer:** **Conversion rate drove the growth.** Monthly users actually declined after peaking in January 2021, while purchase conversion more than doubled from **30.47%** (Jan 2020) to **68.48%** (Mar 2022) — a **+38.01 percentage point** shift.

## Dataset & Provenance
- **Source:** Instructional/sample time-series table (`report`, Amazon-labeled sample metrics) provided during coursework.
- **Shape:** 27 monthly rows (`2020-01` through `2022-03`) × 6 columns (`Month`, `Amazon Users`, `AmazonUsers with Purchase`, `Purchase Rate`, `PRAverage`, `MoM`).

## Data Quality Issues Caught
- **Date typo:** Row 23 (positioned between `2021-10` and `2021-12`) is labeled **`2022-11` instead of `2021-11`**. Left uncorrected, sorting by date breaks the time series and drops November 2021 out of chronological order.
- **Sparse summary column:** `PRAverage` is populated only on year-end rows (`2020-12`: `31.79`; `2021-12`: `56.65`), leaving all other rows blank.
- **Leading null:** `MoM` is blank for `2020-01` (expected, no prior month baseline).
- **Header inconsistency:** `AmazonUsers with Purchase` omits the space after `Amazon`.

## Key Verified Metrics

| Metric | Value | Period |
|---|---|---|
| Starting Purchase Rate | **30.47%** | 2020-01 |
| Lowest Purchase Rate | **27.69%** | 2020-03 |
| 2020 Annual Mean Rate (`PRAverage`) | **31.79%** | 2020 (12 months) |
| 2021 Annual Mean Rate (`PRAverage`) | **56.65%** | 2021 (12 months, after fixing `2022-11`) |
| Q1 2022 Mean Rate | **68.93%** | Jan–Mar 2022 |
| Peak Monthly Traffic | **87,315 users** | 2021-01 |
| Peak Monthly Buyers | **49,928 buyers** | 2022-01 |
| Peak Purchase Rate | **69.82%** | 2022-01 |
| Largest MoM Conversion Jump | **+32.07%** | 2020-11 *(followed by +22.33% in 2020-12)* |
| Largest MoM Conversion Drop | **−10.43%** | 2020-06 |

- **Traffic vs. conversion divergence:** From January 2021 to January 2022, total users dropped from **87,315 → 71,509**, yet purchasing users rose from **42,507 → 49,928** as conversion climbed **+21.14 pp** (48.68% → 69.82%).

## Workflow & Files
- `notebook.ipynb` — Date typo repair (`2022-11` → `2021-11`), conversion & MoM recomputation check, dual-axis traffic vs. purchase-rate chart, and YoY January comparison.
- `data/report.csv` — Raw source spreadsheet export.
- `figures/` — Exported trend and MoM charts (*add PNGs here once generated*).

## Limitations
- Instructional summary data lacks channel attribution, order value, or cohort segmentation, so the analysis quantifies *what* changed in the funnel rather than proving *why* conversion stepped up in Q4 2020.

## How to Run
```bash
pip install pandas matplotlib jupyter
jupyter notebook notebook.ipynb
