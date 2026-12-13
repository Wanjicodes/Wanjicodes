## Wanjiru Ndung'u (Wanji)

I build forecasts and measurement that commercial leaders use to decide, and I build the data systems underneath them myself.

I have worked in data for eleven years: market research at Ipsos, market-entry and pricing analytics in Ethiopia, and since 2023 forecasting and measurement for multi-market brands from Dubai.

### The questions I work on

- **How much will we sell, and how sure are we?** Market sizing, annual and launch forecasts, simulation.
- **What should we charge?** Choice-based conjoint, pricing and bundling.
- **Did it work?** Channel measurement, churn and retention models, conversion analysis.

I prefer models that can be questioned: explainable methods, honest intervals, and a plain account of what the numbers support.

### Projects

| Repository | The question | What it shows |
|---|---|---|
| [aviation-route-monte-carlo](https://github.com/Wanjicodes/aviation-route-monte-carlo) | Will this route make money, and how sure are we? | A Monte Carlo profit-and-loss model for Dubai to Mumbai: five correlated risks, six stress scenarios, and a Prophet load-factor forecast validated on rolling history. The limits are written down, including an 80% interval that covers about 72% of actuals. Built from public sources. |
| [tessera-data-platform](https://github.com/Wanjicodes/tessera-data-platform) | Can the numbers under the model be trusted? | A reference data platform for sources that disagree: YAML data contracts, a dbt metric layer where each metric has an owner and a version, a FastAPI metric registry, tests and CI. |

Next: a causal inference case study.

### How I work

- **Source logic first.** What each system holds, where it disagrees with the others, and what the canonical model has to look like.
- **One definition per metric.** Versioned, owned and tested, not buried in someone's spreadsheet.
- **Limits stated.** Every forecast ships with its interval and with what it cannot tell you.
- **Decisions written down.** Architecture Decision Records as the work happens, not after. Future-me always needs the context.

### Problems I find interesting

- Source systems that don't agree with each other, with no canonical model in between
- KPIs that mean three different things depending on who you ask, and nobody owns the definition
- Manual processes that have quietly become load-bearing infrastructure
- Reports nobody trusts but everyone still uses
- Multi-market operations where the same metric has to mean the same thing in 12 different contexts

### Stack

**Modelling:** Python (pandas, NumPy, SciPy, Prophet), SQL.

**Data layer:** dbt, DuckDB, Prefect, FastAPI, Great Expectations, YAML data contracts.

**Cloud:** Azure (Synapse, Fabric). The route project adds a production design on Data Factory, Databricks (PySpark, Delta, MLflow) and Synapse.

**Workflow:** Git, Docker, GitHub Actions, Architecture Decision Records.

### A note on the work

Client work isn't published. The repositories here use public data, synthetic data, or simplified versions of problems I have worked on in production.

---

[LinkedIn](https://www.linkedin.com/in/junewanjirundungu/)
