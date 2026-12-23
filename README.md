# Hi, I'm Fernando 👋

Data engineer working remotely from Brazil. I build batch pipelines and data products end to end: ingestion from APIs and databases with Python and SQL, orchestration with Airflow, Docker for deployment, and REST APIs, Streamlit and Power BI to put the data in people's hands. Right now I'm adding AWS (S3 and Athena, built with Terraform) and Spark through the project below (dbt, DuckDB and Terraform are already in it).

**Open to remote Data Engineer roles**, with good overlap with US hours. You can reach me on [LinkedIn](https://linkedin.com/in/fmaron).

## What I'm building now

**[us-power-weather](https://github.com/fernando-maron/us-power-weather)**: how does weather drive electricity demand in the US? A batch pipeline (a daily Airflow run in Docker) that joins hourly grid demand from the EIA API with hourly weather from Open-Meteo for five US grid areas.

```mermaid
flowchart LR
    A[EIA API<br/>hourly demand] --> C[Python ingestion<br/>pagination, retries]
    B[Open-Meteo<br/>hourly weather] --> C
    C --> D[(Bronze<br/>raw JSON)]
    D --> E[(Staging, dbt<br/>typed, deduplicated, UTC)]
    E --> F[(Gold, dbt<br/>star schema)]
    F --> G[Dashboard]
    H[Airflow in Docker<br/>daily and weekly runs] -.-> C
```

Progress towards the first version (January 2027):

- [x] Source check: polled both APIs for 36 hours. Found that EIA revises about 5% of recent hours (only in the first 2 days), that the weather API fills in hours that haven't happened yet, and that both APIs time out sometimes, so the pipeline needs retries
- [x] Repo, tooling and CI: ruff, pytest, secret scanning, GitHub Actions checks on every pull request, and a protected `main` branch (a pull request and a passing check are required)
- [ ] CD: automatic deploy with GitHub Actions (infrastructure and dashboard), once they exist
- [x] Demand ingestion from the EIA API, with paging, retries and logs that never leak the API key, and raw files kept exactly as received (bronze)
- [x] Weather ingestion from Open-Meteo, saved raw like the demand, and joined to demand in one table with a chart of demand against temperature
- [x] History back to 2024-01-01: three years, 26,089 hours for each of five grid areas, with the gaps and bad values in the source documented, not filled in
- [x] Silver and a first gold table with dbt (demand next to EIA's forecast, with tests), and a first chart that marks the hours EIA may still revise
- [x] Weather in the gold layer and the dbt star schema: two fact tables, three dimensions and a join table, with 42 dbt checks
- [x] dbt staging replaces the Python silver step: same rows on the real data, and the old tests were ported before the old code was deleted
- [x] Documentation so far: three short decision records (star schema, staging in dbt, Airflow setup) and a dbt docs site with the lineage graph
- [x] Airflow in Docker: a daily DAG (fetch 4 days, then dbt) and a weekly 30-day one, with retries; a missed day is covered by the next run, and a test shows that reruns leave the tables identical
- [x] First AWS step: a private, encrypted S3 bucket created with Terraform (found that the account's organization blocks one region, and moved to another), with the raw files copied in
- [ ] Athena over the S3 files, and the same dbt models running there
- [x] Tests (pytest and dbt tests) running in CI on every pull request: dbt runs on tiny fake data, so a broken model cannot be merged
- [ ] README with the architecture, tool choices, real volumes and the limits of the data

Next: Athena on the S3 data, then a Streamlit dashboard, Spark, and European data to look at how weather drives electricity prices.

## What I've done

Three years as a data engineer and analyst for a retail and distribution network with 10+ stores and about 20k SKUs, fully remote from Brazil since 2025:

- Brought Python, Airflow and Docker to a team that worked in Excel and SQL Server, then designed and operated about 25 production Airflow DAGs with retries and email alerts.
- Rebuilt the purchasing recommendation engine as a REST API (Flask). Generation time fell from about 75 minutes to 3 minutes.
- Rolled out stock levels based on each store's own demand: store inventory fell by about 40% with no impact on sales.
- Replaced a yearly average with regression for trending SKUs: forecast error (WAPE) fell from 27% to 15% in a backtest.

That code belongs to the company, so it isn't public here.

## Stack

- **Daily, in production:** Python (pandas), SQL (SQL Server), Apache Airflow, Docker, Git, Linux
- **Also used:** REST APIs (Flask), Streamlit, Power BI, pytest, scikit-learn; dbt, DuckDB and Terraform in my portfolio project
- **Learning now:** AWS (S3 and Athena), Spark

## Earlier work (data science, 2023)

- [energy-economic-growth](https://github.com/fernando-maron/energy-economic-growth): impact of renewable energy adoption on GDP
- [petropredict](https://github.com/fernando-maron/petropredict): predicting Petrobras share prices with an MLP model

## Background

BSc in Physics, Astrophysics and Cosmology (University of Portsmouth) and a Postgraduate Diploma in Astrophysics (UCL), where I modelled galaxy dynamics in Python on large datasets. Fluent in English, native in Portuguese.

Fun fact: I still say please and thanks to AI assistants.
