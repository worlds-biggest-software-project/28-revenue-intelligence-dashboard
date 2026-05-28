# Revenue Intelligence Dashboard — Phased Development Plan

> Project: #028 · Created: 2026-05-25

---

## Technology Decisions & Rationale

### Data Model: Hybrid Relational + JSONB (Data Model Suggestion 3) with Time-Series Elements from Suggestion 4

**Rationale:** The Hybrid Relational + JSONB model (Suggestion 3) is the primary foundation because it balances development velocity with query capability. Its 18-table design ships 30% faster than the 26-table fully normalized model while preserving typed columns for high-frequency analytical queries (MRR, churn, ARR) and JSONB for provider-specific and extensible data. However, we adopt the TimescaleDB hypertable strategy from Suggestion 4 for the three heaviest analytical tables (`mrr_movements`, `daily_metrics`, `billing_events`) to get automatic partitioning, compression, and continuous aggregates where they matter most. We do not adopt full event sourcing (Suggestion 2) for the MVP; the lightweight `audit_log` table from Suggestion 3 satisfies SOC 2 needs without the implementation complexity of CQRS projections.

| Decision | Choice | Why |
|----------|--------|-----|
| **Primary Database** | PostgreSQL 16 + TimescaleDB | Open source, supports both CRUD and time-series workloads, RLS for multi-tenancy, JSONB for flexibility |
| **Backend Language** | Python 3.12 (FastAPI) | Rich ecosystem for ML (scikit-learn, Prophet), strong Stripe SDK, async support, rapid development |
| **Frontend Framework** | Next.js 15 (React 19, TypeScript) | SSR for SEO/landing pages, React ecosystem for charting (Recharts/Nivo), excellent DX |
| **Charting Library** | Nivo (primary) + Recharts (metric tiles) | Nivo excels at cohort heatmaps and waterfall charts; Recharts is lightweight for simple sparklines |
| **AI/LLM Provider** | Anthropic Claude API (claude-sonnet-4-20250514) | Cost-effective for NL query interpretation, anomaly explanation, narrative generation; prompt caching for repeated schema context |
| **ML Framework** | scikit-learn + Prophet + LightGBM | Prophet for time-series forecasting, LightGBM for churn/expansion scoring, SHAP for explainability |
| **Task Queue** | Celery + Redis | Billing sync, metric snapshot computation, ML model training, export jobs |
| **Authentication** | Auth.js (NextAuth) + FastAPI JWT middleware | OAuth (Google, GitHub), email/password, JWT tokens for API auth |
| **Billing Source SDK** | stripe-python, chargebee-python, recurly-python | Official SDKs for reliable ingestion |
| **Deployment** | Docker Compose (self-hosted), Kubernetes Helm chart (managed SaaS) | Self-hosted option is a key differentiator vs. commercial tools |
| **CI/CD** | GitHub Actions | Automated testing, linting, Docker image builds, database migrations |
| **Monitoring** | OpenTelemetry + Prometheus + Grafana | Standard observability stack; self-hosted friendly |

### Project Structure

```
revenue-intelligence-dashboard/
  docker-compose.yml
  docker-compose.dev.yml
  Makefile
  README.md
  backend/
    pyproject.toml
    alembic.ini
    alembic/
      versions/
    app/
      __init__.py
      main.py                    # FastAPI app factory
      config.py                  # Pydantic settings
      models/                    # SQLAlchemy ORM models
        __init__.py
        base.py
        organization.py
        user.py
        billing_source.py
        customer.py
        subscription.py
        invoice.py
        mrr_movement.py
        daily_metric.py
        cohort.py
        health_score.py
        anomaly.py
        forecast.py
        alert.py
        dashboard.py
        nl_query.py
        audit.py
      schemas/                   # Pydantic request/response schemas
        __init__.py
        billing.py
        customer.py
        metric.py
        dashboard.py
        alert.py
        ai.py
      api/                       # FastAPI routers
        __init__.py
        v1/
          __init__.py
          auth.py
          billing_sources.py
          customers.py
          subscriptions.py
          metrics.py
          dashboards.py
          alerts.py
          forecasts.py
          anomalies.py
          health_scores.py
          nl_query.py
          exports.py
      services/                  # Business logic
        __init__.py
        billing_sync/
          __init__.py
          base.py                # Abstract sync interface
          stripe_sync.py
          chargebee_sync.py
          recurly_sync.py
        metrics/
          __init__.py
          mrr_calculator.py
          cohort_calculator.py
          snapshot_builder.py
        ai/
          __init__.py
          anomaly_detector.py
          anomaly_explainer.py
          nl_query_engine.py
          narrative_generator.py
        ml/
          __init__.py
          feature_builder.py
          churn_model.py
          expansion_model.py
          forecaster.py
        notifications/
          __init__.py
          slack.py
          email.py
      tasks/                     # Celery tasks
        __init__.py
        sync_tasks.py
        metric_tasks.py
        ml_tasks.py
        export_tasks.py
        alert_tasks.py
      middleware/
        __init__.py
        tenant.py                # Sets organization context for RLS
        auth.py
  frontend/
    package.json
    next.config.ts
    tsconfig.json
    src/
      app/
        layout.tsx
        page.tsx                 # Landing / marketing page
        (auth)/
          login/page.tsx
          signup/page.tsx
        (dashboard)/
          layout.tsx             # Authenticated dashboard shell
          overview/page.tsx
          metrics/page.tsx
          customers/page.tsx
          customers/[id]/page.tsx
          cohorts/page.tsx
          waterfall/page.tsx
          alerts/page.tsx
          forecasts/page.tsx
          health/page.tsx
          ask/page.tsx           # NL query interface
          settings/
            page.tsx
            billing-sources/page.tsx
            team/page.tsx
      components/
        charts/
          MrrWaterfall.tsx
          MrrTrendLine.tsx
          CohortHeatmap.tsx
          MetricTile.tsx
          ForecastChart.tsx
          HealthScoreCard.tsx
        dashboard/
          DashboardGrid.tsx
          WidgetWrapper.tsx
        customers/
          CustomerTable.tsx
          CustomerDetail.tsx
        alerts/
          AlertRuleForm.tsx
          AlertHistory.tsx
        ai/
          NlQueryInput.tsx
          AnomalyCard.tsx
          NarrativePreview.tsx
      lib/
        api-client.ts            # Typed fetch wrapper for backend API
        auth.ts
        types.ts                 # Shared TypeScript interfaces
        chart-utils.ts
        format.ts                # Currency, date, percentage formatters
  tests/
    backend/
      conftest.py
      test_mrr_calculator.py
      test_stripe_sync.py
      test_cohort_calculator.py
      test_anomaly_detector.py
      test_nl_query_engine.py
      test_churn_model.py
      test_api_metrics.py
      test_api_customers.py
    frontend/
      __tests__/
        MrrWaterfall.test.tsx
        CohortHeatmap.test.tsx
        MetricTile.test.tsx
    integration/
      test_stripe_webhook_flow.py
      test_metric_pipeline.py
      test_multi_tenant_isolation.py
```

---

## Phase Dependency Graph

```
Phase 1: Foundation
    |
    v
Phase 2: Billing Ingestion (Stripe)
    |
    v
Phase 3: MRR Engine & Metrics ------+
    |                                |
    v                                v
Phase 4: Dashboard UI          Phase 5: Alerting & Exports
    |                                |
    +---------- both complete -------+
                    |
                    v
           Phase 6: Cohort Analysis
                    |
                    v
           Phase 7: AI Anomaly Detection & Explanation
                    |
                    v
           Phase 8: Natural Language Query Interface
                    |
                    v
           Phase 9: Churn & Expansion Scoring (ML)
                    |
                    v
           Phase 10: Forecasting Engine
                    |
                    v
           Phase 11: Multi-Billing-Source Support
                    |
                    v
           Phase 12: Production Hardening & SaaS Launch
```

---

## Phase 1: Foundation & Infrastructure

**Goal:** Bootable project skeleton with database, auth, multi-tenancy, and CI pipeline.

**Duration:** 2 weeks

### Task 1.1: Project Scaffolding & Docker Environment

**What:** Create the monorepo structure with FastAPI backend, Next.js frontend, PostgreSQL + TimescaleDB, Redis, and Docker Compose for local development.

**Design:**

```python
# backend/app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str = "postgresql+asyncpg://rid:rid@localhost:5432/rid"
    redis_url: str = "redis://localhost:6379/0"
    secret_key: str
    jwt_algorithm: str = "HS256"
    jwt_expiration_minutes: int = 60 * 24  # 24 hours
    cors_origins: list[str] = ["http://localhost:3000"]
    stripe_webhook_tolerance_seconds: int = 300
    claude_api_key: str = ""
    claude_model: str = "claude-sonnet-4-20250514"

    class Config:
        env_file = ".env"
```

```yaml
# docker-compose.yml (key services)
services:
  db:
    image: timescale/timescaledb:latest-pg16
    environment:
      POSTGRES_DB: rid
      POSTGRES_USER: rid
      POSTGRES_PASSWORD: rid
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
    environment:
      - DATABASE_URL=postgresql+asyncpg://rid:rid@db:5432/rid

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend

  worker:
    build: ./backend
    command: celery -A app.tasks worker --loglevel=info
    depends_on:
      - db
      - redis
```

**Testing:**
- `docker compose up` starts all services with zero manual configuration
- Backend healthcheck at `GET /api/v1/health` returns `200 OK` with database and Redis connectivity status
- Frontend loads at `http://localhost:3000` with no console errors
- TimescaleDB extension is enabled: `SELECT extversion FROM pg_extension WHERE extname = 'timescaledb'` returns a version

### Task 1.2: Database Schema & Migrations (Core Tables)

**What:** Create Alembic migration infrastructure and the foundational tables: organizations, users, organization_memberships, billing_sources, and audit_log.

**Design:**

```python
# backend/app/models/organization.py
from sqlalchemy import Column, String, Boolean, DateTime, text
from sqlalchemy.dialects.postgresql import UUID, JSONB
from app.models.base import Base

class Organization(Base):
    __tablename__ = "organizations"

    id = Column(UUID(as_uuid=True), primary_key=True, server_default=text("gen_random_uuid()"))
    name = Column(String(255), nullable=False)
    slug = Column(String(100), nullable=False, unique=True)
    plan_tier = Column(String(50), nullable=False, server_default="free")
    timezone = Column(String(50), nullable=False, server_default="UTC")
    default_currency = Column(String(3), nullable=False, server_default="USD")
    settings = Column(JSONB, nullable=False, server_default="{}")
    created_at = Column(DateTime(timezone=True), nullable=False, server_default=text("now()"))
    updated_at = Column(DateTime(timezone=True), nullable=False, server_default=text("now()"))
```

```sql
-- Migration: 001_foundation_tables.sql
-- Enable TimescaleDB
CREATE EXTENSION IF NOT EXISTS timescaledb;

-- Organizations (tenants)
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

-- Users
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

-- Memberships
CREATE TABLE organization_memberships (
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',
    permissions     JSONB NOT NULL DEFAULT '[]',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organization_id, user_id)
);

-- Billing Sources
CREATE TABLE billing_sources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,
    display_name    VARCHAR(255),
    credentials     JSONB NOT NULL DEFAULT '{}',
    sync_config     JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    sync_status     VARCHAR(50) DEFAULT 'pending',
    sync_error      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_billing_sources_org ON billing_sources (organization_id);

-- Audit Log
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,
    resource_type   VARCHAR(100) NOT NULL,
    resource_id     UUID,
    changes         JSONB NOT NULL DEFAULT '{}',
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_org ON audit_log (organization_id, created_at);
```

