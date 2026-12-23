
---

### 5. `05-data-cleaning-and-filtering-labs/README.md`

```markdown
# Data Cleaning & Filtering Labs (`clients`, `table2`, `table4.png`)

![Banner](banner.png)

**Focus:** Hands-on Pandas labs tackling messy CSV delimiters, typos, embedded currency units, outliers, duplicate names, and multi-condition boolean filtering.

## Dataset & Provenance
- **Source:** Three instructional exercises provided during coursework:
  1. `clients` (7 rows × 5 columns: `surname`, `name`, `city`, `salary`, `age`)
  2. `table2` (17 drink-purchase rows × 6 header columns: `Name`, `Date`, `Bar`, `Name of the Drink`, `Price of the Drink`, `Ice Cubes`)
  3. `table4.png` (Reference screenshot of a Pokémon filtering specification — full CSV is **not** stored in this repository)

## Lab 1 — `clients`: Duplicate Names & Outliers
- **Total salary:** **21,500** across 7 rows.
- **Mean-salary sensitivity:** Raw mean is **3,071.43**, but excluding one row (`Bianchi, Ettore`, Milano, `age = 15`, `salary = 0`) lifts the average to **3,583.33** (+16.7%).
- **Identity trap:** `Bianchi, Ettore` appears **twice** with different cities, ages, and salaries (`Milano / 0 / 15` vs. `Rimini / 4500 / 25`) — never deduplicate solely on `(surname, name)` without verifying secondary keys.

## Lab 2 — `table2`: Dirty CSV & String Parsing
### Defects Fixed
| Defect | Rows Affected | Fix |
|---|---|---|
| Extra comma inside `Date` (`"Saturday,16 March 2022"`) | All 17 rows | Re-parse into 7 tokens / merge weekday + date safely |
| Misspelled weekday `"Sundat"` | 5 Cafe Imperial rows | Replace `"Sundat"` → `"Sunday"` |
| Spreadsheet auto-fill year drift (`2022` → `2033` / `2026`) | 15 rows | Flagged as synthetic drag error; do **not** treat as multi-year trend |
| Text currency inside numeric field (`"10.00 euro"`) | All 17 rows | Strip `" euro"` suffix and cast to `float64` |

### Verified Spend Summary (Post-Cleaning)
- **Hemingway:** 12 drinks — **€86.00** total, **19 ice cubes**
- **Cafe Imperial:** 5 drinks — **€27.00** total, **4 ice cubes**
- **Combined:** 17 drinks — **€113.00** total (**€6.65** mean price/drink)

## Lab 3 — `table4.png`: Multi-Condition Filtering Spec
- Reference worksheet illustrating attribute-based lookup and boolean indexing across columns (`pokedex_number`, `name`, `height_m`, `weight_kg`, `hp`, `defense`, `sp_attack`, `sp_defense`, `speed`, `type1`, `type2`, `generation`, `is_legendary`), including criteria examples such as `pokedex_number = 100` (`Voltorb`, `electric`) and `weight_kg = 460` (`Snorlax`).
- Because only the screenshot (`table4.png`, showing `#1 Bulbasaur`–`#35 Clefairy` plus filter examples) is archived here, this lab documents `.loc[]` / `.query()` filter logic without claiming full-dataset summary statistics.

## Workflow & Files
- `notebook.ipynb` — Step-by-step cleaning functions, assertions validating row counts/types after parsing, and boolean filter exercises.
- `data/` — Raw `clients.csv` and `table2.csv`.
- `reference/table4.png` — Original filtering exercise specification screenshot.

## How to Run
```bash
pip install pandas jupyter
jupyter notebook notebook.ipynb
