# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Revenue Intelligence Dashboard · Created: 2026-05-11

## Philosophy

This model follows classical third-normal-form (3NF) relational design, where every concept in the revenue intelligence domain receives its own table with explicit foreign key relationships. The schema is designed to be a single source of truth for subscription state, billing events, customer health, and revenue metrics, with strict referential integrity enforced at the database level.

The normalized approach mirrors how mature billing platforms (Stripe, Chargebee, Recurly) structure their own data: customers, subscriptions, plans, invoices, and line items as distinct entities joined through foreign keys. This means data ingested from billing providers maps cleanly onto the internal schema without impedance mismatch. Metrics like MRR, ARR, and churn are computed on-the-fly via SQL queries and materialized views rather than stored as denormalized snapshots.

This architecture is well-proven in financial systems where data integrity, auditability, and complex cross-entity reporting are paramount. It is the safest choice for teams familiar with relational modeling and wanting a schema that can grow predictably as new features (dunning, forecasting, CRM) are added.

**Best for:** Teams prioritizing data integrity, complex ad-hoc reporting, and a schema that maps directly to billing provider APIs.

**Trade-offs:**
- (+) Strong referential integrity prevents orphaned data and inconsistencies
- (+) Complex joins and aggregations are straightforward with standard SQL
- (+) Maps cleanly to Stripe/Chargebee/Recurly object models
- (+) Well-understood by most backend engineers
- (-) More tables means more migrations as the domain evolves
- (-) Real-time metric computation via joins can be slow at scale without aggressive materialized view management
- (-) Adding billing-provider-specific fields requires schema migrations rather than flexible storage
- (-) Temporal queries ("what was this customer's MRR on March 1st?") require explicit snapshot tables

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ASC 606 / IFRS 15 | `contracts` and `performance_obligations` tables model the five-step revenue recognition framework; `revenue_schedules` track recognition timing |
| ISO 4217 | All monetary columns use a separate `currency` CHAR(3) field referencing ISO 4217 codes |
| ISO 3166-1 alpha-2 | Customer `country` fields use two-letter country codes for jurisdiction modeling |
| ISO 8601 | All timestamps stored as `TIMESTAMPTZ`; date ranges use start/end pairs |
| SaaStr/Bessemer Metrics | MRR movement types (new, expansion, contraction, churn, reactivation) follow industry-standard definitions |
| Stripe Billing API | Entity structure (Customer, Subscription, Invoice, InvoiceLineItem, Plan/Price) mirrors Stripe's object model |

---

## Entity Management

### Organizations (Tenants)

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',  -- free, pro, enterprise
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    default_currency CHAR(3) NOT NULL DEFAULT 'USD',      -- ISO 4217
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_organizations_slug ON organizations (slug);
```

### Users & Access Control

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    name            VARCHAR(255),
    password_hash   VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organization_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',  -- owner, admin, analyst, viewer
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE INDEX idx_org_memberships_org ON organization_memberships (organization_id);
CREATE INDEX idx_org_memberships_user ON organization_memberships (user_id);
```

---

## Billing Source Integration

```sql
CREATE TABLE billing_sources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,   -- stripe, chargebee, recurly, zuora, custom
    provider_account_id VARCHAR(255),       -- e.g. Stripe account ID
    display_name    VARCHAR(255),
    api_key_encrypted BYTEA,               -- encrypted API key
    webhook_secret_encrypted BYTEA,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    sync_status     VARCHAR(50) DEFAULT 'pending',  -- pending, syncing, synced, error
    sync_error      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_billing_sources_org ON billing_sources (organization_id);
CREATE INDEX idx_billing_sources_provider ON billing_sources (provider);
```

---

## Core Subscription Entities

### Plans / Products

```sql
CREATE TABLE plans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id) ON DELETE CASCADE,
    external_id     VARCHAR(255) NOT NULL,  -- ID in the billing provider
    name            VARCHAR(255) NOT NULL,
    interval        VARCHAR(20) NOT NULL,   -- month, year, week, day
    interval_count  INTEGER NOT NULL DEFAULT 1,
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',  -- ISO 4217
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_plans_org ON plans (organization_id);
CREATE INDEX idx_plans_billing_source ON plans (billing_source_id);
```

