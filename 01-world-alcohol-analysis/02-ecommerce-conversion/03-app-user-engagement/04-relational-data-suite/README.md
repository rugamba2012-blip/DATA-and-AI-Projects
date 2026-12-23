
---

### 4. `04-sales-orders-relational-analysis/README.md`

```markdown
# Sales Orders & Department Relational Analysis

![Banner](banner.png)

**Question:** Across the linked `orders`, `customer`, `salesman`, and `emp_department` tables, how is revenue distributed by sales rep—and what schema/referential discrepancies appear before joining?

**Short Answer:** The 12 orders total **17,541.18** (**1,461.77 average order value**), with **75.6%** handled by just two reps (`Mc Lyon` and `James Hoog`). Joining `orders` directly to `customer` exposes **cross-rep order assignments** and **version-to-version foreign-key drift** across Drive copies.

## Dataset & Provenance
- **Source:** Four instructional relational tables (`orders`, `customer`, `salesman`, `emp_department`) provided during coursework.
- **Row counts & date window:**
  - `orders`: 12 rows (`2012-04-25` to `2012-10-10`)
  - `customer`: 8 rows
  - `salesman`: 6 rows
  - `emp_department`: 5 rows (standalone department budget table; total allotment **450,000**)

## Key Verified Findings

### Order Revenue by `orders.salesman_id`
| Salesman ID | Name | City | Commission | Orders | Total Revenue |
|---|---|---|---|---:|---:|
| `5006` | Mc Lyon | Paris | 0.14 | 2 | **7,743.43** |
| `5001` | James Hoog | New York | 0.15 | 3 | **5,511.46** |
| `5003` | Lauson Hense / Hen | *Missing / San Jose*\* | 0.12 | 2 | **2,590.90** |
| `5002` | Nail Knite | Paris | 0.13 | 3 | **1,349.45** |
| `5005` | Pit Alex | London | 0.11 | 1 | **270.65** |
| `5007` | Paul Adam | Rome | 0.13 | 1 | **75.29** |
| **Total** | | | | **12** | **17,541.18** |

*\*Differs between the two `salesman` copies in the coursework folder (see Data Integrity Audit below).*

- **Largest single order:** Order `#70008` (**5,760.00**, `2012-09-10`, customer `3002` Nick Rimando, rep `5006` Mc Lyon).
- **Department budget split (`emp_department`):** HR accounts for **53.3%** of the **450,000** budget (`HR`: 240,000; `QC`: 75,000; `IT`: 65,000; `RD`: 55,000; `Finance`: 15,000).

## Data Integrity Audit (Relational Gotchas)
1. **Column-shift risk on missing values:**
   - In `customer`, Brad Guzan (`3001`, London) has a **missing `grade`**.
   - In one `salesman` copy, `5003` (Lauson Hense) is **missing `city`**; a naive delimiter split shifts `commission` (`0.12`) into the `city` column.
2. **Whitespace formatting:** The alternate `salesman` copy contains a trailing space in `"Rome "` — strip string columns before joining or grouping.
3. **Cross-rep billing discrepancy:** In `orders`, `#70008` (`customer_id = 3002`, Nick Rimando) is attributed to `salesman_id = 5006` (Mc Lyon), whereas `customer` assigns Nick Rimando to `5001` (James Hoog). Joining on `orders.salesman_id` vs. `customer.salesman_id` changes rep revenue totals.
4. **Source-file drift across duplicate copies:** Two `customer` copies swap the `salesman_id` assigned to `3001` (Brad Guzan) and `3003` (Jozy Altidore) between `5005` and `5007`; pin a single canonical copy before running joins.

## Workflow & Files
- `notebook.ipynb` — Defensive CSV loading, whitespace trimming, `merge()` audits (inner vs. left joins), revenue & commission calculations, and department budget bar chart.
- `data/` — Canonical copies of `orders.csv`, `customer.csv`, `salesman.csv`, and `emp_department.csv`.

## Limitations
- Tiny teaching schema (12 orders over 6 months in 2012) with no product/line-item table and no foreign-key link connecting `emp_department` to `salesman`.

## How to Run
```bash
pip install pandas matplotlib jupyter
jupyter notebook notebook.ipynb
