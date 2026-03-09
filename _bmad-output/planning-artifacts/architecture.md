---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
inputDocuments: ['brainstorming-session-2026-03-06-163432.md', 'prd.md']
workflowType: 'architecture'
lastStep: 8
status: 'complete'
completedAt: '2026-03-09'
project_name: 'chatbot_gc'
user_name: 'Gia Huy'
date: '2026-03-07'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:**

36 FRs phân thành 6 capability areas:

| Capability Area | FR Count | Core Architectural Need |
|---|---|---|
| Conversational Query | FR1–FR7 | Vietnamese NLP pipeline, confidence scoring, source citation |
| NL2SQL Engine | FR8–FR12 | SQL generation từ text, Golden Query Library, Query Decomposition |
| Agent Orchestration | FR13–FR16 | Module routing, LLM provider abstraction, zero-downtime agent addition |
| Data Security & Tenant Isolation | FR17–FR21 | company_id hard enforcement, parameterized queries, ERP permission inheritance |
| RAG Management | FR22–FR28 | CRUD RAG Sources, embedding pipeline, file upload |
| Conversation Store & Observability | FR29–FR36 | Full audit trail, SQL trace, analytics, session context propagation |

**Non-Functional Requirements:**

| Category | Key Constraints |
|---|---|
| Performance | Simple query < 10s; Complex/decomposition < 30s; RAG retrieval < 3s; UI non-blocking |
| Security | 100% company_id enforcement independent of AI logic; bind variables only; on-premise LLM mandatory |
| Reliability | ≥99% availability business hours; circuit breaker response < 5s; audit trail never lost |
| Data Integrity | ≥90% SQL correctness on golden test set; ≥95% agent routing accuracy; 100% Golden Query accuracy |
| Scalability | ≥10 concurrent users/company; response time degradation < 50% vs baseline; zero-downtime agent addition |

**Scale & Complexity:**

- Primary domain: Enterprise AI Middleware / ERP Integration
- Complexity level: **Enterprise**
- Estimated architectural components: ~15
- Solo developer constraint: architecture must be maintainable by 1 person

### Technical Constraints & Dependencies

- **Oracle 19c:** ERP data + Conversation Store — SQL phải tương thích Oracle 19c syntax, không dùng 21c/23ai features trên DB này
- **Oracle 23ai:** Vector Store + Semantic Cache + Verified Answers — dùng DBMS_VECTOR native
- **Oracle APEX 24.2 + ORDS:** Integration layer duy nhất; session context (`user_id`, `company_id`, `role`, `dept_id`) phải propagate qua ORDS headers
- **Local LLM:** Qwen2.5-Coder 32B (NL2SQL) + bge-m3 (embedding) — on-premise GPU, không có cloud API dependency trong production
- **LLM Abstraction Layer:** Bắt buộc từ ngày đầu — swap local ↔ cloud API chỉ qua config change
- **Python FastAPI:** Middleware core — cx_Oracle driver cho cả hai DB

### Cross-Cutting Concerns Identified

| Concern | Layers Affected |
|---|---|
| **Tenant Isolation** | SQL Guardrail, Vector Store queries, Conversation Store, RAG Sources — mọi data operation |
| **Session Context Propagation** | APEX → ORDS headers → FastAPI → SQL injection — mọi request, không được mất/tamper |
| **Confidence Scoring** | RAG retrieval + SQL generation + Query Decomposition → aggregated score per response |
| **Circuit Breaker / Graceful Degradation** | LLM inference, embedding, mọi external call — fail fast, không treo |
| **Audit Trail** | Conversation Store ghi mọi request kể cả failed responses |
| **Vietnamese NLP** | Query rewriting, embedding input, LLM prompt construction — xuyên suốt text pipeline |

## Starter Template Evaluation

### Primary Technology Domain

Python Microservices Middleware — không có generic starter phù hợp do đặc thù Oracle ERP + Local LLM + APEX integration. Sử dụng custom project structure với **Agent-as-Service microservices pattern**.

### Tooling Decisions

| Tool | Selection | Lý do |
|---|---|---|
| Package manager | `uv` + uv workspaces | Monorepo support, fastest Python package manager |
| Oracle driver | `oracledb` | Thay thế `cx_Oracle` — pure Python, async support tốt hơn |
| Pydantic | v2 | Standard hiện tại (v1 EOL tháng 6/2024) |
| Linting/Format | `ruff` | Thay thế flake8 + isort + black trong một tool |
| Type checking | `mypy` | Standard Python type checking |
| Testing | `pytest` + `httpx` + `pytest-asyncio` | Standard FastAPI testing stack |
| Orchestration | Docker Compose | On-premise, solo dev friendly — không cần Kubernetes |

### Initialization Commands