**Testing:**
- `alembic upgrade head` runs without errors on a fresh database
- `alembic downgrade base` then `alembic upgrade head` runs cleanly (migration reversibility)
- All foreign key constraints verified: inserting an `organization_membership` with a nonexistent `user_id` raises `IntegrityError`
- TimescaleDB extension is present after migration: `SELECT * FROM pg_extension WHERE extname = 'timescaledb'`

### Task 1.3: Authentication & Multi-Tenancy Middleware

**What:** Implement JWT-based authentication, organization context middleware that sets `app.current_organization_id` for PostgreSQL RLS, and role-based access control.

**Design:**

```python
# backend/app/middleware/tenant.py
from fastapi import Request, HTTPException
from sqlalchemy import text

class TenantMiddleware:
    """Sets PostgreSQL session variable for Row-Level Security."""

    async def __call__(self, request: Request, call_next):
        org_id = request.state.organization_id  # Set by auth middleware
        if org_id:
            async with request.state.db.begin():
                await request.state.db.execute(
                    text("SET LOCAL app.current_organization_id = :org_id"),
                    {"org_id": str(org_id)}
                )
        response = await call_next(request)
        return response
```

```python
# backend/app/schemas/auth.py
from pydantic import BaseModel, EmailStr
from uuid import UUID

class SignupRequest(BaseModel):
    email: EmailStr
    password: str  # min 8 chars, validated
    name: str
    organization_name: str

class LoginRequest(BaseModel):
    email: EmailStr
    password: str

class TokenResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"
    organization_id: UUID
    role: str

class UserProfile(BaseModel):
    id: UUID
    email: str
    name: str
    organizations: list["OrgMembership"]

class OrgMembership(BaseModel):
    organization_id: UUID
    organization_name: str
    role: str
```

```python
# backend/app/api/v1/auth.py
from fastapi import APIRouter, Depends, HTTPException, status

router = APIRouter(prefix="/auth", tags=["auth"])

@router.post("/signup", response_model=TokenResponse, status_code=201)
async def signup(request: SignupRequest, db: AsyncSession = Depends(get_db)):
    """Create user, organization, and owner membership in one transaction."""
    ...

@router.post("/login", response_model=TokenResponse)
async def login(request: LoginRequest, db: AsyncSession = Depends(get_db)):
    ...

@router.post("/invite", status_code=201)
async def invite_member(email: EmailStr, role: str, org_id: UUID = Depends(get_current_org)):
    """Owner/admin invites a new member to the organization."""
    ...
```

```sql
-- Row-Level Security policies
ALTER TABLE billing_sources ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_log ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON billing_sources
    USING (organization_id = current_setting('app.current_organization_id')::UUID);

CREATE POLICY tenant_isolation ON audit_log
    USING (organization_id = current_setting('app.current_organization_id')::UUID);
```

**Testing:**
- `POST /api/v1/auth/signup` creates user + organization + membership; returns JWT token
- `POST /api/v1/auth/login` with valid credentials returns JWT; invalid credentials returns 401
- Authenticated request to `GET /api/v1/billing-sources` with Org A token returns only Org A data (RLS test)
- Attempt to access Org B data from Org A token returns empty results, not 403 (RLS is transparent)
- Expired JWT returns 401 with `token_expired` error code
- `viewer` role cannot `POST /api/v1/auth/invite` (returns 403)

### Task 1.4: CI Pipeline

**What:** Configure GitHub Actions for linting, type checking, unit tests, and Docker image builds on every push and pull request.

**Design:**

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: timescale/timescaledb:latest-pg16
        env:
          POSTGRES_DB: rid_test
          POSTGRES_USER: rid
          POSTGRES_PASSWORD: rid
        ports: ["5432:5432"]
      redis:
        image: redis:7-alpine
        ports: ["6379:6379"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -e ".[dev]"
        working-directory: backend
      - run: ruff check .
        working-directory: backend
      - run: mypy app/
        working-directory: backend
      - run: pytest --cov=app --cov-report=xml
        working-directory: backend
        env:
          DATABASE_URL: postgresql+asyncpg://rid:rid@localhost:5432/rid_test

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "22" }
      - run: npm ci
        working-directory: frontend
      - run: npm run lint
        working-directory: frontend
      - run: npm run type-check
        working-directory: frontend
      - run: npm test -- --coverage
        working-directory: frontend
```

**Testing:**
- Push to any branch triggers CI; all jobs pass on a clean checkout
- `ruff check` finds zero linting errors on the initial codebase
- `mypy` passes with strict mode on `app/` directory
- `pytest` runs at least one smoke test and exits 0
- `npm run lint` and `npm run type-check` both pass
- Docker build succeeds for both backend and frontend images

### Definition of Done — Phase 1
- [ ] `docker compose up` brings up all services (db, redis, backend, frontend, worker) in under 60 seconds
- [ ] `alembic upgrade head` creates all foundation tables with correct constraints and indexes
- [ ] Signup/login flow works end-to-end; JWT tokens issued and validated
- [ ] RLS enforces tenant isolation; cross-tenant data access is impossible
- [ ] CI pipeline passes on GitHub Actions for both backend and frontend
- [ ] README documents local development setup in 5 steps or fewer

---

## Phase 2: Billing Ingestion (Stripe)

**Goal:** Connect to Stripe, perform initial data sync, process real-time webhooks, and populate customers and subscriptions.

**Duration:** 2.5 weeks

### Task 2.1: Stripe OAuth Connection Flow

**What:** Implement the billing source setup flow where a user connects their Stripe account via restricted API key entry (with OAuth upgrade path), with encrypted credential storage.

**Design:**

```python
# backend/app/services/billing_sync/base.py
from abc import ABC, abstractmethod
from uuid import UUID
from dataclasses import dataclass
from datetime import datetime

@dataclass
class SyncResult:
    billing_source_id: UUID
    customers_synced: int
    subscriptions_synced: int
    invoices_synced: int
    errors: list[str]
    started_at: datetime
    completed_at: datetime

class BillingProvider(ABC):
    """Abstract interface for billing provider integrations."""

    @abstractmethod
    async def validate_credentials(self, credentials: dict) -> bool:
        """Verify that the provided credentials are valid."""
        ...

    @abstractmethod
    async def sync_customers(self, since: datetime | None = None) -> list[dict]:
        """Fetch customers from the billing provider."""
        ...

    @abstractmethod
    async def sync_subscriptions(self, since: datetime | None = None) -> list[dict]:
        """Fetch subscriptions from the billing provider."""
        ...

    @abstractmethod
    async def sync_invoices(self, since: datetime | None = None) -> list[dict]:
        """Fetch invoices from the billing provider."""
        ...

    @abstractmethod
    async def parse_webhook(self, payload: bytes, signature: str) -> dict:
        """Validate and parse an incoming webhook event."""
        ...
```

```python
# backend/app/api/v1/billing_sources.py
from fastapi import APIRouter, Depends, HTTPException

router = APIRouter(prefix="/billing-sources", tags=["billing"])

@router.post("/", response_model=BillingSourceResponse, status_code=201)
async def connect_billing_source(
    request: ConnectBillingSourceRequest,
    org_id: UUID = Depends(get_current_org),
    db: AsyncSession = Depends(get_db),
):
    """
    Connect a billing source (Stripe, Chargebee, Recurly).
    Validates credentials, stores encrypted, triggers initial sync.
    """
    ...

@router.get("/", response_model=list[BillingSourceResponse])
async def list_billing_sources(
    org_id: UUID = Depends(get_current_org),
    db: AsyncSession = Depends(get_db),
):
    ...

@router.delete("/{source_id}", status_code=204)
async def disconnect_billing_source(
    source_id: UUID,
    org_id: UUID = Depends(get_current_org),
    db: AsyncSession = Depends(get_db),
):
    ...
```

```python
# backend/app/schemas/billing.py
from pydantic import BaseModel, Field
from uuid import UUID
from datetime import datetime

class ConnectBillingSourceRequest(BaseModel):
    provider: str = Field(..., pattern="^(stripe|chargebee|recurly)$")
    api_key: str = Field(..., min_length=10)
    display_name: str | None = None
    sync_from: datetime | None = None  # None = sync all historical data

class BillingSourceResponse(BaseModel):
    id: UUID
    provider: str
    display_name: str | None
    is_active: bool
    sync_status: str
    last_sync_at: datetime | None
    created_at: datetime
```

**Testing:**
- `POST /api/v1/billing-sources` with valid Stripe test key returns 201 and starts background sync
- `POST /api/v1/billing-sources` with invalid API key returns 400 with "invalid_credentials" error
- Credential is stored encrypted in `billing_sources.credentials`; raw API key is not in the database
- Duplicate connection to same Stripe account returns 409 Conflict

### Task 2.2: Stripe Initial Sync (Historical Backfill)

**What:** Implement paginated backfill of Stripe customers, subscriptions, and invoices into the local database, running as a Celery task with progress tracking.

**Design:**

```python
# backend/app/services/billing_sync/stripe_sync.py
import stripe
from app.services.billing_sync.base import BillingProvider, SyncResult

class StripeSyncProvider(BillingProvider):
    def __init__(self, api_key: str):
        self.client = stripe.StripeClient(api_key)

    async def validate_credentials(self, credentials: dict) -> bool:
        try:
            self.client.accounts.retrieve("me")
            return True
        except stripe.AuthenticationError:
            return False

    async def sync_customers(self, since: datetime | None = None) -> list[dict]:
        """Paginate through all Stripe customers, yielding normalized dicts."""
        customers = []
        params = {"limit": 100}
        if since:
            params["created"] = {"gte": int(since.timestamp())}

        for customer in self.client.customers.list(**params).auto_paging_iter():
            customers.append(self._normalize_customer(customer))
        return customers

    def _normalize_customer(self, stripe_customer: stripe.Customer) -> dict:
        return {
            "external_id": stripe_customer.id,
            "email": stripe_customer.email,
            "name": stripe_customer.name,
            "company": stripe_customer.metadata.get("company"),
            "country": (stripe_customer.address or {}).get("country"),
            "status": "active" if not stripe_customer.deleted else "churned",
            "provider_data": dict(stripe_customer),
        }

    async def sync_subscriptions(self, since: datetime | None = None) -> list[dict]:
        subs = []
        params = {"limit": 100, "status": "all"}
        for sub in self.client.subscriptions.list(**params).auto_paging_iter():
            subs.append(self._normalize_subscription(sub))
        return subs

    def _normalize_subscription(self, stripe_sub: stripe.Subscription) -> dict:
        item = stripe_sub.items.data[0] if stripe_sub.items.data else None
        mrr_cents = self._calculate_mrr(stripe_sub)
        return {
            "external_id": stripe_sub.id,
            "customer_external_id": stripe_sub.customer,
            "plan_name": item.price.nickname or item.price.id if item else "unknown",
            "plan_external_id": item.price.id if item else None,
            "status": stripe_sub.status,
            "quantity": item.quantity if item else 1,
            "mrr_cents": mrr_cents,
            "currency": stripe_sub.currency.upper(),
            "interval": item.price.recurring.interval if item else "month",
            "interval_count": item.price.recurring.interval_count if item else 1,
            "started_at": datetime.fromtimestamp(stripe_sub.start_date, tz=timezone.utc),
            "canceled_at": datetime.fromtimestamp(stripe_sub.canceled_at, tz=timezone.utc) if stripe_sub.canceled_at else None,
            "provider_data": dict(stripe_sub),
        }

    def _calculate_mrr(self, sub: stripe.Subscription) -> int:
        """Normalize subscription amount to monthly cents."""
        item = sub.items.data[0] if sub.items.data else None
        if not item:
            return 0
        amount = item.price.unit_amount * (item.quantity or 1)
        interval = item.price.recurring.interval
        interval_count = item.price.recurring.interval_count
        if interval == "year":
            return amount // (12 * interval_count)
        elif interval == "month":
            return amount // interval_count
        elif interval == "week":
            return amount * 52 // (12 * interval_count)
        elif interval == "day":
            return amount * 365 // (12 * interval_count)
        return amount
