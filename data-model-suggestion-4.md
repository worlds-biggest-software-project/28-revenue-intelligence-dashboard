# Data Model Suggestion 4: Time-Series Analytics-First

> Project: Revenue Intelligence Dashboard · Created: 2026-05-11

## Philosophy

This model is designed around the premise that a revenue intelligence dashboard is fundamentally a time-series analytics platform. The primary workload is not CRUD on individual subscriptions — it is aggregating, trending, forecasting, and anomaly-detecting across time-partitioned metric data. The schema is optimized for these analytical queries using PostgreSQL with the TimescaleDB extension, which provides hypertables (automatic time-based partitioning), continuous aggregates (incrementally maintained materialized views), and compression for historical data.

The core insight is that once billing data is ingested and MRR movements are computed, most user-facing queries are time-range aggregations: "show MRR trend for the last 12 months," "compare Q1 vs. Q2 churn rates," "forecast ARR for the next 6 months." These queries dominate the workload, and optimizing for them — rather than optimizing for the less frequent CRUD on customer and subscription records — produces a system that feels fast at the dashboard layer where users spend 90% of their time.

This approach draws from observability platforms (Prometheus, InfluxDB, Datadog) and financial analytics systems that partition data by time and pre-aggregate at multiple resolutions. TimescaleDB is a natural fit because it runs as a PostgreSQL extension, requiring no separate database infrastructure, and provides purpose-built features (time_bucket, continuous aggregates, compression) that would otherwise require custom application code.

**Best for:** Teams building a dashboard-first product where query performance on time-range aggregations is the top priority, and who want built-in compression and retention policies for growing data.

**Trade-offs:**
- (+) Time-range queries (the dominant workload) are extremely fast with hypertable partitioning
- (+) Continuous aggregates provide real-time dashboards without background batch jobs
- (+) Automatic compression reduces storage costs for historical data by 90%+
- (+) Retention policies automate data lifecycle management (keep raw events for 2 years, aggregates forever)
- (+) All the power of PostgreSQL (joins, CTEs, window functions) plus time-series extensions
- (-) Requires TimescaleDB extension — adds an operational dependency beyond vanilla PostgreSQL
- (-) Hypertables have constraints: no unique indexes across partitions on non-time columns
- (-) CRUD-heavy operations on individual entities (customer updates) don't benefit from the time-series optimizations
- (-) Continuous aggregates add complexity — must understand refresh policies and invalidation
- (-) Less portable than pure PostgreSQL — harder to migrate to a different database

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ASC 606 / IFRS 15 | Revenue recognition schedules stored as time-series data with daily granularity for precise recognition timing |
| ISO 4217 | All monetary fields include a `currency` column (CHAR(3)); multi-currency aggregation handled in continuous aggregates |
| ISO 3166-1 alpha-2 | Customer `country` used as a dimension in metric aggregation |
| ISO 8601 | `event_time` TIMESTAMPTZ on all hypertables; `time_bucket()` functions for ISO-aligned intervals |
| SaaStr/Bessemer Metrics | MRR, ARR, NRR, GRR, churn rate, ARPU, LTV, CAC computed as continuous aggregates |
| TimescaleDB best practices | Hypertable chunk intervals, compression policies, and retention policies follow TimescaleDB documentation |

---

## Operational Tables (Standard PostgreSQL)

These tables store entity state and are queried by primary key or small result sets. They are regular PostgreSQL tables, not hypertables.

### Organizations & Users

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    default_currency CHAR(3) NOT NULL DEFAULT 'USD',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    name            VARCHAR(255),
    password_hash   VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    preferences     JSONB NOT NULL DEFAULT '{}',
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organization_memberships (
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organization_id, user_id)
);
```

### Billing Sources

```sql
CREATE TABLE billing_sources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,
    display_name    VARCHAR(255),
    credentials     JSONB NOT NULL DEFAULT '{}',  -- encrypted at application layer
    sync_config     JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    sync_status     VARCHAR(50) DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_billing_sources_org ON billing_sources (organization_id);
