<div align="center">

# Pivota — AI Data Navigator & Security Engine

### *Find where your data lives. Securely.*

An enterprise-oriented, multi-tenant AI metadata navigation platform that connects to heterogeneous SQL and NoSQL databases, extracts structural schemas and relationships into a centralized catalog, indexes metadata with `pgvector`, and powers a LangGraph AI Data Analyst Copilot — secured behind an isolated Two-Factor Authentication (2FA) microservice and a policy-based Identity & Access Management (IAM) engine.

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8.2-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-SQLAlchemy%202.0-4169E1?logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![LangGraph](https://img.shields.io/badge/LangGraph-0.2+-1C3C3C)](https://langchain-ai.github.io/langgraph/)
[![Tests](https://img.shields.io/badge/Pytest-74%20test%20cases-0A9EDC?logo=pytest&logoColor=white)](#-testing--verification)

[Architecture](#-system-architecture) · [Features](#-key-features-deep-dive) · [AI Pipeline](#-ask-pivota-ai--langgraph-pipeline) · [ERD](#-database-schema--erd) · [API Reference](#-complete-api-reference) · [Security](#-security-architecture--defense-in-depth) · [Setup](#-getting-started--local-development-setup) · [Known Issues](#-known-issues-limitations--technical-notes)

</div>

> **Repository Snapshot Note:** This README documents the complete current state of the Pivota workspace across all five sub-projects (`backend`, `frontend`, `auth-service`, `auth-frontend`, and `presentation`). A small set of advanced additions — including the **Groq** and **OpenRouter** LLM providers, the **13-tool Analyst Agent** module, the **`InsightBadges`** and **`VisualizationBlock`** chat components, multi-host MongoDB URI parsing, and the new marketing **`LandingPage`** — are present locally in the working tree and marked with **(Local WIP)** where applicable until those feature files are committed alongside their respective branches.

---

## Table of Contents

1. [What Is Pivota?](#-what-is-pivota)
2. [System Architecture](#-system-architecture)
3. [Key Features Deep Dive](#-key-features-deep-dive)
   - [Isolated 2FA Microservice](#31-isolated-two-factor-authentication-2fa)
   - [IAM & Policy Management](#32-iam--policy-based-access-management)
   - [Connection Wizard & URI Security](#33-connection-wizard--uri-protocol-security)
   - [Multi-Provider Connectors & Discovery](#34-multi-provider-connectors--metadata-discovery)
   - [Interactive Data Map](#35-interactive-data-map-radial-graph-explorer)
   - [Catalog, Search & Query Workbench](#36-metadata-catalog-search--query-workbench)
   - [Ask Pivota AI Copilot](#37-ask-pivota-ai--langgraph-copilot--analyst-agent)
   - [Dashboard, Settings & Governance UI](#38-dashboard-settings--governance-ui)
   - [Interactive Presentation Deck](#39-interactive-presentation-deck-presentation)
   - [Design System](#310-design-system-codex)
4. [Ask Pivota AI — LangGraph Pipeline](#-ask-pivota-ai--langgraph-pipeline)
   - [Pipeline Graph](#41-14-node-langgraph-execution-flow)
   - [Analyst Agent Tools](#42-analyst-agent-tool-suite-13-tools)
   - [LLM, Embedding & Vector Providers](#43-llm-embedding--vector-store-providers)
   - [SSE Streaming Events](#44-sse-streaming-event-reference)
   - [State Schema](#45-pivotachatstate-reference)
5. [Database Schema & ERD](#-database-schema--erd)
6. [Complete API Reference](#-complete-api-reference)
   - [Pivota Backend API (`/api/v1`)](#61-pivota-backend-api-localhost8000)
   - [Auth Pivota Service API (`/api`)](#62-auth-pivota-service-api-localhost8001)
   - [Quick `curl` Recipes](#63-quick-curl-recipes)
7. [Frontend Routes & Feature Matrix](#-frontend-routes--feature-matrix)
8. [Security Architecture & Defense-in-Depth](#-security-architecture--defense-in-depth)
9. [Technology Stack](#-technology-stack)
10. [Repository Directory Structure](#-repository-directory-structure)
11. [Getting Started & Local Development Setup](#-getting-started--local-development-setup)
12. [Environment Variables Reference](#-environment-variables-reference)
13. [Testing & Verification](#-testing--verification)
14. [Troubleshooting Guide](#-troubleshooting-guide)
15. [Known Issues, Limitations & Technical Notes](#-known-issues-limitations--technical-notes)
16. [Roadmap](#-roadmap)
17. [Documentation Index](#-documentation-index)
18. [Contributing, License & Acknowledgments](#-contributing-license--acknowledgments)

---

## 🎯 What Is Pivota?

Modern organizations scatter data across PostgreSQL clusters, MySQL replicas, SQL Server instances, MongoDB Atlas deployments, and Supabase projects. Answering simple questions — *"Where does customer revenue live?"*, *"Which collections reference `user_id`?"*, or *"Break down top categories by total sales"* — requires jumping between database clients, outdated wiki pages, and tribal knowledge.

**Pivota** solves this with a unified, multi-tenant workspace built around five pillars:

| Pillar | What Pivota Delivers |
| :--- | :--- |
| **Metadata-First Discovery** | Connects to external SQL & NoSQL systems and extracts databases, schemas, tables/views/collections, columns, primary/foreign keys, indexes, RLS policies, extensions, triggers, and inferred MongoDB relationships **without importing business records during sync**. |
| **Semantic Schema RAG** | Converts catalog structures into vector documents, embeds them via Ollama (`nomic-embed-text`) or HuggingFace (`sentence-transformers`), and stores them in PostgreSQL `pgvector` for organization-isolated retrieval. |
| **AI Data Analyst Copilot** | A **14-node LangGraph** workflow classifies intent, retrieves schema context and `JOIN` relationships, generates read-only SQL/MongoDB queries, runs 4-layer safety validation, self-repairs failing queries, detects KPIs/insights, and outputs chart-ready Recharts visualizations via SSE streaming. |
| **Isolated 2FA & IAM Security** | Admin accounts are strictly gated behind a **separate Two-Factor Authentication microservice** (`auth-service` + `auth-frontend`) combining Gmail OTP verification with rotating 30-second HMAC-SHA256 TOTP codes. Delegated employees authenticate via a password-only IAM flow governed by granular JSON policies. |
| **Visual Navigation** | Combines an executive dashboard, an interactive **radial Data Map**, a hierarchical **Metadata Catalog**, instant search, and an **11-slide interactive presentation deck** with a clickable ERD. |

> **Metadata Sync vs. On-Demand Query Execution:** During schema synchronization and discovery, Pivota **never imports or persists source business records** (MongoDB inference only inspects structural shapes and types from sampled documents without saving field values). However, when an authenticated user explicitly opens the **Catalog Records Preview**, runs a statement in the **Catalog Query Tool**, or asks a `DATA_QUERY` question in **Ask Pivota AI**, the backend executes that query live against the connected database on demand. (By contrast, [`presentation/`](presentation/README.md) describes the stricter "Zero-Data Read" design vision.)

---

## 🏗 System Architecture

### Multi-Service Monorepo Topology

Pivota splits its runtime into **five distinct applications** sharing one PostgreSQL application database (`pivota` with `pgvector`) to isolate security domains and responsibilities:

```mermaid
flowchart LR
    subgraph Users["Browser Clients"]
        AdminUser["Admin / IAM User"]
        AuthUser["Admin 2FA Portal"]
        DeckUser["Viewer / Stakeholder"]
    end

    subgraph Frontends["Frontend Web Apps (Vite + React 19 + TS)"]
        FE["Pivota Frontend<br/>localhost:3000"]
        AFE["Auth Pivota Portal<br/>localhost:3001"]
        PRES["Presentation Deck<br/>localhost:3002"]
    end

    subgraph Backends["Backend Microservices (FastAPI + SQLAlchemy 2.0)"]
        BE["Pivota Backend API<br/>localhost:8000"]
        AS["Auth Pivota Service<br/>localhost:8001"]
    end

    subgraph Storage["Application Storage"]
        PG["PostgreSQL App DB<br/>pivota (16 core + otp_records)"]
        VEC["pgvector Extension<br/>schema_embeddings"]
    end

    subgraph External["External Targets & AI Providers"]
        DBS["Target Databases<br/>PostgreSQL · MySQL · SQL Server<br/>MongoDB · Supabase"]
        LLM["LLM & Embedding Providers<br/>Ollama · Groq · OpenRouter<br/>HuggingFace SentenceTransformers"]
        SMTP["Gmail SMTP<br/>STARTTLS:587 / SSL:465"]
    end

    AdminUser --> FE
    AuthUser --> AFE
    DeckUser --> PRES

    FE -->|"REST + SSE<br/>/api/v1/*"| BE
    AFE -->|"REST<br/>/api/auth/* · /api/totp/*"| AS

    BE --> PG
    BE --> VEC
    AS --> PG

    BE -->|"Connectors & Queries"| DBS
    BE -->|"Generate & Embed"| LLM
    BE -->|"IAM Invites"| SMTP
    AS -->|"Email OTP"| SMTP
```

### Service & Port Matrix

| Sub-Project | Path | Stack | Default Port | Vite Proxy / Base URL | Role |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Pivota Backend** | [`backend/`](backend/) | FastAPI, SQLAlchemy 2.0, LangGraph, `pgvector` | **`8000`**\* | `/api/v1` (Swagger: `/docs`) | Core API, connectors, catalog, IAM, secrets, AI Copilot |
| **Pivota Frontend** | [`frontend/`](frontend/) | React 19, TypeScript, Vite 8, Tailwind v4, Zustand, TanStack Query | **`3000`** | Proxies `/api` → `http://localhost:8000` | Primary app shell, Data Map, Catalog, Ask AI, Settings |
| **Auth Pivota Service** | [`auth-service/`](auth-service/) | FastAPI, SQLAlchemy 2.0, bcrypt, HMAC-SHA256 TOTP | **`8001`** | `/api/auth`, `/api/totp` | Isolated 2FA microservice (Email OTP + 30s TOTP) |
| **Auth Pivota Frontend** | [`auth-frontend/`](auth-frontend/) | React 19, TypeScript, Vite 8, Axios | **`3001`** | Proxies `/api` → `http://localhost:8001` | Dedicated authenticator portal with SVG countdown ring |
| **Presentation Deck** | [`presentation/`](presentation/) | React 19, TypeScript, Vite 8 | **`3002`** | Static / no proxy | 11-slide interactive project deck & Classic ERD |

> \* **Port Note (`8000` vs. `8080`):** [`frontend/vite.config.ts`](frontend/vite.config.ts), [`frontend/src/services/api/apiClient.ts`](frontend/src/services/api/apiClient.ts), [`frontend/src/features/ask-ai/hooks/useStreamingResponse.ts`](frontend/src/features/ask-ai/hooks/useStreamingResponse.ts), and [`backend/README.md`](backend/README.md) all target **`http://localhost:8000`**. The previous root README listed `--port 8080`; use **`8000`** so the frontend connects out of the box without editing `.env`.

### Backend Layered Architecture

```mermaid
flowchart TD
    API["API Layer — app/api/v1/<br/>auth · data_sources · catalog · dashboard · ai"]
    DEP["Dependencies & Guards<br/>get_current_active_user · check_permission · ai_authorization"]
    SVC["Service Layer — app/services/<br/>auth · data_source · dashboard · audit · secret_manager"]
    AI["AI & RAG Layer — app/ai/<br/>LangGraph · analyst tools · schema RAG · query validator/executor · prompt security"]
    CORE["Core & Crypto — app/core/<br/>security (bcrypt, JWT, Fernet) · authorization · uri_parser · exceptions"]
    CONN["Connectors & Adapters — app/connectors/ & app/adapters/<br/>PostgreSQL · MySQL · SQL Server · MongoDB · Supabase"]
    DB["Persistence — app/models/ & app/db/<br/>SQLAlchemy 2.0 ORM · PostgreSQL + pgvector"]

    API --> DEP
    DEP --> SVC
    DEP --> AI
    SVC --> CORE
    SVC --> CONN
    SVC --> DB
    AI --> CORE
    AI --> CONN
    AI --> DB
```

### Frontend Feature-Based Architecture

```text
frontend/src/
├── App.tsx                         # QueryClientProvider, BrowserRouter, ProtectedRoute
├── components/layout/              # AppShell, permission-filtered Sidebar, TopBar
├── services/api/apiClient.ts       # Axios + Bearer injection + 401 refresh interceptor
├── stores/authStore.ts             # Zustand auth session store
└── features/
    ├── landing/                    # Static marketing landing page (Local WIP)
    ├── auth/                       # Admin Login/Signup/2FA + IAM Login/Password Reset
    ├── dashboard/                  # KPIs, health overview, recent activity
    ├── data-sources/               # List + 6-step Add Data Source Wizard
    ├── data-map/                   # Radial graph canvas, custom nodes/edges, inspector
    ├── catalog/                    # Tree explorer, metadata tabs, records preview, query tool
    ├── search/                     # Debounced catalog search + type filters
    ├── ask-ai/                     # Streaming LangGraph chat, SQL blocks, tables, KPIs, charts
    ├── alerts/                     # Placeholder ("Coming Soon")
    ├── audit-logs/                 # Placeholder ("Coming Soon")
    └── settings/                   # My Profile + IAM Access Management console
```

### Implemented vs. Design-Doc Architecture

The [`documentation/`](documentation/) directory holds the original long-term blueprint documents. Here is how the **actual implementation** compares:

| Area | Design Docs (`documentation/`) | Current Codebase Implementation |
| :--- | :--- | :--- |
| **Vector Store** | Qdrant or `pgvector` | **`pgvector`** inside Pivota's PostgreSQL DB (`schema_embeddings`) |
| **Background Jobs** | Redis + Celery / RQ / Arq | **FastAPI `BackgroundTasks`** (`sync_data_source_background`) |
| **Database Migrations** | Alembic | **`Base.metadata.create_all()`** + startup `ALTER TABLE` auto-migration in `main.py` (`alembic` is installed as a dependency) |
| **LLM / AI Layer** | Generic LLM provider + hybrid search | **LangGraph 14-node pipeline** with Ollama, Groq **(Local WIP)**, and OpenRouter **(Local WIP)** + `pgvector` cosine RAG |
| **Database Providers** | PostgreSQL, MySQL, SQL Server, Oracle | **PostgreSQL, MySQL, SQL Server, MongoDB, Supabase** (no Oracle connector) |
| **Authentication** | JWT / OAuth-compatible | **Custom JWT (HS256)** + **isolated 2FA microservice** (Email OTP + HMAC-SHA256 TOTP) + **IAM policies** |
| **Graph Visualization** | React Flow / Cytoscape | **Custom radial layout engine** (`radialLayout.ts`) + custom node/edge components |
| **Styling** | Tailwind CSS | **Tailwind CSS v4** (`@tailwindcss/vite`) + custom CSS tokens (`Codex` design system) |
| **Containerization** | Docker / `docker-compose.yml` | Not yet added (run locally via Python venv + Vite dev servers) |

---

## ✨ Key Features Deep Dive

### 3.1 Isolated Two-Factor Authentication (2FA)

Admin accounts are strictly gated behind a standalone 2FA ecosystem (`auth-service` on `:8001` + `auth-frontend` on `:3001`) that shares only the `users` table (plus its own `otp_records` table) in PostgreSQL:

```mermaid
sequenceDiagram
    actor Admin
    participant FE as Pivota Frontend (:3000)
    participant BE as Pivota Backend (:8000)
    participant AFE as Auth Portal (:3001)
    participant AS as Auth Service (:8001)
    participant Mail as Gmail SMTP
    participant DB as PostgreSQL (pivota)

    Admin->>FE: Sign up or Log in (email + password)
    FE->>BE: POST /api/v1/auth/login (or /signup)
    BE->>DB: Reset users.is_2fa_verified = FALSE
    BE-->>FE: JWT access_token + refresh_token
    FE-->>Admin: Redirect to /verify-2fa (all other APIs return 401)

    Admin->>AFE: Open http://localhost:3001 & log in
    AFE->>AS: POST /api/auth/login
    AS->>DB: Verify bcrypt hash (shared users table)
    AS-->>AFE: auth_service JWT (is_email_verified = false)

    AFE->>AS: POST /api/auth/send-otp
    AS->>DB: Invalidate old OTPs & store 6-digit code (300s TTL)
    AS->>Mail: Send OTP (STARTTLS:587 with SSL:465 fallback)
    Admin->>AFE: Enter 6-digit email OTP
    AFE->>AS: POST /api/auth/verify-otp
    AS->>DB: Mark OTP as is_used = TRUE
    AS-->>AFE: Verified

    loop Every 30 seconds
        AFE->>AS: GET /api/totp/current-code (Bearer JWT)
        AS-->>AFE: HMAC-SHA256 6-digit TOTP + remaining_seconds
    end

    Admin->>FE: Enter 6-digit TOTP code on /verify-2fa
    FE->>BE: POST /api/v1/auth/verify-2fa
    BE->>BE: Verify HMAC-SHA256(TOTP_SECRET_KEY, user.id:step) +/- 1 step
    BE->>DB: Set users.is_2fa_verified = TRUE + audit 2FA_VERIFIED
    BE-->>FE: 200 OK -> Redirect to /dashboard
```

- **Custom HMAC-SHA256 TOTP:** Both `backend` and `auth-service` compute 6-digit dynamic-truncated tokens from `HMAC-SHA256(TOTP_SECRET_KEY, "{user_id}:{floor(time/30)}")`, validating across a ±1 step window (90 s tolerance) with constant-time `hmac.compare_digest`. *(Note: does **not** use PyTOTP/RFC 6238 SHA-1.)*
- **SVG Countdown Wheel:** [`auth-frontend/src/pages/HomePage.tsx`](auth-frontend/src/pages/HomePage.tsx) displays a live animated 6-digit code with a circular SVG countdown ring (green >10 s, amber >5 s, red ≤5 s), copy button, and auto-refresh.
- **Session-Hardened Admin Logout & Re-Login:** On every admin `login` and `logout`, `users.is_2fa_verified` is reset to `False`. `get_current_active_user` blocks unverified admins with `401 "2FA verification required"` on every route except `/auth/verify-2fa`, `/auth/logout`, and `/auth/me`.
- **SMTP Resilience with Dev Fallback:** Emails try `STARTTLS` on `SMTP_HOST:SMTP_PORT` (`smtp.gmail.com:587`) and automatically fall back to `SMTP_SSL` (`smtp.gmail.com:465`). If `SMTP_EMAIL`/`SMTP_APP_PASSWORD` are unset, codes are printed to stdout (`[DEV MODE]`).

### 3.2 IAM & Policy-Based Access Management

Admins can delegate scoped access to employees/contractors without sharing admin credentials or requiring 2FA:

```mermaid
stateDiagram-v2
    [*] --> INVITED: Admin creates IAM user<br/>(EMP-XXXX + 12-char temp password)
    INVITED --> FIRST_LOGIN: Employee logs in at /iam/login<br/>(returns 10-min iam_temp_reset JWT)
    FIRST_LOGIN --> ACTIVE: Employee completes mandatory reset<br/>at /iam/change-password
    ACTIVE --> ACTIVE: Subsequent logins issue<br/>iam_access + refresh JWTs (bypasses 2FA)
    INVITED --> INVITED: Admin resends details<br/>(regenerates temp password & emails invite)
```

Every newly registered organization automatically receives **4 default IAM policies** ([`auth_service.py`](backend/app/services/auth_service.py)):

| Permission Key | `Viewer` | `Data Analyst` | `Data Engineer` | `Admin` | What It Controls |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `view_catalog` | ✅ | ✅ | ✅ | ✅ | List data sources, databases, schemas, objects, and search |
| `view_tables` | ✅ | ✅ | ✅ | ✅ | View object columns, indexes, and relationships |
| `view_data_map` | ✅ | ✅ | ✅ | ✅ | Access relationships API and Data Map navigation |
| `run_select_queries` | ❌ | ✅ | ✅ | ✅ | Preview table records and access Ask Pivota AI endpoints |
| `create_connections` | ❌ | ❌ | ✅ | ✅ | Create, update, test, connect, disconnect, and discover data sources |
| `delete_data_sources` | ❌ | ❌ | ❌ | ✅ | Soft-delete data sources and purge secrets |
| `manage_iam_users` | ❌ | ❌ | ❌ | ✅ | List, create, invite/resend, and delete IAM users |
| `modify_policies` | ❌ | ❌ | ❌ | ✅ | List/manage organization IAM policies |

- **Automated Email Invites:** Calling `POST /api/v1/auth/iam/users/{user_id}/send-details` regenerates a 12-character temporary password, resets status to `INVITED`, and delivers an HTML onboarding email containing the `EMP-*` ID, email, temporary password, and login link (`http://localhost:3000/iam/login`).
- **Dynamic Sidebar Filtering:** [`Sidebar.tsx`](frontend/src/components/layout/Sidebar.tsx) automatically hides restricted navigation links (`Data Map`, `Catalog`, `Search`, `Ask Pivota AI`, `Data Sources`) based on `user.permissions`. *(Backend enforces permissions on endpoints; see [Known Issues](#-known-issues-limitations--technical-notes) for noted gaps.)*

### 3.3 Connection Wizard & URI Protocol Security

[`AddDataSourceWizard.tsx`](frontend/src/features/data-sources/components/AddDataSourceWizard.tsx) guides admins through a **6-step workflow**:

1. **Provider** — Choose `PostgreSQL`, `MySQL`, `SQL Server`, `MongoDB`, or `Supabase`
2. **Connection** — Paste a full connection URI **or** enter host, port, database, and provider options
3. **Credentials** — Username, password (encrypted via Fernet into the `secrets` table), auth method
4. **Security** — TLS/SSL options, certificates, network mode
5. **Test Connection** — Live step-by-step diagnostic probe (`POST /api/v1/data-sources/test-connection`)
6. **Review & Register** — Persists connection, encrypts credentials, runs initial test, and triggers background metadata discovery

**Strict URI Protocol Allowlist** ([`backend/app/core/uri_parser.py`](backend/app/core/uri_parser.py)):
- **Allowed base schemes** (supports SQLAlchemy driver composites like `postgresql+psycopg2://`, `mysql+pymysql://`): `postgresql`, `postgres`, `mysql`, `mongodb`, `mongodb+srv`, `mssql`, `sqlserver`
- **Explicitly tested & rejected:** `file://`, `ftp://`, `gopher://`, `http://`, `https://`, `sqlite://`, `oracle://`, `http+postgres://`, and empty/schemeless URIs
- **Multi-host & IPv6 support (Local WIP):** Parses comma-separated replica set URIs (recording `provider_config["replica_set_hosts"]`), bracketed IPv6 `[host]:port` hosts, URL-encoded credentials, Atlas detection (`mongodb+srv` or `mongodb.net`), and MongoDB query parameters (`replicaSet`, `authSource`, `tls`/`ssl`, `connectTimeoutMS`, `serverSelectionTimeoutMS`, `tlsAllowInvalidCertificates`, `directConnection`).

### 3.4 Multi-Provider Connectors & Metadata Discovery

Pivota features **5 native connectors** (`app/connectors/`) plus **3 legacy adapters** (`app/adapters/`):

| Provider | Category | Diagnostic Steps | Key Metadata Extracted | Special Capabilities |
| :--- | :---: | :---: | :--- | :--- |
| **PostgreSQL** | SQL | **7** (`configuration` → `dns` → `network` → `tls` → `authentication` → `database_access` → `metadata_access`) | Non-template DBs (owner, encoding), user schemas, tables/views (`pg_stat_user_tables` est. rows, comments), columns (`native_type`, descriptions), composite PKs, composite FKs (`pg_constraint` + update/delete actions), composite indexes (`pg_index`) | Full SQL, schemas, transactions, native FK relationships |
| **MySQL** | SQL | **7** (`configuration` → `dns` → `network` → `tls` → `authentication` → `database_access` → `metadata_access`) | Databases (excl. `information_schema`, `mysql`, `performance_schema`, `sys`), synthetic `default` schema, tables/views, columns (`column_type`), composite PKs, composite FKs (`referential_constraints`), composite indexes (`statistics`) | Classifies MySQL error codes `1045`, `1049`, `2003`, `2006`, `2013`, SSL/TLS |
| **SQL Server** | SQL | **7** (`configuration` → `driver` → `network` → `encryption` → `authentication` → `database_access` → `metadata_access`) | User DBs (excl. `master`, `model`, `msdb`, `tempdb`), user schemas (excl. built-in/`db_*`), tables/views (`sys.objects`, `sys.partitions`, `MS_Description`), columns (`nvarchar`/`nchar` `/2`, `-1`→`max`), composite PKs, FKs, non-PK indexes | Auto-detects/falls back `pyodbc` ODBC drivers; SQL Server or Integrated auth; classifies `18456`, `4060`, `HYT00`, `08S01`, `229` |
| **Supabase** | Managed PG | **8** (adds `host_validation` SSRF check before `dns`) | Project ref → `db.{ref}.supabase.co` (pooler port `6543` / direct `5432`), `pg_policies` & RLS flags (`relrowsecurity`, `relforcerowsecurity`), extensions, triggers, functions, `vector(N)` dimensions | SSRF blocklist (private/loopback/link-local/metadata IPs), enforced `ssl_mode="require"`. *(See [Known Issues](#-known-issues-limitations--technical-notes) for extractor signature bugs.)* |
| **MongoDB** | NoSQL | **8** (`configuration` → `driver` → `dns` SRV → `network` → `tls` → `authentication` → `server_selection` → `metadata_access`) | Topology/replica set/sharded info, DBs (excl. `admin`, `config`, `local`), collections/views (capped, timeseries, est. docs), compound/unique/sparse/TTL/partial/hidden indexes, **inferred schema & relationships** | Atlas auto-detection, SRV DNS lookup via `dnspython`, SSRF network protection, non-fatal `metadata_access` step |

#### MongoDB Schema & Relationship Inference Engine

Because MongoDB collections are schema-less, Pivota includes dedicated structural inference modules under [`backend/app/connectors/mongodb/`](backend/app/connectors/mongodb/):

- **`schema_inferencer.py`**: Uses `$sample` aggregation (fallback: `find().limit()`) with `sample_size=500`, `max_depth=5`, skipping documents > 10 MB, inspecting up to 10 array elements per field, and capping at 2,000 distinct fields. Tracks nested dot-notation (`address.city`) and array element paths (`items[].sku`), calculating `occurrence_rate`, `nullable`, and `confidence` (`occurrence_rate × (1.0 if single non-null type else 0.5)`). **Raw values are never stored.**
- **`relationship_inferencer.py`**: Detects probable references using `^(.+)_id$` naming patterns (excluding `_id` and `depth > 2`, minimum confidence `0.5`):
  - `+0.35` if field matches `*_id`
  - `+0.35` if matching target collection exists (exact, `+s`, `+es`, or singular `-s`, excluding self)
  - `+0.20` for `IDENTIFIER` (`ObjectId`) or `+0.05` for `STRING`
  - `+0.10` if `occurrence_rate > 0.7`
  - Emits sorted `INFERRED_REFERENCE` edges targeting `_id`.
- **`type_mapper.py`**: Maps BSON types to canonical types (`STRING`, `INTEGER`, `NUMBER`, `BOOLEAN`, `DATETIME`, `IDENTIFIER`, `BINARY`, `OBJECT`, `ARRAY`, `NULL`, `REFERENCE`, `SPECIAL`, `UNKNOWN`, and `MIXED` when multiple non-null types coexist) plus native BSON labels (`string`, `int32`, `int64`, `double`, `decimal128`, `bool`, `date`, `timestamp`, `objectId`, `binData`, `object`, `array`, `null`, `regex`, `javascript`, `dbPointer`, `minKey`, `maxKey`).

> **Adapters Note:** `app/adapters/capabilities.json` defines capability profiles for all **5** providers, while `app/adapters/registry.py` registers **3** legacy adapters (`postgresql`, `mysql`, `mongodb`). Runtime discovery and testing use the native `app/connectors/manager.py` registry for all 5 providers.

### 3.5 Interactive Data Map (Radial Graph Explorer)

Located at [`frontend/src/features/data-map/`](frontend/src/features/data-map/):
- Renders an interactive **5-tier radial graph** computed by [`radialLayout.ts`](frontend/src/features/data-map/layout/radialLayout.ts): `RootNode` → `ProviderNode` → `DatabaseNode` → `SchemaNode` → `TableNode`
- **Lazy child loading** backed by `fetchedCache` in `useDataMap.ts` so large estates stay fast
- Displays foreign-key and inferred **relationship edges** (`Edges.tsx`)
- Features pan/zoom viewport controls (`DataMapToolbar`), legend (`DataMapLegend`), debounced search, right-click `ContextMenu` (including trigger `Discover` / sync), and a slide-out `InspectorPanel`

### 3.6 Metadata Catalog, Search & Query Workbench

- **Catalog Explorer (`/catalog`)**: Hierarchical left tree (`Database → Schema → Table/View/Collection`) with URL deep-linking (`?objectId=`, `?queryToolDbId=`, `?queryToolDbName=`, `?sql=`).
- **Detail Tabs**: `Records` (paginated live preview, 1–100 rows), `Columns` (data type, native type, PK/FK, nullability, defaults), `Indexes`, `Relationships` (inbound + outbound FKs), and `Query Results`.
- **Split Query Workbench**: Run dialect-appropriate SQL (`postgresql`, `mysql`, `sqlserver`) or MongoDB JSON / `db.<coll>.find(...)` queries against the selected database. *(See [Known Issues](#-known-issues-limitations--technical-notes) regarding permissions and mock fallbacks.)*
- **Global Search (`/search`)**: Debounced (400 ms) case-insensitive search across databases (limit 10), tables/views (limit 20), and columns (limit 20) with category tabs (`All`, `Database`, `Table`, `View`, `Column`) and quick suggestion pills. Clicking any result jumps directly to `/catalog?objectId=...`.

### 3.7 Ask Pivota AI — LangGraph Copilot & Analyst Agent

Located at [`frontend/src/features/ask-ai/`](frontend/src/features/ask-ai/) and [`backend/app/ai/`](backend/app/ai/):
- **Context-Pinned Conversations**: Users select a synced Data Source, Database, and optional Schema before chatting. Conversations persist in PostgreSQL (`conversations`, `conversation_messages`) and auto-generate titles from the first prompt.
- **One-Click Schema Indexing**: `POST /api/v1/ai/index/{data_source_id}` builds structured schema documents and embeds them into `pgvector` collection `schema_{data_source_id}` (also triggered automatically after background sync).
- **Rich Message Rendering**: Streams Markdown (`react-markdown` + `remark-gfm`), syntax-highlighted SQL/Mongo blocks (`SQLBlock.tsx` with copy & "Open in Query Tool" button), interactive `ResultTable.tsx`, KPI & insight callouts (`InsightBadges.tsx` — **Local WIP**), and expandable Recharts visualizations (`VisualizationBlock.tsx` supporting `bar`, `line`, `area`, and `pie` — **Local WIP**).
- **Provider Health Banner**: Automatically inspects active LLM, embedding provider, and `schema_embeddings` table availability via `GET /api/v1/ai/health`.

### 3.8 Dashboard, Settings & Governance UI

- **Dashboard (`/dashboard`)**: Displays org-level totals (data sources, databases, tables, columns), connection overview cards with quick actions, system health panel, and the 10 most recent audit log events.
- **Settings (`/settings`)**: Houses **My Profile** and the **IAM Access Management** console (hidden from IAM users without `manage_iam_users`), enabling admins to create users, pick policies, send/resend Gmail invites, inspect status badges (`INVITED`, `FIRST_LOGIN`, `PASSWORD_CHANGE_REQUIRED`, `ACTIVE`), and delete IAM accounts.
- **Alerts (`/alerts`) & Audit Logs (`/audit-logs`)**: Navigation routes are wired inside the app shell; both pages currently display **"Coming Soon"** placeholders (audit events are already recorded in the backend `audit_logs` table and surfaced on the Dashboard's Recent Activity panel).

### 3.9 Interactive Presentation Deck (`presentation/`)

A standalone 11-slide React presentation running on `http://localhost:3002` with horizontal `translate3d` transitions, inline SVG icon sprite sheets, progress bar, jump-to-slide selector, and keyboard navigation (`ArrowLeft`, `ArrowRight`, `Space`):

1. Cover Page · 2. Problem Statement · 3. Proposed Solution · 4. Interactive 5-Step System Workflow · 5. Interactive Tech Stack Explorer · 6. Features Completed · 7. Advanced Features Showcase · 8. **Interactive Classic ERD (`ClassicERD.tsx` — 12 clickable entities)** · 9. Security Optimization · 10. Limitations & Mitigations · 11. Future Roadmap

### 3.10 Design System (`Codex`)

Documented in [`frontend/codex/DESIGN.md`](frontend/codex/DESIGN.md) and applied across [`frontend/src/index.css`](frontend/src/index.css):
- **Aesthetic**: Minimal, high-contrast black-and-white (`Codex`) canvas where black carries structure and typography drives hierarchy, paired with pill-shaped (`9999px`) controls, flat zero-shadow surfaces, and subtle Gemini-inspired gradient/pulse animations inside `ask-ai`.
- **Tokens**: Primary `#000000`, Secondary/Surface `#FFFFFF`, Text `#111827`, Success `#16A34A`, Warning `#D97706`, Danger `#DC2626`.
- **Typography**: `Open Sans` (UI copy & headings) + `JetBrains Mono` (technical identifiers, labels, SQL).
- **Landing Page (Local WIP)**: [`LandingPage.tsx`](frontend/src/features/landing/LandingPage.tsx) introduces Pivota at `/` with custom branding (`pivota_AI_logo.png`), workflow overview, security highlights, and entry links to `/login` and `/signup`.

---

## 🧠 Ask Pivota AI — LangGraph Pipeline

### 4.1 14-Node LangGraph Execution Flow

Implemented in [`backend/app/ai/langgraph/graph.py`](backend/app/ai/langgraph/graph.py), [`nodes.py`](backend/app/ai/langgraph/nodes.py), and [`state.py`](backend/app/ai/langgraph/state.py):

```mermaid
flowchart TD
    START(("START")) --> LC["1. load_conversation<br/>Load last 10 msgs & max_retries=2"]
    LC --> RC["2. resolve_context<br/>Verify org/user & data source access"]
    RC --> RS["3. retrieve_schema<br/>pgvector top_k=5 + FK relationships"]
    RS --> UR["4. understand_request<br/>Classify intent & requires_database"]

    UR -->|"error"| FR["14. final_response"]
    UR -->|"requires_database = false"| CR["13. conversational_response<br/>GENERAL / METADATA / SQL_EXPLANATION"]
    CR --> FR

    UR -->|"requires_database = true"| GS["5. generate_sql<br/>SQL or MongoDB query (temp=0.1)"]
    GS --> VS["6. validate_sql<br/>4-layer read-only safety check"]
    VS --> PC["7. permission_check<br/>Enforce run_select_queries"]
    PC --> EQ["8. execute_query<br/>Run read query + mask PII + injection check"]

    EQ -->|"error"| FR
    EQ -->|"query_error & retry_count < max_retries"| RQ["9. repair_query<br/>LLM self-repair (temp=0.0)"]
    RQ --> VS
    EQ -->|"query_error & retries exhausted"| FR

    EQ -->|"success"| AR["10. analyze_result<br/>Interpret first 15 rows (temp=0.2)"]
    AR --> DI["11. detect_insights<br/>KPI + insights (LLM w/ rule fallback)"]
    DI --> RV["12. recommend_visualization<br/>kpi / line / bar / pie / table (cap 30 pts)"]
    RV --> FR
    FR --> END(("END"))
```

**Intent Categories Classified by `understand_request`:**
`GENERAL_CONVERSATION` · `DATABASE_METADATA` · `DATA_QUERY` · `SQL_GENERATION` · `SQL_EXPLANATION` · `AMBIGUOUS` (on classifier error, gracefully falls back to `DATA_QUERY` with `requires_database=True`).

### 4.2 Analyst Agent Tool Suite (13 Tools — Local WIP)

Located in [`backend/app/ai/analyst/tools.py`](backend/app/ai/analyst/tools.py) with dedicated prompts in [`analyst_prompts.py`](backend/app/ai/prompts/analyst_prompts.py):

| # | Tool Function | Purpose |
| :---: | :--- | :--- |
| 1 | `get_data_context` | Verifies non-deleted org-scoped `DataSource`; returns provider, DB name, and available tables |
| 2 | `search_schema` | Performs `pgvector` semantic similarity search (`top_k=5`) |
| 3 | `get_table_schema` | Fetches columns/PKs/FKs/types and formats them for LLM context |
| 4 | `find_relationships` | Resolves `RelationshipMetadata` rows into explicit `JOIN` hints (`format_relationships_for_prompt`) |
| 5 | `generate_query` | Generates MongoDB JSON query (`MONGO_GENERATION_PROMPT`) or SQL (`ANALYST_SQL_GENERATION_PROMPT`), stripping markdown fences |
| 6 | `validate_query` | Dispatches to `validate_mongo_query` or `validate_sql_query` |
| 7 | `check_permission` | Loads `User`/`IAMUser`, invokes `verify_ai_access` + `verify_data_source_access` |
| 8 | `execute_query` | Runs read-only query (`max_rows=AI_MAX_ROWS`), checks rows for prompt injection, masks sensitive columns |
| 9 | `repair_query` | Rewrites failing SQL/Mongo query from DB error feedback (`temp=0.0`) |
| 10 | `analyze_result` | Builds concise analyst summary over the first 15 rows (`temp=0.2`) |
| 11 | `detect_insights` | Extracts `summary_kpi` and insight bullets (`temp=0.0`) with deterministic rule-based fallback (top performer + share of total) |
| 12 | `recommend_visualization` | Fast-paths single-row ≤2-col results to `kpi`; otherwise LLM or rule fallback (`line` for date+num, `pie` for cat+num ≤6 rows, `bar` for >6 rows, else `table`) |
| 13 | `generate_visualization` | Packages up to **30 data points**, coerces numeric strings to `int`/`float`, and stringifies non-scalars for Recharts |

### 4.3 LLM, Embedding & Vector Store Providers

| Layer | Provider Key | Class & File | Default Model / Transport | Health Check |
| :--- | :--- | :--- | :--- | :--- |
| **LLM** | `ollama` *(default)* | `OllamaLLMProvider` ([`ollama_provider.py`](backend/app/ai/providers/llm/ollama_provider.py)) | `llama3.2:3b` via `langchain_ollama.ChatOllama` (`OLLAMA_BASE_URL`) | `GET /api/tags` (5 s) + model prefix match |
| **LLM** | `groq` *(Local WIP)* | `GroqLLMProvider` ([`groq_provider.py`](backend/app/ai/providers/llm/groq_provider.py)) | Shared `LLM_MODEL` (e.g., `openai/gpt-oss-120b`, `openai/gpt-oss-20b`) via OpenAI-compatible `httpx` (`GROQ_BASE_URL`) | `GET /models` (10 s) with Bearer key |
| **LLM** | `openrouter` *(Local WIP)* | `OpenRouterLLMProvider` ([`openrouter_provider.py`](backend/app/ai/providers/llm/openrouter_provider.py)) | Shared `LLM_MODEL` via OpenAI-compatible `httpx` (`OPENROUTER_BASE_URL`) + JSON fence stripping | `GET /auth/key` (10 s) with Bearer key |
| **Embeddings** | `ollama` *(default)* | `OllamaEmbeddingProvider` ([`ollama_embeddings.py`](backend/app/ai/providers/embeddings/ollama_embeddings.py)) | `nomic-embed-text` (`768` dims) via `langchain_ollama.OllamaEmbeddings` | Probes embedding service |
| **Embeddings** | *any other value* | `HuggingFaceEmbeddingProvider` ([`huggingface_provider.py`](backend/app/ai/providers/embeddings/huggingface_provider.py)) | Local `sentence_transformers.SentenceTransformer(EMBEDDING_MODEL)`, normalized vectors | Loads local model |
| **Vector Store** | `pgvector` | `PgVectorStore` ([`pgvector_store.py`](backend/app/ai/providers/vector_store/pgvector_store.py)) | Table `schema_embeddings`, cosine similarity (`1 - (embedding <=> ...)`), IVFFlat index (`lists=100`, created when ≥100 rows) | `SELECT 1 FROM schema_embeddings LIMIT 1` |

> **Provider Selection:** `get_llm_provider()` routes to `groq`, `openrouter`, or `ollama` based on `LLM_PROVIDER` (no automatic runtime failover between providers). `PgVectorStore` automatically runs `CREATE EXTENSION IF NOT EXISTS vector;` and recreates `schema_embeddings` if `EMBEDDING_DIMENSIONS` changes.

### 4.4 SSE Streaming Event Reference

`POST /api/v1/ai/chat` streams Server-Sent Events (`text/event-stream`):

| Event `type` | Emitted By | Key Payload Fields |
| :--- | :--- | :--- |
| `message_start` | `chat_service.py` | — |
| `tool_completed` | Multiple nodes | `tool`, plus tool-specific counts (`tables_count`, `relevant_tables`, `relationships_count`, `row_count`, `chart_type`, `attempt`, `status`) |
| `schema_retrieved` / `schema_failed` | `retrieve_schema` | `tables` or `error` |
| `intent_classified` | `understand_request` | `intent`, `requires_database` |
| `sql_generated` | `generate_sql`, `repair_query` | `sql`, `query_type` (`SQL_QUERY` \| `MONGO_QUERY`) |
| `validation_failed` / `query_validated` | `validate_sql` | `message` (on failure) |
| `permission_checked` | `permission_check` | — |
| `query_started` / `query_failed` | `execute_query` | `error` (on failure) |
| `query_completed` | `execute_query` | `row_count`, `columns`, `rows`, `execution_time_ms` |
| `query_repair_attempt` | `repair_query` | `attempt`, `error` |
| `result_interpreted` | `analyze_result` | — |
| `insights_detected` | `detect_insights` | `summary_kpi`, `insights` |
| `visualization_ready` | `recommend_visualization` | `visualization` (`chart_type`, `data`, labels/keys) |
| `conversational_completed` | `conversational_response` | — |
| `text_delta` | `chat_service.py` | `content` (streamed in 3-word chunks) |
| `error` | `final_response`, `chat_service.py` | `message` |
| `message_complete` | `final_response`, `chat_service.py` | `message_id` (on wrapper completion event) |

<details>
<summary><b>4.5 <code>PivotaChatState</code> Field Reference (Click to expand)</b></summary>

| Group | Fields |
| :--- | :--- |
| **Context IDs** | `conversation_id`, `user_id`, `organization_id`, `data_source_id` |
| **DB Scope** | `provider`, `database`, `schema` |
| **Input & History** | `user_message`, `conversation_history` |
| **Schema & Graph** | `retrieved_schema`, `available_tables`, `relevant_tables`, `table_schemas`, `relationships`, `relationships_context` |
| **Intent** | `intent`, `requires_database`, `requires_sql`, `intent_confidence` |
| **Query & Validation** | `generated_query`, `query_type`, `validated_query`, `validation_error` |
| **Execution & Repair** | `query_result`, `query_error`, `last_error`, `retry_count`, `max_retries` |
| **Analysis & Viz** | `analysis`, `insights`, `visualization` |
| **Output & Telemetry** | `final_response`, `stream_events`, `tool_steps`, `error` |

</details>

---

## 🗄 Database Schema & ERD

The shared PostgreSQL database (`pivota`) holds **18 tables**: **16 SQLAlchemy ORM tables** in `backend/app/models/`, **`otp_records`** in `auth-service/app/models.py`, and **`schema_embeddings`** managed directly by `PgVectorStore`. All ORM primary keys are UUID strings (`VARCHAR(36)`), timestamps are timezone-aware UTC, and catalog/conversation foreign keys cascade on delete.

```mermaid
erDiagram
    organizations ||--o{ users : "has"
    organizations ||--o{ iam_policies : "defines"
    organizations ||--o{ iam_users : "contains"
    organizations ||--o{ data_sources : "owns"
    organizations ||--o{ audit_logs : "records"
    organizations ||--o{ conversations : "scopes"

    iam_policies ||--o{ iam_users : "grants"
    users ||--o{ iam_users : "created_by"
    users ||--o{ otp_records : "verifies"

    data_sources ||--o{ metadata_snapshots : "logs"
    data_sources ||--o{ database_metadata : "contains"
    data_sources ||--o{ relationship_metadata : "tracks"
    data_sources ||--o{ conversations : "grounds"

    database_metadata ||--o{ schema_metadata : "contains"
    schema_metadata ||--o{ object_metadata : "contains"
    object_metadata ||--o{ column_metadata : "has"
    object_metadata ||--o{ index_metadata : "has"
    object_metadata ||--o{ relationship_metadata : "from_object"
    object_metadata ||--o{ relationship_metadata : "to_object"

    conversations ||--o{ conversation_messages : "contains"

    organizations {
        string id PK
        string name
        string slug UK
    }
    users {
        string id PK
        string organization_id FK
        string email UK
        string role
        boolean is_2fa_verified
    }
    otp_records {
        string id PK
        string user_id FK
        string otp_code
        boolean is_used
        datetime expires_at
    }
    iam_policies {
        string id PK
        string organization_id FK
        string name
        json permissions
    }
    iam_users {
        string id PK
        string organization_id FK
        string policy_id FK
        string created_by_id FK
        string iam_id UK
        string status
    }
    secrets {
        string id PK
        text encrypted_value
    }
    data_sources {
        string id PK
        string organization_id FK
        string provider
        string host
        int port
        boolean tls
        string secret_reference
        string health_status
    }
    metadata_snapshots {
        string id PK
        string data_source_id FK
        string status
        int duration_ms
        int objects_count
    }
    database_metadata {
        string id PK
        string data_source_id FK
        string name
        string owner
    }
    schema_metadata {
        string id PK
        string database_id FK
        string name
        json provider_metadata
    }
    object_metadata {
        string id PK
        string schema_id FK
        string name
        string type
        int row_count_estimate
    }
    column_metadata {
        string id PK
        string object_id FK
        string name
        string data_type
        boolean is_primary_key
        boolean is_foreign_key
    }
    index_metadata {
        string id PK
        string object_id FK
        string name
        json columns
        boolean unique
    }
    relationship_metadata {
        string id PK
        string from_object_id FK
        string to_object_id FK
        string constraint_name
        json from_columns
        json to_columns
    }
    conversations {
        string id PK
        string user_id
        string user_type
        string data_source_id FK
        string database_name
        string title
    }
    conversation_messages {
        string id PK
        string conversation_id FK
        string role
        string message_type
        json metadata_json
    }
    audit_logs {
        string id PK
        string organization_id FK
        string user_id
        string action
        string resource_type
        datetime timestamp
    }
    schema_embeddings {
        string id PK
        string collection
        text content
        vector embedding
        jsonb metadata
    }
```

<details>
<summary><b>Complete Table-by-Table Column Reference (18 Tables — Click to expand)</b></summary>

#### Identity, Auth & IAM
| Table | Key Columns & Constraints |
| :--- | :--- |
| `organizations` | `id` (PK), `name`, `slug` (UNIQUE, idx), `created_at`, `updated_at` |
| `users` | `id` (PK), `email` (UNIQUE, idx), `full_name`, `hashed_password`, `is_active` (`True`), `is_2fa_verified` (`False`), `role` (`"admin"`), `organization_id` (FK→`organizations.id`, idx), `created_at`, `updated_at` |
| `iam_policies` | `id` (PK), `name`, `description`, `permissions` (JSON), `organization_id` (FK, idx), `created_at`, `updated_at` |
| `iam_users` | `id` (PK), `iam_id` (UNIQUE, idx, e.g. `EMP-1042`), `email` (idx), `full_name`, `hashed_password`, `is_active` (`True`), `status` (`"INVITED"`), `organization_id` (FK, idx), `policy_id` (FK→`iam_policies.id`, idx), `created_by_id` (FK→`users.id`, idx), `created_at`, `updated_at` |
| `otp_records` *(auth-service)* | `id` (PK), `user_id` (FK→`users.id`, idx), `email`, `otp_code` (String(6)), `is_used` (`False`), `expires_at`, `created_at` |

#### Data Sources, Secrets & Audit
| Table | Key Columns & Constraints |
| :--- | :--- |
| `data_sources` | `id` (PK), `name`, `description`, `provider` (idx), `environment` (`"development"`), `host`, `port`, `connection_mode` (`"direct"`), `network_mode` (`"public"`), `provider_config` (JSON), `auth_method` (`"password"`), `tls` (`False`), `secret_reference` (`"secret:<uuid>"`), `access_policy` (JSON), `health_status` (`"unknown"`), `health_last_check`, `health_last_error`, `metadata_normalized` (JSON), `databases_count`, `tables_count`, `columns_count`, `last_sync_at`, `status` (`"active"` \| `"deleted"`), `organization_id` (FK, idx), `created_by`, `created_at`, `updated_at` |
| `secrets` | `id` (PK), `encrypted_value` (Text — Fernet ciphertext) |
| `audit_logs` | `id` (PK), `action` (idx), `resource_type`, `resource_id`, `details` (Text JSON), `ip_address` (String(45)), `user_id` (idx, no FK), `organization_id` (FK, idx), `timestamp` (idx) |

#### Metadata Catalog (`ondelete="CASCADE"`)
| Table | Key Columns & Constraints |
| :--- | :--- |
| `metadata_snapshots` | `id` (PK), `data_source_id` (FK, idx), `organization_id` (FK, idx), `status`, `error_message`, `started_at`, `completed_at`, `databases_count`, `schemas_count`, `objects_count`, `columns_count`, `relationships_count`, `duration_ms`, `provider`, `function_count`, `trigger_count`, `extension_count` |
| `database_metadata` | `id` (PK), `data_source_id` (FK, idx), `organization_id` (FK, idx), `name` (idx), `owner`, `encoding`, `created_at` |
| `schema_metadata` | `id` (PK), `database_id` (FK, idx), `data_source_id` (FK, idx), `organization_id` (FK, idx), `name` (idx), `owner`, `created_at`, `provider_metadata` (JSON) |
| `object_metadata` | `id` (PK), `schema_id` (FK, idx), `data_source_id` (FK, idx), `organization_id` (FK, idx), `name` (idx), `type` (`TABLE`\|`VIEW`), `description`, `row_count_estimate`, `created_at`, `provider_metadata` (JSON) |
| `column_metadata` | `id` (PK), `object_id` (FK, idx), `data_source_id` (FK, idx), `organization_id` (FK, idx), `name` (idx), `ordinal_position`, `data_type`, `native_type`, `nullable`, `default_value`, `character_maximum_length`, `numeric_precision`, `numeric_scale`, `is_primary_key`, `is_foreign_key`, `description` |
| `index_metadata` | `id` (PK), `object_id` (FK, idx), `data_source_id` (FK, idx), `organization_id` (FK, idx), `name` (idx), `columns` (JSON), `unique`, `primary`, `type` |
| `relationship_metadata` | `id` (PK), `data_source_id` (FK, idx), `organization_id` (FK, idx), `constraint_name`, `from_object_id` (FK, idx), `from_columns` (JSON), `to_object_id` (FK, idx), `to_columns` (JSON), `update_action`, `delete_action` |

#### AI Conversations & Vectors
| Table | Key Columns & Constraints |
| :--- | :--- |
| `conversations` | `id` (PK), `user_id` (idx, no FK), `user_type` (`"admin"` \| `"iam"`), `data_source_id` (FK, idx), `provider`, `database_name`, `schema_name`, `title`, `organization_id` (FK, idx), `created_at`, `updated_at` |
| `conversation_messages` | `id` (PK), `conversation_id` (FK, idx), `role`, `content`, `message_type` (`"text"` \| `"sql"` \| `"error"`), `metadata_json` (JSON), `created_at` |
| `schema_embeddings` *(raw DDL / `pgvector`)* | `id` (VARCHAR(255) PK — `{ds_id}:{db}:{schema}:{table}`), `collection` (idx — `schema_{ds_id}`), `content` (TEXT), `embedding` (`vector(EMBEDDING_DIMENSIONS)`), `metadata` (JSONB), `created_at` (TIMESTAMPTZ) |

</details>

---

## 📡 Complete API Reference

Interactive OpenAPI docs are served automatically at **`http://localhost:8000/docs`** (Pivota Backend) and **`http://localhost:8001/docs`** (Auth Pivota Service), with ReDoc at `/redoc`.

### 6.1 Pivota Backend API (`localhost:8000`)

#### System
| Method | Endpoint | Auth / Perm | Response | Notes |
| :---: | :--- | :--- | :--- | :--- |
| `GET` | `/health` | Public | `{ status, app, version }` | Service health probe |

#### Authentication & IAM (`/api/v1/auth`)
| Method | Endpoint | Auth / Permission | Request / Response | Behavior |
| :---: | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/signup` | Public | `SignupRequest` → `SignupPendingResponse` | Creates org, admin (`is_2fa_verified=False`), 4 default IAM policies; returns tokens + `auth_url` |
| `POST` | `/api/v1/auth/login` | Public | `LoginRequest` → `TokenResponse` | Verifies bcrypt password; resets admin `is_2fa_verified=False`; audits `LOGIN` |
| `POST` | `/api/v1/auth/refresh` | Public | `RefreshRequest` → `TokenResponse` | Validates `refresh` JWT for `User` or `IAMUser`; reissues access + refresh pair |
| `POST` | `/api/v1/auth/verify-2fa` | Bearer JWT | `Verify2FARequest` (`code`: 6 digits) → `MessageResponse` | Verifies HMAC-SHA256 TOTP (±1 step); sets `is_2fa_verified=True`; audits `2FA_VERIFIED` |
| `GET` | `/api/v1/auth/me` | Bearer JWT | `UserResponse` | Returns unified profile with org name & IAM permissions (if IAM) |
| `POST` | `/api/v1/auth/logout` | Bearer JWT | `MessageResponse` | Resets admin `is_2fa_verified=False`; audits `LOGOUT` |
| `GET` | `/api/v1/auth/iam/policies` | JWT + `modify_policies` | `List[IAMPolicyResponse]` | Lists org IAM policies |
| `GET` | `/api/v1/auth/iam/users` | JWT + `manage_iam_users` | `List[IAMUserResponse]` | Lists org IAM users with policy names |
| `POST` | `/api/v1/auth/iam/users` | JWT + `manage_iam_users` | `IAMUserCreateRequest` → `IAMUserResponse` | Creates `EMP-*` ID + 12-char temp password (`INVITED`); audits `IAM_USER_CREATED` |
| `POST` | `/api/v1/auth/iam/users/{user_id}/send-details` | JWT + `manage_iam_users` | `MessageResponse` | Regenerates temp password, emails credentials via SMTP; audits `IAM_DETAILS_SENT` |
| `DELETE` | `/api/v1/auth/iam/users/{user_id}` | JWT + `manage_iam_users` | `MessageResponse` | Hard-deletes org IAM user; audits `IAM_USER_DELETED` |
| `POST` | `/api/v1/auth/iam/login` | Public | `IAMLoginRequest` (`email`, `iam_id`, `password`) → `IAMLoginResponse` | Returns 10-min `iam_temp_reset` token if first login, else `iam_access` + `refresh` (bypasses 2FA) |
| `POST` | `/api/v1/auth/iam/reset-password` | `iam_temp_reset` JWT | `IAMResetPasswordRequest` → `TokenResponse` | Activates IAM user (`ACTIVE`), issues `iam_access` + `refresh`; audits `IAM_PASSWORD_CHANGED` |

#### Data Sources (`/api/v1/data-sources`)
| Method | Endpoint | Auth / Permission | Status | Behavior |
| :---: | :--- | :--- | :---: | :--- |
| `GET` | `/api/v1/data-sources` | JWT + `view_catalog` | `200` | Lists non-deleted org data sources with provider capabilities |
| `POST` | `/api/v1/data-sources` | JWT + `create_connections` | `201` | Parses URI if given, encrypts password, tests connection, queues background discovery if healthy |
| `GET` | `/api/v1/data-sources/{source_id}` | JWT + `view_catalog` | `200` | Retrieves single non-deleted org data source |
| `PUT` | `/api/v1/data-sources/{source_id}` | JWT + `create_connections` | `200` | Updates source/URI/secret and retests connection |
| `DELETE` | `/api/v1/data-sources/{source_id}` | JWT + `delete_data_sources` | `204` | Soft-deletes (`status="deleted"`) and deletes encrypted secret |
| `POST` | `/api/v1/data-sources/{source_id}/test` | JWT + `create_connections` | `200` | Runs 7–8 step connector diagnostics; syncs stats on success |
| `POST` | `/api/v1/data-sources/test-connection` | JWT + `create_connections` | `200` | Tests unsaved connection config / URI without persisting |
| `POST` | `/api/v1/data-sources/{source_id}/discover` | JWT + `create_connections` | `200` | Marks `syncing` and queues `sync_data_source_background` (+ `pgvector` indexing) |
| `POST` | `/api/v1/data-sources/{source_id}/connect` | JWT + `create_connections` | `200` | Tests & transitions status to `healthy`/`error`; queues discovery if healthy |
| `POST` | `/api/v1/data-sources/{source_id}/disconnect` | JWT + `create_connections` | `200` | Marks source `disconnected` |

#### Metadata Catalog (`/api/v1/catalog`) & Dashboard (`/api/v1/dashboard`)
| Method | Endpoint | Auth / Permission | Behavior |
| :---: | :--- | :--- | :--- |
| `GET` | `/api/v1/catalog/databases` | JWT + `view_catalog` | Lists all synced databases for non-deleted org data sources |
| `GET` | `/api/v1/catalog/schemas?database_id=` | JWT + `view_catalog` | Lists schemas (optional `database_id` filter) |
| `GET` | `/api/v1/catalog/objects?database_id=&schema_id=` | JWT + `view_catalog` | Lists tables/views/collections (`schema_id` takes precedence) |
| `GET` | `/api/v1/catalog/objects/{object_id}` | JWT + `view_tables` | Full object details: ordered columns, indexes, inbound & outbound relationships |
| `GET` | `/api/v1/catalog/relationships` | JWT + `view_data_map` | Lists all org FK & inferred relationships |
| `GET` | `/api/v1/catalog/search?q=` | JWT + `view_catalog` | Case-insensitive `ilike` search across databases (10), objects (20), columns (20) |
| `GET` | `/api/v1/catalog/objects/{object_id}/records?limit=&offset=` | JWT + `run_select_queries` | Paginated live preview (1–100 rows); falls back to mock rows on error |
| `POST` | `/api/v1/catalog/databases/{database_id}/query` | JWT *(no perm guard — see Known Issues)* | Executes raw SQL or MongoDB query; falls back to mock rows on error |
| `GET` | `/api/v1/dashboard` | JWT | Returns `{ stats, recent_activity, data_source_health }` |

#### Ask Pivota AI (`/api/v1/ai`)
| Method | Endpoint | Auth / Permission | Behavior |
| :---: | :--- | :--- | :--- |
| `POST` | `/api/v1/ai/conversations` | JWT + `run_select_queries` | Creates conversation scoped to `(data_source_id, database, schema_name?)` |
| `GET` | `/api/v1/ai/conversations` | JWT + `run_select_queries` | Lists user's org conversations with counts and last message |
| `GET` | `/api/v1/ai/conversations/{conversation_id}` | JWT + `run_select_queries` | Gets single conversation owned by user |
| `DELETE` | `/api/v1/ai/conversations/{conversation_id}` | JWT + `run_select_queries` | Deletes conversation and cascaded messages |
| `GET` | `/api/v1/ai/conversations/{conversation_id}/messages` | JWT + `run_select_queries` | Lists persisted messages sorted chronologically |
| `POST` | `/api/v1/ai/chat` | JWT *(route lacks `verify_ai_access`; enforced inside graph node)* | Streams SSE events from the 14-node LangGraph pipeline |
| `GET` | `/api/v1/ai/context` | JWT + `run_select_queries` | Lists org data sources with DBs and schemas for context picker |
| `GET` | `/api/v1/ai/health` | Public | Probes LLM, embedding provider, and `schema_embeddings` (`ready` \| `degraded` \| `unavailable`) |
| `POST` | `/api/v1/ai/index/{data_source_id}` | JWT + `run_select_queries` + DS access | Indexes/re-indexes catalog schema documents into `pgvector` |

### 6.2 Auth Pivota Service API (`localhost:8001`)

| Method | Endpoint | Auth | Request / Response | Behavior |
| :---: | :--- | :--- | :--- | :--- |
| `GET` | `/health` | Public | `{ status, app, version }` | Service health probe |
| `POST` | `/api/auth/login` | Public | `LoginRequest` → `AuthTokenResponse` | Verifies email + bcrypt against shared `users`; forces email OTP |
| `POST` | `/api/auth/send-otp` | Public | `{ email }` → `MessageResponse` | Invalidates previous OTPs, stores 6-digit code (300 s TTL), emails via SMTP |
| `POST` | `/api/auth/verify-otp` | Public | `{ email, otp_code }` → `MessageResponse` | Marks latest unused non-expired OTP as used (`400` if invalid/expired) |
| `GET` | `/api/totp/current-code` | Bearer `auth_service` JWT | `TOTPCodeResponse` (`code`, `remaining_seconds`, `total_seconds: 30`) | Computes current HMAC-SHA256 6-digit TOTP |
| `POST` | `/api/totp/verify` | Public | `{ user_id, totp_code }` → `TOTPVerifyResponse` | Verifies TOTP (±1 step) and updates `users.is_2fa_verified = True` |

### 6.3 Quick `curl` Recipes

```bash
# 1. Health checks
curl http://localhost:8000/health
curl http://localhost:8001/health
curl http://localhost:8000/api/v1/ai/health

# 2. Admin login (returns access_token; admin must still verify 2FA)
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"YourPassword123!"}'

# 3. Verify 6-digit TOTP from Auth Pivota (http://localhost:3001)
curl -X POST http://localhost:8000/api/v1/auth/verify-2fa \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"code":"123456"}'

# 4. Search catalog metadata
curl "http://localhost:8000/api/v1/catalog/search?q=orders" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"

# 5. Trigger schema vector indexing for a data source
curl -X POST http://localhost:8000/api/v1/ai/index/<DATA_SOURCE_ID> \
  -H "Authorization: Bearer <ACCESS_TOKEN>"

# 6. Stream Ask Pivota AI response (SSE)
curl -N -X POST http://localhost:8000/api/v1/ai/chat \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"conversation_id":"<CONV_ID>","message":"Show the top 5 tables by row count"}'
```

---

## 🖥 Frontend Routes & Feature Matrix

### Pivota Frontend (`localhost:3000`)

| Route | Component | Guard | Sidebar IAM Permission | Status |
| :--- | :--- | :--- | :--- | :--- |
| `/` | `LandingPage` | Public | — | 🟡 **Local WIP** (static marketing page) |
| `/login` | `LoginPage` | Public | — | ✅ Wired to `/api/v1/auth/login` |
| `/signup` | `SignupPage` | Public | — | ✅ Wired to `/api/v1/auth/signup` |
| `/verify-2fa` | `Verify2FAPage` | Public | — | ✅ Wired to `/api/v1/auth/verify-2fa` |
| `/iam/login` | `IAMLoginPage` | Public | — | ✅ Wired to `/api/v1/auth/iam/login` |
| `/iam/change-password` | `IAMChangePasswordPage` | Public (`sessionStorage` temp token) | — | ✅ Wired to `/api/v1/auth/iam/reset-password` |
| `/dashboard` | `DashboardPage` | `ProtectedRoute` + 2FA | Always visible | ✅ Wired (`GET /dashboard`, `/data-sources`) |
| `/data-sources` | `DataSourcesPage` | `ProtectedRoute` + 2FA | `create_connections` \| `delete_data_sources` | ✅ Wired (6-step wizard, CRUD, test) |
| `/data-map` | `DataMapPage` | `ProtectedRoute` + 2FA | `view_data_map` | ✅ Wired (radial graph, lazy load, discover) |
| `/catalog` | `CatalogPage` | `ProtectedRoute` + 2FA | `view_catalog` | ✅ Wired (tree, metadata, records, query tool) |
| `/search` | `SearchPage` | `ProtectedRoute` + 2FA | `view_catalog` | ✅ Wired (debounced search + filters) |
| `/ask-pivota-ai` | `AskAIPage` | `ProtectedRoute` + 2FA | `run_select_queries` | ✅ Wired (SSE + Local WIP Insights/Charts) |
| `/alerts` | `AlertsPage` | `ProtectedRoute` + 2FA | Always visible | 🚧 **Coming Soon** placeholder |
| `/audit-logs` | `AuditLogsPage` | `ProtectedRoute` + 2FA | Always visible | 🚧 **Coming Soon** placeholder |
| `/settings` | `SettingsPage` | `ProtectedRoute` + 2FA | Always visible (IAM tab checks `manage_iam_users`) | ✅ Wired (Profile + IAM console) |

### Auth Pivota Portal (`localhost:3001`)

| Route | Page | Purpose |
| :--- | :--- | :--- |
| `/login` | `LoginPage` | Email + password login against `auth-service` (`sessionStorage` token) |
| `/verify-email` | `VerifyEmailPage` | Sends 6-digit OTP, 6-box paste/auto-advance input, resend button |
| `/home` | `HomePage` | Live 30 s HMAC-SHA256 TOTP code, SVG circular countdown wheel, Copy, Sign Out |

---

## 🛡 Security Architecture & Defense-in-Depth

```mermaid
flowchart TD
    L1["1. Transport & CORS<br/>Explicit origin allowlist + TLS to external DBs"]
    L2["2. Auth & Isolated 2FA<br/>bcrypt + HS256 JWT + Email OTP + 30s HMAC-SHA256 TOTP"]
    L3["3. Multi-Tenant Isolation<br/>organization_id enforced on ORM queries & vector filters"]
    L4["4. IAM Policy Engine<br/>8 granular JSON permissions + temp-password reset flow"]
    L5["5. Encrypted Secrets<br/>Fernet symmetric encryption via SecretManager"]
    L6["6. URI Allowlist & SSRF Guard<br/>Block file/http/ftp/sqlite/oracle + private/metadata IPs"]
    L7["7. AI Query & Prompt Guard<br/>4-layer SQL/Mongo validator + PII masking + prompt injection checks"]
    L8["8. Audit Trail<br/>Immutable audit_logs for auth, IAM, data sources & AI requests"]

    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7 --> L8
```

| Layer | Implementation Details |
| :--- | :--- |
| **Token Separation** | Distinct JWT `type` claims: `access` (30 min, admin), `iam_access` (30 min, IAM), `iam_temp_reset` (10 min, first login reset), `refresh` (7 days), and `auth_service` (60 min, port `8001`). |
| **Password Security** | Direct `bcrypt` hashing with per-password random salt (`gensalt()` / `hashpw()` / `checkpw()`). |
| **Credential Storage** | External DB passwords are stored in `secrets` encrypted with **Fernet** (`app/services/secret_manager/local.py`), referenced only by `secret:<uuid>` on `data_sources`. Supports bulk key rotation via `rotate_secrets()`. |
| **SSRF & Protocol Controls** | URI allowlist rejects non-DB schemes (`file`, `ftp`, `gopher`, `http`, `https`, `sqlite`, `oracle`, etc.). Supabase and MongoDB connectors enforce public-network IP/domain checks blocking private, loopback, link-local, and cloud metadata addresses when `network_mode="public"`. |
| **AI SQL Safety (4 Layers)** | (1) Single-statement `sqlparse` check; (2) Statement type allowlist (`SELECT`, CTE/`None`/`UNKNOWN`); (3) Flattened token scan blocking 20 DDL/DML keywords (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE`, `CREATE`, `GRANT`, `REVOKE`, `MERGE`, `CALL`, `EXEC`, `EXECUTE`, `REPLACE`, `RENAME`, `COMMENT`, `LOCK`, `UNLOCK`, `LOAD`, `COPY`); (4) Regex net on raw + comment-stripped SQL catching `SELECT ... INTO` and `pg_terminate_backend` / `pg_cancel_backend` / `pg_reload_conf`. |
| **AI MongoDB Safety** | Whitelist (`find`, `aggregate`, `count`, `countdocuments`, `distinct`, `estimateddocumentcount`), 22 forbidden write/admin operations, and blocks `$out` / `$merge` pipeline stages. |
| **AI Prompt & Result Safety** | 10 regex prompt-injection detectors, `[DATABASE_CONTENT_START]`/`[DATABASE_CONTENT_END]` boundary framing, string truncation at 500 chars, and automatic `"***MASKED***"` redaction of columns matching `password`, `secret`, `token`, `api_key`, `access_key`, `private_key`, `credential`, `ssn`, `credit_card`, and `cvv`. |
| **Read-Only DB Sessions** | PostgreSQL/Supabase AI execution enforces `conn.set_session(readonly=True, autocommit=True)` + `SET statement_timeout = AI_QUERY_TIMEOUT_MS` (10 s default). |
| **Audit Events** | Logs `SIGNUP`, `LOGIN`, `LOGOUT`, `2FA_VERIFIED`, `IAM_USER_CREATED`, `IAM_DETAILS_SENT`, `IAM_USER_DELETED`, `IAM_PASSWORD_CHANGED`, `DATA_SOURCE_CREATED/UPDATED/DELETED/CONNECTED/DISCONNECTED`, `CONNECTION_TESTED`, `DATA_SOURCE_DISCOVERY_STARTED`, `METADATA_DISCOVERED`, `METADATA_DISCOVERY_FAILED`, and `AI_CHAT_REQUEST`. |

### Production Hardening Checklist

Before deploying outside localhost, make sure you:
- [ ] Set strong unique values for `SECRET_KEY` (both services), `TOTP_SECRET_KEY` (matching across both services), and a valid Fernet `ENCRYPTION_KEY` (`python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`) — never rely on dev defaults.
- [ ] Set `DEBUG=False` in both `backend/.env` and `auth-service/.env` so unhandled errors never expose trace/exception strings.
- [ ] Restrict `CORS_ORIGINS` to your production HTTPS origins and enforce HTTPS termination via a reverse proxy.
- [ ] Replace `random.randint` OTP generation in `auth-service/app/email_service.py` with `secrets.randbelow`.
- [ ] Add `pymysql` and `pyodbc` to production installs if connecting to MySQL or SQL Server.
- [ ] Address the items listed in [Known Issues](#-known-issues-limitations--technical-notes) (especially the Catalog Query Tool guard and SQL/Mongo executor timeouts).

---

## 🧰 Technology Stack

| Sub-Project | Core Dependencies & Versions |
| :--- | :--- |
| **`backend/`** (`pyproject.toml`, Python `>=3.11`) | `fastapi>=0.115.0` · `uvicorn[standard]>=0.30.0` · `sqlalchemy>=2.0.0` · `alembic>=1.13.0` · `pydantic>=2.0.0` · `pydantic-settings>=2.0.0` · `python-jose[cryptography]>=3.3.0` · `passlib[bcrypt]>=1.7.4` · `psycopg2-binary>=2.9.0` · `pymongo>=4.6.0` · `cryptography>=42.0.0` · `httpx>=0.27.0` · `python-multipart>=0.0.9` · `email-validator>=2.1.0` · `langchain>=0.3.0` · `langgraph>=0.2.0` · `langchain-ollama>=0.2.0` · `sentence-transformers>=3.0.0` · `pgvector>=0.3.0` · `sqlparse>=0.5.0` · `sse-starlette>=2.0.0` · Dev: `pytest>=8.0.0`, `pytest-asyncio>=0.23.0` *(optional runtime extras: `pymysql`, `pyodbc`, `dnspython`)* |
| **`frontend/`** (`package.json`) | `react@^19.2.8` · `react-dom@^19.2.8` · `react-router-dom@^7.18.2` · `@tanstack/react-query@^5.102.2` · `zustand@^5.0.15` · `axios@^1.19.0` · `lucide-react@^1.33.0` · `recharts@^3.10.1` · `react-markdown@^10.1.0` · `remark-gfm@^4.0.1` · `react-syntax-highlighter@^16.1.1` · `@huggingface/transformers@^4.2.0` · Dev: `vite@^8.2.2`, `typescript@~6.0.2`, `tailwindcss@^4.3.3`, `@tailwindcss/vite@^4.3.3`, `oxlint@^1.79.0` |
| **`auth-service/`** (`requirements.txt`) | `fastapi>=0.115.0` · `uvicorn[standard]>=0.30.0` · `sqlalchemy>=2.0.0` · `pydantic>=2.0.0` · `pydantic-settings>=2.0.0` · `python-jose[cryptography]>=3.3.0` · `bcrypt>=4.0.0` · `psycopg2-binary>=2.9.0` · `email-validator>=2.1.0` |
| **`auth-frontend/`** (`package.json`) | `react@^19.2.8` · `react-dom@^19.2.8` · `react-router-dom@^7.18.2` · `axios@^1.19.0` · `lucide-react@^1.34.0` · Dev: `vite@^8.2.2`, `typescript@~6.0.2`, `oxlint@^1.79.0` |
| **`presentation/`** (`package.json`) | `react@^19.2.8` · `react-dom@^19.2.8` · Dev: `vite@^8.2.2`, `typescript@~6.0.2`, `oxlint@^1.79.0` |

---

## 📁 Repository Directory Structure

```text
pivotaAI/
├── backend/                               # Pivota FastAPI Backend (port 8000)
│   ├── pyproject.toml
│   ├── README.md
│   ├── scripts/
│   │   └── recreate_db.py                 # Destructive reset: drops all public tables & recreates
│   ├── app/
│   │   ├── main.py                        # FastAPI app, lifespan auto-migrations, CORS, /health
│   │   ├── config.py                      # Pydantic Settings (.env loader + DB scheme validator)
│   │   ├── dependencies.py                # OAuth2Bearer + 2FA enforcement middleware
│   │   ├── api/
│   │   │   ├── router.py                  # Mounts /api/v1 routers
│   │   │   └── v1/                        # auth.py, data_sources.py, catalog.py, dashboard.py, ai.py
│   │   ├── core/                          # security.py, authorization.py, uri_parser.py, exceptions.py
│   │   ├── db/                            # base.py, session.py
│   │   ├── models/                        # 16 SQLAlchemy ORM tables
│   │   ├── schemas/                       # Pydantic request/response schemas
│   │   ├── services/                      # auth, data_source, dashboard, audit, secret_manager/
│   │   ├── connectors/                    # Native connectors: postgresql, mysql, sqlserver, supabase, mongodb
│   │   ├── adapters/                      # capabilities.json + registry + 3 legacy adapters
│   │   └── ai/
│   │       ├── config.py                  # AISettings wrapper
│   │       ├── analyst/tools.py           # 13 Analyst Agent tools (Local WIP)
│   │       ├── langgraph/                 # state.py, graph.py, nodes.py (14 nodes)
│   │       ├── prompts/                   # system_prompt.py, analyst_prompts.py (Local WIP)
│   │       ├── providers/
│   │       │   ├── llm/                   # ollama_provider.py, groq_provider.py, openrouter_provider.py
│   │       │   ├── embeddings/            # ollama_embeddings.py, huggingface_provider.py
│   │       │   └── vector_store/          # pgvector_store.py
│   │       ├── schema/                    # schema_service.py, schema_indexer.py, schema_retriever.py
│   │       ├── query/                     # query_validator.py, query_executor.py
│   │       ├── chat/                      # conversation_service.py, message_service.py, chat_service.py
│   │       ├── security/                  # ai_authorization.py, prompt_security.py
│   │       └── audit/ai_audit.py          # AI_CHAT_REQUEST audit writer
│   └── tests/                             # 14 test modules (67 functions / 74 runtime cases)
│
├── frontend/                              # Main Pivota React Web App (port 3000)
│   ├── package.json
│   ├── vite.config.ts                     # Proxies /api -> http://localhost:8000
│   ├── codex/                             # DESIGN.md & SKILL.md design system specs
│   └── src/
│       ├── App.tsx                        # Routes + ProtectedRoute + 2FA redirect
│       ├── components/layout/             # AppShell, Sidebar, TopBar
│       ├── services/api/apiClient.ts      # Axios instance + 401 token refresh
│       ├── stores/authStore.ts            # Zustand auth state
│       └── features/                      # landing, auth, dashboard, data-sources, data-map,
│                                          # catalog, search, ask-ai, alerts, audit-logs, settings
│
├── auth-service/                          # Isolated 2FA FastAPI Microservice (port 8001)
│   ├── requirements.txt
│   └── app/                               # main, config, database, models, schemas, totp,
│                                          # email_service, routes/{auth,totp}.py
│
├── auth-frontend/                         # Isolated Auth Pivota Portal (port 3001)
│   ├── package.json
│   ├── vite.config.ts                     # Proxies /api -> http://localhost:8001
│   └── src/                               # pages/{Login,VerifyEmail,Home}Page.tsx, services/api.ts
│
├── presentation/                          # Interactive 11-Slide Deck & ERD (port 3002)
│   ├── package.json
│   ├── vite.config.ts
│   └── src/                               # App.tsx (11 slides), components/ClassicERD.tsx
│
└── documentation/                         # Architectural Blueprint Documents
    ├── Pivota_System_Architecture.md
    ├── Pivota_Backend_Architecture.md
    └── Pivota_Frontend_Architecture.md
```

---

## 🚀 Getting Started & Local Development Setup

### Prerequisites

- **Python** `3.11+`
- **Node.js** `18+` (or `20+` LTS) and `npm`
- **PostgreSQL** `14+` with the **`pgvector`** extension installed
- *(Optional, for local AI)* **Ollama** running at `http://localhost:11434` — OR API keys for **Groq** / **OpenRouter** (Local WIP)
- *(Optional, for emails)* A **Gmail account with an App Password** (without SMTP credentials, OTPs and IAM invites print to stdout in `[DEV MODE]`)
- *(Optional, for SQL Server / MySQL targets)* Microsoft ODBC Driver for SQL Server + `pyodbc`, or `pymysql`

### Step 1: Clone & Prepare PostgreSQL

```bash
git clone https://github.com/karthi-s-13/pivotaAI.git
cd pivotaAI
```

Create the `pivota` database and enable `pgvector`:

```sql
CREATE DATABASE pivota;
\c pivota
CREATE EXTENSION IF NOT EXISTS vector;
```

### Step 2: Configure Environment Files (`.env`)

Create `.env` files with **your own values** (all `.env` files are git-ignored):

**`backend/.env`:**
```env
DATABASE_URL=postgresql://postgres:your-password@localhost:5432/pivota
SECRET_KEY=replace-with-a-strong-random-jwt-secret
TOTP_SECRET_KEY=replace-with-matching-shared-totp-secret
ENCRYPTION_KEY=replace-with-a-valid-fernet-key
AUTH_SERVICE_URL=http://localhost:8001

# SMTP (leave blank for [DEV MODE] console logging)
SMTP_EMAIL=your-gmail@gmail.com
SMTP_APP_PASSWORD=your-gmail-app-password
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587

# AI Provider (ollama | groq | openrouter)
LLM_PROVIDER=ollama
LLM_MODEL=llama3.2:3b
OLLAMA_BASE_URL=http://localhost:11434

# Optional Cloud LLM keys (Local WIP)
GROQ_API_KEY=your-groq-api-key
OPENROUTER_API_KEY=your-openrouter-api-key

# Embeddings (ollama | huggingface)
EMBEDDING_PROVIDER=ollama
EMBEDDING_MODEL=nomic-embed-text
EMBEDDING_DIMENSIONS=768
```

**`auth-service/.env`:**
```env
DATABASE_URL=postgresql://postgres:your-password@localhost:5432/pivota
SECRET_KEY=replace-with-a-separate-strong-auth-jwt-secret
TOTP_SECRET_KEY=replace-with-matching-shared-totp-secret
SMTP_EMAIL=your-gmail@gmail.com
SMTP_APP_PASSWORD=your-gmail-app-password
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
```

*(Note: `TOTP_SECRET_KEY` **must be identical** in both `backend/.env` and `auth-service/.env` so rotating 6-digit TOTP codes verify across both services.)*

### Step 3: Optional — Pull Local Ollama Models

If using the default `LLM_PROVIDER=ollama` and `EMBEDDING_PROVIDER=ollama`:

```bash
ollama pull llama3.2:3b
ollama pull nomic-embed-text
```

### Step 4: Start All Services (Separate Terminals)

#### Terminal 1 — Pivota Backend (`:8000`)
```bash
cd backend
python -m venv venv
.\venv\Scripts\activate          # Windows PowerShell
# source venv/bin/activate       # macOS / Linux

pip install -e ".[dev]"
# Optional extra DB drivers if connecting to MySQL or SQL Server:
# pip install pymysql pyodbc dnspython

# Fresh database only (DESTRUCTIVE — drops all public tables before recreating):
python -m scripts.recreate_db

uvicorn app.main:app --port 8000 --reload
```

#### Terminal 2 — Pivota Frontend (`:3000`)
```bash
cd frontend
npm install
npm run dev
```

#### Terminal 3 — Auth Pivota Service (`:8001`)
```bash
cd auth-service
python -m venv venv
.\venv\Scripts\activate          # Windows PowerShell
# source venv/bin/activate       # macOS / Linux

pip install -r requirements.txt
uvicorn app.main:app --port 8001 --reload
```

#### Terminal 4 — Auth Pivota Frontend (`:3001`)
```bash
cd auth-frontend
npm install
npm run dev
```

#### Terminal 5 *(Optional)* — Presentation Deck (`:3002`)
```bash
cd presentation
npm install
npm run dev
```

### Step 5: Verify Services Are Live

- Pivota Frontend: `http://localhost:3000`
- Pivota Backend Swagger / Health: `http://localhost:8000/docs` · `http://localhost:8000/health`
- AI Engine Health: `http://localhost:8000/api/v1/ai/health`
- Auth Pivota Portal: `http://localhost:3001`
- Auth Pivota Service Swagger / Health: `http://localhost:8001/docs` · `http://localhost:8001/health`
- Presentation Deck: `http://localhost:3002`

### Step 6: First-Run Walkthrough

1. Open `http://localhost:3000/signup` and create your organization + Admin account → you are redirected to `/verify-2fa`.
2. Open `http://localhost:3001`, sign in with the same email/password, click **Send OTP**, and enter the 6-digit code from Gmail (or the `auth-service` console in dev mode).
3. Copy the rotating 6-digit TOTP code from the countdown ring and enter it at `http://localhost:3000/verify-2fa` to unlock the dashboard.
4. Go to **Data Sources → Add Data Source**, complete the 6-step wizard, test connectivity, and wait for background metadata discovery + `pgvector` indexing.
5. Explore the schema via **Data Map**, **Catalog**, and **Search**.
6. Open **Ask Pivota AI**, pick your data source & database, and ask natural-language questions (e.g., *"Which tables store customer revenue?"* or *"Show the top 5 products by sales"*).
7. Go to **Settings → IAM Access Management** to invite an employee with `Data Analyst`, `Data Engineer`, or `Viewer` permissions, then test first-login password reset at `http://localhost:3000/iam/login`.

---

## ⚙ Environment Variables Reference

### `backend/.env` ([`backend/app/config.py`](backend/app/config.py))

| Variable | Type | Default | Description |
| :--- | :---: | :--- | :--- |
| `APP_NAME` | `str` | `"Pivota Data Navigator"` | FastAPI title and health check app name |
| `APP_ENV` | `str` | `"development"` | Runtime environment label |
| `DEBUG` | `bool` | `True` | Exposes exception messages in 500 JSON responses when `True` |
| `DATABASE_URL` | `str` | `"postgresql://postgres:postgres@localhost:5432/pivota"` | App DB URL (validated scheme allowlist) |
| `SECRET_KEY` | `str` | *(dev fallback)* | HS256 JWT signing key |
| `JWT_ALGORITHM` | `str` | `"HS256"` | JWT signing algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `int` | `30` | Access token lifetime (minutes) |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `int` | `7` | Refresh token lifetime (days) |
| `TOTP_SECRET_KEY` | `str` | *(dev fallback)* | Shared HMAC-SHA256 secret (must match `auth-service`) |
| `AUTH_SERVICE_URL` | `str` | `"http://localhost:8001"` | URL of the isolated Auth Pivota service |
| `ENCRYPTION_KEY` | `str` | `""` *(dev fallback)* | Fernet key for encrypting external DB credentials |
| `SMTP_EMAIL` | `str` | `""` | Sender Gmail address (blank enables console `[DEV MODE]`) |
| `SMTP_APP_PASSWORD` | `str` | `""` | Gmail App Password |
| `SMTP_HOST` | `str` | `"smtp.gmail.com"` | SMTP host for STARTTLS |
| `SMTP_PORT` | `int` | `587` | SMTP port for STARTTLS (SSL fallback uses `smtp.gmail.com:465`) |
| `LLM_PROVIDER` | `str` | `"ollama"` | `ollama` \| `groq` *(Local WIP)* \| `openrouter` *(Local WIP)* |
| `LLM_MODEL` | `str` | `"llama3.2:3b"` | Model identifier passed to active LLM provider |
| `OLLAMA_BASE_URL` | `str` | `"http://localhost:11434"` | Ollama server base URL (LLM + embeddings) |
| `GROQ_API_KEY` | `str` | `""` | Groq Bearer key *(Local WIP)* |
| `GROQ_BASE_URL` | `str` | `"https://api.groq.com/openai/v1"` | Groq OpenAI-compatible base URL *(Local WIP)* |
| `OPENROUTER_API_KEY` | `str` | `""` | OpenRouter Bearer key *(Local WIP)* |
| `OPENROUTER_BASE_URL` | `str` | `"https://openrouter.ai/api/v1"` | OpenRouter OpenAI-compatible base URL *(Local WIP)* |
| `EMBEDDING_PROVIDER` | `str` | `"ollama"` | `ollama` or any other value → `huggingface` |
| `EMBEDDING_MODEL` | `str` | `"nomic-embed-text"` | Model name for active embedding provider |
| `EMBEDDING_DIMENSIONS` | `int` | `768` | Vector dimension for `schema_embeddings` |
| `AI_MAX_HISTORY_MESSAGES` | `int` | `12` | Configured history window *(note: `chat_service.py` slices last 10)* |
| `AI_MAX_ROWS` | `int` | `1000` | Max rows fetched by AI query executor |
| `AI_QUERY_TIMEOUT_MS` | `int` | `10000` | Query timeout in ms *(enforced on PostgreSQL/Supabase)* |
| `AI_MAX_RETRIES` | `int` | `2` | Max LangGraph `repair_query` retry attempts |
| `AI_MAX_RESULT_SIZE_MB` | `int` | `10` | Configured cap *(not yet enforced in executor)* |
| `CORS_ORIGINS` | JSON `str` | `'["http://localhost:5173","http://localhost:3000","http://localhost:3001"]'` | JSON array of allowed origins |

### `auth-service/.env` ([`auth-service/app/config.py`](auth-service/app/config.py))

| Variable | Type | Default | Description |
| :--- | :---: | :--- | :--- |
| `DATABASE_URL` | `str` | `"postgresql://postgres:postgres@localhost:5432/pivota"` | Shared Pivota PostgreSQL DB URL |
| `SECRET_KEY` | `str` | *(dev fallback)* | HS256 JWT signing key for `auth_service` tokens |
| `JWT_ALGORITHM` | `str` | `"HS256"` | JWT algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `int` | `60` | Auth portal token lifetime (minutes) |
| `TOTP_SECRET_KEY` | `str` | *(dev fallback)* | Shared HMAC-SHA256 secret (must match `backend`) |
| `SMTP_EMAIL` / `SMTP_APP_PASSWORD` | `str` | `""` | Gmail SMTP sender credentials |
| `SMTP_HOST` / `SMTP_PORT` | `str` / `int` | `"smtp.gmail.com"` / `587` | Primary STARTTLS relay (falls back to `SMTP_SSL:465`) |
| `OTP_EXPIRY_SECONDS` | `int` | `300` | Email OTP validity window (5 minutes) |
| `OTP_LENGTH` | `int` | `6` | Email OTP digit length |
| `CORS_ORIGINS` | JSON `str` | `'["http://localhost:3001", "http://localhost:3000"]'` | Allowed origins |
| `APP_NAME` / `DEBUG` | `str` / `bool` | `"Auth Pivota"` / `True` | App title / debug mode |

### Frontend `.env` Variables

| App | Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `frontend/.env` | `VITE_API_BASE_URL` | `"http://localhost:8000/api/v1"` | Backend API + SSE chat base URL |
| `auth-frontend/.env` | `VITE_API_BASE_URL` | `"/api"` (proxied to `:8001`) | Auth service base URL |

---

## 🧪 Testing & Verification

### Backend Test Suite (`backend/tests/`)

**14 test files · 67 test functions · 74 runtime test cases** (with `@pytest.mark.parametrize` ×8 in `test_uri_parser.py`):

| Test File | Tests | Scope | Requires Live PG? |
| :--- | :---: | :--- | :---: |
| `test_admin_2fa_logout.py` | 2 | Admin login resets `is_2fa_verified`; unverified admin blocked on protected routes (401) | No |
| `test_ai_authorization.py` | 7 | `verify_ai_access`, org-scoped `verify_data_source_access`, conversation ownership | No |
| `test_ai_conversation.py` | 1 | `POST /api/v1/ai/conversations` via `TestClient` | No |
| `test_ai_prompt_security.py` | 5 | PII column masking, truncation, injection regexes, boundary framing | No |
| `test_ai_query_validator.py` | 7 | Safe SELECT/CTE SQL, DDL/DML & obfuscation blocks, Mongo whitelist & `$out`/`$merge` blocks | No |
| `test_ai_schema_service.py` | 2 | `format_schema_for_llm`, `generate_schema_documents` | No |
| `test_analyst_agent.py` *(Local WIP)* | 7 | Relationships formatter, query validation, async repair, insight & viz fallbacks, Recharts builder, routing | No |
| `test_catalog.py` | 2 | `sync_data_source_background` snapshots & `ObjectMetadata` `ilike` search | **Yes** |
| `test_data_source_crud.py` | 4 | URI create, secret rotation, URI update, secret purge on delete | **Yes** |
| `test_diagnostics.py` | 1 | 7-step diagnostic failure at `network` (port 9999) skips `tls` | No |
| `test_groq_provider.py` *(Local WIP)* | 7 | `GroqLLMProvider` headers, generate, JSON fence strip, SSE stream, health check, factory | No |
| `test_iam.py` | 4 *(+3 fixtures)* | IAM ID/temp password generation, user creation, policy allow/403 deny | No |
| `test_openrouter_provider.py` *(Local WIP)* | 6 | `OpenRouterLLMProvider` headers, generate, JSON fence strip, health check, factory | No |
| `test_uri_parser.py` | 12 *(19 runtime)* | PG/Mongo SRV/multi-host replica set/composite URIs, 8 blocked schemes, capabilities, adapter validation | No |

```bash
# Run full backend suite
cd backend
.\venv\Scripts\pytest -v                    # Windows
# pytest -v                                 # macOS / Linux

# Run without integration tests requiring PostgreSQL
pytest -v --ignore=tests/test_catalog.py --ignore=tests/test_data_source_crud.py

# Run targeted module
pytest -v tests/test_ai_query_validator.py tests/test_uri_parser.py
```

### Frontend Type-Check, Lint & Build

```bash
# Main Pivota Frontend
cd frontend
npm run lint && npm run build

# Auth Pivota Frontend
cd auth-frontend
npm run lint && npm run build

# Presentation Deck
cd presentation
npm run lint && npm run build
```

---

## 🔧 Troubleshooting Guide

| Symptom | Cause & Fix |
| :--- | :--- |
| Frontend cannot reach backend (`ECONNREFUSED` / Network Error) | Verify the backend is running on **port `8000`** (not `8080`). Check `frontend/vite.config.ts` and `VITE_API_BASE_URL`. |
| `pgvector` error (`type "vector" does not exist`) | Connect to the `pivota` database as a superuser and run `CREATE EXTENSION IF NOT EXISTS vector;`. Install the `pgvector` PostgreSQL package if missing. |
| Ask Pivota AI shows offline banner | Check `GET /api/v1/ai/health`. For `ollama`, verify `ollama serve` is running and `ollama pull llama3.2:3b` + `ollama pull nomic-embed-text` succeeded. |
| Gmail OTP / IAM invite emails fail to send | Use a **Gmail App Password** (not your account password). In local dev, leave `SMTP_EMAIL` and `SMTP_APP_PASSWORD` empty to log OTPs and invites directly to the terminal (`[DEV MODE]`). |
| `ModuleNotFoundError: No module named 'pymysql'` or `'pyodbc'` | Those drivers are imported lazily for MySQL / SQL Server live queries and aren't listed in `pyproject.toml`. Install via `pip install pymysql pyodbc` (plus OS ODBC Driver for SQL Server). |
| MongoDB Atlas `mongodb+srv://` fails at DNS step | Install `dnspython` in `backend/venv` so SRV `_mongodb._tcp.<host>` resolution succeeds, and verify outbound port `27017` / Atlas IP allowlist. |
| Admin gets `401 "2FA verification required"` | Expected after signup, login, or logout. Complete OTP + TOTP at `http://localhost:3001`, then submit the 6-digit code at `http://localhost:3000/verify-2fa`. Confirm `TOTP_SECRET_KEY` matches in both `.env` files. |
| CORS error in browser console | Add your frontend origin to `CORS_ORIGINS` (valid JSON array string) in `backend/.env` and/or `auth-service/.env`, then restart uvicorn. |
| Schema looks out of sync after upgrading models | For a clean local reset, run `python -m scripts.recreate_db` inside `backend/` (**warning:** drops every table in `public`). |

---

## ⚠ Known Issues, Limitations & Technical Notes

Transparency matters for engineering teams adopting or extending this repo. The following issues were identified during source inspection:

1. **Missing `import json` in `message_service.py`:** `backend/app/ai/chat/message_service.py` calls `json.dumps(metadata_json)` without importing `json`, causing persisted assistant `metadata_json` to fall back to `{"error": "Unserializable metadata"}`.
2. **Query Executor Parity Gaps (`query_executor.py`):**
   - MySQL branch calls nonexistent `connector._get_connection_params()` on `MySQLConnector`.
   - MongoDB branch calls `connector._get_client()` without closing the client, and does not yet execute `distinct` or `estimateddocumentcount` even though the validator allows them.
   - `AI_QUERY_TIMEOUT_MS` and `readonly=True` sessions are currently enforced only on **PostgreSQL/Supabase**.
3. **Catalog Query Endpoint Safety (`catalog.py`):** `POST /api/v1/catalog/databases/{database_id}/query` does not call `check_permission(...)`, interpolates raw SQL/identifiers without read-only validation, and silently falls back to mock rows on error (and `get_object_records` has a MySQL `DictCursor` integer-index bug that triggers the mock fallback).
4. **Supabase Connector Mismatches (`supabase/connector.py`):** `list_schemas`, `get_columns`, and `get_relationships` have signature/return-shape mismatches against `PostgreSQLMetadataExtractor`.
5. **Undefined `logger` in Background Sync:** `data_source_service.py` invokes `logger.error(...)` if `pgvector` auto-indexing fails inside `sync_data_source_background` without importing `logger`.
6. **Dashboard Stat Status Mismatch:** `dashboard_service.py` counts `health_status == "connected"`, whereas `data_source_service.py` writes `"healthy"`, leaving healthy sources uncounted in `connected_count`. Recent activity only joins `User` (not `IAMUser`), so IAM actor names render as `None`.
7. **Live SSE Streaming Wiring (`useChat.ts` / `aiStore.ts`):** `useStreamingResponse.ts` parses `insights_detected`, `visualization_ready`, `tool_completed`, and `query_repair_attempt`, but `useChat.ts` / `aiStore.ts` do not forward them during streaming — so insights, retries, and charts appear only after `onMessageComplete` refetches persisted messages.
8. **AI Config Constants & Minor Bugs:** `AI_MAX_HISTORY_MESSAGES` (`chat_service.py` hardcodes `[-10:]`), `AI_MAX_RESULT_SIZE_MB`, and `AI_SCHEMA_TOP_K` (`nodes.py` passes `top_k=5`) are not wired end-to-end. `analyst/tools.py` calls `json.dumps(res.rows)` without `default=str` (fails on `datetime`/`Decimal`). `chat_service.py` emits a duplicate `message_complete` event and hits an `AttributeError` if `final_state["query_result"]` is explicitly `None`.
9. **Non-IAM Role Check & Frontend Guards:** `check_permission()` in `app/core/authorization.py` currently bypasses all checks for any non-IAM user regardless of `role`. In the frontend, `ProtectedRoute` checks authentication + 2FA only (IAM permission filtering lives in `Sidebar.tsx`).
10. **Placeholder & Minor UI Edges:** `/alerts` and `/audit-logs` are Coming Soon placeholders; `TopBar` search/bell and `DataSourceOverview` Disconnect menu item are UI stubs; `DashboardPage` Sync button calls `testConnection`; `AskAIPage` offline message hardcodes Ollama instructions; `SQLBlock` passes `dataSourceId` as `queryToolDbId`.
11. **Unused/Shadowed Legacy Files:** Legacy `app/connectors/postgresql.py`, `app/connectors/mongodb.py`, and `app/services/secret_manager.py` are shadowed by their same-named Python packages.

---

## 🗺 Roadmap

- [ ] **Bug Fixes & Hardening** — Fix `message_service.py` `json` import, MySQL/Mongo/Supabase connector & executor gaps, Catalog Query Tool permission/read-only enforcement, and live SSE `insights`/`visualization` callbacks
- [ ] **Additional Connectors** — Snowflake, BigQuery, Amazon Redshift, Oracle
- [ ] **Alerts & Audit Logs UI** — Full filtering, export, and schema drift notifications (Slack, PagerDuty, webhooks)
- [ ] **Background Worker Queue** — Redis + Celery/Arq workers for large-estate syncs and scheduled refreshes
- [ ] **Change Data Capture (CDC)** — Real-time schema & metadata drift detection (e.g., Debezium WAL streaming)
- [ ] **Alembic Migrations & Containers** — Replace startup raw SQL auto-migrations with versioned Alembic migrations + `Dockerfile` / `docker-compose.yml` + GitHub Actions CI
- [ ] **Cloud Embeddings & Failover** — Native cloud embedding providers + automatic LLM provider fallback
- [ ] **Semantic Lineage & GNNs** — Automated cross-source relationship discovery and graph-based data lineage

---

## 📚 Documentation Index

| Document | Description |
| :--- | :--- |
| [`documentation/Pivota_System_Architecture.md`](documentation/Pivota_System_Architecture.md) | Target system architecture, multi-tenant model, retrieval & sync design |
| [`documentation/Pivota_Backend_Architecture.md`](documentation/Pivota_Backend_Architecture.md) | Detailed backend layering, RBAC, connector contract, ingestion specs |
| [`documentation/Pivota_Frontend_Architecture.md`](documentation/Pivota_Frontend_Architecture.md) | Frontend module design, navigation, UX, visual system blueprint |
| [`backend/README.md`](backend/README.md) | Minimal backend quickstart |
| [`frontend/codex/DESIGN.md`](frontend/codex/DESIGN.md) | `Codex` visual design tokens, typography, and component principles |
| [`presentation/README.md`](presentation/README.md) | 11-slide interactive project deck usage & outline |

---

## 🤝 Contributing, License & Acknowledgments

### Contributing

1. Fork the repository and create a feature branch (`git checkout -b feat/my-feature`).
2. Keep changes scoped to the relevant sub-project (`backend`, `frontend`, `auth-service`, `auth-frontend`, or `presentation`).
3. Never commit `.env` files, API keys, SMTP passwords, or Fernet keys.
4. Run `pytest` in `backend/` and `npm run lint && npm run build` in any modified frontend app.
5. Open a Pull Request describing the change, affected endpoints/routes, and verification steps.

### License

No `LICENSE` file is currently present in the repository root. Add one (e.g., MIT or Apache-2.0) before distributing or accepting external contributions.

### Acknowledgments

Built by **Karthikeyan** with assistance from **Gemini**, **Codex**, and **Claude Code**. Powered by FastAPI, React, TypeScript, Vite, PostgreSQL, `pgvector`, LangGraph, Ollama, Groq, OpenRouter, and Recharts.
