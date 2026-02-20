# macrodata# Macrodata API

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Dagster](https://img.shields.io/badge/Dagster-654FF0?style=for-the-badge&logo=dagster&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Hetzner](https://img.shields.io/badge/Hetzner-D50C2D?style=for-the-badge&logo=hetzner&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

![Status](https://img.shields.io/badge/status-in_development-yellow?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

**A containerized modern data stack that ingests, transforms, and serves German macroeconomic data — with LLM-powered narrative generation and a public API.**

---

## Project Brief

Macrodata API is a production-grade data platform that aggregates German macroeconomic indicators from official statistical sources, transforms them through a dbt-modeled warehouse, enriches them with econometric analysis and LLM-generated narratives, and serves the results through both a public REST API and a React-based dashboard.

The system runs as a fully containerized stack on a single VPS, orchestrated with daily update jobs — demonstrating end-to-end ownership of a modern analytics engineering pipeline in production.

### Core Objectives

- **Ingest** macroeconomic time series from multiple official German and European data sources (Destatis, Bundesbank, ECB, Eurostat)
- **Transform** raw data into analysis-ready models using dbt with full lineage, testing, and documentation
- **Analyze** trends using econometric and statistical methods, storing computed metadata and model outputs
- **Narrate** key findings through LLM-powered narrative generation (market summaries, trend commentary)
- **Serve** current and historical data via a documented public REST API with rate limiting
- **Visualize** indicators and narratives in a React dashboard with daily refresh

> **🚧 Under active development.** Setup instructions and API documentation will be added as components are deployed.

---

## Architecture

```mermaid
flowchart TB
    subgraph Sources["📡 Official Data Sources"]
        DESTATIS[Destatis API]
        BUBA[Bundesbank API]
        ECB[ECB SDMX API]
        EUROSTAT[Eurostat API]
    end

    subgraph Orchestration["⚙️ Orchestration Layer"]
        DAGSTER[Dagster]
    end

    subgraph Ingestion["📥 Ingestion"]
        EXTRACT[Python Extractors]
    end

    subgraph Warehouse["🏗️ Data Warehouse"]
        direction TB
        RAW[(Raw Layer)]
        DBT[dbt Transformations]
        STAGING[(Staging Models)]
        MARTS[(Mart Models)]
        POSTGRES[(PostgreSQL)]
    end

    subgraph Analytics["📊 Analytics & Enrichment"]
        STATS[Econometrics Module<br/><i>statsmodels · scipy</i>]
        META[(Analysis Metadata)]
        LLM[LLM Narrative Engine]
    end

    subgraph Serving["🚀 Serving Layer"]
        API[FastAPI<br/><i>Public REST API</i>]
        CACHE[Response Cache]
    end

    subgraph Frontend["🖥️ Frontend"]
        REACT[React Dashboard]
    end

    subgraph Infra["☁️ Infrastructure"]
        DOCKER[Docker Compose]
        HETZNER[Hetzner VPS]
        GHACTIONS[GitHub Actions CI/CD]
    end

    Sources --> DAGSTER
    DAGSTER --> EXTRACT
    EXTRACT --> RAW
    RAW --> DBT
    DBT --> STAGING --> MARTS
    MARTS --> POSTGRES
    POSTGRES --> STATS
    STATS --> META --> POSTGRES
    POSTGRES --> LLM
    LLM -->|Narratives| POSTGRES
    POSTGRES --> API
    API --> CACHE
    API --> REACT
    DAGSTER -.->|Schedules daily| EXTRACT
    DAGSTER -.->|Triggers| DBT
    DAGSTER -.->|Triggers| STATS
    DAGSTER -.->|Triggers| LLM
    GHACTIONS -.->|Deploys to| HETZNER
    DOCKER -.->|Runs on| HETZNER
```

---

## Scope

### In Scope

| Layer | Details |
|---|---|
| **Data Sources** | Destatis (GENESIS API), Bundesbank time series, ECB Statistical Data Warehouse, Eurostat bulk datasets |
| **Indicators** | GDP, CPI/HICP, interest rates, unemployment, housing indices, industrial production, trade balance |
| **Transformation** | dbt project with staging → intermediate → mart models, schema tests, documentation, freshness checks |
| **Analytics** | Trend decomposition, moving averages, YoY/MoM changes, basic forecasting, anomaly flags |
| **Narrative** | LLM-generated daily/weekly market summaries contexualizing indicator movements |
| **API** | Versioned REST endpoints, query by indicator/date range/granularity, rate-limited public access |
| **Dashboard** | Interactive time series charts, indicator cards, narrative feed, daily auto-refresh |
| **Infrastructure** | Single Docker Compose stack, Hetzner VPS (€5–10/mo), GitHub Actions for CI/CD |

### Out of Scope (for now)

- Real-time streaming / sub-daily updates
- User authentication and personalized dashboards
- Multi-country expansion beyond Germany/Eurozone
- Production ML model serving

---

## Tech Stack

| Component | Technology |
|---|---|
| API Framework | FastAPI |
| Database | PostgreSQL + DuckDB (analytical queries) |
| Transformation | dbt-core |
| Orchestration | Dagster |
| Analytics | statsmodels, scipy, pandas |
| Narrative | LLM API (Claude / OpenAI) |
| Frontend | React |
| Containerization | Docker Compose |
| CI/CD | GitHub Actions |
| Hosting | Hetzner Cloud VPS |

---

## Getting Started

> **🚧 Under active development.** Setup instructions and API documentation will be added as components are deployed.

---

## License

MIT