```

### Customers (Dimensional)

```sql
CREATE TABLE customers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    email           VARCHAR(255),
    name            VARCHAR(255),
    company         VARCHAR(255),
    country         CHAR(2),
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    segment         VARCHAR(100),           -- enterprise, mid_market, smb
    cohort_month    DATE,                   -- first day of signup month
    attributes      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_customers_org ON customers (organization_id, status);
CREATE INDEX idx_customers_segment ON customers (organization_id, segment);
CREATE INDEX idx_customers_cohort ON customers (organization_id, cohort_month);
CREATE INDEX idx_customers_attributes ON customers USING GIN (attributes jsonb_path_ops);
```

### Subscriptions (Dimensional)

```sql
CREATE TABLE subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    plan_name       VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL,
    quantity        INTEGER NOT NULL DEFAULT 1,
    mrr_cents       BIGINT NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    interval        VARCHAR(20) NOT NULL,
    started_at      TIMESTAMPTZ NOT NULL,
    canceled_at     TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    plan_details    JSONB NOT NULL DEFAULT '{}',
    provider_data   JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_subscriptions_org ON subscriptions (organization_id, status);
CREATE INDEX idx_subscriptions_customer ON subscriptions (customer_id);
```

---

## Time-Series Hypertables (TimescaleDB)

These tables are converted to hypertables with time-based partitioning. They are the heart of the analytics engine.

### Billing Events (Raw Ingestion)

```sql
CREATE TABLE billing_events (
    event_time      TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,
    billing_source_id UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,   -- invoice.paid, subscription.created, etc.
    customer_id     UUID NOT NULL,
    subscription_id UUID,
    external_event_id VARCHAR(255),
    amount_cents    BIGINT DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    payload         JSONB NOT NULL DEFAULT '{}'
);

-- Convert to hypertable with 1-week chunks
SELECT create_hypertable('billing_events', 'event_time',
    chunk_time_interval => INTERVAL '1 week');

CREATE INDEX idx_billing_events_org ON billing_events (organization_id, event_time DESC);
CREATE INDEX idx_billing_events_customer ON billing_events (customer_id, event_time DESC);
CREATE INDEX idx_billing_events_type ON billing_events (event_type, event_time DESC);

-- Compress chunks older than 30 days
ALTER TABLE billing_events SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'organization_id,customer_id',
    timescaledb.compress_orderby = 'event_time DESC'
);

SELECT add_compression_policy('billing_events', INTERVAL '30 days');

-- Retain raw events for 2 years
SELECT add_retention_policy('billing_events', INTERVAL '2 years');
```

### MRR Movements (Computed Facts)

```sql
CREATE TABLE mrr_movements (
    event_time      TIMESTAMPTZ NOT NULL,     -- when the movement took effect
    organization_id UUID NOT NULL,
    customer_id     UUID NOT NULL,
    subscription_id UUID NOT NULL,
    movement_type   VARCHAR(30) NOT NULL,     -- new_business, expansion, contraction, churn, reactivation
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    previous_mrr_cents BIGINT NOT NULL DEFAULT 0,
    new_mrr_cents   BIGINT NOT NULL DEFAULT 0,
    plan_name       VARCHAR(255),
    segment         VARCHAR(100),             -- denormalized from customer for fast aggregation
    country         CHAR(2),                  -- denormalized from customer for fast aggregation
    context         JSONB DEFAULT '{}'
);

SELECT create_hypertable('mrr_movements', 'event_time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_mrr_movements_org ON mrr_movements (organization_id, event_time DESC);
CREATE INDEX idx_mrr_movements_type ON mrr_movements (organization_id, movement_type, event_time DESC);
CREATE INDEX idx_mrr_movements_customer ON mrr_movements (customer_id, event_time DESC);
CREATE INDEX idx_mrr_movements_segment ON mrr_movements (organization_id, segment, event_time DESC);

ALTER TABLE mrr_movements SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'organization_id,movement_type',
    timescaledb.compress_orderby = 'event_time DESC'
);