```

```python
# backend/app/tasks/sync_tasks.py
from celery import shared_task

@shared_task(bind=True, max_retries=3, default_retry_delay=60)
def run_initial_sync(self, billing_source_id: str):
    """Full backfill sync from a billing provider. Updates sync_status on billing_sources."""
    ...

@shared_task
def run_incremental_sync(billing_source_id: str):
    """Sync only changes since last_sync_at. Scheduled every 5 minutes."""
    ...
```

**Testing:**
- Initial sync of a Stripe test account with 500 customers, 600 subscriptions, and 2000 invoices completes in under 120 seconds
- All Stripe customers appear in `customers` table with correct `external_id`, `email`, `status`
- `subscriptions.mrr_cents` is correctly calculated: a $99/month plan = 9900 cents; a $1188/year plan = 9900 cents
- A $49/quarter plan correctly normalizes to 1633 cents MRR (4900 * 4 / 12)
- `billing_sources.sync_status` transitions: `pending` -> `syncing` -> `synced`
- Sync is idempotent: running twice produces the same row count (upsert on `external_id`)
- `billing_sources.last_sync_at` is updated after successful sync

### Task 2.3: Stripe Webhook Processing

**What:** Accept and validate incoming Stripe webhooks, updating customers and subscriptions in real-time as events occur.

**Design:**

```python
# backend/app/api/v1/webhooks.py
from fastapi import APIRouter, Request, Header, HTTPException

router = APIRouter(prefix="/webhooks", tags=["webhooks"])

@router.post("/stripe/{billing_source_id}")
async def stripe_webhook(
    billing_source_id: UUID,
    request: Request,
    stripe_signature: str = Header(..., alias="Stripe-Signature"),
    db: AsyncSession = Depends(get_db),
):
    """
    Receives Stripe webhook events. Validates signature, dispatches to handler.
    Handles: customer.*, subscription.*, invoice.*
    """
    payload = await request.body()
    # Verify webhook signature
    # Parse event type and dispatch
    ...

# Webhook event handlers
STRIPE_EVENT_HANDLERS = {
    "customer.created": handle_customer_created,
    "customer.updated": handle_customer_updated,
    "customer.deleted": handle_customer_deleted,
    "customer.subscription.created": handle_subscription_created,
    "customer.subscription.updated": handle_subscription_updated,
    "customer.subscription.deleted": handle_subscription_deleted,
    "customer.subscription.trial_will_end": handle_trial_ending,
    "invoice.paid": handle_invoice_paid,
    "invoice.payment_failed": handle_payment_failed,
}
```

```sql
-- Migration: 002_customer_subscription_tables.sql
CREATE TABLE customers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id) ON DELETE CASCADE,
    external_id     VARCHAR(255) NOT NULL,
    email           VARCHAR(255),
    name            VARCHAR(255),
    company         VARCHAR(255),
    country         CHAR(2),
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    current_mrr_cents BIGINT NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    first_seen_at   TIMESTAMPTZ,
    churned_at      TIMESTAMPTZ,
    attributes      JSONB NOT NULL DEFAULT '{}',
    provider_data   JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_source_id, external_id)
);

ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON customers
    USING (organization_id = current_setting('app.current_organization_id')::UUID);

CREATE TABLE subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    plan_name       VARCHAR(255) NOT NULL,
    plan_external_id VARCHAR(255),
    status          VARCHAR(50) NOT NULL,
    quantity        INTEGER NOT NULL DEFAULT 1,
    mrr_cents       BIGINT NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    interval        VARCHAR(20) NOT NULL,
    interval_count  INTEGER NOT NULL DEFAULT 1,
    started_at      TIMESTAMPTZ NOT NULL,
    trial_end_at    TIMESTAMPTZ,
    canceled_at     TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    current_period_start TIMESTAMPTZ,
    current_period_end   TIMESTAMPTZ,
    plan_details    JSONB NOT NULL DEFAULT '{}',
    provider_data   JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_source_id, external_id)
);

ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON subscriptions
    USING (organization_id = current_setting('app.current_organization_id')::UUID);

CREATE TABLE invoices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id     UUID NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
    subscription_id UUID REFERENCES subscriptions(id),
    billing_source_id UUID NOT NULL REFERENCES billing_sources(id),
    external_id     VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL,
    total_cents     BIGINT NOT NULL DEFAULT 0,
    amount_paid_cents BIGINT NOT NULL DEFAULT 0,
    amount_due_cents  BIGINT NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    invoice_date    DATE NOT NULL,
    paid_at         TIMESTAMPTZ,
    period_start    TIMESTAMPTZ,
    period_end      TIMESTAMPTZ,
    line_items      JSONB NOT NULL DEFAULT '[]',
    provider_data   JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (billing_source_id, external_id)
);

ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON invoices
    USING (organization_id = current_setting('app.current_organization_id')::UUID);
```

**Testing:**
- Valid webhook with correct signature returns 200; invalid signature returns 400
- `customer.subscription.created` webhook creates a new subscription row with correct `mrr_cents`
- `customer.subscription.updated` webhook (plan upgrade from $49 to $99) updates `mrr_cents` from 4900 to 9900
- `customer.subscription.deleted` webhook sets `status = 'canceled'` and `canceled_at` timestamp
- `invoice.paid` webhook creates invoice row with correct amounts and `paid_at` timestamp
- Duplicate webhook delivery (same event ID) is handled idempotently; no duplicate rows
- Webhook for unknown `billing_source_id` returns 404

### Definition of Done — Phase 2
- [ ] Users can connect a Stripe account from the settings UI
- [ ] Initial sync backfills all historical customers, subscriptions, and invoices
- [ ] Webhooks update data in real-time; subscription changes are reflected within seconds
- [ ] `customers.current_mrr_cents` matches sum of active subscriptions' MRR
- [ ] All Stripe test clock scenarios (create, upgrade, downgrade, cancel, reactivate) produce correct data
- [ ] Sync is idempotent and handles failures gracefully with retry

---

## Phase 3: MRR Engine & Metrics Calculation

**Goal:** Compute all core SaaS metrics (MRR, ARR, NRR, GRR, churn, ARPU, LTV) from raw subscription data, with daily snapshots and MRR movement tracking.

**Duration:** 2.5 weeks

### Task 3.1: MRR Movement Detection & Recording

**What:** When subscriptions change state (created, upgraded, downgraded, canceled, reactivated), automatically classify and record the MRR movement type and amount.

**Design:**

```python
# backend/app/services/metrics/mrr_calculator.py
from dataclasses import dataclass
from enum import Enum
from datetime import date

class MovementType(str, Enum):
    NEW_BUSINESS = "new_business"
    EXPANSION = "expansion"
    CONTRACTION = "contraction"
    CHURN = "churn"
    REACTIVATION = "reactivation"

@dataclass
class MrrMovement:
    customer_id: str
    subscription_id: str
    movement_type: MovementType
    amount_cents: int          # positive for new/expansion/reactivation, negative for contraction/churn
    previous_mrr_cents: int
    new_mrr_cents: int
    effective_date: date
    currency: str = "USD"
    context: dict = None       # {"trigger": "plan_upgrade", "previous_plan": "Basic", ...}

class MrrCalculator:
    """Classifies subscription state changes into MRR movement types."""

    def calculate_movement(
        self,
        previous_state: dict | None,   # None if new subscription
        current_state: dict,
    ) -> MrrMovement | None:
        prev_mrr = previous_state["mrr_cents"] if previous_state else 0
        prev_status = previous_state["status"] if previous_state else None
        curr_mrr = current_state["mrr_cents"]
        curr_status = current_state["status"]

        # No MRR change and no status change = no movement
        if prev_mrr == curr_mrr and prev_status == curr_status:
            return None

        movement_type = self._classify(prev_mrr, prev_status, curr_mrr, curr_status)
        if movement_type is None:
            return None

        amount = curr_mrr - prev_mrr
        return MrrMovement(
            customer_id=current_state["customer_id"],
            subscription_id=current_state["subscription_id"],
            movement_type=movement_type,
            amount_cents=amount,
            previous_mrr_cents=prev_mrr,
            new_mrr_cents=curr_mrr,
            effective_date=date.today(),
            currency=current_state.get("currency", "USD"),
        )

    def _classify(
        self, prev_mrr: int, prev_status: str | None,
        curr_mrr: int, curr_status: str
    ) -> MovementType | None:
        was_active = prev_status in ("active", "past_due", "trialing") if prev_status else False
        is_active = curr_status in ("active", "past_due", "trialing")
        was_churned = prev_status in ("canceled", None)

        if not was_active and is_active and was_churned and prev_mrr > 0:
            return MovementType.REACTIVATION
        if not was_active and is_active and prev_mrr == 0:
            return MovementType.NEW_BUSINESS
        if was_active and not is_active:
            return MovementType.CHURN
        if was_active and is_active and curr_mrr > prev_mrr:
            return MovementType.EXPANSION
        if was_active and is_active and curr_mrr < prev_mrr:
            return MovementType.CONTRACTION
        return None
```

```sql
-- Migration: 003_mrr_movements.sql
CREATE TABLE mrr_movements (
    event_time      TIMESTAMPTZ NOT NULL,
    organization_id UUID NOT NULL,
    customer_id     UUID NOT NULL,
    subscription_id UUID NOT NULL,
    movement_type   VARCHAR(30) NOT NULL,
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    previous_mrr_cents BIGINT NOT NULL DEFAULT 0,
    new_mrr_cents   BIGINT NOT NULL DEFAULT 0,
    plan_name       VARCHAR(255),
    segment         VARCHAR(100),
    country         CHAR(2),
    context         JSONB DEFAULT '{}'
);

SELECT create_hypertable('mrr_movements', 'event_time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_mrr_movements_org ON mrr_movements (organization_id, event_time DESC);
CREATE INDEX idx_mrr_movements_type ON mrr_movements (organization_id, movement_type, event_time DESC);
CREATE INDEX idx_mrr_movements_customer ON mrr_movements (customer_id, event_time DESC);

ALTER TABLE mrr_movements ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON mrr_movements
    USING (organization_id = current_setting('app.current_organization_id')::UUID);
```

**Testing:**
- New subscription ($99/mo) produces `new_business` movement with `amount_cents = 9900`
- Upgrade from $49 to $99 produces `expansion` movement with `amount_cents = 5000`
- Downgrade from $99 to $49 produces `contraction` movement with `amount_cents = -5000`
- Cancellation of $99 subscription produces `churn` movement with `amount_cents = -9900`
- Reactivation of previously-canceled customer produces `reactivation` movement
- Subscription paused then resumed: no movement if MRR unchanged; churn if paused removes MRR
- Annual subscription ($1188/yr) correctly classified with `mrr_cents = 9900`

### Task 3.2: Daily Metric Snapshot Engine

**What:** Build a nightly batch job that computes and stores daily aggregate metrics (total MRR, ARR, customer counts, churn rates, ARPU, NRR, GRR, LTV) per organization.

**Design:**

```sql
-- Migration: 004_daily_metrics.sql
CREATE TABLE daily_metrics (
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
    arpu_cents      BIGINT DEFAULT 0,
    extended_metrics JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organization_id, metric_date, currency)
);

