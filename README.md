# Mario Zamudio – Portfolio

**Live site:** [www.mzamudio.com](https://www.mzamudio.com) · [mfzamudio.github.io](https://mfzamudio.github.io)

---

## About

Solution Architect and ML/Data Engineer based in Niagara Falls, ON, Canada. Currently working as a **Business Analyst at Scotiabank** (Technology Program Management & Transformation · IB Data Engineering), supporting cloud data platform enablement for International Banking — building on 15+ years of enterprise integration (IBM webMethods, Kubernetes/Helm), cloud delivery, and AI-assisted engineering across financial services and telecom.

Completed a **Master of Data Analytics** at the University of Niagara Falls Canada (GPA 4.13, President's Distinction List, 2024–2026). Capstone: production-grade ML system with Random Forest (AUC 0.98), K-Means segmentation, and a live Streamlit dashboard on Google BigQuery.

15 years of hands-on delivery for Bell Canada, AT&T, and Claro: Hadoop/Spark/Hive ETL (48+ hours → 2 hours), OpenShift/OpenStack provisioning (3 months → 2 days), Jenkins/Ansible CI/CD (10 days → 1 day).

---

## Design

Dark, sober "tech" theme — vanilla HTML/CSS/JS, no frameworks, no build step.

- **Palette:** near-black navy (`--bg #0a0e17`) with a single cyan→violet accent.
- **Type:** Space Grotesk (display) · Inter (body) · JetBrains Mono (labels/metrics).
- **Structure:** sticky header + dynamically-injected `partials/`; a home hero with animated particle-flow "delivery delta" metric cards; a blog-style **Writing** index. A sticky left **table-of-contents sidebar** is injected on `publications/`, `projects.html`, and `resume.html` (series nav for publications; in-page scroll-spy TOC for Projects and Resume).
- Fully token-driven in `style.css`, responsive (800px breakpoint), and respects `prefers-reduced-motion`.

---

## Featured Projects

| Project | Tools | Links |
|---------|-------|-------|
| [Data Analytics Library](projects/project-data-analytics-library.html) | Python, pandas, scikit-learn, matplotlib, pytest, GitHub Actions | [GitHub](https://github.com/mfzamudio/DataAnalyticsLibrary) |
| [Profit Erosion from E-Commerce Returns](projects/project-profiterosion.html) | Python, scikit-learn, BigQuery, Streamlit, GitHub Actions | [Live App](https://profiterosion.streamlit.app) · [GitHub](https://github.com/mfzamudio/unfc-mda-capstone-project) |
| [Hard Music Collection – Offline-First PWA](projects/project-hard-music-collection.html) | React 19, TypeScript, Vite PWA, IndexedDB, Gemini Vision, Discogs API, d3-geo, Google Drive API, Vitest | [Live PWA](https://mzamudio.com/hard-music-collection/) · [GitHub](https://github.com/mfzamudio/hard-music-collection) |
| [Warzone Armory – AI-Native Full-Stack](projects/project-warzone-armory.html) | Python, GitHub Actions, Claude Code, Vanilla JS | [Live App](https://mfzamudio.github.io/warzone-armory/frontend/) |
| [LR Presets Catalog](projects/project-lr-presets.html) | Python, Pillow, OpenCV, Chart.js, Claude Code | [Live Site](https://mfzamudio.github.io/lr-mz-presets) |
| [LAPD Crime Data Analysis](projects/project-lapdcrimes.html) | Python, Random Forest, EDA | — |
| [Traffic Accident Prediction](projects/project-accidents.html) | Python, Regression | — |
| [Global Trade Analytics](projects/project-global-trade-analytics.html) | Python, Tableau, Random Forest | — |
| [Sales Forecasting Dashboard](projects/project-salesforecast.html) | Power BI, DAX | — |
| [Electric Vehicles Analysis](projects/project-electricvehicles.html) | Python, Power BI | — |
| [Superstore Sales Analysis](projects/project-superstore-tableau.html) | Tableau | — |
| [Global Superstore Analysis](projects/project-global-superstore-tableau.html) | Tableau | — |
| [Global Orders & Profit Dashboard](projects/project-globalorders-tableau.html) | Tableau | — |
| [Spotify Top Songs Analysis](projects/project-spotify.html) | SPSS, Python | — |

### Other Projects

| Project | Tools |
|---------|-------|
| [Bicycle Store SQL Analysis](projects/project-bicycles.html) | SQL |
| [Bus Scheduling Optimization](projects/project-operations.html) | Python, LP solvers |
| [Sales Modeling & DAX](projects/project-powerbi1.html) | Power BI |
| [Iris Dataset Analysis](projects/project-iris.html) | Python, Power BI |
| [Housing Prices & Bike Sharing](projects/project-housing-bikeshare.html) | Python, Power BI |
| [Advanced Visualizations & Insights](projects/project-masterycheck1-tableau.html) | Tableau |
| [Heart Attack Risk Dashboard](projects/project-heartattack-tableau.html) | Tableau |
| [Sales Decline Analysis Dashboard](projects/project-salesdecline-tableau.html) | Tableau |

---

## Publications

**Learn the Pattern, Not the Product** — 12-Part Series (June 2026)
Platform-agnostic data engineering fundamentals that transfer across Snowflake, Databricks, BigQuery, and Microsoft Fabric. Each concept is explained "in 60 seconds," visualized with an animated particle-flow diagram, and mapped across all four platforms.

| Part | Title |
|------|-------|
| Landing | [Series Overview](publications/learn-the-pattern.html) |
| Part 1 | [Anatomy of a Data Platform](publications/pattern-data-platform-layers.html) |
| Part 2 | [Storage vs Compute](publications/pattern-storage-vs-compute.html) |
| Part 3 | [ETL vs ELT](publications/pattern-etl-vs-elt.html) |
| Part 4 | [Batch vs Streaming](publications/pattern-batch-vs-streaming.html) |
| Part 5 | [Data Modeling 101](publications/pattern-data-modeling-101.html) |
| Part 6 | [Dimensional Modeling & the Star Schema](publications/pattern-dimensional-modeling.html) |
| Part 7 | [Lake vs Warehouse vs Lakehouse](publications/pattern-lake-warehouse-lakehouse.html) |
| Part 8 | [Open Table Formats](publications/pattern-open-table-formats.html) |
| Part 9 | [Partitioning & Clustering](publications/pattern-partitioning-clustering.html) |
| Part 10 | [Data Quality & Testing](publications/pattern-data-quality.html) |
| Part 11 | [Orchestration & CDC](publications/pattern-orchestration-cdc.html) |
| Part 12 | [Governance, Catalog & Lineage](publications/pattern-governance-lineage.html) |

**The Modern Data Ecosystem** — 4-Part Series (June 2026)
A practitioner's guide to the three specialized engineering roles shaping data organizations.

| Part | Title |
|------|-------|
| Landing | [The Modern Data Ecosystem — Series Overview](publications/modern-data-ecosystem.html) |
| Part 1 | [The Evolution of Data Architecture](publications/data-evolution.html) |
| Part 2 | [Data Engineer: The Builder](publications/data-engineer.html) |
| Part 3 | [Data Architect: The Strategist](publications/data-architect.html) |
| Part 4 | [ML/AI Engineer: The Deployer](publications/ml-ai-engineer.html) |

**Descriptive Analytics Series** — *Data Analytics: Tackling the Data* (completed June 2026)
A 10-step walk-through of descriptive analytics: collecting, cleaning, transforming, filtering, segmenting, visualizing, comparing, reporting, finding patterns, and publishing. Each step has its own page with an animated particle-flow diagram and runnable Python/pandas + SQL examples, all tied to one synthetic retail dataset. The series closes with a companion notebook that runs all ten steps end-to-end.

| | |
|---------|-------|
| Landing | [Data Analytics: Tackling the Data](publications/descriptive-analytics.html) |
| Notebook | [Descriptive Analytics — End-to-End Pipeline](projects/descriptive-analytics-pipeline.ipynb) |

**Types of Analytics** — *completing the lifecycle* (June 2026)
Four **mini-series** that extend the descriptive series across the analytics lifecycle. Each has a landing page plus four detailed chapters, with **charts rendered by the example Python itself** (matplotlib/seaborn/scikit-learn on the shared synthetic retail dataset) and every statistic computed, not invented. Each cross-links the matching Data Analytics Library module. Figures are reproducible via `tools/charts/` (dev-only; regenerates all PNGs in `publications/images/analytics/`).

| Series (landing) | Chapters |
|---------|-------|
| [Visualization Analytics](publications/visualization-analytics.html) | chart selection · perceptual encoding · advanced charts · dashboard design |
| [Diagnostic Analytics](publications/diagnostic-analytics.html) | correlation · hypothesis testing (t-test, χ²) · drill-down · correlation ≠ causation |
| [Predictive Analytics](publications/predictive-analytics.html) | framing · train/test split & overfitting · regression · classification |
| [Prescriptive Analytics](publications/prescriptive-analytics.html) | scenarios · business rules · optimization (linprog) · feasible-not-just-optimal |

**Capstone** — *From Notebook to Platform Pipeline* (June 2026)
The bridge from an exploratory notebook (or the Data Analytics Library) to a scheduled production pipeline on Microsoft Fabric / Snowflake / Databricks / BigQuery — without rewriting the logic. Modularize, parameterize, package, orchestrate, plus a "same pattern, every platform" mapping table; ties the library to the Learn the Pattern series.

| | |
|---------|-------|
| Capstone | [From Notebook to Platform Pipeline](publications/from-notebook-to-platform-pipeline.html) |

**SQL for Every Data Platform** — 14-Part Series (July 2026)
The first skill any new platform assumes. Fundamentals (DDL/DML/DQL) through schema design, data cleaning, semi-structured/JSON data, the query cookbook, Slowly Changing Dimensions & incremental loading, performance tuning, simulating a platform locally with dbt, procedural SQL (stored procedures/triggers), choosing a database (including in-memory options), and a "same query, every platform" comparison across BigQuery, Snowflake, Databricks, Fabric, and Redshift — closing with a consolidated common-errors-and-fixes reference. Written at reference depth (not a quick skim): every concept explained with a runnable example, every code sample backed by an executed notebook cell. Code companion: [`sql-for-data-platforms`](https://github.com/mfzamudio/sql-for-data-platforms) — 14 runnable Jupyter notebooks (SQLite/DuckDB, no server required) plus a working dbt-duckdb project.

| Part | Title |
|------|-------|
| Landing | [Series Overview](publications/sql-for-every-data-platform.html) |
| Part 1 | [SQL Fundamentals: DDL, DML, DQL](publications/sql-fundamentals.html) |
| Part 2 | [Designing the Schema: Star vs. Snowflake](publications/sql-schema-design-star-snowflake.html) |
| Part 3 | [Joins & Aggregations](publications/sql-joins-aggregations.html) |
| Part 4 | [Subqueries, CTEs & Window Functions](publications/sql-subqueries-ctes-window-functions.html) |
| Part 5 | [Data Cleaning & Formatting with SQL](publications/sql-data-cleaning-formatting.html) |
| Part 6 | [Semi-Structured Data & JSON in SQL](publications/sql-json-semi-structured-data.html) |
| Part 7 | [The Query Cookbook: Day-to-Day Patterns](publications/sql-query-cookbook.html) |
| Part 8 | [Slowly Changing Dimensions & Incremental Loading](publications/sql-scd-incremental-loading.html) |
| Part 9 | [Query Performance & Tuning](publications/sql-performance-tuning.html) |
| Part 10 | [Simulating a Platform Locally (dbt & Governance)](publications/sql-local-simulation.html) |
| Part 11 | [Procedural SQL: Stored Procedures, Triggers & PL/SQL](publications/sql-procedural-plsql-tsql.html) |
| Part 12 | [Same Query, Every Platform](publications/sql-syntax-across-platforms.html) |
| Part 13 | [Choosing Your Database](publications/sql-choosing-your-database.html) |
| Part 14 | [SQL Style & Best Practices](publications/sql-style-best-practices.html) |
| Code | [sql-for-data-platforms — GitHub](https://github.com/mfzamudio/sql-for-data-platforms) |

**Practical AI: From Foundations to Enterprise** — 12-Part Series (December 2026)
A vendor-agnostic AI series designed in four incremental stages: accessible fundamentals and public/local tools for any reader (Stage 1, Parts 1–4), applied data analysis, RAG, and agents (Stage 2, Parts 5–7), corporate privacy, deployment models, and production governance (Stage 3, Parts 8–10), and AI pricing, cost control, budgeting, and an interactive vanilla-JS cost estimator (Stage 4, Parts 11–12).

| Part | Title |
|------|-------|
| Landing | [Series Overview](publications/practical-ai.html) |
| Part 1 | [How Modern AI Actually Works](publications/ai-how-it-works.html) |
| Part 2 | [What AI Can Do Today (and Where It Still Fails)](publications/ai-capabilities-and-limits.html) |
| Part 3 | [Getting Started: Public & Easy-to-Use AI Tools](publications/ai-getting-started-tools.html) |
| Part 4 | [Prompting Patterns That Transfer Everywhere](publications/ai-prompting-patterns.html) |
| Part 5 | [AI for Everyday Data Analysis](publications/ai-everyday-data-analysis.html) |
| Part 6 | [Projects, Custom Workflows & RAG Explained Simply](publications/ai-workflows-and-rag.html) |
| Part 7 | [AI That Acts: Tools, Connectors & Agents](publications/ai-tools-and-agents.html) |
| Part 8 | [Corporate Readiness: Privacy, Security & Shadow AI](publications/ai-corporate-privacy-security.html) |
| Part 9 | [Deployment Patterns: SaaS, API, Cloud or Local](publications/ai-deployment-patterns.html) |
| Part 10 | [Quality & Governance in Production](publications/ai-quality-and-governance.html) |
| Part 11 | [AI Pricing & Subscriptions Decoded](publications/ai-pricing-and-subscriptions.html) |
| Part 12 | [Cost Control, Budgeting & Interactive Calculator](publications/ai-cost-control-budgeting.html) |

---

## Technical Skills

- **Languages & ML:** Python, SQL, R, scikit-learn, Pandas, NumPy, Java, Shell, C++
- **Data Engineering:** PySpark, Apache Airflow, dbt, Apache Kafka, AWS Kinesis, Snowflake, Google BigQuery, Databricks, Delta Lake, Apache Iceberg
- **AI & LLM Engineering:** Claude, Claude Code, LangChain, LangGraph, Pinecone, Weaviate, MLflow, FastAPI, LangSmith, deepeval, Prompt Engineering, RAG
- **BI & Visualization:** Power BI (DAX), Tableau, Streamlit, Chart.js, MicroStrategy, Jupyter, SPSS
- **Cloud:** AWS (ECS, EKS, Lambda, S3, Glue, Kinesis), Azure, GCP, OpenStack, OpenShift
- **DevOps & IaC:** Docker, Podman, Kubernetes, Helm, Terraform, Jenkins, Ansible, Maven, GitHub Actions
- **Databases:** Oracle 19c, PostgreSQL, MySQL, Vertica, SQL Server, TimesTen
- **Observability:** Prometheus, Grafana, Elasticsearch, Kibana
- **Architecture:** TOGAF, Data Mesh, Medallion Architecture, DAMA-DMBOK, SOA, ESB, Microservices, API Gateway, TM Forum SID
- **Integration:** IBM webMethods, TIBCO EAI/BPM, Siebel CRM, Salesforce

---

## Education & Certifications

- Master of Data Analytics – University of Niagara Falls Canada (2024–2026, completed) · GPA 4.13 · President's Distinction List
- Bachelor of Electronic Engineering – Universidad Nacional de Colombia (1996–2002) · WES evaluated, Canada
- Certified SAFe® 6 Product Owner/Product Manager – Scaled Agile (2023)
- webMethods API Management Technical Sales Intermediate – IBM (Oct 2025)
- webMethods Hybrid Integration Sales Foundation – IBM (Nov 2025)
- webMethods Hybrid Integration Intermediate – IBM (Nov 2025)
- Microsoft Azure AI Essentials Professional Certificate – in progress (2026)

---

## Contact & Links

| Platform | Link |
|----------|------|
| Email | [mzamudio@gmail.com](mailto:mzamudio@gmail.com) |
| LinkedIn | [linkedin.com/in/mzamudio](https://linkedin.com/in/mzamudio) |
| GitHub | [github.com/mfzamudio](https://github.com/mfzamudio) |
| Portfolio | [www.mzamudio.com](https://www.mzamudio.com) |

**CV:** [`CV - MARIO ZAMUDIO.pdf`](./CV%20-%20MARIO%20ZAMUDIO.pdf)

---

*Static site — HTML/CSS/JS, dark theme, published via GitHub Pages. Last updated: December 2026.*