SELECT add_compression_policy('mrr_movements', INTERVAL '90 days');
```

### Customer MRR Snapshots (Daily State)

```sql
-- Daily snapshot of each customer's MRR — enables point-in-time queries
CREATE TABLE customer_mrr_daily (
    snapshot_time   TIMESTAMPTZ NOT NULL,     -- midnight UTC of the snapshot date
    organization_id UUID NOT NULL,
    customer_id     UUID NOT NULL,
    mrr_cents       BIGINT NOT NULL DEFAULT 0,
    arr_cents       BIGINT NOT NULL DEFAULT 0,
    active_subscriptions INTEGER NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    plan_name       VARCHAR(255),
    segment         VARCHAR(100),
    country         CHAR(2)
);

SELECT create_hypertable('customer_mrr_daily', 'snapshot_time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_customer_mrr_daily_org ON customer_mrr_daily (organization_id, snapshot_time DESC);
CREATE INDEX idx_customer_mrr_daily_customer ON customer_mrr_daily (customer_id, snapshot_time DESC);

ALTER TABLE customer_mrr_daily SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'organization_id,customer_id',
    timescaledb.compress_orderby = 'snapshot_time DESC'
);

SELECT add_compression_policy('customer_mrr_daily', INTERVAL '90 days');
SELECT add_retention_policy('customer_mrr_daily', INTERVAL '3 years');
```

---

## Continuous Aggregates (Auto-Refreshing Materialized Views)

### Daily MRR Summary

```sql
CREATE MATERIALIZED VIEW daily_mrr_summary
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', event_time) AS bucket,
    organization_id,
    currency,
    SUM(CASE WHEN movement_type = 'new_business' THEN amount_cents ELSE 0 END) AS new_mrr_cents,
    SUM(CASE WHEN movement_type = 'expansion' THEN amount_cents ELSE 0 END) AS expansion_mrr_cents,
    SUM(CASE WHEN movement_type = 'contraction' THEN amount_cents ELSE 0 END) AS contraction_mrr_cents,
    SUM(CASE WHEN movement_type = 'churn' THEN amount_cents ELSE 0 END) AS churn_mrr_cents,
    SUM(CASE WHEN movement_type = 'reactivation' THEN amount_cents ELSE 0 END) AS reactivation_mrr_cents,
    SUM(amount_cents) AS net_mrr_change_cents,
    COUNT(DISTINCT customer_id) FILTER (WHERE movement_type = 'new_business') AS new_customers,
    COUNT(DISTINCT customer_id) FILTER (WHERE movement_type = 'churn') AS churned_customers
FROM mrr_movements
GROUP BY bucket, organization_id, currency;

-- Refresh automatically every 5 minutes, covering the last hour
SELECT add_continuous_aggregate_policy('daily_mrr_summary',
    start_offset => INTERVAL '3 days',
    end_offset   => INTERVAL '1 hour',
    schedule_interval => INTERVAL '5 minutes');
```

### Weekly MRR Summary

```sql
CREATE MATERIALIZED VIEW weekly_mrr_summary
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 week', event_time) AS bucket,
    organization_id,
    currency,
    SUM(CASE WHEN movement_type = 'new_business' THEN amount_cents ELSE 0 END) AS new_mrr_cents,
    SUM(CASE WHEN movement_type = 'expansion' THEN amount_cents ELSE 0 END) AS expansion_mrr_cents,
    SUM(CASE WHEN movement_type = 'contraction' THEN amount_cents ELSE 0 END) AS contraction_mrr_cents,
    SUM(CASE WHEN movement_type = 'churn' THEN amount_cents ELSE 0 END) AS churn_mrr_cents,
    SUM(CASE WHEN movement_type = 'reactivation' THEN amount_cents ELSE 0 END) AS reactivation_mrr_cents,
    SUM(amount_cents) AS net_mrr_change_cents,
    COUNT(DISTINCT customer_id) FILTER (WHERE movement_type = 'new_business') AS new_customers,
    COUNT(DISTINCT customer_id) FILTER (WHERE movement_type = 'churn') AS churned_customers
FROM mrr_movements
GROUP BY bucket, organization_id, currency;

