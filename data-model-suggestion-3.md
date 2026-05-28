# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Revenue Intelligence Dashboard · Created: 2026-05-11

## Philosophy

This model uses a pragmatic hybrid approach: core entities with well-known, queryable fields are stored in typed relational columns, while variable, provider-specific, and extensible data lives in JSONB columns on the same tables. This avoids the table explosion of full normalization while retaining the query performance and integrity of relational design for the fields that matter most.

The hybrid pattern is increasingly the default for modern SaaS applications built on PostgreSQL. It acknowledges that real-world billing data is messy: Stripe subscriptions have different metadata fields than Chargebee subscriptions; customer attributes vary by organization; and new feature requirements often need "just one more field" that does not warrant a migration. By placing these variable fields in JSONB with GIN indexes, the schema stays lean (fewer tables, fewer migrations) while remaining fully queryable.

This approach is used by platforms like Shopify (relational + JSONB for metafields), Linear (PostgreSQL with extensive JSONB use), and many modern SaaS startups that need rapid iteration without sacrificing query capability. It is particularly well-suited for a revenue intelligence MVP that needs to ship fast, support multiple billing providers with different data shapes, and evolve its schema as customer needs emerge.

**Best for:** Teams building an MVP that needs rapid iteration, multi-provider support with varying data shapes, and the flexibility to add fields without migrations.

**Trade-offs:**
- (+) Fewer tables and migrations — faster development velocity
- (+) Naturally handles provider-specific fields without provider-specific columns
- (+) Custom attributes (user-defined segments, tags) stored without schema changes
- (+) Full queryability via PostgreSQL JSONB operators and GIN indexes
- (+) Easy to add new billing providers — just ingest into the same tables with different `provider_data`
- (-) JSONB fields lack database-level type enforcement — validation shifts to application code
- (-) JSONB column bloat can increase row sizes and slow sequential scans
- (-) Partial indexes on JSONB paths are powerful but less discoverable than column indexes
- (-) Reporting tools and BI connectors may struggle with JSONB columns
- (-) Refactoring a JSONB field into a proper column later requires data migration

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ASC 606 / IFRS 15 | Revenue recognition rules stored in `revenue_config` JSONB on organizations; recognition events in `provider_data` on invoices |
| ISO 4217 | `currency` typed column (CHAR(3)) on all monetary tables; additional currencies in JSONB for multi-currency contracts |
| ISO 3166-1 alpha-2 | `country` typed column on customers; additional geographic data in `attributes` JSONB |
| ISO 8601 | All typed timestamp columns are TIMESTAMPTZ; dates within JSONB payloads follow ISO 8601 string format |
| SaaStr/Bessemer Metrics | MRR movement types follow standard definitions; metric calculation rules configurable via JSONB |
| Stripe/Chargebee/Recurly APIs | Raw provider response data preserved in `provider_data` JSONB for lossless ingestion |

---

## Multi-Tenancy & Authentication

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'free',
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    default_currency CHAR(3) NOT NULL DEFAULT 'USD',
    settings        JSONB NOT NULL DEFAULT '{}',
    -- Example settings:
    -- {
    --   "fiscal_year_start_month": 1,
    --   "revenue_recognition": "cash_basis",  -- or "accrual_basis"
    --   "mrr_calculation": "contractual",     -- or "recognized"
    --   "custom_segments": ["enterprise", "mid_market", "smb"],
    --   "alert_defaults": {"channels": ["slack", "email"], "quiet_hours": "22:00-08:00"},
    --   "billing_provider_configs": {
    --     "stripe": {"sync_interval_minutes": 5, "webhook_tolerance_seconds": 300}
    --   }
    -- }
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
    -- Example preferences:
    -- {
    --   "theme": "dark",
    --   "default_date_range": "last_90_days",
    --   "notification_preferences": {"email": true, "slack": true, "in_app": true}
    -- }
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organization_memberships (
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- Example: ["view_dashboards", "create_alerts", "manage_billing_sources", "export_data"]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organization_id, user_id)
);
```

---

## Billing Sources

```sql
CREATE TABLE billing_sources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,
    display_name    VARCHAR(255),
    credentials     JSONB NOT NULL DEFAULT '{}',
    -- Encrypted at application layer before storage
    -- Example for Stripe:
    -- {
    --   "api_key_encrypted": "enc:...",
    --   "webhook_secret_encrypted": "enc:...",
    --   "account_id": "acct_123"
    -- }
    -- Example for Chargebee:
    -- {
    --   "api_key_encrypted": "enc:...",
    --   "site_name": "mycompany",
    --   "product_catalog_version": "2.0"
    -- }
    sync_config     JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "sync_interval_minutes": 5,
    --   "initial_sync_from": "2024-01-01",
    --   "event_types": ["invoice.paid", "customer.subscription.created", ...]
    -- }
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    sync_status     VARCHAR(50) DEFAULT 'pending',
    sync_error      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_billing_sources_org ON billing_sources (organization_id);
