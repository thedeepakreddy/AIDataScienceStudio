# How Data Science Studio is built

A technical overview for engineers and hiring teams. The product's source is private; this page explains the architecture, the main decisions and why they were made. [Back to the overview](../README.md).

---

## Contents

- [Architecture](#architecture)
- [Principle: numbers come from engines, words come from AI](#principle-numbers-come-from-engines-words-come-from-ai)
- [The compute engine](#the-compute-engine)
- [The agent system](#the-agent-system)
- [AI: cost, fallbacks and limits](#ai-cost-fallbacks-and-limits)
- [Data, versions and reproducibility](#data-versions-and-reproducibility)
- [Notebook kernels](#notebook-kernels)
- [Multi-tenancy, privacy and security](#multi-tenancy-privacy-and-security)
- [Testing and CI](#testing-and-ci)
- [Deployment](#deployment)
- [Known limits and what's next](#known-limits-and-whats-next)

---

## Architecture

```text
┌──────────────────────────────── Browser ────────────────────────────────┐
│ React 19 + TypeScript                                                   │
│  • 7 steps (Import → Report), Ask AI chat, Agents panel, cursor layer   │
│  • Agent runtime: planner, task graph, approvals, page lock,            │
│    reviews, self-healing, telemetry                                     │
│  • In-browser engines: parsing, cleaning operations, SQL (read-only),   │
│    KPI formulas, A/B maths                                              │
│  • IndexedDB: datasets & versions, run history, dashboards, models,     │
│    agent runs, plan cache                                               │
└───────────────┬─────────────────────────────────────▲───────────────────┘
                │ JSON requests (data or references)   │ results
                ▼                                      │
┌──────────────────────── Node / Express (stateless) ─┴───────────────────┐
│  • Serves the app; proxies compute to the engine (wakes it if idle)     │
│  • Sessions and sign-in (OIDC); picks each visitor's engine workspace   │
│  • Rate limits, security headers, cross-site request checks             │
│  • AI gateway: planning and narration (Claude, ARC, Gemini)             │
│  • Background jobs for long requests                                    │
└───────────────┬─────────────────────────────────────────────────────────┘
                ▼
┌──────────────────────── Python FastAPI (stateless) ─────────────────────┐
│  /v2/run/{capability} (66 analyses), datasets, jobs, runs,              │
│  one isolated workspace per tenant, erase, quotas,                      │
│  models (registry, serving, monitoring), pipelines and schedules        │
│  scikit-learn · XGBoost · LightGBM · CatBoost · statsmodels · SciPy ·   │
│  SHAP · Optuna · DuckDB · pandas · NumPy · sentence-transformers        │
└───────────────▲─────────────────────────────────────────────────────────┘
                │ workspace key (one workspace, short-lived)
┌───────────────┴──────── Notebook kernels ───────────────────────────────┐
│  Python (ipykernel) and R (IRkernel), unprivileged user, memory cap     │
│  and folder per kernel; a `studio` helper for tables, SQL and saves     │
└─────────────────────────────────────────────────────────────────────────┘
```

**Why the browser holds the work.** The studio runs on Google Cloud Run, which keeps no disk between restarts and scales to zero when idle. Rather than pay for an always-on database, the servers are stateless and the user's work lives in IndexedDB, with the engine workspace as the shared copy across devices. The same entities can move to a server database later without changing the UI. The trade-off: some state (undo history, chat) stays in the browser that made it, so there's a workspace export/import.

**Why three services.** The browser does what's cheap and interactive (parsing, simple cleaning, read-only SQL with DuckDB-WASM and AlaSQL). Node owns sessions, AI keys and rate limits, so no secret ever reaches the browser. Python owns everything numerical, because that's where the trustworthy libraries are.

---

## Principle: numbers come from engines, words come from AI

This is the rule the whole product is built around.

- **Schemas, not instructions.** AI narration endpoints return structured JSON whose schemas have only text fields (summary, flags, next steps). There is nowhere to put a number. Every metric shown next to the text is injected from the engine's result afterwards.
- **Agents can't invent actions.** The planner can only choose from a fixed catalog of capabilities, and every plan is validated in the browser (known capabilities, valid inputs, acyclic dependencies, size limits) whatever produced it.
- **One definition of a number.** A single module decides what counts as a value across Explore, dashboards, KPIs, cleaning, reports and agents: zeros and negatives are real; empty cells and non-numbers are excluded and counted, never turned into 0. Sample standard deviation and linear quantiles match pandas and R, so the studio, the engine and exported notebooks agree.
- **Audited, not assumed.** A full audit removed everything simulated, canned or invented, including a hypothesis test whose p-value came from `Math.random()`. See the [case study](CASE_STUDY.md).
- **Enforced in CI.** Every feature that changes data or produces a result must be reachable by the agents and have a place in the studio; two coverage tests fail the build otherwise.

---

## The compute engine

A FastAPI service with **66 analyses** behind one versioned endpoint, `/v2/run/{capability}`. Each capability declares its parameters; a contract and its documentation are **generated from the code**, and CI fails if they drift.

Highlights:

- **AutoML.** Every suitable family (linear, random forest, extra trees, gradient boosting, XGBoost, LightGBM, CatBoost, more) tuned with Optuna under cross-validation, plus a stacked ensemble and a fair baseline. The winner is picked by cross-validation mean, ties broken by lower fold variance, and the reason is generated from the same sort key. Results include corrected confidence intervals, a significance test against the runner-up, leakage and fairness checks, calibration, cost-based thresholds and conformal prediction intervals.
- **Live training.** Fold scores stream to the browser as they're computed, so the user watches the real race rather than a progress bar.
- **Statistics.** The test is chosen from the column types (Welch t-test, Welch ANOVA + Tukey, Pearson, chi-squared…), with effect sizes, assumption checks and the matching non-parametric test. Regression families, causal inference (matching, diff-in-diff, IV, regression discontinuity, synthetic control), experiments (power, sequential, Bayesian A/B), survival models.
- **MLOps.** Model registry with versions and stages, serving, drift monitoring (PSI, KS, chi-squared) and retraining that only promotes a new version if it beats production on the new data.
- **Reproducibility.** Same seed, same result: a registered model can be rebuilt from its recipe after a restart and reproduces the same score.
- **Imports.** Databases, BigQuery, Cloud Storage, JSON APIs (with pagination styles and auth), and Tableau / Power BI files rebuilt as dashboards, with a conversion report of what came across and what didn't. Every outbound address is checked against private networks.

---

## The agent system

23 specialist agents led by an Orchestrator, running **in the browser** against the studio's real UI.

- **Planning: rules → verified cache → one AI call.** Common requests ("drop column X", "fill gaps with the median", a SELECT) are planned by rules with no AI call. Only valid plans are cached. Anything else costs exactly one call.
- **Durable runtime.** A task graph with a full lifecycle (pending, awaiting approval, running, verifying, completed, failed, blocked, cancelled), dependency scheduling, one data change at a time, parallel backend jobs, timeouts, retries with backoff, pause/resume/cancel, and recovery after a reload without repeating applied changes.
- **Approval classes.** Each capability is autonomous, batched, needs its own approval, or is prohibited. Custom code always needs approval and runs sandboxed.
- **Agents use the real controls.** They open steps, choose options, type and click the same buttons a person would. Every cursor movement maps to a real event, so what you see is what happened.
- **Checking the work.** Results are self-checked, risky ones are re-verified by a different method, contradictions are reported, and the Orchestrator redoes what went wrong. **Undo All** reverts the whole run.
- **25 acceptance tests** from the design blueprint run in CI, plus a coverage test that every feature is operable by an agent.

---

## AI: cost, fallbacks and limits

- **Providers in the owner's order:** Claude by default, then ARC (my OpenAI-compatible router across providers) and Gemini. Each request goes to the first route that's on and has a key, and moves on when it can't answer.
- **Cheap by design.** The capability catalog and agent skill sheets form a fixed system prompt that is **cached for an hour**, so later plans read it at a tenth of the price. JSON answers use strict structured output with a tight token limit: nothing to clean up, nothing to retry. Identical questions are answered from a per-person cache. A typical plan costs a fraction of a cent.
- **Spend control.** The owner sets daily dollar limits for everyone together and per person; usage is counted from the provider's own token report and kept in step across servers.
- **Self-updating models.** For Gemini the server lists the available models and tests them, rather than relying on a hard-coded name that gets retired.
- **Graceful without AI.** Rules still plan, simple questions are answered from the column profile, and narrations fall back to templates built from the real numbers. The UI says plainly why AI is unavailable.

---

## Data, versions and reproducibility

- Every change creates a **version** that records its parent and the operation that produced it: switch or undo at any time.
- Every analysis is logged with the data version it used.
- The **report** exports as PDF, HTML or Markdown; the **reproducibility package** contains the original and current data, lineage, workflows, the pandas script, the model card and a Jupyter notebook that reproduces the studio's numbers.

---

## Notebook kernels

Real Jupyter kernels (Python via ipykernel, R via IRkernel) in a separate service that only the studio's server can call. Each kernel runs as an unprivileged user with a memory cap and its own folder, and reaches the engine with a short-lived key scoped to one workspace. A `studio` helper reads and saves project tables, runs SQL and engine analyses; stale saves are refused. Integration tests prove a kernel can't reach another workspace.

---

## Multi-tenancy, privacy and security

- One isolated engine workspace per visitor, person or organisation; the tenant is chosen by the server from the session, never by the client.
- OpenID Connect sign-in (Google, Microsoft, Okta, any OIDC provider), email sign-in, *Delete my data*, expiry of anonymous workspaces, quotas per plan.
- Rate limits, strict security headers, cross-site request checks, SSRF protection on every import address, read-only SQL, safe parsing of uploaded workbooks (no XML entities, archive size limits).
- Visitors' own AI keys stay in their browser and are sent only with their requests.

---

## Testing and CI

| Suite | What it covers |
|---|---|
| **Vitest (~340 tests)** | Operations, parsers, SQL safety, KPI parser, statistics helpers, notebook models, and the agent system (planner, runtime, approvals, reviews, self-healing, the 25 acceptance tests, feature coverage) |
| **pytest (~220 tests)** | Metric ranges; EDA cross-checked against independent pandas computation; statistics against reference values (Cohen's tables, SciPy, scikit-learn, pingouin); forecast backtests; same-seed reproducibility; workspace isolation |
| **Kernel tests** | Real Python and R kernels against a real engine: versions, refused stale saves, timeouts, limits, isolation |

Every push runs the typecheck, both suites, ESLint, ruff, the build, the kernel tests and the generated-contract check in GitHub Actions.

---

## Deployment

- Docker images for the studio, the engine and the kernel service; `docker compose up` runs everything locally.
- Google Cloud Run for all services, scaling to zero; the studio wakes the engine when it's needed.
- A Google Cloud load balancer gives one canonical address with permanent redirects; pages are pre-rendered for search engines and social previews.

---

## Known limits and what's next

- **Free-tier hosting:** the engine sleeps when idle and has little memory, so very large datasets or many models at once can be slow.
- **Kernels run on one instance;** scaling to many concurrent users needs a kernel per container.
- **Organisations have no roles yet,** and sign-in is OIDC only (no SAML/SCIM).
- **Tableau / Power BI imports rebuild the essentials,** not a pixel copy; the conversion report says what didn't come across.