ALTER TABLE daily_metrics ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON daily_metrics
    USING (organization_id = current_setting('app.current_organization_id')::UUID);
```

```python
# backend/app/services/metrics/snapshot_builder.py
from dataclasses import dataclass
from datetime import date
from decimal import Decimal

@dataclass
class DailySnapshot:
    organization_id: str
    metric_date: date
    currency: str
    mrr_cents: int
    arr_cents: int
    active_customers: int
    new_mrr_cents: int
    expansion_mrr_cents: int
    contraction_mrr_cents: int
    churn_mrr_cents: int
    reactivation_mrr_cents: int
    net_new_mrr_cents: int
    arpu_cents: int
    extended_metrics: dict    # NRR, GRR, quick_ratio, LTV, etc.

class SnapshotBuilder:
    """Computes a full daily metric snapshot from subscription and movement data."""

    async def build_snapshot(self, org_id: str, snapshot_date: date) -> DailySnapshot:
        # 1. Sum MRR from all active subscriptions as of snapshot_date
        total_mrr = await self._sum_active_mrr(org_id, snapshot_date)

        # 2. Count active customers
        active_customers = await self._count_active_customers(org_id, snapshot_date)

        # 3. Aggregate MRR movements for this date
        movements = await self._aggregate_movements(org_id, snapshot_date)

        # 4. Compute derived metrics
        arpu = total_mrr // active_customers if active_customers > 0 else 0
        nrr = self._compute_nrr(org_id, snapshot_date)   # trailing 30-day net revenue retention
        grr = self._compute_grr(org_id, snapshot_date)   # trailing 30-day gross revenue retention
        quick_ratio = self._compute_quick_ratio(movements)  # (new + expansion + reactivation) / (contraction + churn)

        return DailySnapshot(
            organization_id=org_id,
            metric_date=snapshot_date,
            currency="USD",
            mrr_cents=total_mrr,
            arr_cents=total_mrr * 12,
            active_customers=active_customers,
            new_mrr_cents=movements.get("new_business", 0),
            expansion_mrr_cents=movements.get("expansion", 0),
            contraction_mrr_cents=movements.get("contraction", 0),
            churn_mrr_cents=movements.get("churn", 0),
            reactivation_mrr_cents=movements.get("reactivation", 0),
            net_new_mrr_cents=sum(movements.values()),
            arpu_cents=arpu,
            extended_metrics={
                "nrr": float(nrr),
                "grr": float(grr),
                "quick_ratio": float(quick_ratio),
                "logo_churn_rate": float(self._compute_logo_churn(org_id, snapshot_date)),
                "revenue_churn_rate": float(self._compute_revenue_churn(org_id, snapshot_date)),
            },
        )

    def _compute_nrr(self, org_id: str, snapshot_date: date) -> Decimal:
        """Net Revenue Retention = (Start MRR + Expansion - Contraction - Churn) / Start MRR"""
        ...

    def _compute_grr(self, org_id: str, snapshot_date: date) -> Decimal:
        """Gross Revenue Retention = (Start MRR - Contraction - Churn) / Start MRR"""
        ...
```

```python
# backend/app/tasks/metric_tasks.py
from celery import shared_task
from celery.schedules import crontab

@shared_task
def compute_daily_snapshots():
    """Nightly job: compute metric snapshots for all organizations."""
    ...

# Celery beat schedule
CELERY_BEAT_SCHEDULE = {
    "compute-daily-snapshots": {
        "task": "app.tasks.metric_tasks.compute_daily_snapshots",
        "schedule": crontab(hour=1, minute=0),  # 01:00 UTC daily
    },
}
```

**Testing:**
- Org with 100 active customers at $99/mo each produces snapshot with `mrr_cents = 990000`, `arr_cents = 11880000`
- `arpu_cents = 9900` (990000 / 100)
- Day with 3 new ($99 each) + 1 expansion ($50) + 1 churn (-$99) produces correct waterfall totals
- NRR of 112% computed correctly when expansion exceeds churn
- GRR of 95% computed correctly when only contraction + churn are counted
- Quick ratio = (new + expansion + reactivation) / abs(contraction + churn); verified with known inputs
- Snapshot is idempotent: running twice for the same date produces identical results (upsert on PK)

### Task 3.3: Metrics API Endpoints

**What:** Expose REST API endpoints for querying current and historical metrics with date range, granularity, and segment filtering.

**Design:**

```python
# backend/app/api/v1/metrics.py
from fastapi import APIRouter, Depends, Query
from datetime import date
from enum import Enum

class Granularity(str, Enum):
    DAY = "day"
    WEEK = "week"
    MONTH = "month"
    QUARTER = "quarter"

router = APIRouter(prefix="/metrics", tags=["metrics"])

@router.get("/overview")
async def get_metrics_overview(
    org_id: UUID = Depends(get_current_org),
    db: AsyncSession = Depends(get_db),
) -> MetricsOverviewResponse:
    """
    Returns current MRR, ARR, active customers, NRR, GRR, ARPU, and
    period-over-period deltas.
    """
    ...

@router.get("/mrr/timeline")
async def get_mrr_timeline(
    start_date: date = Query(...),
    end_date: date = Query(...),
    granularity: Granularity = Query(default=Granularity.DAY),
    org_id: UUID = Depends(get_current_org),
) -> list[MrrTimelinePoint]:
    """Returns MRR values over time at the specified granularity."""
    ...

@router.get("/mrr/waterfall")
async def get_mrr_waterfall(
    start_date: date = Query(...),
    end_date: date = Query(...),
    org_id: UUID = Depends(get_current_org),
) -> MrrWaterfallResponse:
    """Returns MRR movement breakdown for the specified period."""
    ...

@router.get("/mrr/movements")
async def get_mrr_movements(
    start_date: date = Query(...),
    end_date: date = Query(...),
    movement_type: str | None = Query(default=None),
    segment: str | None = Query(default=None),
    limit: int = Query(default=50, le=500),
    org_id: UUID = Depends(get_current_org),
) -> list[MrrMovementDetail]:
    """Returns individual MRR movements with customer and subscription context."""
    ...
```

```python
# backend/app/schemas/metric.py
from pydantic import BaseModel
from datetime import date
from uuid import UUID

class MetricsOverviewResponse(BaseModel):
    current_mrr_cents: int
    current_arr_cents: int
    active_customers: int
    mrr_growth_pct: float          # vs. previous period
    nrr: float                     # e.g. 1.12
    grr: float                     # e.g. 0.95
    arpu_cents: int
    quick_ratio: float
    period: str                    # "last_30_days"

class MrrTimelinePoint(BaseModel):
    date: date
    mrr_cents: int
    arr_cents: int
    active_customers: int

class MrrWaterfallResponse(BaseModel):
    start_mrr_cents: int
    new_business_cents: int
    expansion_cents: int
    contraction_cents: int
    churn_cents: int
    reactivation_cents: int
    end_mrr_cents: int
    net_change_cents: int
```

**Testing:**
- `GET /api/v1/metrics/overview` returns current MRR matching sum of active subscription MRR
- `GET /api/v1/metrics/mrr/timeline?start_date=2026-01-01&end_date=2026-05-01&granularity=month` returns 5 data points
- Waterfall endpoint: `start_mrr + new + expansion + contraction + churn + reactivation == end_mrr`
- Date range filter correctly excludes movements outside the range
- Empty organization (no data yet) returns zeroed-out response, not 404

### Definition of Done — Phase 3
- [ ] Every subscription state change generates a correctly classified MRR movement
- [ ] Daily snapshots compute MRR, ARR, NRR, GRR, ARPU, quick ratio, and churn rates
- [ ] Metrics API returns correct data for all supported granularities (day, week, month, quarter)
- [ ] Waterfall arithmetic is always balanced: start + movements = end
- [ ] Nightly snapshot job runs reliably via Celery beat
- [ ] All metric calculations match SaaStr/Bessemer standard definitions

---

## Phase 4: Dashboard UI

**Goal:** Build the core dashboard frontend with MRR trend line, waterfall chart, metric tiles, customer list, and customer detail view.

**Duration:** 3 weeks

### Task 4.1: Dashboard Layout & Metric Tiles

**What:** Create the authenticated dashboard shell with navigation, date range picker, and real-time metric tiles (MRR, ARR, Active Customers, NRR, Churn Rate, ARPU) that auto-refresh.

**Design:**

```typescript
// frontend/src/lib/types.ts
export interface MetricsOverview {
  current_mrr_cents: number;
  current_arr_cents: number;
  active_customers: number;
  mrr_growth_pct: number;
  nrr: number;
  grr: number;
  arpu_cents: number;
  quick_ratio: number;
  period: string;
}

export interface DateRange {
  start: string;  // ISO date
  end: string;
}
```

```tsx
// frontend/src/components/charts/MetricTile.tsx
interface MetricTileProps {
  label: string;
  value: string;              // formatted display value
  delta: number;              // percentage change
  deltaLabel: string;         // e.g. "vs. last month"
  format: "currency" | "percentage" | "number";
  loading?: boolean;
}

export function MetricTile({ label, value, delta, deltaLabel, format, loading }: MetricTileProps) {
  // Renders a card with:
  // - Large metric value
  // - Green/red delta badge with arrow
  // - Sparkline (last 30 days)
  ...
}
```

```tsx
// frontend/src/app/(dashboard)/overview/page.tsx
export default async function OverviewPage() {
  // Server component that fetches initial data
  // Renders 6 MetricTiles in a 3x2 grid
  // MRR trend line chart below
  // MRR waterfall chart below that
  ...
}
```

**Testing:**
- Dashboard loads within 2 seconds on first visit after login
- All 6 metric tiles display correct values matching API response
- Delta badges show green for positive changes, red for negative
- Date range picker updates all charts and tiles when changed
- Dashboard is responsive: 3-column on desktop, 2-column on tablet, 1-column on mobile
- Loading skeletons display during data fetch

### Task 4.2: MRR Trend & Waterfall Charts

**What:** Implement the MRR trend line chart (area chart with time on x-axis, MRR on y-axis) and the MRR waterfall chart (stacked bar showing new, expansion, contraction, churn, reactivation).

**Design:**

```tsx
// frontend/src/components/charts/MrrTrendLine.tsx
import { ResponsiveLine } from "@nivo/line";

interface MrrTrendLineProps {
  data: Array<{ date: string; mrr_cents: number; arr_cents: number }>;
  dateRange: DateRange;
  granularity: "day" | "week" | "month";
}

export function MrrTrendLine({ data, dateRange, granularity }: MrrTrendLineProps) {
  const chartData = [{
    id: "MRR",
    data: data.map(d => ({
      x: d.date,
      y: d.mrr_cents / 100,  // display in dollars
    })),
  }];

  return (
    <ResponsiveLine
      data={chartData}
      xScale={{ type: "time", format: "%Y-%m-%d" }}
      yScale={{ type: "linear", min: "auto", max: "auto" }}
      yFormat={v => `$${Number(v).toLocaleString()}`}
      enableArea={true}
      areaOpacity={0.1}
      curve="monotoneX"
      enablePointLabel={false}
      axisBottom={{ format: "%b %Y", tickRotation: -45 }}
      axisLeft={{ format: v => `$${(Number(v) / 1000).toFixed(0)}K` }}
      tooltip={/* custom tooltip with exact value and date */}
      margin={{ top: 20, right: 20, bottom: 60, left: 80 }}
    />
  );
}
```

```tsx
// frontend/src/components/charts/MrrWaterfall.tsx
import { ResponsiveBar } from "@nivo/bar";

interface WaterfallData {
  start_mrr_cents: number;
  new_business_cents: number;
  expansion_cents: number;
  contraction_cents: number;
  churn_cents: number;
  reactivation_cents: number;
  end_mrr_cents: number;
}