```

---

## Customers

```sql
CREATE TABLE customers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id) ON DELETE CASCADE,
    external_id     VARCHAR(255) NOT NULL,
    
    -- Core relational fields (always present, always queried)
    email           VARCHAR(255),
    name            VARCHAR(255),
    company         VARCHAR(255),
    country         CHAR(2),                -- ISO 3166-1
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    current_mrr_cents BIGINT NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    first_seen_at   TIMESTAMPTZ,
    churned_at      TIMESTAMPTZ,
    
    -- Variable/extensible fields
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- User-defined attributes for segmentation. Examples:
    -- {
    --   "segment": "enterprise",
    --   "industry": "fintech",
    --   "acquisition_channel": "organic",
    --   "sales_rep": "Jane Smith",
    --   "contract_type": "annual",
    --   "nps_score": 8,
    --   "tags": ["high_touch", "expansion_candidate"]
    -- }
    
    provider_data   JSONB NOT NULL DEFAULT '{}',
    -- Raw/extra fields from the billing provider. Examples:
    -- Stripe: {"stripe_customer_id": "cus_abc", "default_source": "card_xyz",
    --          "tax_exempt": "none", "balance": -500, "metadata": {...}}
    -- Chargebee: {"cf_custom_field": "value", "auto_collection": "on",
    --             "preferred_currency_code": "EUR"}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_customers_org_status ON customers (organization_id, status);
CREATE INDEX idx_customers_org_mrr ON customers (organization_id, current_mrr_cents DESC);
CREATE INDEX idx_customers_email ON customers (organization_id, email);
CREATE INDEX idx_customers_country ON customers (organization_id, country);

-- GIN index for querying custom attributes
CREATE INDEX idx_customers_attributes ON customers USING GIN (attributes jsonb_path_ops);

-- Example JSONB queries enabled by this index:
-- Find all enterprise customers:
--   SELECT * FROM customers WHERE attributes @> '{"segment": "enterprise"}';
-- Find customers tagged as expansion candidates:
--   SELECT * FROM customers WHERE attributes @> '{"tags": ["expansion_candidate"]}';
```

---

## Subscriptions

```sql
CREATE TABLE subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    
    -- Core relational fields
    plan_name       VARCHAR(255) NOT NULL,
    plan_external_id VARCHAR(255),
    status          VARCHAR(50) NOT NULL,
    quantity        INTEGER NOT NULL DEFAULT 1,
    mrr_cents       BIGINT NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    interval        VARCHAR(20) NOT NULL,   -- month, year, week
    interval_count  INTEGER NOT NULL DEFAULT 1,
    started_at      TIMESTAMPTZ NOT NULL,
    trial_end_at    TIMESTAMPTZ,
    canceled_at     TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    current_period_start TIMESTAMPTZ,
    current_period_end   TIMESTAMPTZ,
    
    -- Variable fields
    plan_details    JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "plan_id": "plan-uuid-if-tracked-separately",
    --   "amount_cents": 9900,
    --   "tiers": [{"up_to": 10, "unit_amount": 900}, {"up_to": null, "unit_amount": 700}],
    --   "usage_type": "licensed",  -- or "metered"
    --   "billing_scheme": "per_unit",  -- or "tiered"
    --   "add_ons": [{"name": "Extra Seats", "quantity": 5, "amount_cents": 500}]
    -- }
    
    provider_data   JSONB NOT NULL DEFAULT '{}',
    -- Raw provider-specific fields preserved for debugging and enrichment
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_subscriptions_org_status ON subscriptions (organization_id, status);
CREATE INDEX idx_subscriptions_customer ON subscriptions (customer_id);
CREATE INDEX idx_subscriptions_mrr ON subscriptions (organization_id, mrr_cents DESC);
CREATE INDEX idx_subscriptions_plan ON subscriptions (organization_id, plan_name);
```

---

## Invoices (Unified)

```sql
CREATE TABLE invoices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
    subscription_id UUID REFERENCES subscriptions(id),
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    
    -- Core relational fields
    status          VARCHAR(50) NOT NULL,
    total_cents     BIGINT NOT NULL DEFAULT 0,
    amount_paid_cents BIGINT NOT NULL DEFAULT 0,
    amount_due_cents  BIGINT NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    invoice_date    DATE NOT NULL,
    paid_at         TIMESTAMPTZ,
    period_start    TIMESTAMPTZ,
    period_end      TIMESTAMPTZ,
    
    -- Line items and provider details in JSONB (avoids a separate table for MVP)
    line_items      JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {
    --     "description": "Pro Plan (May 2026)",
    --     "quantity": 1,
    --     "unit_amount_cents": 9900,
    --     "amount_cents": 9900,
    --     "period_start": "2026-05-01",
    --     "period_end": "2026-06-01",
    --     "proration": false,
    --     "plan_name": "Pro Monthly"
    --   }
    -- ]
    
    provider_data   JSONB NOT NULL DEFAULT '{}',
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    UNIQUE (billing_source_id, external_id)
);

