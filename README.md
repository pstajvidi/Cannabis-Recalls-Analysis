# Cannabis Recalls Analysis

### How do cannabis recalls differ between state regulatory agencies?

This project collects cannabis product recall notices published onto public websites by U.S. state regulators, merges them into one standardized dataset, and compares what gets recalled, why, and how often across states. This analysis fulfilled final project requirements for **PH 433 (Internet as Data)** at UC San Diego's Wertheim School of Public Health.

The merged dataset covers **16 states**, **~24,800 product-level records** (after dropping exact duplicates), and recall dates from **December 2016 to December 2026**.

---

## Pipeline at a glance

```
cannacollector.ipynb  ──►  recall_outputs/<state>/recalls.{csv,xlsx}
                                          │
ORrecalls.xlsx, MArecalls.xlsx ───────────┤
                                          ▼
                              megarecall_merge.ipynb
                                          │
                                          ▼
                       all_recalls.csv / all_recalls.xlsx
                                          │
                                          ▼
                          recall_cannanalysis.ipynb
                                          │
                                          ▼
              recall_outputs/*.png, summary_*.csv, state_recall_map.html
```

| Step | Notebook | What it does |
|------|----------|--------------|
| 1. Collect | `cannacollector.ipynb` | Scrapes recall notices, bulletins, spreadsheets and PDFs from 14 state agency sites. Writes one folder per state with a `recalls.csv` and a multi-sheet `recalls.xlsx` (Notices, Recalls, Coverage, Sources). |
| 2. Merge | `megarecall_merge.ipynb` | Combines the scraper output with two externally supplied spreadsheets (Oregon and Massachusetts), normalizes dates and text, classifies product types, and writes the unified `all_recalls.csv` / `all_recalls.xlsx`. |
| 3. Analyze | `recall_cannanalysis.ipynb` | Buckets free-text recall reasons, tallies product types, pesticides and contaminants, ranks states, drills into the top states, and builds charts plus an interactive tile map. |

## Repository contents

| Path | Description |
|------|-------------|
| `all_recalls.csv`, `all_recalls.xlsx` | The merged, analysis-ready dataset |
| `ORrecalls.xlsx`, `MArecalls.xlsx` | Source spreadsheets for Oregon and Massachusetts (not scraped) |
| `cannacollector.ipynb` | State-by-state web scraper / document parser |
| `megarecall_merge.ipynb` | Merge and standardization notebook |
| `recall_cannanalysis.ipynb` | Wrangling, seaborn visualizations, and summary answers |
| `recall_outputs/` | Per-state scraper output, summary tables (`summary_*.csv`), figures (`*.png`), and `state_recall_map.html` |
| `recall_outputs/_previous/` | Timestamped snapshots of earlier scraper runs |

## Data

### States covered

- **Scraped (14):** California, Colorado, Maine, Michigan, Mississippi, Missouri, Montana, Nevada, New Jersey, New Mexico, New York, Ohio, Oklahoma, Washington
- **From supplied spreadsheets (2):** Oregon, Massachusetts

Record counts are very uneven: Massachusetts (~7,570), Missouri (~7,560) and Oklahoma (~5,190) account for most of the data, while Montana (6) and New Jersey (2) have only a handful.

### Schema (`all_recalls.csv`)

| Column | Description |
|--------|-------------|
| `recall_id` | Identifier for the source notice (one notice can list many products) |
| `recall_date` | Recall date, standardized to `YYYY-MM-DD` |
| `state` | State (lowercase, underscores) |
| `product_name` | Product description as published |
| `product_type` | Flower, Pre-roll, Vape / cartridge, Concentrate, Edible, Beverage, etc. |
| `route_category` | Inhalable, Ingestible, Topical, or Unknown |
| `recall_reason` | Reason as published (free text) |
| `notice_type` | Agency's notice category (e.g., voluntary recall) |
| `contaminant_categories` | Semicolon-separated: pesticide, microbial, heavy metal, residual solvent, mycotoxin |
| `pesticide_names` | Semicolon-separated named pesticides |
| `pesticide_detail` | Extra pesticide context where available |
| `notice_url` | Link to the source notice |
| `product_source` | Source page or file the row came from |

> **Unit of analysis.** One row is one recalled product (or published scope) within a notice, so a single notice can contribute thousands of rows. The analysis reports both **records** and distinct **notices** for this reason.

## Key findings (exploratory)

Figures come from `recall_cannanalysis.ipynb` and the CSVs in `recall_outputs/`.