```bash
# Root workspace
uv init chatbot-gc
cd chatbot-gc

# Shared library
uv init packages/chatbot-gc-core --lib

# Services
uv init services/orchestrator
uv init services/agent-san-xuat
uv init services/embedding
```

### Architecture: Agent-as-Service Microservices

```
APEX 24.2 (UI)
     │ ORDS REST
     ▼
┌─────────────────────────────────────┐
│  Orchestrator Service  :8000        │
│  - Module routing + session check   │
│  - Conversation Store write (async) │
└────┬──────────┬──────────┬──────────┘
     │  REST    │  REST    │  REST
     │ internal │ Docker   │ network
┌────▼────┐ ┌──▼────┐ ┌───▼──────┐
│agent-   │ │agent- │ │agent-    │
│san-xuat │ │kho    │ │kinh-doanh│
│:8001    │ │:8002  │ │:8003     │
└────┬────┘ └──┬────┘ └───┬──────┘
     └─────────┼──────────┘
               │
    ┌──────────▼──────────────────┐
    │  AI Infrastructure          │
    │  llm-service :11434 (GPU)   │
    │  embedding   :8010  (GPU)   │
    │  Oracle 19c  (ERP + Conv)   │
    │  Oracle 23ai (Vector+Cache) │
    └─────────────────────────────┘
```

**Service Communication:** REST HTTP — Docker internal network (~0.1–0.5ms/hop). Đủ cho ≤10 concurrent users/company. Migrate sang gRPC khi team lớn hơn nếu cần.

**Service Decomposition Rationale (Algorithm Olympics):** Agent-as-Service thắng 6/8 benchmark criteria — Nano-services loại vì latency est. 35s vượt NFR-P2, Monolith loại vì không đáp ứng independent module deployment.

### Project Structure

```
chatbot-gc/
├── packages/
│   └── chatbot-gc-core/           # Shared library (uv workspace)
│       ├── nl2sql/                # NL2SQL engine
│       ├── guardrail/             # SQL Guardrail (company_id enforcement)
│       ├── rag/                   # RAG retrieval
│       ├── confidence/            # Confidence scoring
│       ├── db/                    # Oracle 19c + 23ai connection pools
│       └── schemas/               # Pydantic models
├── services/
│   ├── orchestrator/              # :8000 — router + conversation store
│   │   ├── app/main.py
│   │   ├── app/router.py
│   │   └── Dockerfile
│   ├── agent-san-xuat/            # :8001 — Phase 1
│   │   ├── app/main.py
│   │   ├── app/agent.py
│   │   ├── app/golden_queries.py
│   │   └── Dockerfile
│   ├── agent-kho/                 # :8002 — Phase 2 (copy pattern)
│   ├── embedding/                 # :8010 — bge-m3 wrapper
│   │   └── Dockerfile
│   └── llm/                       # :11434 — Ollama/vLLM (GPU)
├── docker-compose.yml
├── docker-compose.dev.yml
└── pyproject.toml                  # uv workspace root
```

### Circuit Breakers (Bắt buộc)

| Service | Trigger | Fallback |
|---|---|---|
| LLM Service | 3 failures trong 60s | Cloud API (OpenAI/Claude) via LLM Abstraction Layer |
| Embedding Service | Timeout > 5s | Skip RAG, dùng Golden Query Library only |
| Oracle 23ai | Timeout > 3s | Skip Vector Search, dùng Golden Query Library only |

### Deployment Gate

`chatbot-gc-core` không được deploy nếu SQL Guardrail test suite fail — CI hard block. Mọi thay đổi Guardrail logic phải có unit test coverage trước khi merge.

### Adding a New Module Agent

```bash
cp -r services/agent-san-xuat services/agent-kho
# Customize agent.py + golden_queries.py
# Add service entry to docker-compose.yml
docker-compose up -d --build agent-kho
```

**Note:** Project initialization là story đầu tiên trong implementation phase.

## Core Architectural Decisions

_Các quyết định kỹ thuật cụ thể áp dụng xuyên suốt mọi service trong hệ thống._

### D1 — Oracle Connection Pool: min=1, max=3 per service

- **Decision:** Mỗi service dùng `oracledb.create_pool(min=1, max=3)` riêng
- **Rationale:** ≤10 concurrent users/company; pool chia nhỏ tránh connection starvation; Oracle 19c license cost per connection
- **Constraint:** `max_per_service × num_services` phải ≤ Oracle max_sessions limit

### D2 — Oracle DDL Scripts (không dùng ORM migration)

- **Decision:** Schema migration bằng versioned `.sql` files, chạy thủ công qua SQL*Plus hoặc CI script
- **Rationale:** Oracle DDL không transactional — Alembic/Flyway rollback không đáng tin trên Oracle; DBA thường yêu cầu review manual
- **Convention:** `migrations/V{n}__{description}.sql` — chạy theo thứ tự số version

