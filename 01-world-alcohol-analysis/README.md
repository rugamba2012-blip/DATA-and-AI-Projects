# Global Beverage Consumption (`world_alcohol`)

![Banner](banner.png)

**Question:** How does reported per-capita beverage consumption vary across WHO regions, beverage types, and survey years (1984–1989), and what data quality gaps affect comparisons?

## Dataset & Provenance
- **Source:** Instructional/sample dataset (`world_alcohol`) provided during coursework.
- **Shape:** 100 rows × 5 columns (`Year`, `WHO region`, `Country`, `Beverage Types`, `Display Value`).
- **Regional coverage:** Africa (29), Europe (22), Americas (19), Eastern Mediterranean (18), Western Pacific (8), South-East Asia (4).
- **Years present:** 1984, 1985, 1986, 1987, and 1989 (**1988 is absent**).

## Data Quality Issues & Cleaning Notes
- **Missing values:** 5 records have a null `Display Value`, and **all 5 occur in the `Other` beverage category**: Comoros (1985), Lithuania (1985), Italy (1986), Ukraine (1986), and Madagascar (1987).
- **Encoding typo:** `Cte d'Ivoire` (1985, Africa, Wine, `1.62`) is missing the accented character (`Côte d'Ivoire`).
- **Repeated country–beverage entries:** Countries such as Viet Nam, Ukraine, Iraq, Mauritania, and Afghanistan appear across multiple years; aggregations should group by `(Year, Country)` or specify the metric unit clearly.

## Key Verified Findings
- **Highest single-record observations (`Display Value`):**
  1. Luxembourg — 1985, Wine: **7.38**
  2. Czech Republic — 1986, Beer: **6.82**
  3. Nigeria — 1984, Other: **6.10**
  4. Croatia — 1989, Wine: **5.10**
  5. Costa Rica — 1989, Spirits: **4.51**
- **Structural imbalance:** Because sample counts range from 4 rows (South-East Asia) to 29 rows (Africa) and 1988 is missing, raw sums exaggerate heavily sampled regions; compare **means/medians alongside row counts**.

## Workflow & Files
- `notebook.ipynb` — Exploratory analysis, missing-value audit, string normalization, `groupby` / pivot aggregations, and visualizations.
- `data/world_alcohol.csv` — Source dataset (raw sample kept unmodified).
- `figures/` — Exported charts (*add PNG screenshots here once generated*).

## Limitations
- Small instructional sample (100 rows total across 5 non-consecutive years); findings describe **this sample table only**, not complete national or WHO global consumption estimates.

## How to Run
```bash
pip install pandas matplotlib jupyter
jupyter notebook notebook.ipynb