### Customers

```sql
CREATE TABLE customers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id) ON DELETE CASCADE,
    external_id     VARCHAR(255) NOT NULL,  -- ID in the billing provider
    email           VARCHAR(255),
    name            VARCHAR(255),
    company         VARCHAR(255),
    country         CHAR(2),                -- ISO 3166-1 alpha-2
    city            VARCHAR(255),
    status          VARCHAR(50) NOT NULL DEFAULT 'active',  -- active, churned, lead
    first_seen_at   TIMESTAMPTZ,
    churned_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_customers_org ON customers (organization_id);
CREATE INDEX idx_customers_billing_source ON customers (billing_source_id);
CREATE INDEX idx_customers_status ON customers (organization_id, status);
CREATE INDEX idx_customers_email ON customers (organization_id, email);
```

### Subscriptions

```sql
CREATE TABLE subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
    plan_id         UUID NOT NULL REFERENCES plans(id),
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL,  -- active, trialing, past_due, canceled, paused
    quantity        INTEGER NOT NULL DEFAULT 1,
    mrr_cents       BIGINT NOT NULL DEFAULT 0,    -- normalized monthly amount
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    started_at      TIMESTAMPTZ NOT NULL,
    trial_end_at    TIMESTAMPTZ,
    canceled_at     TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    current_period_start TIMESTAMPTZ,
    current_period_end   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_subscriptions_org ON subscriptions (organization_id);
CREATE INDEX idx_subscriptions_customer ON subscriptions (customer_id);
CREATE INDEX idx_subscriptions_status ON subscriptions (organization_id, status);
CREATE INDEX idx_subscriptions_plan ON subscriptions (plan_id);
```

### Invoices

```sql
CREATE TABLE invoices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
    subscription_id UUID REFERENCES subscriptions(id),
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL,  -- draft, open, paid, void, uncollectible
    subtotal_cents  BIGINT NOT NULL DEFAULT 0,
    tax_cents       BIGINT NOT NULL DEFAULT 0,
    total_cents     BIGINT NOT NULL DEFAULT 0,
    amount_paid_cents BIGINT NOT NULL DEFAULT 0,
    amount_due_cents  BIGINT NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    invoice_date    DATE NOT NULL,
    due_date        DATE,
    paid_at         TIMESTAMPTZ,
    period_start    TIMESTAMPTZ,
    period_end      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_invoices_org ON invoices (organization_id);
CREATE INDEX idx_invoices_customer ON invoices (customer_id);
CREATE INDEX idx_invoices_subscription ON invoices (subscription_id);
CREATE INDEX idx_invoices_date ON invoices (organization_id, invoice_date);
CREATE INDEX idx_invoices_status ON invoices (organization_id, status);
```

### Invoice Line Items

```sql
CREATE TABLE invoice_line_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoices(id) ON DELETE CASCADE,
    subscription_id UUID REFERENCES subscriptions(id),
    plan_id         UUID REFERENCES plans(id),
    description     TEXT,
    quantity        INTEGER NOT NULL DEFAULT 1,
    unit_amount_cents BIGINT NOT NULL DEFAULT 0,
    amount_cents    BIGINT NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    period_start    TIMESTAMPTZ,
    period_end      TIMESTAMPTZ,
    proration       BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_invoice_line_items_invoice ON invoice_line_items (invoice_id);
CREATE INDEX idx_invoice_line_items_subscription ON invoice_line_items (subscription_id);
```

---

## MRR Movements & Metrics

### MRR Movements