SELECT add_continuous_aggregate_policy('weekly_mrr_summary',
    start_offset => INTERVAL '2 weeks',
    end_offset   => INTERVAL '1 hour',
    schedule_interval => INTERVAL '30 minutes');
```

### Monthly MRR Summary

```sql
CREATE MATERIALIZED VIEW monthly_mrr_summary
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 month', event_time) AS bucket,
    organization_id,
    currency,
    SUM(CASE WHEN movement_type = 'new_business' THEN amount_cents ELSE 0 END) AS new_mrr_cents,
    SUM(CASE WHEN movement_type = 'expansion' THEN amount_cents ELSE 0 END) AS expansion_mrr_cents,
    SUM(CASE WHEN movement_type = 'contraction' THEN amount_cents ELSE 0 END) AS contraction_mrr_cents,
    SUM(CASE WHEN movement_type = 'churn' THEN amount_cents ELSE 0 END) AS churn_mrr_cents,
    SUM(CASE WHEN movement_type = 'reactivation' THEN amount_cents ELSE 0 END) AS reactivation_mrr_cents,
    SUM(amount_cents) AS net_mrr_change_cents,
    COUNT(DISTINCT customer_id) FILTER (WHERE movement_type = 'new_business') AS new_customers,
    COUNT(DISTINCT customer_id) FILTER (WHERE movement_type = 'churn') AS churned_customers
FROM mrr_movements
GROUP BY bucket, organization_id, currency;

