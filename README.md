# STEM Pathways Dashboard

Counselors, college advisors and education leaders can use this dashboard to explore STEM degrees awarded by Illinois colleges. It helps an advisor find colleges in a student’s field, compare degrees at one institution and share a shortlist for a follow-up conversation.

**[Open the live Version 2 dashboard](https://stem-pathways-dashboard.vercel.app/) · [Open the data cleaning notebook in Google Colab](https://colab.research.google.com/github/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/1cccfa9824591d6fc0a63ca69856d1b9f9f8e579/notebooks/clean_ipeds.ipynb)**

## Final submission

| Material | What it contains |
|---|---|
| [Version 2 enhancements and recommendations](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c6ec97310a0e28b9c7472ced5e3333ea669f2df6/docs/reports/Version-2-Enhancements-and-Recommendations.docx) | A one-page summary of the chart, filter and data changes, graph design references and two recommended improvements. |
| [Final presentation with voiceover](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c6ec97310a0e28b9c7472ced5e3333ea669f2df6/docs/reports/STEM-Pathways-Version-2-Narrated.pptx) | Seven narrated slides that follow a counselor’s advising question through the dashboard. Download and open in PowerPoint Slide Show to hear the narration. |
| [Watch or download the walkthrough](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c6ec97310a0e28b9c7472ced5e3333ea669f2df6/docs/reports/STEM-Pathways-Version-2-Walkthrough.mp4) | The same presentation as a 3-minute-5-second video with audio. |
| [Cleaning notebook on GitHub](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/1cccfa9824591d6fc0a63ca69856d1b9f9f8e579/notebooks/clean_ipeds.ipynb) | The executed notebook with the cleaning steps, row counts and verification results. |

## How to use the dashboard

The dashboard opens on **Overview** with the five most recent award years, 2021–2025. Select **Show full history** to extend the view to 2016–2025. STEM field, degree level, city and institution control each accept multiple choices. The year selectors set a continuous period.

| Advising question | Where to look |
|---|---|
| How have Illinois STEM awards changed over time? | **Overview** shows annual counts and the change between endpoints. Switch between **Fit to selected values** and **Start at zero**, or open the exact-value table. |
| Which STEM fields grew fastest over a selected period? | **STEM fields** shows growth between the selected start and end years. A single year has no growth rate. |
| How do associate, bachelor’s and master’s awards compare? | Use the degree-level chart on **Overview**, or select multiple levels on **Institutions** to compare them within one college. |
| Which colleges award the most degrees in a field? | Filter **Overview** by field, then read **Share of degrees awarded**. Selecting a named college opens its profile. **Compare** puts up to three colleges side by side. |
| What does a particular college’s STEM profile look like? | Search by name on **Institutions** for its trend, field mix and field-by-degree table. **Map** locates colleges with matching awards. |

**Try a comparison.** On **Institutions**, choose **University of Illinois Chicago**, select computing and engineering, and check bachelor’s and master’s for 2021–2025. The table shows 2,517 computing bachelor’s awards and 2,745 engineering bachelor’s awards, with the master’s counts alongside. Use **Copy selection link** to reopen that view, **Download matching CSV** for the underlying rows or **Print advising brief** for a meeting.

## Data sources and scope

The [NCES IPEDS Data Center](https://nces.ed.gov/ipeds/use-the-data) supplies annual **Completions** and **Institutional Directory** files. The pipeline joins records by institution ID (UNITID) and award year. The [source manifest](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c6ec97310a0e28b9c7472ced5e3333ea669f2df6/data/source-manifest.json) records the 20 archives, selected CSV members and checksums.

| Coverage | Version 2 snapshot |
|---|---|
| Geography and years | Illinois, 2016–2025. Counts through 2024 are revised. The 2025 counts are provisional. |
| Degree levels | Associate, bachelor’s and master’s. |
| STEM fields | Computing and information sciences (11), engineering (14), engineering technologies (15), biological and biomedical sciences (26), mathematics and statistics (27), and physical sciences (40). |
| Size | 243,002 awards across 4,746 aggregate records. The directory includes 332 historical institutions. Of those, 124 reported positive awards in scope. |
| Counting rule | Sum first-major total awards from six-digit CIP detail. Exclude subtotals. Preserve reported zeros and distinguish them from missing records. |

The numbers measure degrees awarded. They do not measure enrollment, unique students, program quality or job placement. City and institution control follow each award year’s directory. Map coordinates use each college’s latest directory record in the snapshot. **About the data** explains these limits and the 2020 change in program classification.

## Local setup

The frontend uses React, Vite and Recharts. Use Node.js 24 and npm. The cleaned JSON and CSV files are included, so the dashboard can run without Python or a database.

```bash
git clone https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard.git
cd STEM-Pathways-Dashboard
git switch --detach c6ec97310a0e28b9c7472ced5e3333ea669f2df6
npm ci
npm run dev
```

Open the local URL Vite prints. The pinned commit contains the Version 2 app, data and presentation files. To run the frontend checks and preview a production build:

```bash
npm test
npm run build
npm run preview
```

## Reproducing the data

Open the [Colab notebook](https://colab.research.google.com/github/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/1cccfa9824591d6fc0a63ca69856d1b9f9f8e579/notebooks/clean_ipeds.ipynb) in a fresh runtime and choose **Runtime → Run all**. It checks out the published pipeline, verifies source checksums and reproduces the six exports in `public/data/`.

For a local rebuild, use Python 3.11 or 3.12. From the repository root, create a virtual environment with `python -m venv .venv` and activate it using `source .venv/bin/activate` on macOS/Linux or `.venv\Scripts\Activate.ps1` in Windows PowerShell. Then run:

```bash
python -m pip install -r requirements.txt
python scripts/build_data.py
python scripts/verify_data.py
python scripts/verify_questions.py
python scripts/review_cip.py
```

The [independent reconciliation](https://github.com/APS-Data-Technologies/STEM-Pathways-Dashboard/blob/c6ec97310a0e28b9c7472ced5e3333ea669f2df6/docs/qa/full-source-check.json) accounts for all 4,746 records and 243,002 awards. The 21 frontend and data tests include 1,540 combinations of field, degree level and year range.

## Team members

APS Data Technologies × Judson University · Team B. The table records each person’s area of responsibility. The implementation was prepared with AI assistance on the project lead’s behalf.

| Team member | Role | Major work |
|---|---|---|
| Sri Dhanush Reddy Kondapalli | Product Owner / Project Lead and Frontend | Coordinated scope and demo feedback. Owned React navigation, shared filters, institution comparisons, exports and saved selections. |
| Twinkle Mohan | UX/UI and Data Visualization | Owned the Figma wireframes, chart layouts, map view and accessible tables for checking exact values. |
| Yoshna Bandi | Data Engineer | Owned the IPEDS source data, annual institution joins, cleaning notebook, reproducible exports and data validation. |
| Shraddha Patel | QA and Documentation | Owned regression and export checks, validation records, the counselor guide and handover documentation. |