```sql
CREATE TABLE mrr_movements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    subscription_id UUID NOT NULL REFERENCES subscriptions(id),
    movement_type   VARCHAR(30) NOT NULL,  -- new_business, expansion, contraction, churn, reactivation
    amount_cents    BIGINT NOT NULL,        -- positive for new/expansion/reactivation, negative for contraction/churn
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    effective_date  DATE NOT NULL,
    previous_mrr_cents BIGINT NOT NULL DEFAULT 0,
    new_mrr_cents   BIGINT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_mrr_movements_org_date ON mrr_movements (organization_id, effective_date);
CREATE INDEX idx_mrr_movements_customer ON mrr_movements (customer_id);
CREATE INDEX idx_mrr_movements_type ON mrr_movements (organization_id, movement_type, effective_date);
```

### Daily Metric Snapshots (Materialized)

```sql
CREATE TABLE metric_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    snapshot_date   DATE NOT NULL,
    mrr_cents       BIGINT NOT NULL DEFAULT 0,
    arr_cents       BIGINT NOT NULL DEFAULT 0,
    active_customers INTEGER NOT NULL DEFAULT 0,
    new_customers   INTEGER NOT NULL DEFAULT 0,
    churned_customers INTEGER NOT NULL DEFAULT 0,
    new_mrr_cents   BIGINT NOT NULL DEFAULT 0,
    expansion_mrr_cents BIGINT NOT NULL DEFAULT 0,
    contraction_mrr_cents BIGINT NOT NULL DEFAULT 0,
    churn_mrr_cents BIGINT NOT NULL DEFAULT 0,
    reactivation_mrr_cents BIGINT NOT NULL DEFAULT 0,
    net_mrr_movement_cents BIGINT NOT NULL DEFAULT 0,
    arpu_cents      BIGINT NOT NULL DEFAULT 0,    -- average revenue per user
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, snapshot_date, currency)
);

CREATE INDEX idx_metric_snapshots_org_date ON metric_snapshots (organization_id, snapshot_date);
```

---

## Revenue Recognition (ASC 606 / IFRS 15)

```sql
CREATE TABLE contracts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    subscription_id UUID REFERENCES subscriptions(id),
    contract_start  DATE NOT NULL,
    contract_end    DATE,
    total_value_cents BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE performance_obligations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    description     TEXT NOT NULL,
    standalone_price_cents BIGINT NOT NULL,
    allocated_price_cents  BIGINT NOT NULL,
    satisfaction_method VARCHAR(50) NOT NULL DEFAULT 'over_time',  -- over_time, point_in_time
    recognition_start DATE NOT NULL,
    recognition_end   DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE revenue_schedules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    performance_obligation_id UUID NOT NULL REFERENCES performance_obligations(id) ON DELETE CASCADE,
    recognition_date DATE NOT NULL,
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    recognized      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_revenue_schedules_date ON revenue_schedules (recognition_date, recognized);
```

---

## Cohort Analysis

```sql
CREATE TABLE customer_cohorts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    cohort_month    DATE NOT NULL,          -- first day of the signup month
    initial_plan_id UUID REFERENCES plans(id),
    initial_mrr_cents BIGINT NOT NULL DEFAULT 0,
    country         CHAR(2),
    segment         VARCHAR(100),           -- user-defined segment label
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, customer_id)
);

CREATE INDEX idx_customer_cohorts_month ON customer_cohorts (organization_id, cohort_month);
CREATE INDEX idx_customer_cohorts_segment ON customer_cohorts (organization_id, segment);

CREATE TABLE cohort_retention (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    cohort_month    DATE NOT NULL,
    months_since_signup INTEGER NOT NULL,
    customers_remaining INTEGER NOT NULL,
    mrr_remaining_cents BIGINT NOT NULL,
    retention_rate  NUMERIC(5,4),           -- 0.0000 to 1.0000
    revenue_retention_rate NUMERIC(5,4),
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, cohort_month, months_since_signup, currency)
);

CREATE INDEX idx_cohort_retention_org ON cohort_retention (organization_id, cohort_month);
```

---

## AI & ML Features

### Account Health Scoring