- **Most common reason:** Testing violations / unreliable testing (37.0% of records with a stated reason), followed by track-and-trace (Metrc) violations (20.1%) and pesticide contamination (19.5%). By number of *notices*, pesticide contamination (115) and microbial / mold contamination (108) lead.
- **Most recalled product type:** Flower (44.0% of records), then pre-rolls (25.1%) and vape / cartridge products (12.6%). Inhalable products make up about 91% of all records.
- **Contaminants:** Pesticides account for 78.4% of tagged contaminant records, then microbial (17.3%) and heavy metals (2.5%).
- **Pesticides:** Spinosad (2,072 records) and ethephon (706) top the record counts, but chlorfenapyr appears in the most notices (25) across the most states (4).
- **States:** Massachusetts (~7,570 records) and Missouri (~7,560) are nearly tied for the most, followed by Oklahoma and Nevada. Montana and New Jersey have the fewest.
- **Drill-downs:** Because Massachusetts publishes no recall reasons, the notebook drills into Missouri as well as Massachusetts (see `05_drilldown_*.png`).

### Figures

All figures are written to `recall_outputs/`:

| File | Shows |
|------|-------|
| `01a`–`01c` | Recall reasons overall, by state (heatmap), and as a word cloud |
| `02a`–`02b` | Product types overall and by state |
| `03a`–`03b` | Top pesticides and contaminant categories |
| `04_recalls_by_state.png` | Records and notices per state |
| `05_drilldown_*.png` | Reasons and product types for the top states |
| `state_recall_map.html` | Interactive equal-tile map of recall counts by state (open in a browser) |

## Caveats

- **Single notices dominate some counts.** All Spinosad records come from one Nevada notice, and Oklahoma's "Improper Testing" is one notice covering thousands of products. Compare the `records` and `notices` columns before drawing conclusions.
- **Massachusetts reports no reasons**, so it is excluded from the reason analysis; its notice IDs also don't map to distinct notices the way other states' do.
- **Coverage is incomplete for some states.** The collection summary flags Colorado and Ohio as *partial index* and several others as *review*. Check `recall_outputs/collection_summary.csv` and each state's `Sources` sheet before comparing state totals.
- **Reason categories are keyword-based.** `recall_reason` is free text (~380 distinct strings), bucketed by ordered regex rules in the analysis notebook ("first matching rule wins"). Edit `REASON_RULES` to change the buckets.
- **States differ in what they publish and when,** so differences in counts reflect both real differences in recalls and differences in agency reporting practices.

## Getting started

**Requirements:** Python 3.10+ and JupyterLab or VS Code.

```bash
git clone https://github.com/pstajvidi/Cannabis-Recalls-Analysis.git
cd Cannabis-Recalls-Analysis
```

### Just explore the data

Open `recall_cannanalysis.ipynb`. It reads `all_recalls.csv` and writes outputs to `recall_outputs/`. The first cell installs `wordcloud` via conda; if you use pip, run `pip install wordcloud` instead. Other dependencies: `pandas`, `numpy`, `matplotlib`, `seaborn`.

### Re-run the full pipeline

1. **Collect.** Run `cannacollector.ipynb` top to bottom (the first cell installs `requests`, `beautifulsoup4`, `pandas`, `openpyxl`, `xlrd`, `pymupdf`, `xlsxwriter`). To test one state first, set `STATES_TO_RUN = ["Michigan"]`. A full run takes several minutes because California portal pages and large Missouri workbooks are fetched one by one. Each run keeps the previous results under `recall_outputs/_previous/`.
2. **Merge.** Run `megarecall_merge.ipynb`. It expects `recall_outputs/` plus `ORrecalls.xlsx` and `MArecalls.xlsx` in the project folder. Note that its base directory defaults to `~/Desktop/python/PH433/cannanalysis/` and falls back to the current directory, so adjust `BASE_DIR` if your layout differs.
3. **Analyze.** Run `recall_cannanalysis.ipynb`.

If an agency site blocks a request, the collector notebook explains how to save the page or PDF locally and map it in with `LOCAL_SOURCES`. It also has instructions for adding another state.

## Limitations and next steps

- Add more states and re-run the collector as agencies publish new notices.
- Replace the keyword classifier with a validated coding scheme for recall reasons.
- Normalize counts (e.g., per licensed facility or per sales volume) so states of different sizes can be compared fairly.

## License and data use

Recall notices are public records published by state regulatory agencies; each row links back to its source via `notice_url` / `product_source`. No license file is currently included in this repository. Add one if you plan to share or reuse the code.