### D3 — No Inter-Service Authentication (Docker Network Isolation)

- **Decision:** Services giao tiếp nội bộ qua Docker bridge network, không có JWT/API key giữa các service
- **Rationale:** Solo dev; Docker network đã isolate hoàn toàn; complexity không justify với ≤10 users
- **Security boundary:** Chỉ `orchestrator` exposed ra ngoài qua ORDS — tất cả agents ở internal network

### D4 — Docker Compose Secrets cho Credentials

- **Decision:** Oracle passwords, LLM API keys lưu trong Docker Compose secrets (file-based) — KHÔNG hardcode vào `.env` hoặc image
- **Rationale:** On-premise deployment; secrets không xuất hiện trong `docker inspect` hay logs
- **Pattern:** `docker-compose.yml` khai báo `secrets:`, mount vào container tại `/run/secrets/`

### D5 — URL Versioning: `/api/v1/` Prefix

- **Decision:** Tất cả API endpoints đều có prefix `/api/v1/`
- **Rationale:** Forward compatibility — cho phép breaking changes mà không break APEX integration cũ
- **Convention:** Orchestrator: `/api/v1/query`; Agent: `/api/v1/process`; Embedding: `/api/v1/embed`

### D6 — Shared Pydantic `ErrorResponse` trong `chatbot-gc-core`

- **Decision:** Tất cả services dùng chung `ErrorResponse` schema từ `chatbot-gc-core.schemas`
- **Rationale:** APEX expects consistent error format; debugging dễ hơn khi format đồng nhất
- **Schema:** `{ "error_code": str, "message": str, "request_id": str, "timestamp": datetime }`

### D7 — Structured JSON Logging to stdout

- **Decision:** Tất cả services log JSON structured ra stdout — Docker thu thập, không ghi file
- **Rationale:** Docker log driver quản lý rotation; JSON dễ parse bằng log aggregator sau này
- **Fields bắt buộc:** `timestamp`, `level`, `service`, `request_id`, `company_id`, `message`

### D8 — `/health` Endpoint Standard trên Mọi Service

- **Decision:** Mỗi service expose `GET /health` → `{ "status": "ok", "service": "...", "version": "..." }`
- **Rationale:** Docker Compose `healthcheck`, circuit breaker detection, monitoring
- **SLA:** `/health` phải respond < 100ms — không call DB hay external service

### D9 — `.env.{service}` Per-Service Config

- **Decision:** Mỗi service có file `.env.orchestrator`, `.env.agent-san-xuat`, v.v. — không share `.env` chung
- **Rationale:** Tránh leak config của service này sang service kia; dễ audit per-service secrets
- **Convention:** `.env.{service}.example` commit vào git; `.env.{service}` trong `.gitignore`

### D10 — HNSW Vector Index (Oracle 23ai)

- **Decision:** Dùng HNSW (Hierarchical Navigable Small World) index cho vector similarity search trên Oracle 23ai
- **Rationale:** HNSW tốt hơn IVF cho dataset nhỏ-vừa (<1M vectors); Oracle 23ai DBMS_VECTOR hỗ trợ native; latency < 3s (NFR-P3)
- **Config:** `ORGANIZATION INMEMORY NEIGHBOR GRAPH` — balance giữa build time và query accuracy


## Implementation Patterns & Consistency Rules

_Các pattern này ngăn AI agents tạo ra code không tương thích nhau. Mọi agent PHẢI tuân thủ._

### Naming Patterns

**Oracle DB (19c + 23ai):**

| Element | Convention | Ví dụ |
|---|---|---|
| Tables | `SCREAMING_SNAKE_CASE` | `CHATBOT_SESSIONS`, `RAG_SOURCES` |
| Columns | `SCREAMING_SNAKE_CASE` | `COMPANY_ID`, `CREATED_AT` |
| Primary key | Luôn là `ID` | Không dùng `SESSION_ID` trên bảng `SESSIONS` |
| Foreign keys | `FK_{TABLE}_{REF_TABLE}` | `FK_RAG_SOURCES_COMPANY` |
| Indexes | `IDX_{TABLE}_{COLUMN}` | `IDX_SESSIONS_COMPANY_ID` |
| Sequences | `SEQ_{TABLE}` | `SEQ_SESSIONS` |

**Python Code:**