SELECT add_continuous_aggregate_policy('monthly_mrr_summary',
    start_offset => INTERVAL '3 months',
    end_offset   => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');
```

### MRR by Segment (Daily)

```sql
CREATE MATERIALIZED VIEW daily_mrr_by_segment
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', event_time) AS bucket,
    organization_id,
    segment,
    currency,
    SUM(amount_cents) AS net_mrr_change_cents,
    COUNT(DISTINCT customer_id) AS affected_customers
FROM mrr_movements
WHERE segment IS NOT NULL
GROUP BY bucket, organization_id, segment, currency;

SELECT add_continuous_aggregate_policy('daily_mrr_by_segment',
    start_offset => INTERVAL '3 days',
    end_offset   => INTERVAL '1 hour',
    schedule_interval => INTERVAL '10 minutes');
```

### MRR by Plan (Daily)

```sql
CREATE MATERIALIZED VIEW daily_mrr_by_plan
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', event_time) AS bucket,
    organization_id,
    plan_name,
    currency,
    SUM(amount_cents) AS net_mrr_change_cents,
    COUNT(DISTINCT customer_id) AS affected_customers
FROM mrr_movements
WHERE plan_name IS NOT NULL
GROUP BY bucket, organization_id, plan_name, currency;

SELECT add_continuous_aggregate_policy('daily_mrr_by_plan',
    start_offset => INTERVAL '3 days',
    end_offset   => INTERVAL '1 hour',
    schedule_interval => INTERVAL '10 minutes');
```

---

## AI & ML Tables

### Anomaly Detection Results

```sql
CREATE TABLE anomaly_detections (
    detection_time  TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,
    metric_name     VARCHAR(100) NOT NULL,
    anomaly_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL,
    expected_value  NUMERIC NOT NULL,
    actual_value    NUMERIC NOT NULL,
    deviation_pct   NUMERIC NOT NULL,
    explanation     TEXT,
    is_acknowledged BOOLEAN NOT NULL DEFAULT false,
    context         JSONB NOT NULL DEFAULT '{}'
);

SELECT create_hypertable('anomaly_detections', 'detection_time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_anomaly_org ON anomaly_detections (organization_id, detection_time DESC);
CREATE INDEX idx_anomaly_severity ON anomaly_detections (organization_id, severity, detection_time DESC);
```

### Forecast Points

```sql
CREATE TABLE forecast_points (
    forecast_time   TIMESTAMPTZ NOT NULL,     -- the date being predicted
    organization_id UUID NOT NULL,
    metric_name     VARCHAR(100) NOT NULL,
    model_type      VARCHAR(50) NOT NULL,
    predicted_value NUMERIC NOT NULL,
    lower_bound_95  NUMERIC,
    upper_bound_95  NUMERIC,
    lower_bound_80  NUMERIC,
    upper_bound_80  NUMERIC,
    currency        CHAR(3) DEFAULT 'USD',
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    model_details   JSONB DEFAULT '{}'
);

SELECT create_hypertable('forecast_points', 'forecast_time',
    chunk_time_interval => INTERVAL '3 months');

CREATE INDEX idx_forecast_org ON forecast_points (organization_id, metric_name, forecast_time DESC);
```

### Account Health Score History

```sql
CREATE TABLE account_health_history (
    score_time      TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,
    customer_id     UUID NOT NULL,
    churn_probability   NUMERIC(5,4) NOT NULL,
    expansion_probability NUMERIC(5,4) NOT NULL,
    health_grade    CHAR(1) NOT NULL,
    model_version   VARCHAR(50) NOT NULL,
    top_factors     JSONB NOT NULL DEFAULT '[]'
);

SELECT create_hypertable('account_health_history', 'score_time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_health_history_org ON account_health_history (organization_id, score_time DESC);
CREATE INDEX idx_health_history_customer ON account_health_history (customer_id, score_time DESC);

ALTER TABLE account_health_history SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'organization_id,customer_id',
    timescaledb.compress_orderby = 'score_time DESC'
);

SELECT add_compression_policy('account_health_history', INTERVAL '90 days');
```

### Feature Store (for ML model inputs)

```sql
CREATE TABLE ml_features (
    feature_time    TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,
    customer_id     UUID NOT NULL,
    -- Pre-computed features for churn/expansion models
    login_count_7d  INTEGER DEFAULT 0,
    login_count_30d INTEGER DEFAULT 0,
    api_calls_7d    BIGINT DEFAULT 0,
    api_calls_30d   BIGINT DEFAULT 0,
    support_tickets_14d INTEGER DEFAULT 0,
    support_tickets_30d INTEGER DEFAULT 0,
    mrr_trend_30d   NUMERIC,                -- percentage change
    mrr_trend_90d   NUMERIC,
    days_since_last_login INTEGER,
    seat_utilization NUMERIC(5,4),
    feature_adoption_score NUMERIC(5,4),
    nps_score       SMALLINT,
    days_until_renewal INTEGER,
    extra_features  JSONB DEFAULT '{}'       -- extensible feature storage
);

SELECT create_hypertable('ml_features', 'feature_time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_ml_features_org ON ml_features (organization_id, feature_time DESC);
CREATE INDEX idx_ml_features_customer ON ml_features (customer_id, feature_time DESC);

ALTER TABLE ml_features SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'organization_id,customer_id',
    timescaledb.compress_orderby = 'feature_time DESC'
);

SELECT add_compression_policy('ml_features', INTERVAL '90 days');
```

---

## Alerting & Dashboards

```sql
CREATE TABLE alert_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    created_by      UUID NOT NULL REFERENCES users(id),
    name            VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    rule_config     JSONB NOT NULL,
    last_triggered_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE alert_history (
    alert_time      TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,
    alert_rule_id   UUID NOT NULL,
    metric_value    NUMERIC NOT NULL,
    threshold_value NUMERIC NOT NULL,
    delivery_status VARCHAR(50) NOT NULL DEFAULT 'pending',
    delivery_details JSONB DEFAULT '{}'
);

SELECT create_hypertable('alert_history', 'alert_time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_alert_history_org ON alert_history (organization_id, alert_time DESC);

CREATE TABLE dashboards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    created_by      UUID NOT NULL REFERENCES users(id),
    name            VARCHAR(255) NOT NULL,
    is_default      BOOLEAN NOT NULL DEFAULT false,
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE nl_query_log (
    query_time      TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,
    user_id         UUID NOT NULL,
    query_text      TEXT NOT NULL,
    generated_sql   TEXT,
    result_summary  TEXT,
    execution_time_ms INTEGER,
    was_successful  BOOLEAN NOT NULL DEFAULT true,
    feedback_rating SMALLINT,
    query_context   JSONB DEFAULT '{}'
);

SELECT create_hypertable('nl_query_log', 'query_time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_nl_query_org ON nl_query_log (organization_id, query_time DESC);
```

---

## Example Analytical Queries

### Current MRR (using continuous aggregate)

```sql
-- Fast: reads pre-aggregated data
SELECT
    bucket,
    new_mrr_cents,
    expansion_mrr_cents,
    contraction_mrr_cents,
    churn_mrr_cents,
    reactivation_mrr_cents,
    net_mrr_change_cents
FROM daily_mrr_summary
WHERE organization_id = $org_id
  AND bucket >= now() - INTERVAL '90 days'
ORDER BY bucket;
```

### MRR Waterfall for a Given Month

```sql
SELECT
    movement_type,
    SUM(amount_cents) AS total_cents,
    COUNT(DISTINCT customer_id) AS customer_count
FROM mrr_movements
WHERE organization_id = $org_id
  AND event_time >= '2026-04-01'
  AND event_time < '2026-05-01'
GROUP BY movement_type
ORDER BY
    CASE movement_type
        WHEN 'new_business' THEN 1
        WHEN 'reactivation' THEN 2
        WHEN 'expansion' THEN 3
        WHEN 'contraction' THEN 4
        WHEN 'churn' THEN 5
    END;
```

### Cohort Retention (computed from daily snapshots)

```sql
WITH cohort_start AS (
    SELECT
        c.cohort_month,
        COUNT(DISTINCT c.id) AS cohort_size,
        SUM(cmd.mrr_cents) AS initial_mrr
    FROM customers c
    JOIN customer_mrr_daily cmd ON cmd.customer_id = c.id
        AND cmd.snapshot_time = c.cohort_month + INTERVAL '1 day'
    WHERE c.organization_id = $org_id
    GROUP BY c.cohort_month
),
cohort_monthly AS (
    SELECT
        c.cohort_month,
        time_bucket('1 month', cmd.snapshot_time) AS month,
        COUNT(DISTINCT cmd.customer_id) FILTER (WHERE cmd.mrr_cents > 0) AS active,
        SUM(cmd.mrr_cents) AS total_mrr
    FROM customers c
    JOIN customer_mrr_daily cmd ON cmd.customer_id = c.id
        AND cmd.organization_id = c.organization_id
    WHERE c.organization_id = $org_id
    GROUP BY c.cohort_month, time_bucket('1 month', cmd.snapshot_time)
)
SELECT
    cs.cohort_month,
    cs.cohort_size,
    cm.month,
    EXTRACT(MONTH FROM age(cm.month, cs.cohort_month))::INTEGER AS months_since,
    cm.active,
    cm.active::NUMERIC / cs.cohort_size AS customer_retention,
    cm.total_mrr,
    cm.total_mrr::NUMERIC / NULLIF(cs.initial_mrr, 0) AS revenue_retention
FROM cohort_start cs
JOIN cohort_monthly cm USING (cohort_month)
ORDER BY cs.cohort_month, cm.month;
```

### Customer MRR at a Point in Time

```sql
-- What was customer X's MRR on March 1st?
SELECT mrr_cents, plan_name, active_subscriptions
FROM customer_mrr_daily
WHERE customer_id = $customer_id
  AND snapshot_time <= '2026-03-01'
ORDER BY snapshot_time DESC
LIMIT 1;
```

### Forecast vs. Actual Comparison

```sql
SELECT
    f.forecast_time AS period,
    f.predicted_value,
    f.lower_bound_95,
    f.upper_bound_95,
    COALESCE(
        (SELECT SUM(net_mrr_change_cents)
         FROM daily_mrr_summary
         WHERE organization_id = f.organization_id
           AND bucket = f.forecast_time),
        NULL
    ) AS actual_value
FROM forecast_points f
WHERE f.organization_id = $org_id
  AND f.metric_name = 'mrr'
  AND f.model_type = 'prophet'
  AND f.forecast_time BETWEEN '2026-01-01' AND '2026-06-01'
ORDER BY f.forecast_time;
```

---

## Row-Level Security

```sql
ALTER TABLE billing_events ENABLE ROW LEVEL SECURITY;
ALTER TABLE mrr_movements ENABLE ROW LEVEL SECURITY;
ALTER TABLE customer_mrr_daily ENABLE ROW LEVEL SECURITY;
ALTER TABLE anomaly_detections ENABLE ROW LEVEL SECURITY;
ALTER TABLE forecast_points ENABLE ROW LEVEL SECURITY;
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON billing_events
    USING (organization_id = current_setting('app.current_organization_id')::UUID);

-- Same pattern for all tenant-scoped tables and hypertables
```

---

## Table Count Summary

| Category | Tables | Type | Notes |
|----------|--------|------|-------|
| Multi-tenancy & Auth | 3 | Regular | organizations, users, organization_memberships |
| Billing Integration | 1 | Regular | billing_sources |
| Dimensional Entities | 2 | Regular | customers, subscriptions |
| Raw Ingestion | 1 | Hypertable | billing_events (compressed after 30d) |
| MRR Facts | 1 | Hypertable | mrr_movements |
| Point-in-Time State | 1 | Hypertable | customer_mrr_daily (compressed after 90d) |
| Continuous Aggregates | 5 | Materialized Views | daily/weekly/monthly summaries, by segment, by plan |
| AI & ML | 4 | Hypertable | anomaly_detections, forecast_points, account_health_history, ml_features |
| Alerting | 2 | Regular + Hypertable | alert_rules (regular), alert_history (hypertable) |
| Dashboards & NL Query | 2 | Regular + Hypertable | dashboards (regular), nl_query_log (hypertable) |
| **Total** | **17 tables + 5 continuous aggregates** | | |

---

## Key Design Decisions

1. **TimescaleDB hypertables for all time-series data** — billing_events, mrr_movements, customer_mrr_daily, anomaly_detections, forecast_points, account_health_history, ml_features, alert_history, and nl_query_log are all hypertables. This provides automatic time-based partitioning, compression, and retention policies without application-level partition management.

2. **Continuous aggregates replace batch metric computation** — instead of a nightly job that populates a `metric_snapshots` table, TimescaleDB continuous aggregates incrementally update materialized views as new data arrives. Dashboard queries hit pre-aggregated data, providing sub-second response times.

3. **Multiple aggregation granularities (daily/weekly/monthly)** — separate continuous aggregates at each granularity avoid the cost of re-bucketing. A dashboard showing monthly MRR trend reads from `monthly_mrr_summary`, not from raw movements re-aggregated with `time_bucket('1 month', ...)`.

4. **Dimension denormalization on fact tables** — `mrr_movements` includes `plan_name`, `segment`, and `country` copied from the customer/subscription at the time of the movement. This avoids joins in analytical queries and captures the dimensional values as they were at the time of the event (not current values).

5. **`customer_mrr_daily` as a slowly-changing-dimension snapshot** — a daily record of each customer's MRR enables point-in-time queries without replaying events. Combined with compression, storage cost is manageable. This is the key enabler for cohort analysis.

6. **Compression policies tiered by data temperature** — raw billing_events compress after 30 days, analytical tables after 90 days. Compressed data is still queryable (TimescaleDB decompresses on the fly) but uses 90%+ less storage.

7. **Retention policies for data lifecycle** — raw billing_events are retained for 2 years, daily customer snapshots for 3 years. Aggregated continuous aggregate data is retained indefinitely (it is already small).

8. **Dedicated ML feature store hypertable** — pre-computed features for churn/expansion models are stored as a time-series, enabling point-in-time-correct training data. The `extra_features` JSONB column allows adding new features without schema changes.

9. **Regular PostgreSQL tables for entities, hypertables for facts** — customers and subscriptions are CRUD entities queried by ID; they do not benefit from time-partitioning. Keeping them as regular tables avoids hypertable constraints (e.g., no unique indexes on non-time columns).

10. **Segment and plan continuous aggregates** — `daily_mrr_by_segment` and `daily_mrr_by_plan` support the "breakdown by" dimension queries that are common in revenue dashboards, pre-aggregated rather than computed at query time.
