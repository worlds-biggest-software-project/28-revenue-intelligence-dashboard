# Data Model Suggestion 2: Event-Sourced / Audit-First

> Project: Revenue Intelligence Dashboard · Created: 2026-05-11

## Philosophy

This model treats every change to the revenue system as an immutable event appended to an event store. The event stream is the single source of truth; all current-state tables (subscriptions, customers, metrics) are materialized projections that can be rebuilt from scratch by replaying the event log. This is the CQRS (Command Query Responsibility Segregation) pattern: writes append events, reads query projections.

Event sourcing is a natural fit for revenue intelligence because the domain is fundamentally about understanding change over time. Questions like "what was this customer's MRR on March 1st?", "when exactly did this deal churn?", and "show me every state change this subscription went through" are first-class queries rather than expensive reconstructions. The full audit trail also satisfies compliance requirements (ASC 606 audit trails, SOX controls) without bolting on separate audit logging.

This approach is used by financial ledger systems, banking platforms, and event-driven architectures like those built on Apache Kafka or EventStoreDB. PostgreSQL serves as both the event store (using JSONB payloads with sequential ordering) and the projection database, keeping the infrastructure simple while preserving the architectural benefits.

**Best for:** Teams that need complete audit trails, temporal querying ("what was true at time T?"), and AI analytics that benefit from full change history.

**Trade-offs:**
- (+) Complete, immutable audit trail satisfies compliance and debugging needs
- (+) Temporal queries are trivial — replay events up to any point in time
- (+) AI/ML models get rich training data from the full event history
- (+) Schema evolution is easier — new event types don't require migrations to existing tables
- (+) Projections can be rebuilt if business logic changes
- (-) More complex to implement than simple CRUD — requires event handling infrastructure
- (-) Storage grows continuously (every change is recorded, never updated in place)
- (-) Eventual consistency between event store and projections requires careful handling
- (-) Debugging projection bugs requires understanding the full event replay chain
- (-) Simple queries like "show current MRR" still need projections — you cannot query raw events efficiently

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ASC 606 / IFRS 15 | The event log IS the audit trail; revenue recognition events are first-class event types with full lineage |
| ISO 4217 | All monetary values in event payloads use ISO 4217 currency codes |
| ISO 3166-1 alpha-2 | Customer location events reference ISO 3166 country codes |
| ISO 8601 | All event timestamps are ISO 8601 TIMESTAMPTZ; business dates are DATE |
| SaaStr/Bessemer Metrics | MRR movement projections follow standard definitions; derived from subscription lifecycle events |
| CloudEvents 1.0 | Event envelope structure follows CloudEvents specification (id, source, type, time, data) |

---

## Event Store (Write Model)

### Core Event Table

```sql
CREATE TABLE events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,              -- aggregate root ID (e.g. subscription ID)
    stream_type     VARCHAR(100) NOT NULL,       -- subscription, customer, invoice, billing_source
    organization_id UUID NOT NULL,               -- tenant partition key
    event_type      VARCHAR(200) NOT NULL,       -- e.g. 'subscription.created', 'invoice.paid'
    event_version   INTEGER NOT NULL,            -- sequential version within the stream
    occurred_at     TIMESTAMPTZ NOT NULL,        -- when the event actually happened
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),  -- when we recorded it
    actor_id        UUID,                        -- user or system that caused the event
    actor_type      VARCHAR(50) DEFAULT 'system', -- user, system, webhook, sync
    source          VARCHAR(100) NOT NULL,       -- stripe, chargebee, recurly, internal
    correlation_id  UUID,                        -- links related events across streams
    causation_id    UUID,                        -- the event that caused this event
    payload         JSONB NOT NULL,              -- event-specific data
    metadata        JSONB DEFAULT '{}',          -- processing metadata
    
    -- Ensure sequential ordering within each stream
    UNIQUE (stream_id, event_version)
);

-- Primary query pattern: events for a stream in order
CREATE INDEX idx_events_stream ON events (stream_id, event_version);

-- Tenant-scoped queries
CREATE INDEX idx_events_org ON events (organization_id, occurred_at);

-- Event type queries (for projections that consume specific types)
CREATE INDEX idx_events_type ON events (event_type, recorded_at);

-- Correlation tracking
CREATE INDEX idx_events_correlation ON events (correlation_id) WHERE correlation_id IS NOT NULL;

-- JSONB payload queries (for ad-hoc investigation)
CREATE INDEX idx_events_payload ON events USING GIN (payload jsonb_path_ops);
```

