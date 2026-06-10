# AENE 2025 Budget Analytics — Capstone Submission
**Assessment 6: End-to-End Analytics Capstone**
**Dataset:** National Treasury Adjustments Estimates of National Expenditure 2025

---

## What is in this zip

```
aene_capstone/
├── data/
│   ├── source/                        # Original AENE CSV — do not edit
│   ├── stg_raw/aene_raw.csv           # Staged raw data (built by ingest script)
│   └── powerbi/                       # 5 CSVs ready to load into Power BI
│       ├── fact_budget_allocations.csv
│       ├── dim_department.csv
│       ├── dim_programme.csv
│       ├── dim_econ_class.csv
│       └── dim_budget_phase.csv
├── ingest/
│   ├── fetch_aene.py                  # Incremental ingest with watermark
│   └── watermark.json                 # Tracks rows loaded (row_count: 40819)
├── aene_dbt/
│   ├── dbt_project.yml
│   └── models/
│       ├── staging/
│       │   ├── stg_aene_budget.sql    # Cleaning, dedup, type casting
│       │   └── sources.yml
│       └── mart/
│           ├── dim_department.sql
│           ├── dim_programme.sql
│           ├── dim_econ_class.sql
│           ├── dim_budget_phase.sql
│           ├── fact_budget_allocations.sql
│           └── schema.yml             # 26 data quality tests
├── docs/
│   ├── data_quality_report.md
│   ├── powerbi_dax_measures.md
│   ├── accessibility_checklist.md
│   ├── sla_and_monitoring.md
│   └── prompt_reflection_log.md
├── postmortem/
│   └── incident_001.md
├── .github/workflows/
│   └── daily_ingest.yml               # GitHub Actions — daily schedule + alert
└── README.md
```

> `aene.duckdb` is not included in the zip — it is rebuilt by dbt in Step 5 below.
> The CSVs in `data/powerbi/` are pre-exported and can be loaded into Power BI immediately without running the pipeline.

---

## Prerequisites

| Tool | Version | Where to get it |
|------|---------|----------------|
| Python | 3.12 or later | python.org/downloads |
| pip packages | pandas, dbt-duckdb, duckdb | installed in Step 2 |
| Power BI Desktop | Latest | Microsoft Store or powerbi.com |
| Git | Any recent | git-scm.com |
| VS Code | Any recent | code.visualstudio.com |

---

## Setup — run these steps in order

### Step 1 — Unzip the project

Right-click `aene_capstone.zip` → **Extract All** → choose a folder, e.g. `C:\Projects\`

Open the extracted `aene_capstone` folder in VS Code: **File → Open Folder**

---

### Step 2 — Install Python dependencies

Open the VS Code terminal (`Ctrl + `` ` ``) and run:

```bash
pip install pandas dbt-duckdb duckdb
```

Verify:

```bash
dbt --version
```

You should see dbt-core and dbt-duckdb version numbers printed.

---

### Step 3 — Configure the dbt profile

Create a file called `profiles.yml` in your dbt home directory:

- **Windows:** `C:\Users\YOUR_NAME\.dbt\profiles.yml`
- **Mac / Linux:** `~/.dbt/profiles.yml`

Paste this content, updating the path to match where you unzipped:

```yaml
aene_dbt:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: C:\Projects\aene_capstone\data\aene.duckdb
      threads: 4
```

---

### Step 4 — Run the incremental ingest

From the `aene_capstone` root folder in the terminal:

```bash
python ingest/fetch_aene.py
```

Expected output:
```
[ingest] Loaded 40,819 new rows. Total in raw: 40,819.
```

This creates `data/stg_raw/aene_raw.csv` and writes `ingest/watermark.json`.
Running the script again will print `No new rows` — the watermark prevents reloading.

---

### Step 5 — Build the dbt models

```bash
cd aene_dbt
dbt run --full-refresh
```

Expected output — all 6 models green:
```
1 of 6 OK  stg_aene_budget          (view)
2 of 6 OK  dim_budget_phase         (table)
3 of 6 OK  dim_department           (table)
4 of 6 OK  dim_econ_class           (table)
5 of 6 OK  dim_programme            (table)
6 of 6 OK  fact_budget_allocations  (incremental)