export function MrrWaterfall({ data }: { data: WaterfallData }) {
  // Transforms waterfall data into a stacked bar format
  // Positive values (new, expansion, reactivation) in green shades
  // Negative values (contraction, churn) in red shades
  // Start and end as neutral (blue) reference bars
  ...
}
```

**Testing:**
- MRR trend line renders 12 months of data with correct y-axis values
- Hovering any point shows tooltip with exact date and MRR value
- Waterfall chart bars are correctly sized relative to each other
- Waterfall colors: green for growth, red for loss, blue for totals
- Chart resizes correctly when browser window is resized
- Empty state (no data) shows "Connect a billing source to see your metrics" prompt

### Task 4.3: Customer List & Detail Views

**What:** Build a paginated, sortable, filterable customer list and a customer detail page showing MRR history, subscription timeline, plan changes, and payment status.

**Design:**

```python
# backend/app/api/v1/customers.py
@router.get("/", response_model=PaginatedResponse[CustomerSummary])
async def list_customers(
    status: str | None = Query(default=None),
    search: str | None = Query(default=None),      # email, name, company
    sort_by: str = Query(default="current_mrr_cents"),
    sort_order: str = Query(default="desc"),
    segment: str | None = Query(default=None),
    page: int = Query(default=1, ge=1),
    page_size: int = Query(default=50, le=200),
    org_id: UUID = Depends(get_current_org),
):
    ...

@router.get("/{customer_id}", response_model=CustomerDetail)
async def get_customer(customer_id: UUID, org_id: UUID = Depends(get_current_org)):
    """Returns customer details with subscription history and MRR movements."""
    ...
```

```typescript
// frontend/src/lib/types.ts
export interface CustomerSummary {
  id: string;
  email: string;
  name: string | null;
  company: string | null;
  status: "active" | "churned" | "lead";
  current_mrr_cents: number;
  plan_name: string;
  country: string | null;
  first_seen_at: string;
}

export interface CustomerDetail extends CustomerSummary {
  subscriptions: SubscriptionInfo[];
  mrr_history: Array<{ date: string; mrr_cents: number }>;
  mrr_movements: MrrMovementDetail[];
  attributes: Record<string, unknown>;
}
```

**Testing:**
- Customer list loads with 50 rows per page; pagination controls work
- Search by email "john@example.com" filters results correctly
- Sort by MRR descending shows highest-paying customers first
- Filter by `status=churned` shows only churned customers
- Customer detail page shows MRR sparkline matching movement history
- Customer detail shows all subscriptions with current status and plan
- Customer with no subscriptions shows appropriate empty state

### Definition of Done — Phase 4
- [ ] Dashboard overview page renders metric tiles, MRR trend, and waterfall chart
- [ ] Customer list with search, sort, filter, and pagination works end-to-end
- [ ] Customer detail page shows complete subscription and MRR movement history
- [ ] All charts render correctly with real data from Stripe-synced organization
- [ ] Dashboard is responsive across desktop, tablet, and mobile
- [ ] Page load times under 2 seconds for all views with 1000 customers

---

## Phase 5: Alerting & Exports

**Goal:** Threshold-based metric alerts delivered via Slack/email, plus CSV/PNG export for board reporting.

**Duration:** 1.5 weeks

### Task 5.1: Alert Rule Engine

**What:** Allow users to create alert rules on any metric (e.g., "alert me if churn MRR increases >50% week-over-week") with configurable channels (Slack webhook, email) and cooldown periods.

**Design:**

```python
# backend/app/services/notifications/alert_evaluator.py
from dataclasses import dataclass

@dataclass
class AlertEvaluation:
    rule_id: str
    triggered: bool
    metric_value: float
    threshold_value: float
    message: str

class AlertEvaluator:
    """Evaluates alert rules against current metric values."""

    async def evaluate_rule(self, rule: dict, org_id: str) -> AlertEvaluation:
        config = rule["rule_config"]
        metric_name = config["metric"]
        condition = config["condition"]
        threshold = config["threshold"]
        lookback_days = config.get("lookback_days", 7)

        current_value = await self._get_current_metric_value(org_id, metric_name)
        previous_value = await self._get_previous_metric_value(org_id, metric_name, lookback_days)

        if condition == "gt":
            triggered = current_value > threshold
        elif condition == "lt":
            triggered = current_value < threshold
        elif condition == "pct_change_gt":
            pct_change = ((current_value - previous_value) / previous_value * 100) if previous_value else 0
            triggered = pct_change > threshold
            current_value = pct_change
        elif condition == "pct_change_lt":
            pct_change = ((current_value - previous_value) / previous_value * 100) if previous_value else 0
            triggered = pct_change < threshold
            current_value = pct_change
        else:
            triggered = False

        return AlertEvaluation(
            rule_id=rule["id"],
            triggered=triggered,
            metric_value=current_value,
            threshold_value=threshold,
            message=self._format_message(rule, current_value, threshold),
        )
```

```python
# backend/app/api/v1/alerts.py
@router.post("/rules", response_model=AlertRuleResponse, status_code=201)
async def create_alert_rule(request: CreateAlertRuleRequest, ...):
    ...

@router.get("/rules", response_model=list[AlertRuleResponse])
async def list_alert_rules(...):
    ...

@router.get("/history", response_model=list[AlertHistoryItem])
async def get_alert_history(limit: int = Query(default=50), ...):
    ...
```

**Testing:**
- Alert rule "MRR < $10,000" triggers when current MRR is $9,500; does not trigger at $10,500
- Alert rule "churn MRR pct_change_gt 50%" triggers when churn rises from $1,000 to $1,600 (60%)
- Cooldown: triggered alert does not re-trigger within cooldown period (e.g., 60 minutes)
- Slack webhook delivery sends formatted message with metric name, value, and threshold
- Email delivery sends HTML email with metric summary
- Alert history records all triggered alerts with delivery status

### Task 5.2: Dashboard Export (CSV, PNG)

**What:** Allow users to export any dashboard view as CSV (data) or PNG (chart screenshot) for board and investor reporting.

**Design:**

```python
# backend/app/api/v1/exports.py
@router.post("/", response_model=ExportJobResponse, status_code=202)
async def create_export(request: CreateExportRequest, ...):
    """Creates an async export job. Returns job ID for polling."""
    ...

@router.get("/{job_id}/download")
async def download_export(job_id: UUID, ...):
    """Returns the export file when ready."""
    ...

class CreateExportRequest(BaseModel):
    export_type: str = Field(..., pattern="^(csv|png|pdf)$")
    data_source: str      # "metrics_overview", "mrr_timeline", "customer_list", "waterfall"
    parameters: dict = {}  # date_range, filters, etc.
```

**Testing:**
- CSV export of MRR timeline produces correctly formatted file with headers: `date,mrr_cents,arr_cents,active_customers`
- CSV export of customer list includes all filterable columns
- PNG export of waterfall chart produces image with minimum 1200px width
- Export job completes within 30 seconds for up to 10,000 rows
- Download link expires after configured TTL (default 1 hour)
- Export with invalid parameters returns 400 with descriptive error

### Definition of Done — Phase 5
- [ ] Users can create, edit, and delete alert rules from the UI
- [ ] Alert evaluation runs every 5 minutes via Celery beat
- [ ] Slack and email notifications deliver within 60 seconds of trigger
- [ ] CSV exports are correctly formatted and downloadable
- [ ] PNG exports produce publication-quality chart images
- [ ] Alert history page shows all past triggers with delivery status

---

## Phase 6: Cohort Analysis

**Goal:** Build cohort retention analysis with configurable grouping (signup month, plan, geography, custom segment) and both customer-count and revenue retention views.

**Duration:** 2 weeks

### Task 6.1: Cohort Computation Engine

**What:** Implement the cohort calculation service that groups customers by signup month (or other dimensions), tracks their retention over time, and computes both logo and revenue retention rates.

**Design:**

```python
# backend/app/services/metrics/cohort_calculator.py
from dataclasses import dataclass

@dataclass
class CohortRow:
    cohort_month: str           # "2026-01"
    period_offset: int          # months since cohort start
    segment: str                # "all", "enterprise", "Pro Monthly"
    customers_start: int
    customers_remaining: int
    mrr_start_cents: int
    mrr_remaining_cents: int
    customer_retention: float   # 0.0 to 1.0
    revenue_retention: float    # can exceed 1.0 with expansion

class CohortCalculator:
    """Computes retention cohort data from customer and MRR snapshot data."""

    async def compute_cohorts(
        self,
        org_id: str,
        grouping: str = "signup_month",   # signup_month, plan, country, segment
        max_periods: int = 12,
    ) -> list[CohortRow]:
        """
        1. Assign each customer to a cohort based on grouping dimension
        2. For each cohort, compute retention at each period offset
        3. Return list of CohortRow for UI rendering
        """
        ...
```

```sql
-- Migration: 005_cohort_snapshots.sql
CREATE TABLE cohort_snapshots (
    organization_id UUID NOT NULL,
    cohort_month    DATE NOT NULL,
    period_offset   INTEGER NOT NULL,
    segment         VARCHAR(100) NOT NULL DEFAULT 'all',
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    customers_start INTEGER NOT NULL,
    customers_remaining INTEGER NOT NULL,
    mrr_start_cents BIGINT NOT NULL,
    mrr_remaining_cents BIGINT NOT NULL,
    customer_retention NUMERIC(5,4),
    revenue_retention  NUMERIC(5,4),
    breakdown       JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organization_id, cohort_month, period_offset, segment, currency)
);

ALTER TABLE cohort_snapshots ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON cohort_snapshots
    USING (organization_id = current_setting('app.current_organization_id')::UUID);
```

**Testing:**
- 100 customers signing up in January, 90 remaining in February: customer_retention = 0.9000
- Revenue retention > 1.0 when expansion exceeds churn (e.g., $100K start, $110K remaining = 1.1000)
- Grouping by "plan" produces separate cohort rows for each plan
- Period offset 0 always has customer_retention = 1.0 and revenue_retention = 1.0
- Cohorts with zero customers at start are excluded from results

### Task 6.2: Cohort Heatmap UI

**What:** Build the interactive cohort retention heatmap showing retention rates in a matrix (rows = cohort months, columns = months since signup), with color intensity representing retention percentage and toggle between customer and revenue retention.

**Design:**

```tsx
// frontend/src/components/charts/CohortHeatmap.tsx
interface CohortHeatmapProps {
  data: CohortRow[];
  metric: "customer_retention" | "revenue_retention";
  maxPeriods: number;
}

export function CohortHeatmap({ data, metric, maxPeriods }: CohortHeatmapProps) {
  // Renders a matrix where:
  // - Rows = cohort months (e.g., "Jan 2026", "Feb 2026")
  // - Columns = period offsets (Month 0, Month 1, ..., Month 12)
  // - Cell color: green gradient for retention, red for low retention
  // - Cell text: percentage value (e.g., "92%")
  // - Hover tooltip: absolute numbers (e.g., "92 of 100 customers remaining")
  ...
}
```

**Testing:**
- Heatmap renders 12 rows (cohorts) x 12 columns (periods) with correct color gradients
- Toggle between "Customer Retention" and "Revenue Retention" updates all cells
- Revenue retention cells > 100% show a distinct color (blue/purple)
- Hovering a cell shows tooltip with absolute customer count and MRR value
- Grouping dropdown (signup_month, plan, country) re-fetches and re-renders
- Heatmap exports correctly in both CSV and PNG formats

### Definition of Done — Phase 6
- [ ] Cohort engine computes correct retention rates for all grouping dimensions
- [ ] Cohort heatmap renders with correct colors, values, and tooltips
- [ ] Revenue retention correctly shows values above 100% for expanding cohorts
- [ ] Cohort data refreshes nightly alongside daily metric snapshots
- [ ] Export to CSV produces a pivot-table-compatible format

---

## Phase 7: AI Anomaly Detection & Explanation

**Goal:** Detect anomalous metric movements automatically and use Claude to generate natural-language explanations correlating the anomaly with contextual signals.

**Duration:** 2.5 weeks

### Task 7.1: Statistical Anomaly Detection

**What:** Implement a statistical anomaly detection service that identifies unusual metric values using a combination of z-score analysis on trailing windows and percentage-change thresholds.

**Design:**

```python
# backend/app/services/ai/anomaly_detector.py
from dataclasses import dataclass
from enum import Enum
import numpy as np