### Event Type Taxonomy

The `event_type` field follows a hierarchical naming convention:

```
-- Billing source events
billing_source.connected
billing_source.disconnected
billing_source.sync_started
billing_source.sync_completed
billing_source.sync_failed

-- Customer lifecycle events
customer.created
customer.updated
customer.merged
customer.archived

-- Subscription lifecycle events
subscription.created
subscription.activated
subscription.trial_started
subscription.trial_ended
subscription.upgraded          -- plan change to higher MRR
subscription.downgraded        -- plan change to lower MRR
subscription.quantity_changed
subscription.paused
subscription.resumed
subscription.cancellation_scheduled
subscription.canceled
subscription.reactivated

-- Invoice events
invoice.created
invoice.finalized
invoice.paid
invoice.payment_failed
invoice.voided
invoice.refunded

-- MRR movement events (derived, not from billing provider)
mrr.new_business
mrr.expansion
mrr.contraction
mrr.churn
mrr.reactivation

-- AI/ML events
anomaly.detected
anomaly.acknowledged
anomaly.dismissed
forecast.generated
health_score.computed

-- Alert events
alert.triggered
alert.delivered
alert.acknowledged
```

### Example Event Payloads

```sql
-- subscription.created event payload:
-- {
--   "external_id": "sub_1234abc",
--   "customer_id": "cust-uuid-here",
--   "plan_id": "plan-uuid-here",
--   "plan_name": "Pro Monthly",
--   "status": "active",
--   "quantity": 1,
--   "mrr_cents": 9900,
--   "currency": "USD",
--   "interval": "month",
--   "started_at": "2026-05-01T00:00:00Z",
--   "current_period_start": "2026-05-01T00:00:00Z",
--   "current_period_end": "2026-06-01T00:00:00Z"
-- }

-- subscription.upgraded event payload:
-- {
--   "previous_plan_id": "plan-basic-uuid",
--   "new_plan_id": "plan-pro-uuid",
--   "previous_mrr_cents": 4900,
--   "new_mrr_cents": 9900,
--   "mrr_delta_cents": 5000,
--   "effective_at": "2026-05-15T00:00:00Z"
-- }

-- anomaly.detected event payload:
-- {
--   "metric_name": "churn_mrr",
--   "anomaly_type": "spike",
--   "severity": "high",
--   "expected_value": 2500.00,
--   "actual_value": 8750.00,
--   "deviation_pct": 250.0,
--   "explanation": "Churn MRR spiked 250% driven by 3 enterprise accounts
--                   canceling after pricing change announcement on May 10"
-- }
```

---

## Projection Tables (Read Model)

Projections are materialized views of the event stream, optimized for specific query patterns. They can be rebuilt from scratch by replaying all events.

### Projection Checkpoints

