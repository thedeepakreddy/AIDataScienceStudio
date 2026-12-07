<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/header-dark.svg">
    <img src="media/header-light.svg" alt="Data Science Studio: import, clean, explore, test, model, dashboard and report on the same data" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://www.datasciencestudio.run.place"><b>Try it free → datasciencestudio.run.place</b></a>
  &nbsp;·&nbsp;
  <a href="#for-recruiters-and-engineers">For recruiters and engineers</a>
  &nbsp;·&nbsp;
  <a href="docs/ENGINEERING.md">How it's built</a>
  &nbsp;·&nbsp;
  <a href="docs/CASE_STUDY.md">Case study</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5.8">
  <img src="https://img.shields.io/badge/Node.js-Express-5FA04E?logo=nodedotjs&logoColor=white" alt="Node.js and Express">
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white" alt="Python 3.13">
  <img src="https://img.shields.io/badge/engine-FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/SQL-DuckDB-FFF000?logo=duckdb&logoColor=black" alt="DuckDB">
  <img src="https://img.shields.io/badge/AI-Claude-D97757?logo=claude&logoColor=white" alt="Claude">
  <img src="https://img.shields.io/badge/runs_on-Google_Cloud_Run-4285F4?logo=googlecloud&logoColor=white" alt="Google Cloud Run">
</p>

> **The whole data science workflow in one place.** Import, clean, explore, test, train models, build dashboards and write the report, in order, on the same data, instead of moving between a SQL client, a Python notebook and a BI tool. Do every step yourself, or let a team of AI agents do it on your screen. **Every number comes from a real engine, never from an AI's imagination.**

<p align="center">
  <img src="media/tour.webp" alt="A real run through the studio: importing the churn sample, fixing its gaps, exploring it, asking what drives churn, training and comparing 12 models live, and building a dashboard" width="100%">
</p>
<p align="center"><sub>A real, unedited run on the churn sample, sped up. <a href="media/tour.mp4">Watch the full tour (1 minute, MP4)</a>.</sub></p>

> [!NOTE]
> This repository is the public home of **Data Science Studio**: what it does, how it looks and how it's built. The product's source code is kept private. If you're hiring and want to walk through the code, [get in touch](#contact).

---

## Contents