```sql
CREATE TABLE account_health_scores (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    score_date      DATE NOT NULL,
    churn_probability   NUMERIC(5,4) NOT NULL,  -- 0.0000 to 1.0000
    expansion_probability NUMERIC(5,4) NOT NULL,
    health_grade    CHAR(1) NOT NULL,           -- A, B, C, D, F
    model_version   VARCHAR(50) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, customer_id, score_date)
);

CREATE INDEX idx_health_scores_org_date ON account_health_scores (organization_id, score_date);
CREATE INDEX idx_health_scores_customer ON account_health_scores (customer_id);

CREATE TABLE score_feature_attributions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    health_score_id UUID NOT NULL REFERENCES account_health_scores(id) ON DELETE CASCADE,
    feature_name    VARCHAR(100) NOT NULL,       -- e.g. 'login_frequency', 'support_tickets_30d'
    feature_value   NUMERIC,
    shap_value      NUMERIC NOT NULL,            -- SHAP attribution value
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_score_features_score ON score_feature_attributions (health_score_id);
```

### Anomaly Detection

```sql
CREATE TABLE anomaly_detections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    metric_name     VARCHAR(100) NOT NULL,  -- mrr, churn_rate, expansion_mrr, etc.
    anomaly_type    VARCHAR(50) NOT NULL,   -- spike, drop, trend_change
    severity        VARCHAR(20) NOT NULL,   -- low, medium, high, critical
    expected_value  NUMERIC NOT NULL,
    actual_value    NUMERIC NOT NULL,
    deviation_pct   NUMERIC NOT NULL,
    explanation     TEXT,                    -- AI-generated explanation
    is_acknowledged BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomalies_org ON anomaly_detections (organization_id, detected_at);
CREATE INDEX idx_anomalies_severity ON anomaly_detections (organization_id, severity);
```

### Forecasts

```sql
CREATE TABLE forecasts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    metric_name     VARCHAR(100) NOT NULL,
    forecast_date   DATE NOT NULL,           -- the date being predicted
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    model_type      VARCHAR(50) NOT NULL,    -- prophet, arima, monte_carlo, bayesian
    predicted_value NUMERIC NOT NULL,
    lower_bound_95  NUMERIC,
    upper_bound_95  NUMERIC,
    lower_bound_80  NUMERIC,
    upper_bound_80  NUMERIC,
    currency        CHAR(3) DEFAULT 'USD',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_forecasts_org ON forecasts (organization_id, metric_name, forecast_date);
```

---

## Alerting & Notifications

```sql
CREATE TABLE alert_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    created_by      UUID NOT NULL REFERENCES users(id),
    name            VARCHAR(255) NOT NULL,
    metric_name     VARCHAR(100) NOT NULL,
    condition       VARCHAR(50) NOT NULL,   -- gt, lt, gte, lte, pct_change_gt, pct_change_lt
    threshold_value NUMERIC NOT NULL,
    lookback_days   INTEGER NOT NULL DEFAULT 7,
    notification_channels TEXT[] NOT NULL,   -- ['email', 'slack']
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE alert_notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    alert_rule_id   UUID NOT NULL REFERENCES alert_rules(id) ON DELETE CASCADE,
    triggered_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    metric_value    NUMERIC NOT NULL,
    threshold_value NUMERIC NOT NULL,
    channel         VARCHAR(50) NOT NULL,
    delivery_status VARCHAR(50) NOT NULL DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alert_notifications_rule ON alert_notifications (alert_rule_id, triggered_at);
```

---

## Dashboards & Exports