| Element | Convention | Ví dụ |
|---|---|---|
| Files/modules | `snake_case.py` | `golden_queries.py` |
| Classes | `PascalCase` | `QueryRequest`, `AgentResponse` |
| Functions/variables | `snake_case` | `get_company_context()` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRIES = 3` |

**JSON Fields (API):**

- Tất cả fields: `snake_case` — `company_id`, `confidence_score`, `created_at`
- Booleans: prefix `is_*` — `is_verified`, `is_active`
- Timestamps: suffix `_at` — `created_at`, `updated_at`

**API Endpoints:**

- Nouns: plural, kebab-case — `/api/v1/rag-sources`, `/api/v1/golden-queries`
- Actions: POST verb — `POST /api/v1/query`, `POST /api/v1/embed`
- Health: `GET /health` (không prefix `/api/v1/`)

### Structure Patterns

**Service layout chuẩn (mỗi agent service):**

```
services/agent-{name}/
├── app/
│   ├── main.py            # FastAPI init, lifespan hooks, /health endpoint
│   ├── router.py          # Route definitions
│   ├── agent.py           # Core agent logic
│   ├── golden_queries.py  # Golden Query definitions
│   └── models.py          # Service-specific Pydantic models (extends core schemas)
├── tests/
│   ├── test_agent.py
│   └── test_router.py
├── pyproject.toml
├── Dockerfile
└── .env.agent-{name}.example
```

**Test location:** `tests/` tại service root — KHÔNG co-located với source files.

**Core library layout:**

```
packages/chatbot-gc-core/
├── src/chatbot_gc_core/
│   ├── nl2sql/
│   ├── guardrail/
│   ├── rag/
│   ├── confidence/
│   ├── db/
│   └── schemas/
└── tests/
```

### Format Patterns

**API Success Response:**

```json
{
  "data": { "...": "..." },
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": "2026-03-07T10:00:00Z"
}
```

**API Error Response (D6 — shared `ErrorResponse`):**

```json
{
  "error_code": "GUARDRAIL_001",
  "message": "company_id không hợp lệ hoặc bị thiếu",
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": "2026-03-07T10:00:00Z"
}
```

**Error Code Convention:** `{COMPONENT}_{3-digit-number}`

| Code | Meaning |
|---|---|
| `NL2SQL_001` | SQL generation failed |
| `NL2SQL_002` | Query decomposition failed |
| `GUARDRAIL_001` | company_id missing từ request |
| `GUARDRAIL_002` | company_id mismatch (SQL injection attempt) |
| `RAG_001` | Embedding service unavailable |
| `LLM_001` | LLM service timeout |
| `ORCH_001` | Không tìm thấy agent cho query |

**HTTP Status Codes:**

| Code | Khi nào dùng |
|---|---|
| `200` | Success |
| `400` | Invalid input (client error) |
| `401` | Missing session context headers |
| `403` | Guardrail block — company_id mismatch |
| `422` | Pydantic validation error |
| `503` | Circuit breaker open |

**DateTime:** ISO 8601 UTC — `2026-03-07T10:00:00Z` — luôn timezone-aware, không dùng Unix timestamp trong JSON.

### Communication Patterns

**Session Context Headers (ORDS → FastAPI):**

```
X-User-Id: {user_id}       # bắt buộc
X-Company-Id: {company_id} # CRITICAL — mandatory trên mọi request
X-Role: {role}             # bắt buộc
X-Dept-Id: {dept_id}       # optional
```

**Inter-Service Request Body (Orchestrator → Agent):**

```json
{
  "query": "Sản lượng tháng này là bao nhiêu?",
  "session_id": "uuid",
  "context": {
    "user_id": "U001",
    "company_id": "C001",
    "role": "manager",
    "dept_id": "D001"
  },
  "conversation_history": []
}
```

**Confidence Score Convention:**

| Source | Score | Hiển thị |
|---|---|---|
| Verified Answer | `1.0` | Kết quả xác nhận |
| Golden Query | `0.95` | Kết quả tin cậy |
| NL2SQL generated | `0.70–0.90` | Kết quả AI |
| RAG only | `0.50–0.80` | Kết quả tham khảo |
| < 0.50 | Từ chối | Lỗi — không đủ tin cậy |

Threshold:
- ≥ 0.80 → hiển thị kết quả bình thường
- 0.50–0.79 → hiển thị kèm cảnh báo "Kết quả có thể chưa chính xác"
- < 0.50 → trả về error, không hiển thị kết quả

### Process Patterns

**Oracle Bind Variables (MANDATORY — không được vi phạm):**

```python
# CORRECT — luôn dùng bind variables
await conn.execute(
    "SELECT * FROM ERP_TABLE WHERE COMPANY_ID = :company_id AND DEPT_ID = :dept_id",
    {"company_id": ctx.company_id, "dept_id": ctx.dept_id}
)