Done. PASS=6 WARN=0 ERROR=0
```

---

### Step 6 — Run the data quality tests

```bash
dbt test
```

Expected output:
```
Done. PASS=26 WARN=0 ERROR=0 SKIP=0 NO-OP=0 TOTAL=26
```

All 26 tests must pass. See `docs/data_quality_report.md` for what each test checks.

---

### Step 7 — Verify the totals

```bash
cd ..
python3 -c "
import duckdb
con = duckdb.connect('data/aene.duckdb')
r = con.execute(\"\"\"
    SELECT SUM(value_zar)/1e9
    FROM main.fact_budget_allocations
    WHERE budget_phase='Adjusted appropriation'
\"\"\").fetchone()[0]
print(f'Total adjusted appropriation: R{r:,.1f} bn')
"
```

Expected output:
```
Total adjusted appropriation: R2,147.0 bn
```

---

## Building the Power BI report

The CSVs in `data/powerbi/` are pre-built and ready. Open Power BI Desktop and follow these steps:

1. **Get Data** → Text/CSV → load `fact_budget_allocations.csv`
2. Repeat for all 4 dimension CSVs (`dim_department`, `dim_programme`, `dim_econ_class`, `dim_budget_phase`)
3. Go to **Model view** → create relationships:
   - `fact[vote_number]` → `dim_department[vote_number]`
   - `fact[prog_key]` → `dim_programme[prog_key]`
   - `fact[econ_key]` → `dim_econ_class[econ_key]`
   - `fact[phase_key]` → `dim_budget_phase[phase_key]`
4. Add DAX measures — open `docs/powerbi_dax_measures.md` and paste each measure via **Home → New Measure**
5. Build 3 report pages using the visual config in `docs/powerbi_dax_measures.md`:
   - **Page 1 — Executive Summary:** 3 KPI cards + top-10 departments bar chart + current vs capital donut
   - **Page 2 — Department Drill-Down:** department slicer + programme matrix with conditional formatting
   - **Page 3 — Economic Classification:** treemap + detail table
6. Set accessibility: format each visual → **General → Alt text** → **View → Tab order**
7. Publish: **Home → Publish → My Workspace** (Dev stage)
8. In Power BI Service → **Deployment pipelines** → promote Dev → Test → Production

---

## Key numbers

| Metric | Value |
|--------|-------|
| Total adjusted appropriation 2024/25 | **R2,147.0 billion** |
| Total original appropriation | R2,122.7 billion |
| Net adjustment | +R24.3 billion (+1.1%) |
| Largest vote | National Treasury — R1,103.5 bn |
| Biggest % increase | Communications & Digital Technologies +89.0% |
| Biggest % decrease | Water and Sanitation −14.0% |
| Current spending share | 93.2% |
| Capital spending share | 6.3% |
| dbt models | 6 (1 staging view, 4 dimension tables, 1 incremental fact) |
| dbt tests | **26 / 26 passing** |

---

## Data quality findings

Four issues were found and resolved during development. Full details in `docs/data_quality_report.md`.

| # | Finding | Severity | Resolution |
|---|---------|----------|-----------|
| 1 | 5 genuinely identical duplicate rows in source CSV | Low | `ROW_NUMBER()` in staging keeps first occurrence |
| 2 | Capitalisation inconsistencies in Subprogramme names e.g. `"Corporate Services"` vs `"Corporate services"` | Low | `LOWER()` normalisation in `dim_programme.sql` |
| 3 | Scientific notation with comma decimal e.g. `1,06087E+11` causes silent NULL on `CAST` | Medium | `REPLACE(',','.')` before `TRY_CAST` in staging |
| 4 | Value column is in full Rand, not R thousands — a common misassumption for Treasury data | Medium | Multiplier removed; documented in model header and DQ report |

---

## Submission checklist

| Status | Deliverable | Location |
|--------|------------|----------|
| ✅ | Code and configuration | `aene_capstone/` in this zip |
| ✅ | Data quality report | `docs/data_quality_report.md` |
| ✅ | Accessibility checklist | `docs/accessibility_checklist.md` |
| ✅ | Prompt reflection log | `docs/prompt_reflection_log.md` |
| ✅ | SLA and monitoring definition | `docs/sla_and_monitoring.md` |
| ✅ | Blameless postmortem | `postmortem/incident_001.md` |
| ✅ | GitHub Actions pipeline | `.github/workflows/daily_ingest.yml` |
| ✅ | DAX measures reference | `docs/powerbi_dax_measures.md` |
| ⏳ | Power BI `.pbix` file | Build in Power BI Desktop → save as `aene_report.pbix` |
| ⏳ | Pipeline screenshots (Dev, Test, Rules, Prod) | Take in Power BI Service → `screenshots/` |
| ⏳ | Alert proof (email screenshot) | Take after Power Automate fires → `screenshots/` |
| ⏳ | Demo video link | Record ≤5 min → upload to Google Drive → paste link below |

**Demo video link:** *(paste your Google Drive link here)*

---

## Demo video outline (≤ 5 minutes)

| Time | What to show |
|------|-------------|
| 0:00–0:30 | Open VS Code — walk through the folder structure |
| 0:30–1:15 | Run `python ingest/fetch_aene.py` — show watermark.json updating |
| 1:15–2:00 | Run `dbt run && dbt test` — show 6 models OK and 26/26 PASS |
| 2:00–3:00 | Open Power BI — show all 3 report pages and demonstrate a drill-down |
| 3:00–3:45 | Power BI Service — show deployment pipeline Dev → Test → Production |
| 3:45–4:20 | GitHub Actions — trigger the workflow manually, show green run log |
| 4:20–4:45 | Power Automate — show the alert flow and a sample failure email |
| 4:45–5:00 | Point to docs/ — mention SLA, postmortem, accessibility checklist |

---

## Troubleshooting

**`dbt not found` after installation**
Close and reopen VS Code so the PATH update takes effect. Or run `python -m dbt run`.

**`profiles.yml not found` error**
The file must be at `C:\Users\YOUR_NAME\.dbt\profiles.yml` — not inside the project folder.

**DuckDB connector not listed in Power BI**
Use **Get Data → Text/CSV** and load from `data/powerbi/` — you do not need the DuckDB ODBC driver.

**`Loaded 0 new rows` on second ingest run**
This is correct — the watermark prevents duplicates. To force a full reload, delete `ingest/watermark.json` and re-run.

**dbt test failures after a full rebuild**
Run `dbt run --full-refresh` first, then `dbt test`. The incremental fact table can have stale rows if you ran `dbt run` (without `--full-refresh`) after changing the models.

---

## Supporting documents

| Document | What it covers |
|----------|---------------|
| `docs/data_quality_report.md` | 4 DQ findings, all 26 test results, risks and assumptions, freshness SLA |
| `docs/powerbi_dax_measures.md` | Every DAX measure and exact visual config for all 3 report pages |
| `docs/accessibility_checklist.md` | Microsoft Power BI accessibility checklist — fully completed |
| `docs/sla_and_monitoring.md` | Freshness targets, Power Automate alert setup, operational runbook |
| `docs/prompt_reflection_log.md` | 10-entry log of prompt iterations during development |
| `postmortem/incident_001.md` | Blameless postmortem for the Value unit misclassification incident |