class Severity(str, Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"

@dataclass
class DetectedAnomaly:
    metric_name: str
    anomaly_type: str          # "spike", "drop", "trend_change"
    severity: Severity
    expected_value: float
    actual_value: float
    deviation_pct: float
    z_score: float
    window_mean: float
    window_std: float

class AnomalyDetector:
    """Detects anomalies in time-series metric data using statistical methods."""

    def __init__(self, z_threshold: float = 2.5, min_window: int = 14):
        self.z_threshold = z_threshold
        self.min_window = min_window

    def detect(self, metric_name: str, values: list[float], dates: list[str]) -> list[DetectedAnomaly]:
        if len(values) < self.min_window:
            return []

        anomalies = []
        window = values[:-1]  # all but latest
        latest = values[-1]

        mean = np.mean(window)
        std = np.std(window)

        if std == 0:
            return []

        z_score = (latest - mean) / std

        if abs(z_score) >= self.z_threshold:
            deviation_pct = ((latest - mean) / mean * 100) if mean != 0 else 0
            anomaly_type = "spike" if z_score > 0 else "drop"
            severity = self._classify_severity(abs(z_score), abs(deviation_pct))

            anomalies.append(DetectedAnomaly(
                metric_name=metric_name,
                anomaly_type=anomaly_type,
                severity=severity,
                expected_value=mean,
                actual_value=latest,
                deviation_pct=deviation_pct,
                z_score=z_score,
                window_mean=mean,
                window_std=std,
            ))

        return anomalies

    def _classify_severity(self, abs_z: float, abs_deviation_pct: float) -> Severity:
        if abs_z >= 4.0 or abs_deviation_pct >= 100:
            return Severity.CRITICAL
        if abs_z >= 3.5 or abs_deviation_pct >= 50:
            return Severity.HIGH
        if abs_z >= 3.0 or abs_deviation_pct >= 25:
            return Severity.MEDIUM
        return Severity.LOW
```

**Testing:**
- Metric series [100, 102, 98, 101, 99, 100, 250] detects a spike on the last value
- Metric series [100, 102, 98, 101, 99, 100, 40] detects a drop on the last value
- Flat series [100, 100, 100, 100, 100, 100, 100] produces no anomalies
- Series with fewer than 14 points returns empty list (insufficient data)
- Severity classification: z-score 4.5 = CRITICAL, 3.6 = HIGH, 3.1 = MEDIUM, 2.6 = LOW

### Task 7.2: AI-Powered Anomaly Explanation

**What:** When an anomaly is detected, use Claude to generate a natural-language explanation by correlating the metric change with contextual signals (support tickets, product usage changes, pricing events, customer segments affected).

**Design:**

```python
# backend/app/services/ai/anomaly_explainer.py
import anthropic

class AnomalyExplainer:
    """Uses Claude to explain detected anomalies in plain English."""

    def __init__(self, api_key: str, model: str = "claude-sonnet-4-20250514"):
        self.client = anthropic.Anthropic(api_key=api_key)
        self.model = model

    async def explain(self, anomaly: DetectedAnomaly, context: dict) -> str:
        """
        context includes:
        - affected_customers: list of customers involved in the anomaly
        - recent_events: subscription changes, plan changes near the anomaly date
        - segment_breakdown: which segments contributed most to the change
        - historical_pattern: whether similar anomalies occurred before
        """
        prompt = f"""You are a revenue analyst. An anomaly was detected in a SaaS company's metrics.

ANOMALY:
- Metric: {anomaly.metric_name}
- Type: {anomaly.anomaly_type}
- Expected: {anomaly.expected_value:,.2f}
- Actual: {anomaly.actual_value:,.2f}
- Deviation: {anomaly.deviation_pct:+.1f}%

CONTEXT:
- Affected customers: {len(context['affected_customers'])}
- Top segments affected: {context['segment_breakdown']}
- Recent events: {context['recent_events']}
- Historical pattern: {context['historical_pattern']}

Explain this anomaly in 2-3 sentences. Be specific about likely causes based on the context data. Do not speculate beyond what the data supports."""

        response = self.client.messages.create(
            model=self.model,
            max_tokens=300,
            messages=[{"role": "user", "content": prompt}],
        )
        return response.content[0].text
```

**Testing:**
- Churn spike + 5 enterprise cancellations produces explanation mentioning enterprise segment impact
- Expansion spike + 10 plan upgrades produces explanation mentioning upgrade pattern
- Explanation is under 300 tokens and reads naturally
- API failure (rate limit, timeout) is handled gracefully; anomaly is recorded with `explanation = null`
- Claude prompt includes prompt caching for the system context (schema description)

### Definition of Done — Phase 7
- [ ] Anomaly detection runs daily after metric snapshots are computed
- [ ] Detected anomalies are stored with severity, deviation, and expected vs. actual values
- [ ] AI explanation is generated for MEDIUM, HIGH, and CRITICAL anomalies
- [ ] Anomaly cards appear on the dashboard with severity badges and explanations
- [ ] Anomaly alerts integrate with Phase 5 alert rules (users can set anomaly-based alerts)

---

## Phase 8: Natural Language Query Interface

**Goal:** Let users ask questions about their revenue data in plain English and receive SQL-backed answers with auto-generated visualizations.

**Duration:** 2 weeks

### Task 8.1: NL-to-SQL Query Engine

**What:** Translate natural-language questions about subscription data into SQL queries, execute them safely, and return structured results.

**Design:**

```python
# backend/app/services/ai/nl_query_engine.py
import anthropic

class NlQueryEngine:
    """Translates natural-language revenue questions into SQL and executes them."""

    SCHEMA_CONTEXT = """
    You have access to the following tables in a PostgreSQL database:
    - customers (id, email, name, company, country, status, current_mrr_cents, currency, attributes JSONB)
    - subscriptions (id, customer_id, plan_name, status, mrr_cents, currency, interval, started_at, canceled_at)
    - mrr_movements (event_time, customer_id, subscription_id, movement_type, amount_cents, currency, plan_name, segment, country)
    - daily_metrics (metric_date, mrr_cents, arr_cents, active_customers, new_mrr_cents, expansion_mrr_cents, contraction_mrr_cents, churn_mrr_cents, extended_metrics JSONB)
    - cohort_snapshots (cohort_month, period_offset, segment, customers_start, customers_remaining, mrr_start_cents, mrr_remaining_cents, customer_retention, revenue_retention)

    All monetary values are in cents (divide by 100 for dollars).
    movement_type values: new_business, expansion, contraction, churn, reactivation.
    """

    def __init__(self, api_key: str, model: str = "claude-sonnet-4-20250514"):
        self.client = anthropic.Anthropic(api_key=api_key)
        self.model = model

    async def process_query(self, question: str, org_id: str) -> NlQueryResult:
        # 1. Generate SQL from natural language
        sql = await self._generate_sql(question)

        # 2. Validate SQL (read-only, no mutations)
        self._validate_sql(sql)

        # 3. Execute with organization context (RLS)
        results = await self._execute_sql(sql, org_id)

        # 4. Generate summary and visualization suggestion
        summary = await self._summarize_results(question, results)

        return NlQueryResult(
            question=question,
            generated_sql=sql,
            results=results,
            summary=summary,
            visualization_type=self._suggest_visualization(question, results),
        )

    def _validate_sql(self, sql: str) -> None:
        """Ensures SQL is read-only. Raises ValueError for mutations."""
        forbidden = ["INSERT", "UPDATE", "DELETE", "DROP", "ALTER", "CREATE", "TRUNCATE"]
        upper_sql = sql.upper()
        for keyword in forbidden:
            if keyword in upper_sql:
                raise ValueError(f"Query contains forbidden keyword: {keyword}")

    async def _generate_sql(self, question: str) -> str:
        response = self.client.messages.create(
            model=self.model,
            max_tokens=500,
            system=self.SCHEMA_CONTEXT + "\nGenerate a PostgreSQL query that answers the user's question. Return ONLY the SQL, no explanation.",
            messages=[{"role": "user", "content": question}],
        )
        return response.content[0].text.strip().strip("```sql").strip("```").strip()
```

```python
# backend/app/schemas/ai.py
from pydantic import BaseModel

class NlQueryRequest(BaseModel):
    question: str = Field(..., min_length=5, max_length=500)

class NlQueryResult(BaseModel):
    question: str
    generated_sql: str
    results: list[dict]
    summary: str
    visualization_type: str | None  # "bar_chart", "line_chart", "table", "number"
    execution_time_ms: int
```

**Testing:**
- "What is our current MRR?" generates SQL selecting latest MRR from daily_metrics; returns correct value
- "Which customer segments drove expansion MRR this quarter?" generates SQL grouping MRR movements by segment
- "Show me the top 10 customers by MRR" generates correct ORDER BY ... LIMIT 10 query
- Mutation attempts ("DELETE FROM customers") are blocked by SQL validation
- SQL injection attempts via question text are prevented (parameterized org_id context)
- Query execution timeout after 10 seconds prevents runaway queries
- Failed queries return helpful error message, not stack trace

### Task 8.2: NL Query UI

**What:** Build the "Ask your data" interface with a text input, streaming response, auto-generated chart, and query history.

**Design:**

```tsx
// frontend/src/components/ai/NlQueryInput.tsx
export function NlQueryInput() {
  // - Large text input with placeholder: "Ask about your revenue data..."
  // - Example queries shown as clickable chips below input
  // - Submit button and Enter key trigger query
  // - Loading indicator during query execution
  // - Result area shows: summary text, data table, and suggested chart
  // - Thumbs up/down feedback buttons for rating results
  // - Query history sidebar showing recent questions
  ...
}
```

**Testing:**
- Typing a question and pressing Enter sends request and shows loading state
- Results display within 5 seconds for typical queries
- Auto-generated chart matches the visualization_type from API response
- Clicking an example query chip populates the input and auto-submits
- Feedback rating (thumbs up/down) is recorded in nl_query_log
- Query history shows last 20 queries with timestamps

### Definition of Done — Phase 8
- [ ] Users can ask revenue questions in plain English and get correct SQL-backed answers
- [ ] Results include a natural-language summary and auto-generated visualization
- [ ] SQL validation prevents all mutation queries (INSERT, UPDATE, DELETE, DROP)
- [ ] Query execution has a 10-second timeout
- [ ] Query history and feedback ratings are stored for model improvement
- [ ] At least 80% of common revenue questions (list of 20 test cases) produce correct answers

---

## Phase 9: Churn & Expansion Scoring (ML)

**Goal:** Train and deploy ML models that score each customer's probability of churning or expanding, with SHAP-based feature explanations.

**Duration:** 2.5 weeks

### Task 9.1: Feature Engineering Pipeline

**What:** Build a feature engineering pipeline that computes per-customer features (MRR trend, tenure, plan tier, activity signals) from subscription and movement data, suitable for training churn/expansion models.

**Design:**

```python
# backend/app/services/ml/feature_builder.py
from dataclasses import dataclass
import pandas as pd

@dataclass
class CustomerFeatures:
    customer_id: str
    # MRR features
    current_mrr_cents: int
    mrr_trend_30d: float         # % change in last 30 days
    mrr_trend_90d: float
    # Tenure features
    tenure_days: int
    days_until_renewal: int | None
    # Activity features (placeholder until product usage integration)
    subscription_count: int
    plan_tier: str               # "basic", "pro", "enterprise"
    billing_interval: str        # "month", "year"
    # Historical features
    prior_expansions: int        # count of expansion movements
    prior_contractions: int
    time_since_last_change_days: int
    # Segment features
    country: str | None
    segment: str | None

class FeatureBuilder:
    """Computes ML features for each customer from subscription and movement data."""

    async def build_features(self, org_id: str) -> pd.DataFrame:
        """Returns a DataFrame with one row per active customer and computed features."""
        customers = await self._get_active_customers(org_id)
        movements = await self._get_movements(org_id, lookback_days=365)
        subscriptions = await self._get_subscriptions(org_id)

        features = []
        for customer in customers:
            cust_movements = movements[movements["customer_id"] == customer["id"]]
            cust_subs = subscriptions[subscriptions["customer_id"] == customer["id"]]

            features.append(CustomerFeatures(
                customer_id=customer["id"],
                current_mrr_cents=customer["current_mrr_cents"],
                mrr_trend_30d=self._compute_mrr_trend(cust_movements, days=30),
                mrr_trend_90d=self._compute_mrr_trend(cust_movements, days=90),
                tenure_days=self._compute_tenure(customer),
                days_until_renewal=self._compute_renewal_days(cust_subs),
                subscription_count=len(cust_subs[cust_subs["status"] == "active"]),
                plan_tier=self._infer_tier(cust_subs),
                billing_interval=self._primary_interval(cust_subs),
                prior_expansions=len(cust_movements[cust_movements["movement_type"] == "expansion"]),
                prior_contractions=len(cust_movements[cust_movements["movement_type"] == "contraction"]),
                time_since_last_change_days=self._days_since_last_change(cust_movements),
                country=customer["country"],
                segment=customer.get("attributes", {}).get("segment"),
            ))

        return pd.DataFrame([vars(f) for f in features])
```

**Testing:**
- Feature builder produces a DataFrame with correct number of rows (one per active customer)
- `mrr_trend_30d` for a customer who upgraded from $49 to $99 is approximately +102%
- `tenure_days` for a customer who signed up 180 days ago equals 180
- `prior_expansions` correctly counts the number of expansion movements
- Features have no NaN values in required columns (NaN only in nullable columns like `country`)

### Task 9.2: Churn & Expansion Model Training

**What:** Train a LightGBM model for churn prediction and a separate one for expansion prediction, using historical labeled data (customers who actually churned or expanded), with SHAP explanations.

**Design:**

```python
# backend/app/services/ml/churn_model.py
import lightgbm as lgb
import shap
from dataclasses import dataclass

@dataclass
class AccountScore:
    customer_id: str
    churn_probability: float
    expansion_probability: float
    health_grade: str           # A, B, C, D, F
    top_risk_factors: list[dict]     # [{"name": "mrr_trend_30d", "value": -0.15, "shap": -0.35}]
    top_expansion_signals: list[dict]
    model_version: str

class ChurnModel:
    """LightGBM-based churn probability model with SHAP explanations."""

    def train(self, features: pd.DataFrame, labels: pd.Series) -> None:
        """Train on historical data where labels indicate churn within 90 days."""
        self.model = lgb.LGBMClassifier(
            n_estimators=200,
            max_depth=6,
            learning_rate=0.05,
            min_child_samples=20,
            subsample=0.8,
            colsample_bytree=0.8,
            random_state=42,
        )
        self.model.fit(features, labels)
        self.explainer = shap.TreeExplainer(self.model)

    def predict_with_explanation(self, features: pd.DataFrame) -> list[dict]:
        """Returns churn probabilities with top SHAP feature attributions."""
        probabilities = self.model.predict_proba(features)[:, 1]
        shap_values = self.explainer.shap_values(features)[1]  # class 1 = churn

        results = []
        for i, row in features.iterrows():
            top_factors = self._top_shap_factors(
                feature_names=features.columns.tolist(),
                feature_values=row.values,
                shap_vals=shap_values[i],
                top_n=5,
            )
            results.append({
                "probability": float(probabilities[i]),
                "top_factors": top_factors,
            })
        return results

    def _top_shap_factors(self, feature_names, feature_values, shap_vals, top_n=5):
        factors = [
            {"name": name, "value": float(val), "shap": float(sv)}
            for name, val, sv in zip(feature_names, feature_values, shap_vals)
        ]
        factors.sort(key=lambda f: abs(f["shap"]), reverse=True)
        return factors[:top_n]
```

```sql
-- Migration: 006_account_scores.sql
CREATE TABLE account_scores (
    organization_id UUID NOT NULL,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    score_date      DATE NOT NULL,
    churn_probability   NUMERIC(5,4) NOT NULL,
    expansion_probability NUMERIC(5,4) NOT NULL,
    health_grade    CHAR(1) NOT NULL,
    details         JSONB NOT NULL DEFAULT '{}',
    PRIMARY KEY (organization_id, customer_id, score_date)
);

ALTER TABLE account_scores ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON account_scores
    USING (organization_id = current_setting('app.current_organization_id')::UUID);
```

**Testing:**
- Model trains on at least 200 customers with known churn/no-churn outcomes
- AUC-ROC > 0.70 on held-out test set (minimum viable model quality)
- SHAP explanations are non-empty for every scored customer
- Health grade assignment: A (churn_prob < 0.1), B (< 0.25), C (< 0.5), D (< 0.75), F (>= 0.75)
- Scores are stored in `account_scores` with correct `score_date`
- Model retraining Celery task runs weekly without errors

### Task 9.3: Health Score Dashboard

**What:** Build a customer health dashboard showing health grades, churn risk distribution, and per-customer SHAP explanations.

**Design:**

```tsx
// frontend/src/components/charts/HealthScoreCard.tsx
interface HealthScoreCardProps {
  customer: CustomerSummary;
  churnProbability: number;
  expansionProbability: number;
  healthGrade: "A" | "B" | "C" | "D" | "F";
  topRiskFactors: Array<{ name: string; value: number; shap: number }>;
}

export function HealthScoreCard({ customer, churnProbability, healthGrade, topRiskFactors }: HealthScoreCardProps) {
  // - Health grade badge (color-coded A-F)
  // - Churn probability gauge (0-100%)
  // - Expansion probability gauge
  // - Horizontal bar chart of top SHAP factors (red = risk, green = positive)
  ...
}
```

**Testing:**
- Health dashboard shows distribution of grades (e.g., "45 A, 30 B, 15 C, 8 D, 2 F")
- Clicking a customer row opens HealthScoreCard with correct SHAP factor bars
- SHAP factors are displayed as horizontal bars with feature name and human-readable value
- Sorting by "churn risk" (high to low) shows F-graded customers first
- Health scores refresh after weekly model retraining

### Definition of Done — Phase 9
- [ ] Feature engineering pipeline computes all features without errors for organizations with 100+ customers
- [ ] Churn model achieves AUC-ROC > 0.70 on test data
- [ ] Expansion model achieves AUC-ROC > 0.65 on test data
- [ ] Every scored customer has a health grade (A-F) and top 5 SHAP explanations
- [ ] Health dashboard displays score distribution and per-customer details
- [ ] Model retrains weekly via Celery beat task

---

## Phase 10: Forecasting Engine

**Goal:** Implement time-series revenue forecasting with Prophet and Monte Carlo simulation, producing predictions with confidence intervals and transparent assumptions.

**Duration:** 2 weeks

### Task 10.1: Prophet Baseline Forecast

**What:** Use Facebook Prophet to generate MRR and ARR forecasts from historical daily metric data, with 80% and 95% confidence intervals.

**Design:**

```python
# backend/app/services/ml/forecaster.py
from prophet import Prophet
from dataclasses import dataclass
import pandas as pd

@dataclass
class ForecastPoint:
    forecast_date: str
    predicted_value: float
    lower_bound_95: float
    upper_bound_95: float
    lower_bound_80: float
    upper_bound_80: float

class RevenueForecaster:
    """Generates revenue forecasts using Prophet with optional Monte Carlo simulation."""

    def prophet_forecast(
        self,
        historical: pd.DataFrame,      # columns: ds (date), y (metric value)
        periods: int = 90,              # days to forecast
    ) -> list[ForecastPoint]:
        model = Prophet(
            yearly_seasonality=True,
            weekly_seasonality=False,
            daily_seasonality=False,
            changepoint_prior_scale=0.05,
            interval_width=0.95,
        )
        model.fit(historical)

        future = model.make_future_dataframe(periods=periods)
        forecast = model.predict(future)

        # Extract only future predictions
        future_forecast = forecast[forecast["ds"] > historical["ds"].max()]

        results = []
        for _, row in future_forecast.iterrows():
            results.append(ForecastPoint(
                forecast_date=row["ds"].strftime("%Y-%m-%d"),
                predicted_value=row["yhat"],
                lower_bound_95=row["yhat_lower"],
                upper_bound_95=row["yhat_upper"],
                lower_bound_80=row["yhat_lower"] + (row["yhat"] - row["yhat_lower"]) * 0.25,
                upper_bound_80=row["yhat_upper"] - (row["yhat_upper"] - row["yhat"]) * 0.25,
            ))
        return results

    def monte_carlo_forecast(
        self,
        current_mrr: float,
        monthly_growth_rate: float,
        growth_std: float,
        churn_rate: float,
        churn_std: float,
        months: int = 12,
        simulations: int = 10000,
    ) -> list[ForecastPoint]:
        """Monte Carlo simulation with configurable assumptions."""
        import numpy as np

        all_paths = np.zeros((simulations, months))
        for sim in range(simulations):
            mrr = current_mrr
            for month in range(months):
                growth = np.random.normal(monthly_growth_rate, growth_std)
                churn = np.random.normal(churn_rate, churn_std)
                churn = max(churn, 0)  # churn cannot be negative
                mrr = mrr * (1 + growth - churn)
                all_paths[sim, month] = mrr

        results = []
        for month in range(months):
            values = all_paths[:, month]
            results.append(ForecastPoint(
                forecast_date=(date.today() + timedelta(days=30 * (month + 1))).strftime("%Y-%m-%d"),
                predicted_value=float(np.median(values)),
                lower_bound_95=float(np.percentile(values, 2.5)),
                upper_bound_95=float(np.percentile(values, 97.5)),
                lower_bound_80=float(np.percentile(values, 10)),
                upper_bound_80=float(np.percentile(values, 90)),
            ))
        return results
```

**Testing:**
- Prophet forecast on 365 days of trending-up MRR data produces an upward-sloping prediction
- Confidence intervals widen as forecast horizon extends (wider at month 6 than month 1)
- Monte Carlo with 5% growth rate and 2% churn produces net-positive MRR trajectory
- Monte Carlo with 1% growth and 5% churn produces declining MRR trajectory
- 95% confidence interval is wider than 80% interval at every point
- Forecast MAPE (mean absolute percentage error) < 15% on backtested data (train on 9 months, test on 3)

### Task 10.2: Forecast UI with Assumption Controls

**What:** Build a forecast visualization page with a confidence band chart and interactive sliders for Monte Carlo assumptions (growth rate, churn rate, expansion rate).

**Design:**

```tsx
// frontend/src/components/charts/ForecastChart.tsx
interface ForecastChartProps {
  historicalData: Array<{ date: string; value: number }>;
  forecastData: ForecastPoint[];
  metric: "mrr" | "arr" | "customers";
}

export function ForecastChart({ historicalData, forecastData, metric }: ForecastChartProps) {
  // - Solid line for historical data
  // - Dashed line for predicted values
  // - Light shaded band for 95% confidence interval
  // - Darker shaded band for 80% confidence interval
  // - Vertical dotted line marking "today" boundary
  // - Hover tooltip showing point estimate and interval bounds
  ...
}
```

**Testing:**
- Chart renders historical data as solid line and forecast as dashed line
- Confidence bands are visible with appropriate transparency (95% lighter than 80%)
- Adjusting growth rate slider from 3% to 8% visually steepens the forecast curve
- Adjusting churn rate slider from 2% to 5% visually flattens/reverses the forecast
- "Reset to defaults" button restores sliders to values computed from historical data
- Forecast regenerates within 3 seconds of slider change

### Definition of Done — Phase 10
- [ ] Prophet forecast runs on historical metric data and produces 90-day forecasts
- [ ] Monte Carlo simulation accepts user-configurable assumptions
- [ ] Confidence intervals widen appropriately with forecast horizon
- [ ] Forecast chart clearly separates historical from predicted data
- [ ] Backtested MAPE < 15% on at least 3 test organizations
- [ ] Forecast results are stored in `forecasts` table for historical comparison

---

## Phase 11: Multi-Billing-Source Support

**Goal:** Extend the ingestion layer to support Chargebee and Recurly alongside Stripe, with unified metrics across all sources.

**Duration:** 2 weeks

### Task 11.1: Chargebee Integration

**What:** Implement the BillingProvider interface for Chargebee, including credential validation, initial sync, and webhook processing.

**Design:**

```python
# backend/app/services/billing_sync/chargebee_sync.py
import chargebee

class ChargebeeSyncProvider(BillingProvider):
    def __init__(self, api_key: str, site_name: str):
        chargebee.configure(api_key, site_name)

    async def validate_credentials(self, credentials: dict) -> bool:
        try:
            chargebee.Subscription.list({"limit": 1})
            return True
        except chargebee.APIError:
            return False

    async def sync_customers(self, since: datetime | None = None) -> list[dict]:
        ...

    def _normalize_customer(self, cb_customer) -> dict:
        return {
            "external_id": cb_customer.id,
            "email": cb_customer.email,
            "name": f"{cb_customer.first_name or ''} {cb_customer.last_name or ''}".strip(),
            "company": cb_customer.company,
            "country": cb_customer.billing_address.country if cb_customer.billing_address else None,
            "status": "active" if cb_customer.deleted is not True else "churned",
            "provider_data": cb_customer.__dict__,
        }

    def _calculate_mrr(self, cb_subscription) -> int:
        """Normalize Chargebee subscription to monthly cents."""
        amount = cb_subscription.plan_amount or 0
        period = cb_subscription.billing_period
        period_unit = cb_subscription.billing_period_unit  # "month" or "year"
        if period_unit == "year":
            return amount // (12 * period)
        elif period_unit == "month":
            return amount // period
        return amount
```

**Testing:**
- Chargebee connection with valid API key and site name succeeds
- Initial sync populates customers, subscriptions, and invoices with correct external_ids
- MRR normalization: Chargebee annual plan $1200/yr = 10000 cents MRR
- Webhook processing handles `subscription_created`, `subscription_changed`, `subscription_cancelled`
- Multi-source metrics: Stripe + Chargebee MRR are summed in daily_metrics

### Task 11.2: Recurly Integration

**What:** Implement the BillingProvider interface for Recurly.

**Design:**

```python
# backend/app/services/billing_sync/recurly_sync.py
import recurly

class RecurlySyncProvider(BillingProvider):
    def __init__(self, api_key: str):
        self.client = recurly.Client(api_key)

    async def validate_credentials(self, credentials: dict) -> bool:
        try:
            self.client.list_accounts(limit=1).first()
            return True
        except recurly.errors.UnauthorizedError:
            return False

    # Same interface as StripeSyncProvider and ChargebeeSyncProvider
    ...
```

**Testing:**
- Recurly connection with valid API key succeeds
- Initial sync populates all entity types
- Unified dashboard shows data from all connected billing sources
- Disconnecting a billing source removes its data from metric calculations
- `billing_source_id` on all entities correctly traces data lineage

### Definition of Done — Phase 11
- [ ] Chargebee and Recurly integrations pass the same test suite as Stripe
- [ ] Organizations can connect multiple billing sources simultaneously
- [ ] Unified MRR sums correctly across all connected sources
- [ ] Each movement, customer, and subscription traces to its billing source
- [ ] Webhook processing works for all three providers

---

## Phase 12: Production Hardening & SaaS Launch

**Goal:** Production-ready deployment with performance optimization, security hardening, monitoring, documentation, and managed SaaS infrastructure.

**Duration:** 3 weeks

### Task 12.1: Performance Optimization

**What:** Optimize database queries, add caching, implement connection pooling, and ensure all dashboard pages load within 2 seconds under production load.

**Design:**

```python
# backend/app/middleware/cache.py
from fastapi import Request
import redis.asyncio as redis

class CacheMiddleware:
    """Redis-based response caching for expensive metric queries."""

    CACHE_ROUTES = {
        "/api/v1/metrics/overview": 300,          # 5 minutes
        "/api/v1/metrics/mrr/timeline": 300,
        "/api/v1/cohorts": 3600,                  # 1 hour
        "/api/v1/health-scores": 3600,
    }

    async def __call__(self, request: Request, call_next):
        cache_ttl = self._get_cache_ttl(request.url.path)
        if cache_ttl and request.method == "GET":
            cache_key = self._build_cache_key(request)
            cached = await self.redis.get(cache_key)
            if cached:
                return Response(content=cached, media_type="application/json")
        response = await call_next(request)
        if cache_ttl:
            await self.redis.setex(cache_key, cache_ttl, response.body)
        return response
```

**Testing:**
- Dashboard overview page loads in < 2 seconds with 10,000 customers and 2 years of history
- Metric timeline query for 365 days returns in < 500ms (cache miss) and < 50ms (cache hit)
- Load test: 50 concurrent users browsing dashboards produces < 3 second p95 latency
- Database connection pool handles 100 concurrent connections without exhaustion
- TimescaleDB compression reduces storage by > 80% for data older than 90 days

### Task 12.2: Security Hardening

**What:** Implement rate limiting, CSRF protection, credential encryption audit, security headers, and SOC 2-aligned logging.

**Design:**

```python
# Security checklist implemented as middleware and configuration
SECURITY_HEADERS = {
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
    "X-XSS-Protection": "1; mode=block",
    "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
    "Content-Security-Policy": "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'",
    "Referrer-Policy": "strict-origin-when-cross-origin",
}
```

```python
# Rate limiting
from slowapi import Limiter
limiter = Limiter(key_func=get_remote_address)

@router.post("/auth/login")
@limiter.limit("10/minute")
async def login(...):
    ...

@router.post("/webhooks/stripe/{billing_source_id}")
@limiter.limit("1000/minute")
async def stripe_webhook(...):
    ...
```

**Testing:**
- Login endpoint rate-limited to 10 requests/minute per IP; 11th request returns 429
- All API responses include security headers
- Encrypted credentials in `billing_sources.credentials` cannot be decrypted without application secret key
- OWASP ZAP scan finds no high or critical vulnerabilities
- Audit log captures all write operations with user ID, IP address, and timestamp

### Task 12.3: Monitoring, Logging & Deployment

**What:** Set up OpenTelemetry tracing, Prometheus metrics, structured logging, health checks, and production Kubernetes/Docker Compose deployment configurations.

**Design:**

```yaml
# k8s/deployment.yml (abbreviated)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rid-backend
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: backend
          image: rid-backend:latest
          resources:
            requests: { memory: "512Mi", cpu: "500m" }
            limits: { memory: "1Gi", cpu: "1000m" }
          livenessProbe:
            httpGet: { path: /api/v1/health, port: 8000 }
            initialDelaySeconds: 10
          readinessProbe:
            httpGet: { path: /api/v1/health/ready, port: 8000 }
```

**Testing:**
- Health endpoint returns database, Redis, and Celery worker status
- Prometheus `/metrics` endpoint exposes request count, latency histogram, and error rate
- Structured logs (JSON format) include correlation ID, organization ID, and user ID
- `docker compose -f docker-compose.prod.yml up` starts production configuration
- Kubernetes deployment rolls out with zero downtime (rolling update)
- Database migrations run as an init container before backend starts

### Task 12.4: Documentation & Open-Source Launch

**What:** Write comprehensive documentation including quickstart guide, API reference, self-hosting guide, and contributing guidelines.

**Design:**
- `README.md`: Project overview, quickstart (5 steps), feature list, screenshots
- `docs/self-hosting.md`: Docker Compose and Kubernetes deployment guides
- `docs/api-reference.md`: Auto-generated from FastAPI OpenAPI spec
- `docs/configuration.md`: All environment variables and settings
- `docs/contributing.md`: Development setup, code style, PR process
- `SECURITY.md`: Security policy and vulnerability reporting
- `LICENSE`: AGPLv3 (open-source core) with CLA for contributors

**Testing:**
- Quickstart guide works from a clean `git clone` to a running dashboard in < 10 minutes
- API reference matches actual endpoint behavior (generated from OpenAPI spec)
- Self-hosting guide tested on fresh Ubuntu 24.04 LTS VM
- All documentation links resolve (no broken links)

### Definition of Done — Phase 12
- [ ] All dashboard pages load in < 2 seconds under production load
- [ ] Load test passes: 50 concurrent users, < 3s p95 latency
- [ ] Security scan finds no high/critical vulnerabilities
- [ ] Monitoring stack (Prometheus + Grafana) shows backend metrics and alerts
- [ ] Production Docker Compose and Kubernetes configurations are tested
- [ ] Documentation is complete and quickstart works from clean checkout
- [ ] GitHub repository is public with README, LICENSE, and CONTRIBUTING.md
- [ ] First GitHub release tag (`v0.1.0`) is created

---

## Summary

| Phase | Duration | Key Deliverable |
|-------|----------|-----------------|
| 1. Foundation | 2 weeks | Bootable project with auth, multi-tenancy, CI |
| 2. Billing Ingestion | 2.5 weeks | Stripe connection, sync, and webhook processing |
| 3. MRR Engine | 2.5 weeks | MRR movements, daily snapshots, metrics API |
| 4. Dashboard UI | 3 weeks | Metric tiles, trend charts, waterfall, customer views |
| 5. Alerting & Exports | 1.5 weeks | Threshold alerts (Slack/email), CSV/PNG export |
| 6. Cohort Analysis | 2 weeks | Cohort retention engine and heatmap UI |
| 7. AI Anomaly Detection | 2.5 weeks | Statistical detection + Claude-powered explanations |
| 8. NL Query Interface | 2 weeks | "Ask your data" with NL-to-SQL and auto-visualization |
| 9. Churn & Expansion ML | 2.5 weeks | LightGBM scoring with SHAP explanations |
| 10. Forecasting Engine | 2 weeks | Prophet + Monte Carlo with confidence intervals |
| 11. Multi-Billing Sources | 2 weeks | Chargebee and Recurly integrations |
| 12. Production Hardening | 3 weeks | Performance, security, monitoring, documentation |
| **Total** | **~28 weeks** | **Full-featured open-source revenue intelligence platform** |