# FORBIDDEN — mọi hình thức string formatting
# await conn.execute(f"SELECT * FROM ERP_TABLE WHERE COMPANY_ID = '{company_id}'")
```

**Async Convention:**

| Operation | Pattern |
|---|---|
| Oracle DB calls | `async/await` với `oracledb` async mode |
| Inter-service HTTP | `httpx.AsyncClient` |
| CPU-bound (embedding) | `asyncio.run_in_executor(ThreadPoolExecutor, ...)` |
| LLM inference call | `async/await` với timeout |

**Logging Fields (D7 — bắt buộc):**

```json
{
  "timestamp": "2026-03-07T10:00:00Z",
  "level": "INFO",
  "service": "agent-san-xuat",
  "request_id": "uuid",
  "company_id": "C001",
  "message": "Query processed successfully"
}
```

### Enforcement Guidelines

**Tất cả AI agents PHẢI:**

1. Dùng bind variables cho MỌI Oracle query — không có exception
2. Extract `X-Company-Id` header ngay đầu handler — fail fast nếu thiếu
3. Return `ErrorResponse` schema (từ `chatbot-gc-core`) cho mọi error response
4. Log JSON structured với đủ 6 fields bắt buộc
5. Implement `/health` endpoint không call DB hay external service
6. Đặt tests trong `tests/` tại service root

**Anti-Patterns cần tránh:**

- `camelCase` trong JSON fields — dùng `snake_case`
- String formatting trong SQL — dùng bind variables
- Sync DB calls trong async route handlers
- Hardcode `company_id` trong SQL string
- Return raw exception message ra client — dùng `ErrorResponse`
- Custom error format per-service — dùng shared `ErrorResponse`


## Project Structure & Boundaries

### Complete Project Directory Structure

```
chatbot-gc/
├── .github/
│   └── workflows/
│       └── ci.yml                        # Hard block nếu Guardrail tests fail
├── packages/
│   └── chatbot-gc-core/                  # Shared library (uv workspace)
│       ├── src/chatbot_gc_core/
│       │   ├── db/
│       │   │   ├── oracle19c.py          # Connection pool Oracle 19c (ERP + Conv Store)
│       │   │   └── oracle23ai.py         # Connection pool Oracle 23ai (Vector + Cache)
│       │   ├── guardrail/
│       │   │   └── sql_guardrail.py      # company_id enforcement — DEPLOYMENT GATE
│       │   ├── nl2sql/
│       │   │   ├── engine.py             # Text-to-SQL (Qwen2.5-Coder 32B)
│       │   │   ├── decomposer.py         # Query Decomposition (FR10)
│       │   │   └── verified.py           # Verified Answers lookup (Oracle 23ai)
│       │   ├── rag/
│       │   │   ├── retriever.py          # Oracle 23ai HNSW similarity search
│       │   │   └── pipeline.py           # Embedding pipeline + index management
│       │   ├── confidence/
│       │   │   └── scorer.py             # Aggregated confidence scoring
│       │   ├── llm/
│       │   │   ├── base.py               # LLM Abstraction Layer interface
│       │   │   ├── local.py              # Ollama provider (Qwen2.5-Coder 32B)
│       │   │   └── cloud.py              # Cloud API fallback (circuit breaker)
│       │   └── schemas/
│       │       ├── request.py            # QueryRequest, AgentRequest
│       │       ├── response.py           # QueryResponse, AgentResponse
│       │       ├── context.py            # SessionContext (user_id, company_id, role, dept_id)
│       │       └── error.py              # ErrorResponse (D6)
│       ├── tests/
│       │   ├── test_guardrail.py         # DEPLOYMENT GATE — CI hard block
│       │   ├── test_nl2sql.py
│       │   ├── test_rag.py
│       │   └── test_confidence.py
│       └── pyproject.toml
├── services/
│   ├── orchestrator/                     # :8000 — Router + Conversation Store
│   │   ├── app/
│   │   │   ├── main.py                   # FastAPI init, lifespan, /health
│   │   │   ├── router.py                 # Agent routing (FR13–FR16)
│   │   │   ├── conversation.py           # Conversation Store write async (FR29–FR36)
│   │   │   ├── session.py                # Extract SessionContext từ ORDS headers
│   │   │   └── models.py
│   │   ├── tests/
│   │   │   ├── test_router.py
│   │   │   └── test_conversation.py
│   │   ├── pyproject.toml
│   │   ├── Dockerfile
│   │   └── .env.orchestrator.example
│   ├── agent-san-xuat/                   # :8001 — Module Sản Xuất (Phase 1)
│   │   ├── app/
│   │   │   ├── main.py                   # FastAPI init, lifespan, /health
│   │   │   ├── router.py                 # POST /api/v1/process
│   │   │   ├── agent.py                  # Verified → Golden → NL2SQL → RAG pipeline
│   │   │   ├── golden_queries.py         # Golden Query Library — module Sản Xuất
│   │   │   └── models.py
│   │   ├── tests/
│   │   │   ├── test_agent.py
│   │   │   └── test_golden_queries.py
│   │   ├── pyproject.toml
│   │   ├── Dockerfile
│   │   └── .env.agent-san-xuat.example
│   ├── embedding/                        # :8010 — bge-m3 wrapper
│   │   ├── app/
│   │   │   ├── main.py
│   │   │   ├── router.py                 # POST /api/v1/embed, POST /api/v1/index
│   │   │   └── models.py
│   │   ├── tests/
│   │   │   └── test_embedding.py
│   │   ├── pyproject.toml
│   │   ├── Dockerfile
│   │   └── .env.embedding.example
│   └── llm/                              # :11434 — Ollama (no custom code)
│       └── Dockerfile                    # FROM ollama/ollama, pull qwen2.5-coder:32b
├── migrations/
│   ├── oracle19c/
│   │   ├── V001__create_chatbot_sessions.sql
│   │   ├── V002__create_conversation_messages.sql
│   │   └── V003__create_rag_sources.sql
│   └── oracle23ai/
│       ├── V001__create_verified_answers.sql
│       ├── V002__create_rag_embeddings.sql
│       └── V003__create_semantic_cache.sql
├── scripts/
│   ├── run_migrations.sh                 # Chạy DDL scripts theo thứ tự version
│   └── seed_golden_queries.py           # Seed initial Golden Queries
├── docs/
│   └── adr/
│       └── ADR-001-agent-as-service.md
├── docker-compose.yml                    # Production
├── docker-compose.dev.yml                # Development (bind mounts)
├── docker-compose.test.yml               # CI testing
└── pyproject.toml                        # uv workspace root
```

### Architectural Boundaries

**Network Boundaries:**

| Boundary | Nguồn | Đích | Protocol |
|---|---|---|---|
| Public | ORDS (từ APEX 24.2) | Orchestrator :8000 | HTTPS REST |
| Internal Routing | Orchestrator | Agents :8001–800x | HTTP REST (Docker bridge) |
| AI Inference | Agents | LLM :11434, Embedding :8010 | HTTP REST (Docker bridge) |
| Database | Tất cả services | Oracle 19c :1521, 23ai :1522 | TCP (Docker bridge) |

**Security Boundary:** Chỉ Orchestrator exposed ra ngoài. Agents, LLM, Embedding không có public port.

### Requirements to Structure Mapping

**FR Category → File Mapping:**

| FR Category | File(s) |
|---|---|
| FR1–FR7 Conversational Query | `orchestrator/conversation.py`, `chatbot-gc-core/rag/retriever.py`, `confidence/scorer.py` |
| FR8–FR12 NL2SQL Engine | `chatbot-gc-core/nl2sql/engine.py`, `nl2sql/decomposer.py`, `nl2sql/verified.py`, `agent-*/golden_queries.py` |
| FR13–FR16 Agent Orchestration | `orchestrator/router.py`, `chatbot-gc-core/llm/base.py` |
| FR17–FR21 Data Security | `chatbot-gc-core/guardrail/sql_guardrail.py`, `orchestrator/session.py` |
| FR22–FR28 RAG Management | `embedding/app/router.py`, `chatbot-gc-core/rag/pipeline.py` |
| FR29–FR36 Conversation Store | `orchestrator/conversation.py`, `migrations/oracle19c/` |

**Cross-Cutting Concerns → Location:**

| Concern | Location |
|---|---|
| Tenant Isolation | `chatbot-gc-core/guardrail/` — inject + validate mọi SQL |
| Session Context | `orchestrator/session.py` → propagate qua `SessionContext` object |
| Confidence Scoring | `chatbot-gc-core/confidence/scorer.py` — aggregate từ mọi source |
| Circuit Breaker | `chatbot-gc-core/llm/base.py` — wrap mọi external call |
| Audit Trail | `orchestrator/conversation.py` — async write, không blocking response |
| Vietnamese NLP | `chatbot-gc-core/nl2sql/engine.py` — prompt construction |

### Data Flow

**Happy Path (NL2SQL):**

```
APEX → ORDS headers → Orchestrator :8000
  └── session.py: extract SessionContext (X-Company-Id, X-User-Id, X-Role)
  └── router.py: route to agent-san-xuat :8001
      └── agent.py:
          1. verified.py: Verified Answers lookup (Oracle 23ai) → [miss]
          2. golden_queries.py: Golden Query match → [miss]
          3. engine.py: NL2SQL generate (LLM :11434)
          4. sql_guardrail.py: inject + validate company_id
          5. oracle19c.py: execute SQL (bind variables)
          6. retriever.py: RAG augment (Oracle 23ai HNSW)
          7. scorer.py: calculate confidence score
          └── return AgentResponse
  └── conversation.py: async write to CHATBOT_SESSIONS (Oracle 19c)
  └── return QueryResponse to APEX
