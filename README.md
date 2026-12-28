# Snowflake Usage Insights

![Python](https://img.shields.io/badge/Python-100%25-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Multi--Page%20App-FF4B4B?logo=streamlit&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-Data%20Cloud-29B5E8?logo=snowflake&logoColor=white)

A multi-page **Streamlit** application that provides visibility into **Snowflake account usage, compute consumption, and warehouse activity**. Built as a hands-on learning project and practical introduction to the Snowflake Data Cloud, this app explores how to connect Python data apps to Snowflake, query account metadata, and turn raw usage logs into interactive operational insights.

> Forked and customized from [`streamlit/snowflake-usage-app`](https://github.com/streamlit/snowflake-usage-app).

---

## What This Project Does

- **Multi-Page Usage Dashboard (`Home.py` & `pages/`):** Organizes Snowflake observability into dedicated views, including a landing overview (`Home.py`) and targeted compute analytics (`pages/01_🔹_Compute_insights.py`).
- **Warehouse & Compute Monitoring (`utils/`):** Modularizes helper queries and data-fetching logic to inspect Snowflake warehouse activity and compute credit usage.
- **Secure Credential Management (`.streamlit/`):** Uses Streamlit's `.streamlit/secrets.toml` pattern to manage Snowflake connection details cleanly outside application code.
- **Reproducible Python Environment (`Pipfile` & `Pipfile.lock`):** Locks dependencies with Pipenv so the app runs consistently across environments.

---

## Key Learnings (Introduction to Snowflake)

1. **Navigating Snowflake's Compute Model:** Learned how virtual warehouses drive compute consumption and why monitoring `Compute_insights` and warehouse usage is essential for cost optimization.
2. **Connecting Python & Streamlit to Snowflake:** Gained hands-on experience integrating a live cloud data warehouse with an interactive multi-page Streamlit frontend.
3. **Managing Secrets Safely in Data Apps:** Practiced configuring database credentials via `.streamlit/secrets.toml` (note: avoid committing live credentials to public repositories—use `.gitignore` and local/cloud secrets instead).
4. **Structuring Multi-Page Analytics Apps:** Organized entry points (`Home.py`), feature views (`pages/`), and reusable backend helpers (`utils/`) so new Snowflake insights can be added cleanly.

---

## Repository Structure

```text
snowflake-insights/
├── .streamlit/                  # Streamlit config & secrets template
├── pages/
│   └── 01_🔹_Compute_insights.py # Compute & warehouse usage analytics
├── utils/                       # Shared Snowflake query & data helpers
├── Home.py                      # Main Streamlit landing page
├── Pipfile                      # Python dependency specification
├── Pipfile.lock                 # Locked dependency versions
├── .gitignore
└── README.md