CREATE INDEX idx_invoices_org_date ON invoices (organization_id, invoice_date);
CREATE INDEX idx_invoices_customer ON invoices (customer_id);
CREATE INDEX idx_invoices_status ON invoices (organization_id, status);
```

---

## MRR Movements & Metrics

```sql
CREATE TABLE mrr_movements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    subscription_id UUID NOT NULL REFERENCES subscriptions(id),
    movement_type   VARCHAR(30) NOT NULL,   -- new_business, expansion, contraction, churn, reactivation
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    effective_date  DATE NOT NULL,
    previous_mrr_cents BIGINT NOT NULL DEFAULT 0,
    new_mrr_cents   BIGINT NOT NULL DEFAULT 0,
    context         JSONB NOT NULL DEFAULT '{}',
    -- Contextual information about what caused the movement:
    -- {
    --   "trigger": "plan_upgrade",
    --   "previous_plan": "Basic Monthly",
    --   "new_plan": "Pro Monthly",
    --   "related_invoice_id": "inv-uuid"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_mrr_movements_org_date ON mrr_movements (organization_id, effective_date);
CREATE INDEX idx_mrr_movements_customer ON mrr_movements (customer_id);
CREATE INDEX idx_mrr_movements_type ON mrr_movements (organization_id, movement_type, effective_date);

CREATE TABLE daily_metrics (
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    metric_date     DATE NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    
    -- Core metrics as typed columns
    mrr_cents       BIGINT NOT NULL DEFAULT 0,
    arr_cents       BIGINT NOT NULL DEFAULT 0,
    active_customers INTEGER NOT NULL DEFAULT 0,
    new_mrr_cents   BIGINT NOT NULL DEFAULT 0,
    expansion_mrr_cents BIGINT NOT NULL DEFAULT 0,
    contraction_mrr_cents BIGINT NOT NULL DEFAULT 0,
    churn_mrr_cents BIGINT NOT NULL DEFAULT 0,
    reactivation_mrr_cents BIGINT NOT NULL DEFAULT 0,
    net_new_mrr_cents BIGINT NOT NULL DEFAULT 0,
    arpu_cents      BIGINT DEFAULT 0,
    
    -- Extended metrics in JSONB (added as features ship)
    extended_metrics JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "gross_churn_rate": 0.023,
    --   "net_churn_rate": -0.015,
    --   "logo_churn_rate": 0.018,
    --   "quick_ratio": 4.2,
    --   "ltv_cents": 2400000,
    --   "cac_cents": 180000,
    --   "ltv_cac_ratio": 13.3,
    --   "nrr": 1.12,
    --   "grr": 0.95,
    --   "trial_conversion_rate": 0.42,
    --   "new_customers": 15,
    --   "churned_customers": 3,
    --   "by_plan": {
    --     "Pro": {"mrr_cents": 500000, "customers": 50},
    --     "Enterprise": {"mrr_cents": 800000, "customers": 8}
    --   },
    --   "by_country": {
    --     "US": {"mrr_cents": 900000, "customers": 40},
    --     "GB": {"mrr_cents": 200000, "customers": 10}
    --   }
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    PRIMARY KEY (organization_id, metric_date, currency)
);
```

---

## Cohort Analysis

```sql
CREATE TABLE cohort_snapshots (
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    cohort_month    DATE NOT NULL,
    period_offset   INTEGER NOT NULL,       -- months since cohort start
    segment         VARCHAR(100) NOT NULL DEFAULT 'all',
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    
    -- Core retention metrics
    customers_start INTEGER NOT NULL,
    customers_remaining INTEGER NOT NULL,
    mrr_start_cents BIGINT NOT NULL,
    mrr_remaining_cents BIGINT NOT NULL,
    customer_retention NUMERIC(5,4),
    revenue_retention  NUMERIC(5,4),
    
    -- Detailed breakdown in JSONB
    breakdown       JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "churned_customers": 5,
    --   "expanded_customers": 3,
    --   "contracted_customers": 2,
    --   "expansion_mrr_cents": 15000,
    --   "contraction_mrr_cents": -5000,
    --   "churn_mrr_cents": -25000,
    --   "by_plan": {"Pro": {"remaining": 20, "churned": 3}, ...}
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    PRIMARY KEY (organization_id, cohort_month, period_offset, segment, currency)
);
```

---

## AI & ML

```sql
CREATE TABLE account_scores (
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    score_date      DATE NOT NULL,
    
    -- Core scores as typed columns
    churn_probability   NUMERIC(5,4) NOT NULL,
    expansion_probability NUMERIC(5,4) NOT NULL,
    health_grade    CHAR(1) NOT NULL,
    
    -- Feature attributions and details in JSONB
    details         JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "model_version": "v2.3",
    --   "features_used": 24,
    --   "top_risk_factors": [
    --     {"name": "login_frequency_30d", "value": 2, "shap": -0.35, "baseline": 12},
    --     {"name": "support_tickets_14d", "value": 5, "shap": -0.25, "baseline": 1},
    --     {"name": "feature_adoption_score", "value": 0.3, "shap": -0.15, "baseline": 0.7}
    --   ],
    --   "top_expansion_signals": [
    --     {"name": "seat_utilization", "value": 0.95, "shap": 0.40, "baseline": 0.6},
    --     {"name": "api_usage_growth_30d", "value": 2.5, "shap": 0.30, "baseline": 1.0}
    --   ],
    --   "comparable_cohort_churn_rate": 0.08,
    --   "days_until_renewal": 45
    -- }
    
    PRIMARY KEY (organization_id, customer_id, score_date)
);