```sql
CREATE TABLE dashboards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    created_by      UUID NOT NULL REFERENCES users(id),
    name            VARCHAR(255) NOT NULL,
    is_default      BOOLEAN NOT NULL DEFAULT false,
    layout_config   JSONB NOT NULL DEFAULT '[]',  -- widget positions and sizes
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE dashboard_widgets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dashboard_id    UUID NOT NULL REFERENCES dashboards(id) ON DELETE CASCADE,
    widget_type     VARCHAR(50) NOT NULL,    -- mrr_chart, waterfall, cohort_table, metric_tile
    title           VARCHAR(255),
    config          JSONB NOT NULL DEFAULT '{}',  -- metric, filters, date range
    position_x      INTEGER NOT NULL DEFAULT 0,
    position_y      INTEGER NOT NULL DEFAULT 0,
    width           INTEGER NOT NULL DEFAULT 4,
    height          INTEGER NOT NULL DEFAULT 3,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dashboard_widgets_dashboard ON dashboard_widgets (dashboard_id);

CREATE TABLE export_jobs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    requested_by    UUID NOT NULL REFERENCES users(id),
    export_type     VARCHAR(50) NOT NULL,    -- csv, png, pdf
    parameters      JSONB NOT NULL DEFAULT '{}',
    status          VARCHAR(50) NOT NULL DEFAULT 'pending',
    file_url        TEXT,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## NL Query & AI Interactions

```sql
CREATE TABLE nl_queries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    query_text      TEXT NOT NULL,
    generated_sql   TEXT,
    result_summary  TEXT,
    execution_time_ms INTEGER,
    was_successful  BOOLEAN NOT NULL DEFAULT true,
    feedback_rating SMALLINT,                -- 1-5 user rating
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_nl_queries_org ON nl_queries (organization_id, created_at);
```

---

## Row-Level Security

```sql
-- Enable RLS on all tenant-scoped tables
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE mrr_movements ENABLE ROW LEVEL SECURITY;
ALTER TABLE metric_snapshots ENABLE ROW LEVEL SECURITY;

-- Example policy (applied to each tenant-scoped table)
CREATE POLICY tenant_isolation ON customers
    USING (organization_id = current_setting('app.current_organization_id')::UUID);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Multi-tenancy & Auth | 3 | organizations, users, organization_memberships |
| Billing Integration | 1 | billing_sources |
| Subscription Core | 5 | plans, customers, subscriptions, invoices, invoice_line_items |
| MRR & Metrics | 2 | mrr_movements, metric_snapshots |
| Revenue Recognition | 3 | contracts, performance_obligations, revenue_schedules |
| Cohort Analysis | 2 | customer_cohorts, cohort_retention |
| AI & ML | 4 | account_health_scores, score_feature_attributions, anomaly_detections, forecasts |
| Alerting | 2 | alert_rules, alert_notifications |
| Dashboards & Export | 3 | dashboards, dashboard_widgets, export_jobs |
| NL Query | 1 | nl_queries |
| **Total** | **26** | |

---

## Key Design Decisions

1. **All monetary values stored as BIGINT cents** — avoids floating-point precision issues inherent in NUMERIC for financial calculations; matches Stripe/ChartMogul conventions where amounts are integer cents.

2. **Separate `mrr_movements` table rather than computing on the fly** — while MRR could theoretically be derived from subscription state changes, pre-computing and storing movements enables fast waterfall charts and trend analysis without expensive temporal joins.

3. **`metric_snapshots` as a daily roll-up** — provides O(1) lookups for historical metric values rather than re-aggregating from raw data each time. Populated by a nightly batch job.

4. **`billing_source_id` on every ingested entity** — enables multi-billing-source aggregation (Stripe + Recurly in one view) while maintaining clean data lineage back to the source system.

5. **External IDs with uniqueness constraints** — every entity ingested from a billing provider carries its `external_id` with a unique constraint scoped to the billing source, enabling idempotent sync operations.

6. **ASC 606 tables are optional but present** — not all users need revenue recognition, but having the schema ready means the feature can be enabled without a migration.

7. **SHAP values stored per feature per score** — enables the "why is this customer at risk?" explainability UI without re-running the ML model. Trade-off is storage cost (N rows per score × M features).

8. **Row-Level Security for multi-tenancy** — uses PostgreSQL's native RLS with `organization_id` as the partition key, avoiding application-level query filtering bugs that could leak tenant data.

9. **Dashboard layout stored as JSONB** — widget positions and sizes are inherently flexible and rarely queried; JSONB avoids over-normalizing a UI concern.

10. **ISO standards throughout** — ISO 4217 for currencies, ISO 3166 for countries, ISO 8601 for timestamps. Ensures data is portable and aligns with billing provider conventions.