```

### Development Workflow

**Adding a new module (e.g., agent-kho):**

```bash
cp -r services/agent-san-xuat services/agent-kho
# Sửa golden_queries.py cho module Kho
# Sửa .env.agent-kho.example
# Thêm service vào docker-compose.yml
# Thêm route vào orchestrator/router.py
docker-compose up -d --build agent-kho
```

**Running migrations:**

```bash
./scripts/run_migrations.sh oracle19c   # ERP + Conversation Store schema
./scripts/run_migrations.sh oracle23ai  # Vector + Cache + Verified Answers schema
```

**CI/CD Gate:**

```yaml
# .github/workflows/ci.yml — chạy khi có thay đổi trong chatbot-gc-core/
- run: cd packages/chatbot-gc-core && uv run pytest tests/test_guardrail.py
  # FAIL → block deployment
```


## Architecture Validation Results

### Coherence Validation ✅

**Decision Compatibility — PASS:**

- Python FastAPI + oracledb async + Pydantic v2 + uv → fully compatible
- Oracle 19c + Oracle 23ai dual connection pool (D1) → tách biệt hoàn toàn, không conflict
- Ollama :11434 + bge-m3 :8010 → đều REST HTTP, no protocol conflict
- Circuit Breaker + LLM Abstraction Layer → cùng nằm ở `chatbot-gc-core/llm/base.py`, reinforcing nhau
- HNSW (D10) + Oracle 23ai DBMS_VECTOR → native support, không cần external vector library
- No inter-service auth (D3) + chỉ Orchestrator exposed public → security boundary nhất quán

**Pattern Consistency — PASS:**

- Python `snake_case` + Oracle `SCREAMING_SNAKE_CASE` → hai lớp tách biệt, không conflict
- `ErrorResponse` D6 + HTTP status codes → format nhất quán across tất cả services
- Bind variables (Process Patterns) + SQL Guardrail (step-03) → reinforcing nhau, không contradictory

**Structure Alignment — PASS:**

- `chatbot-gc-core/guardrail/` → maps FR17–FR21 Data Security
- `orchestrator/session.py` → Session Context cross-cutting concern
- `migrations/` folder → Oracle DDL D2
- `.env.{service}.example` per service → D9

### Requirements Coverage Validation ✅

**Functional Requirements (36 FRs):**

| FR Category | Coverage |
|---|---|
| FR1–FR7 Conversational Query | `orchestrator/conversation.py` + `rag/retriever.py` + `confidence/scorer.py` |
| FR8–FR12 NL2SQL Engine | `nl2sql/engine.py` + `decomposer.py` + `verified.py` + `agent-*/golden_queries.py` |
| FR13–FR16 Agent Orchestration | `orchestrator/router.py` + `llm/base.py` + Docker zero-downtime |
| FR17–FR21 Data Security | `guardrail/sql_guardrail.py` + `session.py` + bind variables pattern |
| FR22–FR28 RAG Management | `embedding/app/router.py` (CRUD) + `rag/pipeline.py` |
| FR29–FR36 Conversation Store | `orchestrator/conversation.py` + `migrations/oracle19c/` |

**Non-Functional Requirements (15 NFRs):**

| NFR | Architecture Coverage |
|---|---|
| P1 Simple < 10s | Verified Answers (Oracle 23ai instant) + Golden Query (pre-built SQL) |
| P2 Complex < 30s | `nl2sql/decomposer.py` async pipeline |
| P3 RAG < 3s | HNSW D10 + Oracle 23ai native |
| P4 UI non-blocking | Conversation Store async write (không block response) |
| S1 100% company_id | Guardrail DEPLOYMENT GATE + `session.py` + bind variables |
| S2 Bind variables only | Process Patterns — mandatory rule, anti-pattern documented |
| S3 On-premise LLM | `llm/local.py` (Ollama/Qwen2.5-Coder 32B) |
| R1 ≥99% availability | Docker Compose restart policy + circuit breakers |
| R2 Circuit breaker < 5s | Circuit Breakers table với explicit triggers và fallbacks |
| R3 Audit trail never lost | Conversation Store async write — separate từ response path |
| DI1 ≥90% SQL correctness | Golden Query Library + NL2SQL engine |
| DI2 ≥95% routing accuracy | `orchestrator/router.py` |
| DI3 100% Golden Query | `agent-*/golden_queries.py` deterministic |
| SC1 ≥10 concurrent | Connection pool D1 (min=1, max=3 per service) |
| SC3 Zero-downtime add | `docker-compose up -d --build agent-kho` pattern |

### Gap Analysis Results

**Important Gaps (2 — addressed before finalization):**

**GAP-1 RESOLVED: Semantic Cache implementation file**
- Oracle 23ai Semantic Cache có migration (`V003__create_semantic_cache.sql`) nhưng thiếu implementation
- **Fix applied:** Thêm `chatbot-gc-core/src/chatbot_gc_core/rag/cache.py` vào project structure

**GAP-2 RESOLVED: RAG Source CRUD endpoints**
- FR22–FR28 yêu cầu CRUD cho RAG Sources nhưng `embedding/router.py` chưa đủ
- **Fix applied:** Thêm `POST /api/v1/rag-sources`, `GET /api/v1/rag-sources`, `DELETE /api/v1/rag-sources/{id}` vào embedding service

**Nice-to-Have (deferred):**
- Analytics aggregation (FR35–FR36): stdout JSON logs đủ cho Phase 1 — add log aggregator (Grafana Loki hoặc ELK) trong Phase 2 nếu cần

### Updated Project Structure (Post-Gap Fix)

`chatbot-gc-core/rag/` now includes:

```
rag/
├── retriever.py   # Oracle 23ai HNSW similarity search
├── pipeline.py    # Embedding pipeline + index management
└── cache.py       # Semantic Cache lookup/write (Oracle 23ai)  ← ADDED
```

`embedding/app/router.py` now includes:

```
POST   /api/v1/embed              # Generate embedding vector
POST   /api/v1/index              # Index document into Oracle 23ai
POST   /api/v1/rag-sources        # Upload new RAG source      ← ADDED
GET    /api/v1/rag-sources        # List RAG sources           ← ADDED
DELETE /api/v1/rag-sources/{id}   # Delete RAG source          ← ADDED
```

### Architecture Completeness Checklist

**Requirements Analysis ✅**
- [x] 36 FRs phân loại và mapped to implementation locations
- [x] 15 NFRs addressed với concrete architectural mechanisms
- [x] Scale: Enterprise, Solo dev, ≤10 concurrent users/company
- [x] Technical constraints: Oracle 19c/23ai, APEX/ORDS, Local LLM — fully addressed

**Architectural Decisions ✅**
- [x] D1–D10 documented với rationale và constraints
- [x] Circuit Breakers với explicit triggers và fallback strategies
- [x] LLM Abstraction Layer (local ↔ cloud swap via config)
- [x] SQL Guardrail + DEPLOYMENT GATE CI hard block

**Implementation Patterns ✅**
- [x] Naming conventions: Oracle, Python, JSON, API endpoints
- [x] Structure patterns: per-service layout, test location, core library
- [x] Format patterns: success/error response, error codes, datetime, HTTP status
- [x] Communication patterns: session headers, inter-service body, confidence thresholds
- [x] Process patterns: bind variables, async convention, logging fields, anti-patterns

**Project Structure ✅**
- [x] Complete directory tree với annotations
- [x] FR → file mapping (tất cả 6 categories)
- [x] Cross-cutting concerns → location mapping
- [x] Data flow: happy path documented end-to-end
- [x] GAP-1 fixed: `rag/cache.py` added
- [x] GAP-2 fixed: RAG Source CRUD endpoints specified

### Architecture Readiness Assessment

**Overall Status: READY FOR IMPLEMENTATION ✅**

**Confidence Level: HIGH**

**Key Strengths:**
1. SQL Guardrail với DEPLOYMENT GATE CI block — security không thể bypass khi deploy
2. Agent-as-Service pattern — zero-downtime module addition bằng `docker-compose up -d --build`
3. Shared `chatbot-gc-core` library — code reuse mà không inter-service coupling
4. LLM Abstraction Layer từ ngày đầu — cloud fallback sẵn sàng khi local LLM fail
5. Dual Oracle architecture — separation of concerns (ERP data vs AI infrastructure)

**Areas for Future Enhancement (Phase 2+):**
- Migrate REST → gRPC khi team lớn hơn hoặc latency trở thành bottleneck
- Add log aggregation (Grafana Loki) cho analytics FR35–FR36
- Add Prometheus metrics endpoint `/metrics` cho monitoring
- Consider Redis cache layer nếu Oracle 23ai Semantic Cache không đủ TTL flexibility

### Implementation Handoff

**AI Agent Guidelines:**
- Theo đúng D1–D10 architectural decisions — không improvise
- Dùng `chatbot-gc-core` schemas cho tất cả request/response models
- Mọi SQL query phải qua `sql_guardrail.py` trước khi execute
- Log JSON structured với đủ 6 fields bắt buộc (D7)
- Test trong `tests/` folder tại service root — không co-located

**First Implementation Priority:**
```bash
# Story 1: Project Initialization
uv init chatbot-gc
cd chatbot-gc
uv init packages/chatbot-gc-core --lib
uv init services/orchestrator
uv init services/agent-san-xuat
uv init services/embedding
# Setup uv workspace pyproject.toml
# Setup Docker Compose skeleton
```

