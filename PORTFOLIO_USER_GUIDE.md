# GitHub Portfolio User Guide

A practical guide to the projects in [@samuel6183](https://github.com/samuel6183). It explains what each repository is for, where to start, how to run or inspect it, what it demonstrates, and what its current limitations mean.

**Portfolio rule:** a repository can contain working code and passing automated tests without being a production service. Check each project's README, test workflow and deployment notes before treating it as live software.

## Choose a project

| Repository | What it is | Best starting point |
|---|---|---|
| [Kenya Monetary Policy Analysis](https://github.com/samuel6183/kenya-monetary-policy-analysis) | Empirical economic research using CBK and KNBS data; interest-rate transmission and inflation forecasting. | [Research paper](https://github.com/samuel6183/kenya-monetary-policy-analysis/blob/main/RESEARCH_PAPER.pdf), then [analysis notebook](https://github.com/samuel6183/kenya-monetary-policy-analysis/tree/main/notebooks). |
| [Project Sentinel](https://github.com/samuel6183/project-sentinel) | Payment operations, reconciliation signals, transaction-risk research and a separate investigation workflow. | [README](https://github.com/samuel6183/project-sentinel), [operations manual](https://github.com/samuel6183/project-sentinel/blob/main/docs/OPERATIONS.md), [research paper](https://github.com/samuel6183/project-sentinel/blob/main/RESEARCH_PAPER.md). |
| [Project Aegis](https://github.com/samuel6183/project-aegis) | Crypto withdrawal risk-control simulation with restrictive holds, dual review and an audit trail. | [README](https://github.com/samuel6183/project-aegis), [security boundaries](https://github.com/samuel6183/project-aegis/blob/main/docs/SECURITY.md), [evaluation](https://github.com/samuel6183/project-aegis/blob/main/docs/RESEARCH.md). |
| [CivicLens Africa](https://github.com/samuel6183/CivicLens-Africa) | Kenya-first public-document discovery and economic indicator dashboard/API prototype. | [Case study](https://github.com/samuel6183/CivicLens-Africa/blob/main/CASE_STUDY.md), then [architecture](https://github.com/samuel6183/CivicLens-Africa/blob/main/docs/architecture.md). |
| [AlphaScope Investment Intelligence](https://github.com/samuel6183/alphascope-investment-intelligence) | Asset screening, historical risk measurement, portfolio research and scenario valuation. | [Case study](https://github.com/samuel6183/alphascope-investment-intelligence/blob/main/CASE_STUDY.md), [methodology](https://github.com/samuel6183/alphascope-investment-intelligence/blob/main/docs/methodology.md). |
| [Weather Analytics Pipeline](https://github.com/samuel6183/weather-analytics-pipeline) | Open-Meteo ingestion, MongoDB raw storage, Cassandra query storage and Streamlit visualisation. | [README](https://github.com/samuel6183/weather-analytics-pipeline), [architecture](https://github.com/samuel6183/weather-analytics-pipeline/blob/main/docs/architecture.md). |
| [CreditLedger](https://github.com/samuel6183/creditledger) | Apps Script and Google Sheets lending lifecycle: customer records, assessment, maker-checker approvals, payments and journals. | [Installation guide](https://github.com/samuel6183/creditledger/blob/main/docs/INSTALLATION.md), [setup](https://github.com/samuel6183/creditledger/blob/main/docs/SETUP.md). |
| [NEXUS Intelligence](https://github.com/samuel6183/NEXUS-INTELLIGENCE) | Privacy-conscious content recommendation research using explicit preferences and synthetic demo data. | [README](https://github.com/samuel6183/NEXUS-INTELLIGENCE), [notebooks](https://github.com/samuel6183/NEXUS-INTELLIGENCE/tree/main/notebooks), [Streamlit app source](https://github.com/samuel6183/NEXUS-INTELLIGENCE/blob/main/app.py). |
| [KYU CU Website](https://github.com/samuel6183/kyu-cu-website) | PHP website project for the Kirinyaga University Credit Union. | [Development README](https://github.com/samuel6183/kyu-cu-website/blob/master/README.MD). |

---

## 1. Kenya Monetary Policy Analysis

**Purpose:** investigate monetary policy transmission and inflation forecasting in Kenya using monthly official CBK and KNBS observations.

**What to explore**
1. Read the research paper before interpreting individual coefficients.
2. Open the research notebook and run its cells in order.
3. Inspect the canonical processed dataset and source notes.
4. Review the diagnostics and chronological forecast evaluation, not just headline model scores.

**Methods demonstrated:** source reconciliation, time-series preparation, dynamic regression with HAC inference, stationarity testing, VAR diagnostics, and out-of-sample forecasting comparisons.

**Run locally:** from the repository root, create a Python virtual environment, install `requirements.txt`, and open the notebook in Jupyter. Follow the repository's current README and notebook instructions for the exact environment.

**Interpretation caution:** estimates are conditional associations; diagnostics have limitations and the research does not claim causal identification. Forecast rankings depend on the metric and evaluation period.

## 2. Project Sentinel — payment operations and risk

**Purpose:** study payment operations, reconciliation and cost-sensitive transaction-risk methods. The repository contains original simulation research and a separate investigation application.

**Run the local operations demo**
```bash
pip install -r requirements-ops.txt
python -m sentinel_ops
```
Open `http://127.0.0.1:8080`. Use the role tokens printed in the terminal. The repository README and [operations manual](https://github.com/samuel6183/project-sentinel/blob/main/docs/OPERATIONS.md) explain the operator, reviewer and auditor workflows.

**Explore the research:** read `RESEARCH_PAPER.md`, then the notebook and experiment history. The research uses fictional generated transactions; it is not evidence of actual fraud detection performance or realized savings.

**Data-source boundary:** private uploads and PostgreSQL ingestion are designed for authorised data only. Do not connect employer or customer records without written authority, security review, privacy assessment and an approved environment. The public demo is fictional and session-local; it is not a production financial system.

## 3. Project Aegis — crypto withdrawal controls

**Purpose:** simulate a custodial exchange's pre-withdrawal risk gate. Requests can be blocked, held for independent review, or become eligible for a simulated release.

**Run locally**
```bash
python -m venv .venv
# Activate the environment, then:
python -m pip install -r requirements.txt
python -m aegis
```
Open `http://127.0.0.1:8082`. The terminal prints local role tokens. Use the operator, two reviewer identities and auditor to explore the workflow. The README gives a step-by-step scenario.

**Validate**
```bash
python -m unittest discover -s tests -v
node --check aegis/static/app.js
python -m aegis.evaluate
```

**Safety boundary:** all wallet labels, account context, risk intelligence and valuations are synthetic. The app does not hold keys, sign transactions, connect to a live exchange or move cryptocurrency. A simulated release changes local application state only.

## 4. CivicLens Africa — public information and economic intelligence

**Purpose:** make selected public documents and economic indicators easier to discover through a searchable directory and dashboard/API prototype.

**Run locally**
```bash
pip install -r requirements.txt
python -m backend.ingest documents --file frontend/documents.json
python -m backend.ingest world-bank
python -m uvicorn backend.main:app --reload
```
Open `http://127.0.0.1:8000`. Live indicator ingestion requires network access.

**What it demonstrates:** API ingestion, source cataloguing, SQLite storage, FastAPI endpoints, and a browser dashboard. Check the case study for the actual catalogue scope and data coverage.

**Limitations:** a document catalogue is not necessarily a full-text archive. A working local API does not mean a public deployment is currently available. Verify source dates and definitions before using an indicator in analysis.

## 5. AlphaScope Investment Intelligence

**Purpose:** provide a research toolkit for asset screening, historical risk measurement and scenario-based valuation.

**Run locally**
```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
streamlit run app.py
```
If the project README identifies a separate dashboard entry point for a particular workflow, follow that documented entry point.

**What to explore:** screening logic, return and volatility calculations, drawdown, Sharpe/Sortino measures, value-at-risk, fixed-universe backtests and scenario assumptions.

**Limitations:** a screening pass is not a buy signal. Historical backtests and scenario outputs do not prove future returns. Review data licensing, survivorship/look-ahead bias and assumptions before interpreting results. This is not a broker or order-execution system.

## 6. Weather Analytics Pipeline

**Purpose:** demonstrate an end-to-end data pipeline that obtains hourly weather from Open-Meteo, stores original responses in MongoDB and query-ready observations in Cassandra, then visualises them in Streamlit.

**Prerequisites:** Python 3.11, Docker with Compose, and internet access to Open-Meteo.

**Windows PowerShell**
```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
docker compose up -d
docker compose ps
```
Wait for Cassandra readiness, apply the schema as documented in the README, then run:
```powershell
.\.venv\Scripts\python.exe test_api.py
.\.venv\Scripts\python.exe test_mongodb.py
.\.venv\Scripts\python.exe test_cassandra.py
.\.venv\Scripts\python.exe -m streamlit run dashboard.py --server.address=127.0.0.1 --server.port=8502
```
Open `http://127.0.0.1:8502`. The README includes a Kisumu sample query and the corresponding coordinates.

**What to learn:** ETL stages, raw-versus-query storage, document and wide-column data models, idempotent schema setup, time-series handling and dashboard-to-database validation. Weather timestamps and exports are in UTC.

## 7. CreditLedger

**Purpose:** a Google Apps Script and Google Sheets lending operations system. It models a lending lifecycle including customer registration, product configuration, assessment, maker-checker approval, disbursement, repayments, reversals, collections and journal-derived reporting.

**How to use:** this is not a conventional Python application. Start with the [installation guide](https://github.com/samuel6183/creditledger/blob/main/docs/INSTALLATION.md), then the [setup guide](https://github.com/samuel6183/creditledger/blob/main/docs/SETUP.md). Follow the documented Apps Script deployment and spreadsheet configuration steps for the intended installation.

**Important:** the public repository contains application code, not a customer's live records. Each installation has its own Google account permissions, spreadsheet, Drive folders, deployment URL and authorisations. Never paste production customer data, credentials, tokens or private deployment URLs into public issues or commits. Test changes against a separate copy before updating a live installation.

## 8. NEXUS Intelligence

**Purpose:** research explainable content recommendations based on explicitly expressed interests. The current demo uses synthetic users, content and interactions.

**Run locally**
```bash
python -m venv .venv
# Activate the environment, then:
pip install -r requirements.txt
python -m pytest
streamlit run app.py
```

**What to explore:** seven learning notebooks cover data exploration, text features, TF-IDF, recommendation profiles, evaluation, semantic embeddings and model comparison. The Streamlit demo includes topic filters, a popularity baseline and consent-gated session-only feedback.

**Limitations:** the demo does not connect to social accounts, persist real user preferences or control another platform's feed. Feedback is temporary session state. The consent checkbox is a teaching demonstration, not a complete legal consent-management system. The semantic model has separate optional dependencies in `requirements-semantic.txt`.

## 9. KYU CU Website

**Purpose:** a PHP website upgrade project for the Kirinyaga University Credit Union, with a focus on responsive pages, article search, database-backed functionality and safer database access.

**How to approach it:** read `README.MD` on the `master` branch first. It describes the original PHP/PDO development conventions and contribution workflow. Inspect `composer.json` to confirm dependencies before installing. Use a local PHP development environment and a separate local database; do not point experimental code at a live site or database.

**Before deployment:** inspect and secure database configuration, remove diagnostic/test files from public access, review authentication and input validation, check dependencies, and confirm that the project is still authorised and maintained. The repository's README is an older project note, so confirm the current intended maintainer and deployment status before treating it as an active service.

---

## Recommended repository naming strategy

The strongest improvement is to remove generic project prefixes and give each product a name that communicates its distinctive problem. Keep descriptive academic repository names where clarity matters more than branding.

| Current repository | Recommendation | Reason |
|---|---|---|
| `project-sentinel` | **Mtiririko Risk Operations** (`mtiririko-risk-operations`) | Replaces the crowded “Sentinel” label with a distinctive name connected to transaction flow, reconciliation and operational risk. |
| `project-aegis` | **ChainSluice** (`chainsluice-withdrawal-controls`) | Describes a controlled gate for crypto withdrawals; avoids another generic mythological/security name. |
| `weather-analytics-pipeline` | Keep descriptive, or shorten to **WeatherData Foundry** | The current name is clear to technical reviewers; renaming is optional. |
| `alphascope-investment-intelligence` | **AlphaScope** (`alphascope`) | Keep the existing brand but shorten the repository slug. |
| `NEXUS-INTELLIGENCE` | **Nexus Audience Intelligence** (`nexus-audience-intelligence`) | Adds the product category, although “Nexus” itself is a commonly used word. Consider a more distinctive brand before public commercial launch. |
| `CivicLens-Africa` | Keep **CivicLens Africa** | The name already communicates public/civic information and a regional focus. |
| `creditledger` | Keep **CreditLedger** | Directly communicates the lending and ledger domain. Check for naming conflicts before commercial use. |
| `kenya-monetary-policy-analysis` | Keep as-is | It is an academic research title; descriptive naming helps discoverability and credibility. |
| `kyu-cu-website` | Keep as-is | It identifies the institution and project purpose. |
| `samuel6183` | Keep as-is | This is the GitHub profile README repository, not a product. |

### Naming decision notes

- The exact GitHub repository search did not return a matching repository for **Mtiririko Risk Lab** or **ChainSluice** in the search performed for this guide. That is only a preliminary GitHub search, not trademark, company-name, domain or broader internet clearance.
- Do not rename every repository just to sound modern. Research projects benefit from precise descriptive titles; product projects benefit from memorable and ownable names.
- Avoid repeating generic labels such as **Project Sentinel**, **Project Aegis**, **Project Phoenix**, **AI Engine** or **Intelligence Platform** without a distinguishing qualifier.
- Before any rename, update the repository description, README title, profile links, badges, workflow links, deployment configuration, package metadata and any external references. GitHub redirects often help with old repository URLs, but they do not fix hard-coded links, badges, clone remotes or deployment integrations.

**My recommendation:** prioritise renaming only the two generic repositories: Sentinel and Aegis. Keep the other names unless a future product launch justifies a proper brand review. No repository has been renamed as part of this guide.

## A sensible learning order

1. **Kenya Monetary Policy Analysis** — strengthen empirical research and time-series reasoning.
2. **Weather Analytics Pipeline** — understand APIs, ETL, MongoDB and Cassandra.
3. **AlphaScope** — practise financial data analysis and model evaluation.
4. **CivicLens Africa** — understand data ingestion, APIs and information products.
5. **Sentinel / proposed Mtiririko** — connect payments operations, reconciliation and risk analytics.
6. **Aegis / proposed ChainSluice** — understand risk controls, approvals and auditability.
7. **CreditLedger** — study a real operational workflow and maker-checker controls.
8. **NEXUS** — study recommendation systems, privacy and evaluation.
9. **KYU CU Website** — review the legacy PHP application and its maintenance/security needs.

## Standard workflow for working on any repository

1. Read the README and project-specific documentation before editing.
2. Check the branch and current commit. Create a feature branch for substantial changes.
3. Create or activate the documented environment and install only the required dependencies.
4. Run the existing tests before changing code; record the baseline.
5. Make one focused change at a time.
6. Run tests, notebook checks and application smoke tests relevant to that project.
7. Review the Git diff. Never commit credentials, private datasets, personal information or local environment files.
8. Update documentation when commands, assumptions, outputs or limitations change.
9. Commit with a clear message and inspect GitHub Actions after pushing.
10. Do not call a project production-ready until security, access control, privacy, deployment, monitoring, recovery and real-world validation have been addressed.

## Portfolio-wide cautions

- **Synthetic data:** Sentinel, Aegis and NEXUS explicitly use fictional/synthetic data in their research demos. Do not present synthetic metrics as observed business performance.
- **Research quality:** passing tests show that defined checks passed. They do not establish scientific validity, causal inference or commercial effectiveness.
- **Deployment:** a local app, a hosted demonstration and a production service are three different things. Verify the current deployment and its security boundary.
- **Secrets:** never commit API keys, OAuth tokens, passwords, customer records, private statements or employer data.
- **Licensing:** check each repository's licence before permitting reuse or claiming that others may redistribute the code.

**Last reviewed:** 28 December 2026. Repository contents and deployment status can change; use each repository's current README and Actions history as the final authority.
