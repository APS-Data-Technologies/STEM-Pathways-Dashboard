# STEM Pathways Dashboard

[Open the live Version 2 dashboard](https://stem-pathways-dashboard.vercel.app/) · [GitHub repository](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard)

Counselors and college advisors can use this Illinois dashboard to see which institutions awarded degrees in a STEM field, compare degree levels and prepare a shortlist for a student conversation. It uses public NCES IPEDS award counts. The frontend runs on React, Vite and Recharts. A Python pipeline prepares the data.

## First visit

1. Open **Overview**. The initial view covers 2021–2025. Select **Show full history** for 2016–2025.
2. Choose one or more STEM fields, degree levels, cities or institution controls. Start and end years define one continuous period.
3. Select a college in the awards-share legend, or open **Institutions** and search by name. Use its field-by-degree table to compare programs within that college.
4. Open **Compare** for up to three institutions, or **Map** to see where the matching colleges are located.
5. Choose **Copy selection link**, **Download matching CSV** or **Print advising brief** to take the results into a meeting. On Compare, the CSV covers the selected colleges.

[Counselor guide](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c892d05161c2ba0146bb87ee884f9028b5e3d75a/docs/user-guide.md) · [Version 2 release notes](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c892d05161c2ba0146bb87ee884f9028b5e3d75a/docs/advising-charts.md) · [Data contract](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c892d05161c2ba0146bb87ee884f9028b5e3d75a/docs/data-plan-and-contract.md) · [Design notes](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c892d05161c2ba0146bb87ee884f9028b5e3d75a/docs/design.md) · [Original project deliverables](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c892d05161c2ba0146bb87ee884f9028b5e3d75a/docs/deliverables.md)

## What people can do

Use **Overview** for annual awards, field and degree-level totals, leading institutions and a short summary of the current selection. **STEM fields** ranks endpoint growth and lets users sort by growth, total or name. **Institutions** searches the historical directory and shows one college's profile. **Compare** puts up to three institutions beside one another. **Map** plots institutions with matching awards using their directory coordinates. **About the data** explains the counting rules and limits.

Field, degree level, start/end award years, city and institution control work together. Quick-start buttons show the latest computer science bachelor's awards or the full historical period. Users can share the current selection, download its CSV, print an advising brief and open exact-value chart tables. Missing records remain distinct from reported zero counts.

City and control use each award year's directory. Map coordinates use the latest directory record in the snapshot. Institution comparisons describe award volume, not program quality or admission chances.

## Data snapshot

| Item | Coverage |
|---|---|
| Region | Illinois |
| Award years | 2016–2025. The default view is 2021–2025 |
| STEM families | 11, 14, 15, 26, 27, 40 |
| Degrees | Associate, bachelor's, master's |
| Aggregate records | 4,746 |
| Degrees awarded | 243,002 |
| Directory institutions | 332 historical institutions; 124 with positive scoped awards |
| Counting | First majors, six-digit CIP detail, CTOTALT; no subtotal double counting |

All six JSON/CSV exports are below 2 MB each. The official CIP crosswalk review found two moves within family 15 and none across the selected family boundaries. The app retains a classification-change warning. Award years through 2024 use revised files. NCES released provisional 2025 awards in July 2026. The source manifest identifies the exact archive member used for each year.

## Data sources

The [NCES IPEDS Data Center](https://nces.ed.gov/ipeds/use-the-data) supplies annual Completions files (CYYYY_A) and Institutional Characteristics directory files (HDYYYY). Awards are joined to the directory for the same year by UNITID. The [source manifest](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c892d05161c2ba0146bb87ee884f9028b5e3d75a/data/source-manifest.json) records all 20 ZIP URLs, file members and checksums. The [cleaning notebook](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c892d05161c2ba0146bb87ee884f9028b5e3d75a/notebooks/clean_ipeds.ipynb) documents how the exports are produced. City and institution control describe the award year. The map uses the most recent directory coordinates in the snapshot.

## Local setup

Node 24 and npm are recommended. Python 3.11 or newer is needed only to rebuild the data.

```bash
git clone https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard.git
cd STEM-Pathways-Dashboard
# Reproduce the source snapshot used for the public Version 2 build:
git switch --detach c892d05161c2ba0146bb87ee884f9028b5e3d75a
npm ci
npm run dev
```

Open the URL Vite prints. The cleaned data ships with the app, so no raw download is needed for normal use. The pinned commit reproduces the submitted app. Use the reviewed main branch for subsequent development.

```bash
npm test
npm run build
npm run preview
```

## Rebuild and validate data

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python scripts/build_data.py
python scripts/verify_data.py
python scripts/verify_questions.py
python scripts/review_cip.py
python scripts/run_notebook.py
```

The notebook verifies the source checksums and then reproduces the six committed exports byte for byte. The in-process IPython runner executes all seven code cells and saves real outputs. Raw ZIPs stay in ignored `data/raw/`; use `--offline` on the build command to reuse them. An upstream checksum change requires an explained snapshot update and new checks, not a silent override.

Version 2 reconciles all 4,746 exported award records to the source and checks 1,540 field, degree and year-range combinations. The historical QA and reports folder also contains the original version 1 review evidence.

## Team and ownership

| Person | Role | Implemented area and evidence |
|---|---|---|
| Sri Dhanush Reddy Kondapalli | Product Owner / Project Lead + Frontend | Product questions, React pages, shared filters, comparisons, export and saved selections in `src/App.jsx`, `src/data.js`, `docs/product-plan.md` |
| Twinkle Mohan | UX/UI + Data Visualization | Charts, summaries, comparison presentation, location view and accessible tables in `src/components/`, `src/styles.css`, `docs/design.md` |
| Yoshna Bandi | Data Engineer | Raw-source rules, annual joins, schema, crosswalk review, deterministic exports and notebook in `scripts/`, `data/`, `notebooks/` |
| Shraddha Patel | QA & Documentation | Independent checks, browser evidence, bug ledger, user guide, demo and release documentation in `tests/`, `docs/qa/`, `docs/` |

The lead combines Product Owner and Frontend. This implementation was prepared with AI assistance on the lead's behalf. The table assigns responsibility for reviewing and explaining the work; it does not claim that each person personally authored every listed change. Each role report explains the actual artifacts and the review still required.

## GitHub and release process

Everyone uses their own account for genuine changes or reviews. There is no need to upload four copies of the project. Follow the [team GitHub guide](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c892d05161c2ba0146bb87ee884f9028b5e3d75a/docs/github-team-guide.md). One other teammate must approve the integration PR before merge. 