CREATE INDEX idx_account_scores_grade ON account_scores (organization_id, health_grade, score_date);

CREATE TABLE anomalies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    metric_name     VARCHAR(100) NOT NULL,
    anomaly_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL,
    expected_value  NUMERIC NOT NULL,
    actual_value    NUMERIC NOT NULL,
    deviation_pct   NUMERIC NOT NULL,
    explanation     TEXT,
    is_acknowledged BOOLEAN NOT NULL DEFAULT false,
    
    context         JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "correlated_signals": [
    --     {"signal": "support_ticket_volume", "change_pct": 180},
    --     {"signal": "pricing_page_views", "change_pct": -40},
    --     {"signal": "feature_x_adoption", "change_pct": -25}
    --   ],
    --   "affected_customers": ["cust-uuid-1", "cust-uuid-2"],
    --   "affected_segments": ["enterprise", "annual"],
    --   "model_confidence": 0.87
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomalies_org ON anomalies (organization_id, detected_at DESC);

CREATE TABLE forecasts (
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    metric_name     VARCHAR(100) NOT NULL,
    forecast_date   DATE NOT NULL,
    model_type      VARCHAR(50) NOT NULL,
    
    predicted_value NUMERIC NOT NULL,
    lower_bound_95  NUMERIC,
    upper_bound_95  NUMERIC,
    lower_bound_80  NUMERIC,
    upper_bound_80  NUMERIC,
    currency        CHAR(3) DEFAULT 'USD',
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    model_details   JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "model_version": "prophet-v3.1",
    --   "training_window_days": 365,
    --   "seasonality": {"weekly": 0.12, "monthly": 0.35, "yearly": 0.08},
    --   "trend_direction": "up",
    --   "trend_change_points": ["2026-01-15", "2026-03-20"],
    --   "mape": 0.047,
    --   "assumptions": {
    --     "churn_rate_held_constant": true,
    --     "expansion_rate": "trailing_90d_average"
    --   }
    -- }
    
    PRIMARY KEY (organization_id, metric_name, forecast_date, model_type)
);
```

---

## Alerting

```sql
CREATE TABLE alert_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    created_by      UUID NOT NULL REFERENCES users(id),
    name            VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    
    -- Rule definition in JSONB for maximum flexibility
    rule_config     JSONB NOT NULL,
    -- {
    --   "metric": "churn_mrr",
    --   "condition": "pct_change_gt",
    --   "threshold": 50,
    --   "lookback_days": 7,
    --   "comparison": "previous_period",
    --   "filters": {"segment": "enterprise"},
    --   "channels": ["slack", "email"],
    --   "slack_webhook": "https://hooks.slack.com/...",
    --   "email_recipients": ["vp-sales@company.com"],
    --   "quiet_hours": {"start": "22:00", "end": "08:00", "timezone": "America/New_York"},
    --   "cooldown_minutes": 60
    -- }
    
    last_triggered_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE alert_history (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    alert_rule_id   UUID NOT NULL REFERENCES alert_rules(id) ON DELETE CASCADE,
    triggered_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    metric_value    NUMERIC NOT NULL,
    threshold_value NUMERIC NOT NULL,
    delivery_status VARCHAR(50) NOT NULL DEFAULT 'pending',
    delivery_details JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "channels_attempted": ["slack", "email"],
    --   "slack_delivered": true,
    --   "email_delivered": true,
    --   "message_preview": "Churn MRR increased 75% week-over-week..."
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alert_history_rule ON alert_history (alert_rule_id, triggered_at);
```

---

## Dashboards & NL Queries

```sql
CREATE TABLE dashboards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    created_by      UUID NOT NULL REFERENCES users(id),
    name            VARCHAR(255) NOT NULL,
    is_default      BOOLEAN NOT NULL DEFAULT false,
    config          JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "layout": "grid",
    --   "date_range_default": "last_90_days",
    --   "currency_filter": "USD",
    --   "widgets": [
    --     {
    --       "id": "w1", "type": "metric_tile", "title": "Current MRR",
    --       "metric": "mrr", "position": {"x": 0, "y": 0, "w": 3, "h": 2}
    --     },
    --     {
    --       "id": "w2", "type": "waterfall", "title": "MRR Movements",
    --       "position": {"x": 3, "y": 0, "w": 9, "h": 4},
    --       "filters": {"movement_types": ["new_business", "expansion", "churn"]}
    --     },
    --     {
    --       "id": "w3", "type": "cohort_table", "title": "Retention by Cohort",
    --       "position": {"x": 0, "y": 4, "w": 12, "h": 6},
    --       "grouping": "signup_month", "metric": "revenue_retention"
    --     }
    --   ],
    --   "shared_with": ["user-uuid-1", "user-uuid-2"],
    --   "auto_refresh_seconds": 300
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dashboards_org ON dashboards (organization_id);

CREATE TABLE nl_query_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    query_text      TEXT NOT NULL,
    generated_sql   TEXT,
    result_summary  TEXT,
    execution_time_ms INTEGER,
    was_successful  BOOLEAN NOT NULL DEFAULT true,
    feedback_rating SMALLINT,
    
    query_context   JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "model_used": "claude-opus-4-20250514",
    --   "tokens_used": 1250,
    --   "tables_queried": ["customers", "mrr_movements"],
    --   "filters_applied": {"date_range": "2026-Q1", "segment": "enterprise"},
    --   "visualization_type": "bar_chart",
    --   "followup_suggestions": [
    --     "Break this down by country",
    --     "Compare with Q4 2025"
    --   ]
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_nl_query_log_org ON nl_query_log (organization_id, created_at);
```

---

## Audit Log (Lightweight)

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,   -- e.g. 'billing_source.connected', 'alert.created'
    resource_type   VARCHAR(100) NOT NULL,
    resource_id     UUID,
    changes         JSONB NOT NULL DEFAULT '{}',
    -- {"field": "status", "old": "active", "new": "canceled"}
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_org ON audit_log (organization_id, created_at);
CREATE INDEX idx_audit_log_resource ON audit_log (resource_type, resource_id);
```

---

## Row-Level Security

```sql
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE mrr_movements ENABLE ROW LEVEL SECURITY;
ALTER TABLE daily_metrics ENABLE ROW LEVEL SECURITY;
ALTER TABLE account_scores ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON customers
    USING (organization_id = current_setting('app.current_organization_id')::UUID);

-- Same policy pattern applied to all tenant-scoped tables
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Multi-tenancy & Auth | 3 | organizations, users, organization_memberships |
| Billing Integration | 1 | billing_sources |
| Core Entities | 3 | customers, subscriptions, invoices (line items in JSONB) |
| MRR & Metrics | 2 | mrr_movements, daily_metrics (extended metrics in JSONB) |
| Cohort Analysis | 1 | cohort_snapshots (breakdowns in JSONB) |
| AI & ML | 3 | account_scores, anomalies, forecasts (details in JSONB) |
| Alerting | 2 | alert_rules, alert_history (configs in JSONB) |
| Dashboards & NL Query | 2 | dashboards (widgets in JSONB), nl_query_log |
| Audit | 1 | audit_log |
| **Total** | **18** | 30% fewer tables than normalized model |

---

## Key Design Decisions

1. **Invoice line items stored as JSONB array rather than a separate table** — for the MVP, line items are primarily used for display and drill-down, not for aggregation queries. Keeping them as a JSONB array on the invoice eliminates a join and a table. If line-item-level reporting becomes critical, the field can be migrated to a table later.

2. **`provider_data` JSONB on every ingested entity** — preserves the full provider response losslessly. When Stripe adds a new field or Chargebee has a field that Stripe lacks, it is captured without schema migration. Critical for debugging sync issues and future feature development.

3. **`attributes` JSONB on customers for user-defined segmentation** — users can segment by arbitrary fields (industry, acquisition channel, contract type) without the platform needing to know the attribute names in advance. GIN indexes make containment queries (`@>`) fast.

4. **`extended_metrics` JSONB on daily_metrics** — core metrics (MRR, ARR) are typed columns for fast aggregation. Derived and experimental metrics (quick ratio, LTV/CAC, per-plan breakdowns) live in JSONB. This allows shipping new metrics without migrations — just update the calculation job and the UI.

5. **Dashboard widget configuration entirely in JSONB** — dashboard layout is a UI concern with rapidly evolving requirements. A single JSONB column avoids the complexity of widget tables with position/size columns.

6. **Alert rule configuration in JSONB** — alert logic varies widely (threshold vs. percentage change, different metrics, different channels, quiet hours). JSONB captures this naturally. Application-level validation ensures rule configs are valid.

7. **Feature attributions embedded in account scores** — rather than a separate feature attribution table, SHAP values and feature details are stored as a JSONB array. This keeps account health queries to a single row lookup while still supporting the explainability UI.

8. **Lightweight audit log rather than full event sourcing** — a simple append-only audit_log table captures user actions for compliance without the complexity of a full event-sourced architecture. Sufficient for SOC 2 audit trail requirements.

9. **MRR movement `context` JSONB** — captures what triggered each MRR change (plan upgrade, quantity change, cancellation) without normalizing trigger types into a separate table. Enables richer waterfall tooltips and anomaly explanation.

10. **Forecast `model_details` JSONB** — stores model hyperparameters, accuracy metrics, seasonality coefficients, and assumptions alongside predictions. Enables model comparison and transparent uncertainty explanation without separate model metadata tables.