```sql
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID NOT NULL REFERENCES events(event_id),
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    events_processed BIGINT NOT NULL DEFAULT 0,
    status          VARCHAR(50) NOT NULL DEFAULT 'running',  -- running, paused, rebuilding, error
    error_message   TEXT,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Organizations & Users Projection

```sql
CREATE TABLE proj_organizations (
    id              UUID PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    default_currency CHAR(3) NOT NULL DEFAULT 'USD',
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE proj_users (
    id              UUID PRIMARY KEY,
    email           VARCHAR(255) NOT NULL UNIQUE,
    name            VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE proj_organization_memberships (
    organization_id UUID NOT NULL REFERENCES proj_organizations(id),
    user_id         UUID NOT NULL REFERENCES proj_users(id),
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',
    PRIMARY KEY (organization_id, user_id)
);
```

### Customers Projection

```sql
CREATE TABLE proj_customers (
    id              UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    billing_source_id UUID NOT NULL,
    external_id     VARCHAR(255) NOT NULL,
    email           VARCHAR(255),
    name            VARCHAR(255),
    company         VARCHAR(255),
    country         CHAR(2),
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    current_mrr_cents BIGINT NOT NULL DEFAULT 0,
    subscription_count INTEGER NOT NULL DEFAULT 0,
    first_seen_at   TIMESTAMPTZ,
    churned_at      TIMESTAMPTZ,
    last_event_at   TIMESTAMPTZ,
    version         INTEGER NOT NULL DEFAULT 0,  -- tracks projection freshness
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_proj_customers_org ON proj_customers (organization_id, status);
CREATE INDEX idx_proj_customers_mrr ON proj_customers (organization_id, current_mrr_cents DESC);
```

### Subscriptions Projection

```sql
CREATE TABLE proj_subscriptions (
    id              UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    customer_id     UUID NOT NULL,
    plan_id         UUID NOT NULL,
    billing_source_id UUID NOT NULL,
    external_id     VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL,
    quantity        INTEGER NOT NULL DEFAULT 1,
    mrr_cents       BIGINT NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    started_at      TIMESTAMPTZ NOT NULL,
    canceled_at     TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    current_period_start TIMESTAMPTZ,
    current_period_end   TIMESTAMPTZ,
    version         INTEGER NOT NULL DEFAULT 0,
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_proj_subscriptions_org ON proj_subscriptions (organization_id, status);
CREATE INDEX idx_proj_subscriptions_customer ON proj_subscriptions (customer_id);
```

### MRR Timeline Projection

```sql
CREATE TABLE proj_mrr_timeline (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    event_date      DATE NOT NULL,
    customer_id     UUID NOT NULL,
    subscription_id UUID NOT NULL,
    movement_type   VARCHAR(30) NOT NULL,
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    source_event_id UUID NOT NULL REFERENCES events(event_id),
    UNIQUE (source_event_id)
);

CREATE INDEX idx_proj_mrr_timeline_org ON proj_mrr_timeline (organization_id, event_date);
CREATE INDEX idx_proj_mrr_timeline_customer ON proj_mrr_timeline (customer_id, event_date);
CREATE INDEX idx_proj_mrr_timeline_type ON proj_mrr_timeline (organization_id, movement_type, event_date);
```

### Daily Metrics Projection

```sql
CREATE TABLE proj_daily_metrics (
    organization_id UUID NOT NULL,
    metric_date     DATE NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    mrr_cents       BIGINT NOT NULL DEFAULT 0,
    arr_cents       BIGINT NOT NULL DEFAULT 0,
    active_customers INTEGER NOT NULL DEFAULT 0,
    new_mrr_cents   BIGINT NOT NULL DEFAULT 0,
    expansion_mrr_cents BIGINT NOT NULL DEFAULT 0,
    contraction_mrr_cents BIGINT NOT NULL DEFAULT 0,
    churn_mrr_cents BIGINT NOT NULL DEFAULT 0,
    reactivation_mrr_cents BIGINT NOT NULL DEFAULT 0,
    net_new_mrr_cents BIGINT NOT NULL DEFAULT 0,
    gross_churn_rate NUMERIC(7,6),
    net_churn_rate  NUMERIC(7,6),
    arpu_cents      BIGINT DEFAULT 0,
    ltv_cents       BIGINT DEFAULT 0,
    PRIMARY KEY (organization_id, metric_date, currency)
);
```

### Cohort Retention Projection

```sql
CREATE TABLE proj_cohort_retention (
    organization_id UUID NOT NULL,
    cohort_month    DATE NOT NULL,
    period_offset   INTEGER NOT NULL,       -- months since cohort start
    segment         VARCHAR(100) DEFAULT 'all',
    customers_start INTEGER NOT NULL,
    customers_remaining INTEGER NOT NULL,
    mrr_start_cents BIGINT NOT NULL,
    mrr_remaining_cents BIGINT NOT NULL,
    customer_retention_rate NUMERIC(5,4),
    revenue_retention_rate NUMERIC(5,4),    -- can exceed 1.0 with expansion
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    PRIMARY KEY (organization_id, cohort_month, period_offset, segment, currency)
);
```

---

## AI & ML Projections

### Account Health Projection

```sql
CREATE TABLE proj_account_health (
    organization_id UUID NOT NULL,
    customer_id     UUID NOT NULL,
    score_date      DATE NOT NULL,
    churn_probability   NUMERIC(5,4) NOT NULL,
    expansion_probability NUMERIC(5,4) NOT NULL,
    health_grade    CHAR(1) NOT NULL,
    top_risk_factors JSONB NOT NULL DEFAULT '[]',
    -- Example: [
    --   {"feature": "login_frequency_30d", "value": 2, "impact": -0.35},
    --   {"feature": "support_tickets_14d", "value": 5, "impact": -0.25},
    --   {"feature": "mrr_trend_90d", "value": -0.12, "impact": -0.15}
    -- ]
    model_version   VARCHAR(50) NOT NULL,
    source_event_id UUID REFERENCES events(event_id),
    PRIMARY KEY (organization_id, customer_id, score_date)
);
```

### Anomaly Projection

```sql
CREATE TABLE proj_anomalies (
    id              UUID PRIMARY KEY,
    organization_id UUID NOT NULL,
    detected_at     TIMESTAMPTZ NOT NULL,
    metric_name     VARCHAR(100) NOT NULL,
    anomaly_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL,
    expected_value  NUMERIC NOT NULL,
    actual_value    NUMERIC NOT NULL,
    deviation_pct   NUMERIC NOT NULL,
    explanation     TEXT,
    is_acknowledged BOOLEAN NOT NULL DEFAULT false,
    acknowledged_by UUID,
    source_event_id UUID REFERENCES events(event_id)
);

CREATE INDEX idx_proj_anomalies_org ON proj_anomalies (organization_id, detected_at DESC);
```

### Forecast Projection

```sql
CREATE TABLE proj_forecasts (
    organization_id UUID NOT NULL,
    metric_name     VARCHAR(100) NOT NULL,
    forecast_date   DATE NOT NULL,
    model_type      VARCHAR(50) NOT NULL,
    predicted_value NUMERIC NOT NULL,
    lower_bound_95  NUMERIC,
    upper_bound_95  NUMERIC,
    lower_bound_80  NUMERIC,
    upper_bound_80  NUMERIC,
    currency        CHAR(3) DEFAULT 'USD',
    generated_at    TIMESTAMPTZ NOT NULL,
    source_event_id UUID REFERENCES events(event_id),
    PRIMARY KEY (organization_id, metric_name, forecast_date, model_type)
);
```

---

## Temporal Query Examples

### "What was Customer X's MRR on March 1st, 2026?"

```sql
-- Replay subscription events up to the target date
SELECT
    e.stream_id AS subscription_id,
    (e.payload->>'mrr_cents')::BIGINT AS mrr_cents
FROM events e
WHERE e.stream_type = 'subscription'
  AND e.organization_id = $org_id
  AND (e.payload->>'customer_id') = $customer_id
  AND e.occurred_at <= '2026-03-01T23:59:59Z'
  AND e.event_type IN ('subscription.created', 'subscription.upgraded',
                         'subscription.downgraded', 'subscription.quantity_changed',
                         'subscription.canceled', 'subscription.reactivated')
ORDER BY e.stream_id, e.event_version DESC
-- Take the latest event per stream to get the state at that point
```

### "Show all state changes for subscription X"

```sql
SELECT
    e.event_type,
    e.occurred_at,
    e.payload,
    e.actor_type,
    e.source
FROM events e
WHERE e.stream_id = $subscription_id
ORDER BY e.event_version ASC;
```

### "What events correlated with last week's churn spike?"

```sql
WITH churn_events AS (
    SELECT e.*
    FROM events e
    WHERE e.organization_id = $org_id
      AND e.event_type IN ('subscription.canceled', 'mrr.churn')
      AND e.occurred_at BETWEEN '2026-05-01' AND '2026-05-07'
)
SELECT
    e.event_type,
    COUNT(*) AS event_count,
    SUM((e.payload->>'mrr_cents')::BIGINT) AS total_mrr_impact
FROM churn_events e
GROUP BY e.event_type
ORDER BY total_mrr_impact DESC;
```

---

## Projection Rebuild Process

```sql
-- To rebuild a projection from scratch:
-- 1. Mark projection as rebuilding
UPDATE projection_checkpoints
SET status = 'rebuilding', updated_at = now()
WHERE projection_name = 'daily_metrics';

-- 2. Truncate the projection table
TRUNCATE TABLE proj_daily_metrics;

-- 3. Application replays all events of relevant types through the projection handler
-- 4. Update checkpoint when complete
UPDATE projection_checkpoints
SET status = 'running',
    last_event_id = $latest_event_id,
    events_processed = $total_count,
    updated_at = now()
WHERE projection_name = 'daily_metrics';
```

---

## Row-Level Security

```sql
ALTER TABLE events ENABLE ROW LEVEL SECURITY;
ALTER TABLE proj_customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE proj_subscriptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE proj_mrr_timeline ENABLE ROW LEVEL SECURITY;
ALTER TABLE proj_daily_metrics ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON events
    USING (organization_id = current_setting('app.current_organization_id')::UUID);

CREATE POLICY tenant_isolation ON proj_customers
    USING (organization_id = current_setting('app.current_organization_id')::UUID);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | events (the single source of truth) |
| Infrastructure | 1 | projection_checkpoints |
| Auth Projections | 3 | proj_organizations, proj_users, proj_organization_memberships |
| Customer Projections | 1 | proj_customers |
| Subscription Projections | 1 | proj_subscriptions |
| Metric Projections | 3 | proj_mrr_timeline, proj_daily_metrics, proj_cohort_retention |
| AI/ML Projections | 3 | proj_account_health, proj_anomalies, proj_forecasts |
| **Total** | **13** | Plus the event store itself |

---

## Key Design Decisions

1. **Single `events` table rather than per-type tables** — simplifies the event store infrastructure and ensures global ordering via `recorded_at`. Event type is a string field enabling new event types without schema migrations. Trade-off: the table will grow large and requires partitioning at scale.

2. **JSONB payloads rather than typed columns** — each event type has a different shape; JSONB with GIN indexing provides flexibility. Schema validation happens at the application layer, not the database.

3. **CloudEvents-inspired envelope** — the event structure (id, source, type, time, data) follows the CloudEvents 1.0 specification, making it interoperable with event-driven infrastructure like Kafka, AWS EventBridge, or NATS.

4. **`stream_id` + `event_version` for optimistic concurrency** — the unique constraint on `(stream_id, event_version)` prevents concurrent writes from corrupting a single aggregate's event stream. Application code must handle version conflicts.

5. **Projection tables prefixed with `proj_`** — clear naming convention distinguishes source-of-truth (events) from derived state. Any `proj_` table can be dropped and rebuilt from the event log.

6. **`source_event_id` on projections** — links derived data back to the event that created it, enabling debugging and audit trails through projections.

7. **Correlation and causation IDs** — `correlation_id` groups related events across streams (e.g. a billing sync that updates 50 subscriptions). `causation_id` tracks causal chains (e.g. a subscription cancellation event caused an MRR churn event).

8. **Separate `occurred_at` and `recorded_at`** — distinguishes when the real-world event happened (from the billing provider timestamp) from when the system recorded it. Critical for correct temporal queries when syncs run with delays.

9. **Feature attribution stored as JSONB array in health scores** — rather than a separate table per score, the top risk factors are embedded. This is a deliberate denormalization for the read model, keeping account health queries to a single row.

10. **Partitioning strategy** — at production scale, the `events` table should be partitioned by `organization_id` and `recorded_at` (range partitioning on month). PostgreSQL 13+ handles thousands of partitions efficiently.
