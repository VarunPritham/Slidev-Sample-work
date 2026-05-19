---
theme: ./my-theme
title: "Table Layouts Showcase"
transition: slide-left
---

# Table Layouts
### 5 types — each filling the full slide

---
layout: table-data
---

::header::

# Data Table — Model Benchmarks

| Model | Parameters | Accuracy | F1 Score | P99 Latency | Cost / 1k tokens |
|---|---|---|---|---|---|
| GPT-4o | 200B | 96.4% | 0.963 | 142ms | $0.030 |
| Claude Sonnet | 130B | 95.1% | 0.949 | 118ms | $0.018 |
| Llama 3.1 70B | 70B | 92.8% | 0.921 | 87ms | $0.004 |
| Mistral Large | 56B | 91.3% | 0.908 | 74ms | $0.003 |
| GPT-3.5 Turbo | 20B | 88.7% | 0.881 | 61ms | $0.001 |

---
layout: table-compare
---

::header::

# Comparison Table — Orchestration Tools

| Feature | Airflow | Dagster | Prefect | Temporal |
|---|---|---|---|---|
| Python-native DAGs | ✓ | ✓ | ✓ | ✓ |
| Asset-based lineage | ✗ | ✓ | ✗ | ✗ |
| Built-in data catalogue | ✗ | ✓ | ✗ | ✗ |
| Local dev experience | ✗ | ✓ | ✓ | ~ |
| Managed cloud tier | ✓ | ✓ | ✓ | ✓ |
| Dynamic pipelines | ~ | ✓ | ✓ | ✓ |
| Open source | ✓ | ✓ | ✓ | ✓ |
| Learning curve | High | Medium | Low | High |

---
layout: table-metrics
---

::header::

# Metrics Table — Pipeline KPIs · Live

| Metric | Value | Delta | Status |
|---|---|---|---|
| Data Freshness | 4 min | <span class="up">▲ 12%</span> | <span class="badge badge-green">On Track</span> |
| Pipeline Success Rate | 99.2% | <span class="up">▲ 0.4%</span> | <span class="badge badge-green">On Track</span> |
| P99 Query Latency | 187ms | <span class="down">▼ 52%</span> | <span class="badge badge-red">Breached</span> |
| Daily Row Volume | 2.4B | <span class="up">▲ 18%</span> | <span class="badge badge-green">On Track</span> |
| Schema Drift Events | 3 | <span class="down">▼ 5</span> | <span class="badge badge-yellow">Watch</span> |
| SLA Breaches (7d) | 1 | <span class="down">▼ 1</span> | <span class="badge badge-yellow">Watch</span> |
| Feature Store Staleness | 9 min | <span class="flat">→ 0%</span> | <span class="badge badge-blue">Monitoring</span> |

---
layout: table-checklist
---

::header::

# Checklist — Model Release Readiness

| Item | Owner | Status |
|---|---|---|
| Training data audit complete | Data Team | <span class="tick">✓</span> |
| Holdout eval — accuracy > 94% | ML Eng | <span class="tick">✓</span> |
| Bias & fairness review | Ethics Board | <span class="tick">✓</span> |
| Shadow mode — 7 day soak | ML Ops | <span class="spin">◌</span> |
| Latency SLA validated (p99 < 150ms) | Infra | <span class="spin">◌</span> |
| Rollback plan documented | ML Ops | <span class="cross">✗</span> |
| Stakeholder sign-off | Product | <span class="dash">—</span> |

---
layout: table-alerts
---

::header::

# Alerts — Production Monitor · 09:14 UTC

| Sev | Alert | Description | Time |
|---|---|---|---|
| <span class="sev sev-crit">CRIT</span> | P99 Latency Spike | Inference latency exceeded 400ms threshold on GPU cluster A | 09:11 |
| <span class="sev sev-crit">CRIT</span> | Feature Store Lag | Feature freshness > 15 min on `user_risk_score` feature group | 09:08 |
| <span class="sev sev-warn">WARN</span> | Schema Drift | Unexpected null rate increase on `transaction_amount` column | 08:55 |
| <span class="sev sev-warn">WARN</span> | Model Confidence Drop | Mean prediction confidence dropped below 0.80 threshold | 08:41 |
| <span class="sev sev-info">INFO</span> | Retraining Triggered | Automatic retraining job started — estimated 42 min runtime | 08:40 |
| <span class="sev sev-ok">OK</span> | Daily Ingestion | 2.4B rows ingested and validated successfully | 07:30 |
