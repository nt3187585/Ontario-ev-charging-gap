# Charging the Gap: EV Adoption vs. Public Charging Infrastructure in Ontario

BSMM.8730 Data Acquisition and Management – Group Project, Fall 2026, University of Windsor
Instructor: Dr. Andreas S. Maniatis · **Team #8**

| Member | Role |
|---|---|
| Nidhi Chetankumar Tandel | Project Manager / Scrum Master, Data Engineer |
| Temitope Lawal | Data Analyst and BI Developer (Power BI) |
| Shiv Hari Kulhari | Developer – news-release scraper and EV projection |

**Project management (Jira, Scrum):** https://ontario-ev-gap.atlassian.net/jira/software/projects/SCRUM/boards/1
**Repository:** https://github.com/nt3187585/Ontario-ev-charging-gap

## What this project does
Measures, for each of Ontario's 521 forward sortation areas (FSAs), whether public charging keeps
pace with electric-vehicle (EV) adoption. It combines three kinds of data:

| Type | Source | How it is acquired |
|---|---|---|
| Structured | Ontario EV registrations by FSA (13 quarterly CSVs), StatCan population and vehicle registrations | CSV download + web scraper 1 (catalogue links) |
| Semi-structured | NLR / NRCan Alternative Fuel Stations API (4,608 Ontario stations) | REST API, JSON |
| Unstructured | Government of Canada news releases on EV-charger funding | Web scraper 2 + regex text extraction |

Everything is stored in a **MySQL** database (`ev_charging_gap`, 7 tables + 2 views) and presented in a
**Power BI** dashboard (map, gap ranking, trends, projection, funding).

**Key results (2026-Q2):** 274,224 EVs and 12,455 public ports assigned to an FSA → 22.0 EVs per port
(14.4 in 2023-Q1); 63 FSAs have EVs but no public port; Central Ontario is the most underserved region
(32.2 EVs per port). The linear projection reaches 338,763 EVs by 2027-Q2.

## Repository structure
| Folder / file | Contents |
|---|---|
| `src/` | Python pipeline, run in numeric order (fully commented) |
| `sql/01_create_schema.sql` | Schema only: 7 tables, keys, indexes, 2 views |
| `sql/ev_charging_gap_dump.sql` | **Self-contained database** (schema + all data) – import this |
| `sql/03_verify_queries.sql` | Row counts, integrity check and the dashboard queries |
| `data/raw/` | Original downloaded files (never edited) + news-release URL list and text |
| `data/processed/` | Cleaned tables, analysis results, `build_log.txt` (quality checks) |
| `notebooks/` | Google Colab version of acquisition + wrangling (runs in the browser) |
| `dashboard/` | Power BI file `Charging_the_Gap.pbix` and page screenshots |
| `figures/` | Charts used in the final report |
| `docs/` | D.1–D.5 deliverables (requirements, design, deployment, user guide, final report) |

## Pipeline
| Step | Script | Output |
|---|---|---|
| 1 | `src/01_get_ontario_ev_stations.py` | Station JSON + flattened CSV (needs `NLR_API_KEY`) |
| 2 | `src/02_scrape_catalogue_links.py [--download]` | Quarterly EV CSV links (and missing quarters) |
| 3 | `src/03_scrape_news_releases.py` | Scraped federal news releases (JSON lines) |
| 4 | `src/04_wrangle_integrate.py` | Cleaned tables, spatial join, quality log |
| 5 | `src/05_extract_funding.py` | `funding_announcements.csv` (regex extraction) |
| 6 | `src/06_analysis_projection.py` | Gap score, projection, back-test, figures |
| 7 | `src/07_export_mysql_dump.py` | `sql/ev_charging_gap_dump.sql` |
| 8 | `src/08_benchmark_queries.py` | Query timings at 1x–25x data size (optional) |

## Quick start (about 10 minutes)
1. **Just look at the results:** open `dashboard/Charging_the_Gap.pbix` in Power BI Desktop (Windows, free).
2. **Load the database:** MySQL Workbench → *Server → Data Import → Import from Self-Contained File* →
   `sql/ev_charging_gap_dump.sql` → *Start Import*. Then run `sql/03_verify_queries.sql`.
3. **Re-run the pipeline:**
   ```bash
   pip install -r requirements.txt
   python src/04_wrangle_integrate.py
   python src/05_extract_funding.py
   python src/06_analysis_projection.py
   python src/07_export_mysql_dump.py
   ```
   Steps 1–3 download fresh data from the internet; steps 4–7 work offline on `data/raw`.
4. **No installation:** open [`notebooks/03_run_pipeline_in_colab.ipynb` in Google Colab](https://colab.research.google.com/github/nt3187585/Ontario-ev-charging-gap/blob/main/notebooks/03_run_pipeline_in_colab.ipynb) and choose *Runtime → Run all*.

Full instructions: `docs/D4.4_Deployment_Document_Team8.docx` and `docs/D4.5_User_Guide_Team8.docx`.

## Data sources and licences
See [`data/README.md`](data/README.md). All data are open government data (Open Government Licence –
Ontario / Canada, StatCan Open Licence; NLR data is public U.S. government data).
The FSA boundary shapefile (162 MB) is too large for GitHub; download it from StatCan (link in `data/README.md`).

## Security
API keys and database passwords are never committed. The API key is read from the `NLR_API_KEY`
environment variable; Power BI connects with a read-only MySQL user (see `sql/03_verify_queries.sql`, query 9).