- [What it is](#what-it-is)
- [One studio for the whole job](#one-studio-for-the-whole-job)
- [The seven steps](#the-seven-steps)
- [Your AI agent team](#your-ai-agent-team)
- [Notebooks: Jupyter and SQL](#notebooks-jupyter-and-sql)
- [Private by design](#private-by-design)
- [Plans](#plans)
- [For recruiters and engineers](#for-recruiters-and-engineers)
- [Contact](#contact)

---

## What it is

A full-stack data science workstation that runs in the browser.

- **Seven steps, in order:** Import, Clean, Explore, Statistics, Model, Dashboard and Report, all on the same data.
- **Two ways to work:** use each step's own controls, or describe what you want in plain English and **23 specialist AI agents** do it on your page while you watch. One click undoes the whole run.
- **Real numbers only:** statistics, models, forecasts and drift come from a Python engine with **66 analyses** (scikit-learn, XGBoost, LightGBM, CatBoost, statsmodels, SciPy, SHAP, DuckDB). AI writes words, plans and code; it is never the source of a metric.
- **Works without AI:** with no AI available, built-in rules still plan the work and the summaries are written from the real numbers.

---

## One studio for the whole job

| Step | Usually done in | In Data Science Studio |
|---|---|---|
| Import and connect | Excel, or a database client | CSV, Excel, JSON or Parquet files of several GB; PostgreSQL, MySQL, BigQuery, Cloud Storage, any JSON API or web address; Tableau and Power BI workbooks. |
| Query and clean | A SQL client, or pandas in a notebook | Read-only SQL (or ask in plain English), one-tap fixes for gaps and types, a quality audit. Every change is a version you can undo. |
| Explore and test | Python in Jupyter or Colab | Profiles, distributions and correlations, then statistical tests, A/B tests, causal methods and survival analysis, with assumptions checked. |
| Train models | scikit-learn or XGBoost in a notebook | AutoML across 12+ model families with tuning, explanations, fairness checks, forecasting, monitoring and a model registry, without writing code. |
| Build dashboards | Tableau or Power BI | Tap the fields and the studio picks the chart; KPI cards, a filter bar every chart follows, your own colours, cards you move and resize. |
| Report and share | Slides and documents, by hand | An editable report of everything you did, with the code to reproduce each number, as PDF, HTML or Markdown, plus a reproducibility package. |

---

## The seven steps

<table>
  <tr>
    <td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/import-dark.webp">
  <img src="media/import-light.webp" alt="Import: the churn sample loaded" width="100%">
</picture>
      <p><b>1 · Import.</b> Files of several GB, databases, BigQuery, Cloud Storage, APIs and web addresses. Tableau (<code>.twbx</code>, <code>.hyper</code>) and Power BI (<code>.pbix</code>) files open as a working dashboard.</p>
    </td>
    <td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/clean-dark.webp">
  <img src="media/clean-light.webp" alt="Clean: the live table with the cells just changed lit up in green" width="100%">
</picture>
      <p><b>2 · Clean.</b> The table is the workspace. Every change lights up the cells it touched, and every change is a version you can undo.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/explore-dark.webp">
  <img src="media/explore-light.webp" alt="Explore: what stands out, found by checking every column and pair" width="100%">
</picture>
      <p><b>3 · Explore.</b> What stands out, found by checking every column and every pair, each with a chart of the real rows. Segments, PCA/UMAP maps, time series and text analysis on the full data.</p>
    </td>
    <td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/statistics-answer-dark.webp">
  <img src="media/statistics-answer-light.webp" alt="Statistics: what drives churn, answered by a regression" width="100%">
</picture>
      <p><b>4 · Statistics.</b> Ask in plain words (<i>"What drives churn?"</i>); the right test is chosen from your column types and the answer comes first, with effect sizes and assumption checks.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/model-train-dark.webp">
  <img src="media/model-train-light.webp" alt="Model: twelve algorithms racing live, fold by fold" width="100%">
</picture>
      <p><b>5 · Model.</b> Watch every algorithm's real cross-validation scores arrive, fold by fold. Then explain, predict, register, monitor drift and retrain.</p>
    </td>
    <td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/dashboard-dark.webp">
  <img src="media/dashboard-light.webp" alt="Dashboard: cards you can move, resize, edit and recolour" width="100%">
</picture>
      <p><b>6 · Dashboard.</b> Charts you move, resize and recolour, with filters every chart follows. Any result from any step can be pinned here.</p>
    </td>
  </tr>
</table>

**7 · Report.** A structured, editable report of the whole project (data, quality, preparation with the pandas code, exploration, statistics, models, dashboard), exported as PDF, HTML or Markdown. The **reproducibility package** adds the data, its lineage and a Jupyter notebook that reproduces the studio's numbers.

<details>
<summary><b>More screens</b></summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/clean-health-dark.webp">
  <img src="media/clean-health-light.webp" alt="Clean: data health with one-tap fixes" width="100%">
</picture>
<p align="center"><sub>Data health: what needs fixing, each fix one tap away.</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/explore-column-dark.webp">
  <img src="media/explore-column-light.webp" alt="Explore: a column up close" width="100%">
</picture>
<p align="center"><sub>Every column, up close.</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/explore-relate-dark.webp">
  <img src="media/explore-relate-light.webp" alt="Explore: how columns relate" width="100%">
</picture>
<p align="center"><sub>How columns relate: tap a pair for its scatter plot and trend.</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/statistics-dark.webp">
  <img src="media/statistics-light.webp" alt="Statistics: questions suggested from your columns" width="100%">
</picture>
<p align="center"><sub>Questions suggested from your own columns.</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/model-ask-dark.webp">
  <img src="media/model-ask-light.webp" alt="Model: what to predict, with every setting" width="100%">
</picture>
<p align="center"><sub>Choose what to predict; every setting in one panel.</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/model-result-dark.webp">
  <img src="media/model-result-light.webp" alt="Model: the verdict and the race, on rows the model never saw" width="100%">
</picture>
<p align="center"><sub>The verdict in plain words, scored on rows the model never saw.</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/dashboard-builder-dark.webp">
  <img src="media/dashboard-builder-light.webp" alt="Dashboard: the chart builder with a live preview" width="100%">
</picture>
<p align="center"><sub>Add chart: tap the fields; the studio picks the chart and previews the real result.</sub></p>

</details>

---

## Your AI agent team

Tap **Ask AI** and say what you need:

- *"Clean the data, test if contract relates to churn, train a model and write a report."*
- *"Add a bar chart of total MonthlyCharges by Contract and colour the dashboard sunset."*

An **Orchestrator** plans the request and hands each task to the right specialist. The agents work on your own screen, in workflow order: you watch their cursors open menus, type and press the same controls you would.

| Step | Agents |
|---|---|
| Lead | **Orchestrator** · **Verification Agent** (re-checks risky results by a different method) |
| Import & Clean | Data Engineer · Data Quality Agent · Feature Engineer · Data Steward · Automation Engineer · Code Specialist |
| Explore | Data Scientist · Insights Strategist · SQL Analyst |
| Statistics | Statistician · Regression Analyst · Experimentation Scientist |
| Model | ML Engineer · Explainability Analyst · Time-Series Analyst · Segmentation Analyst · MLOps Engineer |
| Dashboard | Dashboard Designer · BI Analyst |
| Report | Research Analyst · Publishing Agent |

- **Watch them work** (the default) or **Ask me first** to approve each change.
- Results are checked, risky ones are reviewed independently, and the **whole run undoes in one click**.
- Common requests are planned by built-in rules with **zero AI calls**; anything else takes one.
- Work you repeat can be saved as a **pipeline** and run on a schedule.

---

## Notebooks: Jupyter and SQL

<table>
  <tr>
    <td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/jupyter-notebook-dark.webp">
  <img src="media/jupyter-notebook-light.webp" alt="Jupyter Notebook: Python reading the project table, a summary and a chart" width="100%">
</picture>
      <p><b>Jupyter Notebook.</b> Python or R in real kernels, on the same tables as the studio. What a notebook saves is back in the studio at once.</p>
    </td>
    <td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/sql-notebook-dark.webp">
  <img src="media/sql-notebook-light.webp" alt="SQL Notebook: a query over the project table, run in the browser" width="100%">
</picture>
      <p><b>SQL Notebook.</b> SQL over every table, in your browser (DuckDB-WASM) or on the engine.</p>
    </td>
  </tr>
</table>

---

## Private by design

- Every visitor, person and company gets **its own workspace** that no one else can see.
- Optional single sign-on: Google, Microsoft, Okta or any OpenID Connect provider.
- **Delete my data**, automatic expiry of anonymous workspaces, rate limits, strict security headers.
- Your own AI keys stay in your browser and are never stored on the server.

---

## Plans

| Plan | Who it's for |
|---|---|
| **Guest** | Try the studio without an account (no AI). |
| **Free** | Everything, with AI and notebooks, within daily limits. |
| **Pro** / **Ultra** | Larger uploads, more AI, more notebooks and scheduled pipelines. |

See current pricing at [datasciencestudio.run.place](https://www.datasciencestudio.run.place).

---

## For recruiters and engineers

I designed and built Data Science Studio end to end, on my own: product, design, frontend, backend, the Python compute engine, the AI agent system, testing, CI and deployment.

### The idea in one line

Once an LLM is part of a data product, **how do you stop it from quietly making up the numbers people decide on?** The studio answers that structurally: AI response schemas have no slot for a number, every metric is computed by a real engine, and a full audit removed anything simulated. → [Case study](docs/CASE_STUDY.md)

### At a glance

| | |
|---|---|
| **Scope** | ~90,000 lines of TypeScript and Python across a React app, a Node/Express server, a FastAPI compute engine and a Jupyter kernel service |
| **Frontend** | React 19, TypeScript, Vite, Tailwind v4, Recharts, CodeMirror, DuckDB-WASM, three.js / React Three Fiber, IndexedDB |
| **Backend** | Node.js / Express (sessions, OIDC sign-in, AI gateway, rate limits, background jobs) |
| **Compute engine** | Python 3.13, FastAPI, scikit-learn, XGBoost, LightGBM, CatBoost, statsmodels, SciPy, SHAP, Optuna, DuckDB, pandas: **66 analyses** behind one versioned API |
| **AI** | Claude (Anthropic) with prompt caching and strict JSON schemas; ARC and Gemini as fallbacks in an owner-chosen order; per-person and global daily spend limits |
| **Agents** | 23 agents: planner, task graph, approvals, page lock, independent reviews, self-healing, one-click undo, telemetry |
| **Notebooks** | Real ipykernel and IRkernel kernels, sandboxed per workspace |
| **Quality** | ~340 Vitest + ~220 pytest tests (metrics checked against SciPy, scikit-learn and published reference tables), kernel integration tests, a generated API contract checked in CI |
| **Infrastructure** | Docker, docker-compose, GitHub Actions, Google Cloud Run (scales to zero), load balancer with one canonical domain |

### Read more

- **[How it's built](docs/ENGINEERING.md)** — architecture, the main design decisions and their trade-offs, the agent system, testing.
- **[Case study](docs/CASE_STUDY.md)** — the hard problems: making metric fabrication impossible, real bugs found by running the product, not just reading it.

The source is private. I'm happy to share it, screen-share a walkthrough or go deep on any part in an interview.

---

## Contact

- **Deepak Reddy** — [LinkedIn](https://www.linkedin.com/in/deepak-reddy-038582223/)
- **Product** — [datasciencestudio.run.place](https://www.datasciencestudio.run.place) · [LinkedIn page](https://www.linkedin.com/company/ai-datasciencestudio) · support@datasciencestudio.run.place

---

<sub>© 2026 Gorisi Deepak Reddy. All rights reserved. Screenshots, text and media in this repository are shared for viewing only; see [LICENSE](LICENSE).</sub>
