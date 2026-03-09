---
stepsCompleted: [1, 2, 3]
status: complete
inputDocuments: ['prd.md', 'architecture.md']
---

# chatbot_gc - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for chatbot_gc, decomposing the requirements from the PRD and Architecture into implementable stories.

## Requirements Inventory

### Functional Requirements

FR1: User có thể gửi câu hỏi nghiệp vụ bằng tiếng Việt tự nhiên và nhận câu trả lời bằng tiếng Việt
FR2: User có thể hỏi câu hỏi cross-module và nhận câu trả lời tổng hợp từ nhiều nguồn data trong một response duy nhất
FR3: System trả về confidence level (HIGH/MEDIUM/LOW) kèm theo mỗi câu trả lời
FR4: System trả về source citation (bảng nào, RAG nào được dùng) kèm theo câu trả lời
FR5: User có thể xem lại conversation history trong phiên làm việc
FR6: System xử lý được viết tắt nội bộ, câu không đầy đủ, và lỗi chính tả tiếng Việt trong câu hỏi
FR7: System trả về thông báo rõ ràng khi câu hỏi nằm ngoài scope của agents hiện có
FR8: System có thể sinh SQL từ câu hỏi tiếng Việt tự nhiên dựa trên RAG Sources được cung cấp
FR9: System có thể trả lời câu hỏi trực tiếp từ Golden Query Library khi câu hỏi khớp với verified query
FR10: System có thể decompose câu hỏi phức tạp thành nhiều sub-queries và tổng hợp kết quả thành một câu trả lời
FR11: System chỉ thực thi SELECT queries — không thực thi INSERT/UPDATE/DELETE *(MVP)*
FR12: User có thể thực hiện WRITE operations qua hội thoại với confirmation step trước khi commit *(Phase 2)*
FR13: System tự động phân loại câu hỏi và route đến đúng module agent
FR14: System fallback yêu cầu user xác nhận module khi routing confidence thấp
FR15: Admin có thể thêm và cấu hình module agents mới mà không cần thay đổi core framework
FR16: Admin có thể cấu hình LLM provider mà không cần thay đổi application code
FR17: System tự động inject `company_id` từ session vào mọi SQL query
FR18: System từ chối thực thi bất kỳ SQL query nào thiếu `company_id` filter
FR19: System chỉ dùng parameterized queries — không hardcode giá trị business trong SQL
FR20: System áp dụng phân quyền data của user theo đúng quyền ERP đã được cấu hình — không tạo lớp phân quyền riêng
FR21: System xử lý gracefully khi LLM/GPU server không khả dụng — không treo indefinitely
FR22: Module Owner có thể tạo mới RAG Source cho module mình phụ trách
FR23: Module Owner có thể xem, chỉnh sửa, và xóa RAG Sources trong module mình phụ trách
FR24: Module Owner có thể trigger embedding cho RAG Source sau khi tạo hoặc chỉnh sửa
FR25: Module Owner có thể upload file làm RAG Source
FR26: Module Owner có thể tìm kiếm và lọc RAG Sources theo module
FR27: Admin có thể quản lý RAG Sources của tất cả modules
FR28: System trả lời câu hỏi về quy trình và chính sách từ tài liệu nội bộ (PDF, Word) *(Phase 3)*
FR29: System lưu toàn bộ conversation (câu hỏi, SQL generated, kết quả, confidence, timestamp) cho mọi request
FR30: Admin có thể xem conversation logs với SQL trace đầy đủ cho từng response
FR31: Admin có thể xem analytics dashboard với agent performance, failure rate, confidence distribution *(Phase 2)*
FR32: System tự động nhóm failed queries theo pattern để guide cải thiện RAG *(Phase 2)*
FR33: System gửi notification đến Module Owner khi fail rate của agent vượt ngưỡng *(Phase 2)*
FR34: System nhận APEX session context (user_id, company_id, role, dept_id) trên mọi request và sử dụng để enforce isolation
FR35: System expose REST API cho APEX UI thông qua ORDS
FR36: System gợi ý câu hỏi follow-up liên quan đến câu trả lời hiện tại *(Phase 3)*

### NonFunctional Requirements

NFR-P1: Simple queries (single-module, không decomposition) phải trả về kết quả trong < 10 giây từ lúc user submit
NFR-P2: Complex queries (cross-module, Query Decomposition) phải trả về kết quả trong < 30 giây
NFR-P3: RAG vector retrieval phải hoàn thành trong < 3 giây (không tính LLM inference time)
NFR-P4: APEX Chat UI không được block user input trong khi chờ response — phải có loading indicator
NFR-S1: company_id filter phải có mặt trong 100% SQL queries thực thi — enforced tại SQL Guardrail layer, độc lập với AI logic
NFR-S2: Mọi SQL phải dùng bind variables — không interpolate giá trị user input trực tiếp vào SQL string
NFR-S3: User input, session tokens, và credentials không được ghi vào application logs ở dạng plain text
NFR-S4: Toàn bộ LLM inference và data storage phải on-premise trong production — không có outbound call đến external AI API trừ khi admin cấu hình rõ ràng failover
NFR-R1: System availability ≥ 99% trong giờ làm việc (7:00–18:00, ngày trong tuần)
NFR-R2: Khi LLM/GPU server không khả dụng, system phải trả về error message trong < 5 giây — circuit breaker không để request treo
NFR-R3: Conversation Store phải ghi nhận mọi request kể cả khi response thất bại — audit trail không được mất
NFR-D1: Mỗi module agent phải đạt ≥ 90% SQL correctness trên golden test set (≥ 50 câu hỏi) trước khi deploy
NFR-D2: Agent routing accuracy ≥ 95% trên test set 100+ câu hỏi cross-module
NFR-D3: Golden Query Library (Verified Answers) phải trả về kết quả chính xác 100% cho các câu hỏi đã verify
NFR-SC1: System phải xử lý được ≥ 10 concurrent users per company với response time không tăng quá 50% so với single-user baseline
NFR-SC2: Thêm module agent mới không yêu cầu downtime cho các agents đang chạy
NFR-SC3: Vector retrieval time phải < 2 giây khi RAG Store có ≤ 10,000 chunks per company

### Additional Requirements

**From Architecture — Project Setup (affects Epic 1 Story 1):**
- Starter: Custom uv workspace init — `uv init chatbot-gc` + `uv init packages/chatbot-gc-core --lib` + `uv init services/orchestrator` + `uv init services/agent-san-xuat` + `uv init services/embedding`
- Docker Compose setup: `docker-compose.yml` (production) + `docker-compose.dev.yml` (development) + `docker-compose.test.yml` (CI)
- Per-service `.env.{service}.example` files committed to git; actual `.env.{service}` in `.gitignore`

**From Architecture — Database Setup:**
- Oracle 19c DDL migrations: `V001__create_chatbot_sessions.sql`, `V002__create_conversation_messages.sql`, `V003__create_rag_sources.sql`
- Oracle 23ai DDL migrations: `V001__create_verified_answers.sql`, `V002__create_rag_embeddings.sql`, `V003__create_semantic_cache.sql`
- `scripts/run_migrations.sh` — run DDL scripts in version order

**From Architecture — Core Infrastructure:**
- Oracle connection pools: min=1, max=3 per service (D1) — separate pools for Oracle 19c and 23ai
- `/health` endpoint on ALL services — must respond < 100ms, no DB calls
- Structured JSON logging: 6 mandatory fields (timestamp, level, service, request_id, company_id, message)
- HNSW vector index on Oracle 23ai for RAG retrieval

**From Architecture — Security (DEPLOYMENT GATE):**
- SQL Guardrail (`sql_guardrail.py`) with CI hard block: `pytest tests/test_guardrail.py` must pass before any deploy
- LLM Abstraction Layer: `llm/base.py` + `llm/local.py` + `llm/cloud.py` — swap local ↔ cloud via config change only

**From Architecture — Shared Library (`chatbot-gc-core`):**
- `schemas/` — shared Pydantic models: `QueryRequest`, `AgentRequest`, `QueryResponse`, `AgentResponse`, `SessionContext`, `ErrorResponse`
- `db/` — Oracle connection pool management (oracle19c.py, oracle23ai.py)
- `confidence/scorer.py` — aggregated confidence scoring
- `rag/cache.py` — Semantic Cache lookup/write (Oracle 23ai)

### FR Coverage Map

FR1: Epic 2 — User gửi câu hỏi tiếng Việt, nhận câu trả lời tiếng Việt
FR2: Epic 3 — Cross-module query, nhận câu trả lời tổng hợp
FR3: Epic 2 — System trả về confidence level (HIGH/MEDIUM/LOW)
FR4: Epic 3 — System trả về source citation (bảng nào, RAG nào)
FR5: Epic 3 — User xem conversation history trong phiên
FR6: Epic 2 — System xử lý viết tắt, câu không đầy đủ, lỗi chính tả tiếng Việt
FR7: Epic 2 — System trả về thông báo khi câu hỏi ngoài scope
FR8: Epic 2 — System sinh SQL từ câu hỏi tiếng Việt dựa trên RAG Sources
FR9: Epic 2 — System trả lời từ Golden Query Library khi khớp
FR10: Epic 3 — System decompose câu hỏi phức tạp thành sub-queries
FR11: Epic 2 — System chỉ thực thi SELECT queries (MVP)
FR12: Epic 6 — WRITE operations qua hội thoại với confirmation (Phase 2)
FR13: Epic 2 — System tự động route câu hỏi đến đúng module agent
FR14: Epic 2 — System fallback xác nhận module khi routing confidence thấp
FR15: Epic 5 — Admin thêm/cấu hình module agents mới không cần thay đổi core
FR16: Epic 5 — Admin cấu hình LLM provider không cần thay đổi code
FR17: Epic 1 — System inject company_id từ session vào mọi SQL query
FR18: Epic 1 — System từ chối SQL query thiếu company_id filter
FR19: Epic 1 — System chỉ dùng parameterized queries
FR20: Epic 2 — System áp dụng phân quyền data theo quyền ERP
FR21: Epic 2 — System xử lý gracefully khi LLM/GPU không khả dụng
FR22: Epic 4 — Module Owner tạo mới RAG Source
FR23: Epic 4 — Module Owner xem, chỉnh sửa, xóa RAG Sources
FR24: Epic 4 — Module Owner trigger embedding sau tạo/chỉnh sửa
FR25: Epic 4 — Module Owner upload file làm RAG Source
FR26: Epic 4 — Module Owner tìm kiếm và lọc RAG Sources theo module
FR27: Epic 4 — Admin quản lý RAG Sources của tất cả modules
FR28: Epic 7 — System trả lời từ tài liệu nội bộ PDF/Word (Phase 3)
FR29: Epic 2 — System lưu toàn bộ conversation vào Conversation Store
FR30: Epic 5 — Admin xem conversation logs với SQL trace đầy đủ
FR31: Epic 6 — Admin xem analytics dashboard (Phase 2)
FR32: Epic 6 — System tự động nhóm failed queries theo pattern (Phase 2)
FR33: Epic 6 — System gửi notification đến Module Owner khi fail rate cao (Phase 2)
FR34: Epic 1 — System nhận APEX session context trên mọi request
FR35: Epic 1 — System expose REST API cho APEX UI qua ORDS
FR36: Epic 7 — System gợi ý câu hỏi follow-up (Phase 3)

## Epic List

### Epic 1: Foundation & Core Security Infrastructure *(Phase 1)*

IT team có thể deploy toàn bộ hệ thống với tenant isolation và SQL Guardrail hoạt động từ ngày đầu — nền tảng bắt buộc cho mọi epic sau.

**FRs covered:** FR17, FR18, FR19, FR34, FR35

**Architecture setup included:**
- uv workspace monorepo: `chatbot-gc` root + `chatbot-gc-core` library + services
- `chatbot-gc-core` shared library: schemas (Pydantic models), DB connection pools, SQL Guardrail (DEPLOYMENT GATE), LLM Abstraction Layer
- Oracle 19c DDL migrations: CHATBOT_SESSIONS, CONVERSATION_MESSAGES, RAG_SOURCES
- Oracle 23ai DDL migrations: VERIFIED_ANSWERS, RAG_EMBEDDINGS, SEMANTIC_CACHE
- Docker Compose setup (production + dev + test)
- `/health` endpoint standard trên tất cả services
- Structured JSON logging (6 mandatory fields)
- ORDS REST integration với APEX session context propagation

---

### Epic 2: Conversational Query Engine — Module Sản Xuất *(Phase 1)*

Quản lý Sản Xuất (Anh Tuấn) có thể hỏi câu hỏi nghiệp vụ tiếng Việt và nhận câu trả lời chính xác từ ERP Oracle 19c — bao gồm Golden Query Library (50+ verified queries) và NL2SQL engine với confidence scoring.

**FRs covered:** FR1, FR3, FR6, FR7, FR8, FR9, FR11, FR13, FR14, FR20, FR21, FR29

---

### Epic 3: Advanced Queries — Cross-Module & Source Transparency *(Phase 1)*

User có thể hỏi câu hỏi phức tạp spanning nhiều bảng/module, nhận câu trả lời tổng hợp với source citation, và xem lại conversation history trong phiên làm việc.

**FRs covered:** FR2, FR4, FR5, FR10

---

### Epic 4: RAG Knowledge Base Management *(Phase 1)*

Module Owner (Chị Mai) có thể tạo, chỉnh sửa, xóa RAG Sources trên APEX, upload file, trigger embedding — xây dựng và duy trì knowledge base của agent mà không cần can thiệp kỹ thuật.

**FRs covered:** FR22, FR23, FR24, FR25, FR26, FR27

---

### Epic 5: Admin Observability & System Management *(Phase 1)*

Admin (Gia Huy) có thể xem conversation logs với SQL trace đầy đủ cho từng response, thêm module agents mới, và cấu hình LLM provider — mà không cần thay đổi application code.

**FRs covered:** FR15, FR16, FR30

---

### Epic 6: Analytics, Smart Monitoring & Write Operations *(Phase 2)*

Admin và Module Owner có thể theo dõi system health tự động qua analytics dashboard, nhận alert khi agent cần cải thiện, và user có thể thực hiện WRITE operations qua hội thoại với confirmation step.

**FRs covered:** FR12, FR31, FR32, FR33

---

### Epic 7: Document Knowledge Assistant *(Phase 3)*

User có thể hỏi câu hỏi về quy trình và chính sách nội bộ từ tài liệu PDF/Word thông qua Document RAG pipeline, và nhận suggested follow-up questions thông minh.

**FRs covered:** FR28, FR36

## Epic 1: Foundation & Core Security Infrastructure *(Phase 1)*

IT team có thể deploy toàn bộ hệ thống với tenant isolation và SQL Guardrail hoạt động từ ngày đầu — nền tảng bắt buộc cho mọi epic sau.

**FRs covered:** FR17, FR18, FR19, FR34, FR35
**NFRs addressed:** NFR-S1, NFR-S2, NFR-S4, NFR-R1, NFR-R2

---

### Story 1.1: Project Workspace & Repository Setup

As a **developer (Gia Huy)**,
I want the monorepo initialized with uv workspaces, service scaffolding, and Docker Compose configuration,
So that all services can be developed and deployed in an organized, reproducible environment.

**Acceptance Criteria:**

**Given** a fresh development environment with uv installed
**When** the workspace setup is complete
**Then** directories `packages/chatbot-gc-core/`, `services/orchestrator/`, `services/agent-san-xuat/`, `services/embedding/`, `services/llm/` exist with valid `pyproject.toml` files
**And** root `pyproject.toml` declares a uv workspace with all packages and services as members
**And** `docker-compose.yml`, `docker-compose.dev.yml`, `docker-compose.test.yml` are created with correct service definitions and port mappings
**And** `.env.orchestrator.example`, `.env.agent-san-xuat.example`, `.env.embedding.example` files exist and are committed
**And** `uv sync` from root installs all dependencies without errors
**And** `.github/workflows/ci.yml` skeleton exists with placeholder for Guardrail test gate

---

### Story 1.2: Shared Core Library — Pydantic Schemas & Oracle Connection Pools

As a **developer**,
I want the `chatbot-gc-core` shared library with consistent Pydantic models and Oracle connection pool factories,
So that all services share the same data contracts and database access pattern without code duplication.

**Acceptance Criteria:**

**Given** the `chatbot-gc-core` library is installed as a uv workspace dependency
**When** any service imports from `chatbot_gc_core.schemas`
**Then** `QueryRequest`, `AgentRequest`, `QueryResponse`, `AgentResponse`, `SessionContext`, `ErrorResponse` models are importable and validate correctly
**And** `ErrorResponse` has fields: `error_code: str`, `message: str`, `request_id: str`, `timestamp: datetime`
**And** `SessionContext` has fields: `user_id: str`, `company_id: str`, `role: str`, `dept_id: Optional[str]`
**When** `chatbot_gc_core.db.oracle19c.create_pool(config)` is called
**Then** it returns an `oracledb` async connection pool with `min=1, max=3`
**And** a separate `oracle23ai.create_pool(config)` works identically for the 23ai database
**And** `pytest packages/chatbot-gc-core/tests/` passes with at least 1 unit test per schema model

---

### Story 1.3: SQL Guardrail & Tenant Isolation (DEPLOYMENT GATE)

As a **system**,
I want the SQL Guardrail layer to validate and inject `company_id` on every Oracle query,
So that tenant data isolation is guaranteed at the infrastructure level, independently of AI logic.

**Acceptance Criteria:**

**Given** a SQL query string and a `SessionContext` with valid `company_id`
**When** `sql_guardrail.validate_and_inject(sql, context)` is called
**Then** it returns the query with `:company_id` bind variable correctly injected
**And** the returned `params` dict includes `{"company_id": context.company_id, ...}`

**Given** a `SessionContext` with `company_id = None` or missing
**When** `validate_and_inject` is called
**Then** it raises `GuardrailError` with `error_code="GUARDRAIL_001"`

**Given** a SQL query that attempts string interpolation of company_id
**When** Guardrail detects the pattern
**Then** it raises `GuardrailError` with `error_code="GUARDRAIL_002"`

**And** `pytest packages/chatbot-gc-core/tests/test_guardrail.py` passes 100%
**And** CI pipeline (`ci.yml`) blocks deployment if `test_guardrail.py` fails

---

### Story 1.4: LLM Abstraction Layer

As a **developer**,
I want the LLM Abstraction Layer with local (Ollama) and cloud (OpenAI/Claude) providers behind a common interface,
So that I can swap LLM providers via config change without modifying any application code.

**Acceptance Criteria:**

**Given** `LLM_PROVIDER=local` in service config
**When** `llm_client.complete(prompt, model)` is called
**Then** it sends the request to Ollama at `http://llm:11434/api/generate` with `model=qwen2.5-coder:32b`
**And** response is returned as a standard `LLMResponse` object

**Given** the Ollama service fails 3 times within 60 seconds
**When** circuit breaker opens
**Then** subsequent calls raise `LLMServiceError(error_code="LLM_001")` within 5 seconds (NFR-R2)

**Given** `LLM_PROVIDER=cloud` in config with API key set
**When** `llm_client.complete(prompt, model)` is called
**Then** it calls the configured cloud provider (OpenAI or Claude API)
**And** `base.py` `LLMClient` interface is identical regardless of provider — no caller code change needed

---

### Story 1.5: Oracle DDL Migrations

As a **developer**,
I want all Oracle DDL migration scripts for both 19c and 23ai databases with a run script,
So that the database schema is reproducibly created in any environment.

**Acceptance Criteria:**

**Given** Oracle 19c connection is available
**When** `./scripts/run_migrations.sh oracle19c` is executed
**Then** tables `CHATBOT_SESSIONS`, `CONVERSATION_MESSAGES`, `RAG_SOURCES` are created with correct columns
**And** all tables include `COMPANY_ID VARCHAR2(50) NOT NULL` column
**And** indexes `IDX_SESSIONS_COMPANY_ID`, `IDX_CONV_MESSAGES_SESSION_ID` are created
**And** script is idempotent — re-running does not error if tables already exist

**Given** Oracle 23ai connection is available
**When** `./scripts/run_migrations.sh oracle23ai` is executed
**Then** tables `VERIFIED_ANSWERS`, `RAG_EMBEDDINGS`, `SEMANTIC_CACHE` are created
**And** HNSW vector index is created on `RAG_EMBEDDINGS.EMBEDDING` column with `ORGANIZATION INMEMORY NEIGHBOR GRAPH`
**And** all tables include `COMPANY_ID` column with NOT NULL constraint

---

### Story 1.6: APEX/ORDS Integration & Session Context Propagation

As an **APEX user**,
I want the system to receive and validate my session context via ORDS headers on every API request,
So that all requests are properly authenticated and tenant-isolated without any extra login.

**Acceptance Criteria:**

**Given** an APEX page makes a REST call via ORDS with headers `X-User-Id`, `X-Company-Id`, `X-Role`
**When** the Orchestrator FastAPI receives the request
**Then** `session.py` extracts these into a `SessionContext` object with correct field mapping
**And** the `SessionContext` is available to all downstream handlers via FastAPI dependency injection

**Given** a request arrives without `X-Company-Id` header
**When** the session middleware processes it
**Then** it returns HTTP 401 with `ErrorResponse(error_code="GUARDRAIL_001")`

**Given** all services are running
**When** `GET /health` is called on any service
**Then** each returns `{"status": "ok", "service": "<name>", "version": "<version>"}` within 100ms
**And** the `/health` endpoint does NOT call the database or any external service


## Epic 2: Conversational Query Engine — Module Sản Xuất *(Phase 1)*

Quản lý Sản Xuất (Anh Tuấn) có thể hỏi câu hỏi nghiệp vụ tiếng Việt và nhận câu trả lời chính xác từ ERP Oracle 19c — bao gồm Golden Query Library (50+ verified queries) và NL2SQL engine với confidence scoring.

**FRs covered:** FR1, FR3, FR6, FR7, FR8, FR9, FR11, FR13, FR14, FR20, FR21, FR29
**NFRs addressed:** NFR-P1, NFR-D1, NFR-D3, NFR-R2, NFR-S1, NFR-S2

---

### Story 2.1: Orchestrator Service & Query Routing

As a **user via APEX**,
I want the Orchestrator to receive my query and route it to the correct module agent,
So that my question reaches the right domain specialist automatically.

**Acceptance Criteria:**

**Given** APEX sends `POST /api/v1/query` with `{"query": "...", "session_id": "..."}` and valid session headers
**When** the Orchestrator processes the request
**Then** it extracts `SessionContext` from headers and attaches to the request
**And** it analyzes the query content and routes to `agent-san-xuat` via `POST http://agent-san-xuat:8001/api/v1/process`
**And** it returns the `AgentResponse` from the agent to the caller within the latency budget (NFR-P1)

**Given** query routing confidence is below threshold (no clear module match)
**When** the Orchestrator cannot confidently determine the module
**Then** it returns HTTP 200 with `ErrorResponse(error_code="ORCH_001")` and message asking user to clarify module (FR14)

**Given** the target agent service is unreachable
**When** the Orchestrator attempts to call it
**Then** it returns HTTP 503 with `ErrorResponse(error_code="ORCH_002")` within 5 seconds

---

### Story 2.2: Agent Sản Xuất — Golden Query Library

As a **production manager (Anh Tuấn)**,
I want frequently asked production queries answered instantly from a pre-verified library,
So that common questions get 100% accurate results without LLM inference delay.

**Acceptance Criteria:**

**Given** a Vietnamese query that semantically matches a Golden Query (e.g., "lệnh sản xuất đang chạy hôm nay")
**When** `golden_queries.match(query)` is called
**Then** it returns the matching `GoldenQuery` object with pre-built SQL and `confidence=0.95`
**And** the SQL is executed against Oracle 19c with bind variables including `:company_id`

**Given** a matched Golden Query SQL is executed
**When** Oracle 19c returns results
**Then** response includes `confidence_score=0.95`, `source="golden_query"`, and `query_id` of the matched query

**Given** no Golden Query matches the input
**When** `golden_queries.match(query)` is called
**Then** it returns `None` — allowing the pipeline to fall through to NL2SQL

**And** `golden_queries.py` contains at minimum 15 verified seed queries for Module Sản Xuất covering: lệnh sản xuất, tiến độ, nguyên vật liệu, tồn kho, định mức
**And** all Golden Query SQLs include `WHERE COMPANY_ID = :company_id` (enforced by Guardrail)
**And** `pytest tests/test_golden_queries.py` passes — all 15 seed queries return expected structure

---

### Story 2.3: NL2SQL Engine — Vietnamese Text to Oracle SQL

As a **production manager**,
I want to ask ad-hoc questions about production data in natural Vietnamese and receive SQL-generated answers,
So that I can access ERP data without knowing SQL, table names, or report locations.

**Acceptance Criteria:**

**Given** a Vietnamese query that doesn't match any Golden Query
**When** `nl2sql/engine.py` processes it with available RAG Sources context
**Then** it constructs a prompt for Qwen2.5-Coder 32B including schema context from RAG Sources
**And** it calls `llm_client.complete(prompt)` and extracts the generated SQL

**Given** the LLM returns a SQL query
**When** `sql_guardrail.validate_and_inject(sql, context)` is called before execution
**Then** the query is validated and `company_id` is injected as bind variable
**And** the query is executed against Oracle 19c using `async oracledb` connection

**Given** the query asks about abbreviations or typos (e.g., "LSX" for "lệnh sản xuất", "nvl" for "nguyên vật liệu")
**When** query rewriting preprocesses the input
**Then** common abbreviations are expanded before prompt construction (FR6)

**Given** the LLM generates a non-SELECT query (INSERT/UPDATE/DELETE)
**When** the Guardrail checks the query type
**Then** it rejects the query with `error_code="GUARDRAIL_003"` — SELECT only enforced (FR11)

**Given** no relevant data is found or query is out of scope
**When** results are empty or LLM cannot generate valid SQL
**Then** system returns a clear Vietnamese message: "Tôi không tìm thấy dữ liệu phù hợp" (FR7)

---

### Story 2.4: Query Pipeline — Confidence Scoring & Graceful Degradation

As a **user**,
I want every response to include a confidence level and for the system to gracefully handle service failures,
So that I know how reliable each answer is and the system never hangs indefinitely.

**Acceptance Criteria:**

**Given** a response from any source (Verified Answer, Golden Query, or NL2SQL)
**When** `confidence/scorer.py` calculates the final score
**Then** Verified Answer returns `1.0`, Golden Query returns `0.95`, NL2SQL returns `0.70–0.90` based on LLM self-score

**Given** `confidence_score >= 0.80`
**When** response is returned to caller
**Then** it includes `confidence_level="HIGH"` and the result data (FR3)

**Given** `confidence_score` between `0.50` and `0.79`
**When** response is returned
**Then** it includes `confidence_level="MEDIUM"` and warning: "Kết quả có thể chưa chính xác, vui lòng xác nhận lại"

**Given** the LLM circuit breaker is open (service unavailable)
**When** agent attempts NL2SQL generation
**Then** it falls back to Golden Query Library only
**And** if no Golden Query matches, returns `ErrorResponse(error_code="LLM_001")` with message within 5 seconds (NFR-R2, FR21)

---

### Story 2.5: Conversation Store — Async Audit Trail

As a **system**,
I want every query and its full response details saved to the Conversation Store asynchronously,
So that a complete audit trail is maintained without adding latency to the user response.

**Acceptance Criteria:**

**Given** any query is processed (success or failure)
**When** the Orchestrator receives the final response
**Then** it fires a background task to write to `CHATBOT_SESSIONS` and `CONVERSATION_MESSAGES` in Oracle 19c
**And** the background write does NOT block the HTTP response to APEX (FR29, NFR-P1)

**Given** the Conversation Store write is triggered
**When** `conversation.py` writes to Oracle 19c
**Then** the record includes: `session_id`, `user_id`, `company_id`, `query_text`, `generated_sql`, `response_text`, `confidence_score`, `source` (golden/nl2sql), `timestamp`

**Given** Oracle 19c is temporarily unavailable during the background write
**When** the write fails
**Then** the error is logged with `level="ERROR"` including all 6 mandatory JSON fields
**And** the user response is NOT affected — the main response was already sent (NFR-R3)


## Epic 3: Advanced Queries — Cross-Module & Source Transparency *(Phase 1)*

User có thể hỏi câu hỏi phức tạp spanning nhiều bảng/module, nhận câu trả lời tổng hợp với source citation, và xem lại lịch sử hội thoại trong phiên làm việc.

**FRs covered:** FR2, FR4, FR5, FR10
**NFRs addressed:** NFR-P2, NFR-P3, NFR-SC3

---

### Story 3.1: RAG Source Retrieval — Vector Search Integration

As a **production manager**,
I want the system to enrich SQL generation with relevant semantic context retrieved from RAG Sources,
So that the NL2SQL engine understands domain-specific terminology, table relationships, and business rules specific to my company.

**Acceptance Criteria:**

**Given** a Vietnamese query arrives at the NL2SQL engine
**When** `rag/retriever.py` is called with the query text and `company_id`
**Then** it calls the Embedding Service (`POST http://embedding:8010/api/v1/embed`) to vectorize the query
**And** it queries Oracle 23ai HNSW index for the top-5 most similar RAG Source chunks filtered by `company_id`
**And** the retrieved chunks are returned within 3 giây (NFR-P3)

**Given** the retrieved RAG chunks are available
**When** the NL2SQL engine constructs the LLM prompt
**Then** the top-5 chunks are included as context (schema descriptions, business rules, column meanings)
**And** generated SQL quality improves for domain-specific terminology (e.g., "tồn khả dụng", "định mức BOM")

**Given** the Oracle 23ai vector store has ≤ 10,000 chunks for a company
**When** HNSW vector retrieval runs
**Then** it completes within 2 giây (NFR-SC3)

**Given** the Embedding Service is unavailable (circuit breaker open)
**When** RAG retrieval is attempted
**Then** system falls back to NL2SQL without RAG context (Golden Query Library still available)
**And** `confidence_score` is reduced by 0.10 to reflect missing context

---

### Story 3.2: Query Decomposition — Complex Multi-Table Queries

As a **production manager (Anh Tuấn)**,
I want to ask complex questions spanning multiple tables (lệnh sản xuất + nguyên vật liệu + tồn kho) and receive a single synthesized answer,
So that I get cross-module insights in one question without opening multiple reports.

**Acceptance Criteria:**

**Given** a complex query containing multiple data domains (e.g., "Lệnh LSX-089 còn thiếu nguyên vật liệu gì, tồn kho hiện tại bao nhiêu, và định mức cần bao nhiêu?")
**When** `nl2sql/decomposer.py` analyzes the query
**Then** it identifies 2+ distinct data needs and breaks them into separate sub-queries

**Given** sub-queries are generated
**When** each sub-query is executed
**Then** each goes through the full pipeline: Guardrail → Oracle 19c execution → results collected
**And** all sub-queries run sequentially with individual Guardrail validation

**Given** all sub-query results are collected
**When** the synthesis step runs
**Then** LLM combines results into a single coherent Vietnamese response
**And** the overall `confidence_score` is the weighted average of all sub-query confidence scores
**And** total response time is within 30 giây (NFR-P2) (FR2, FR10)

**Given** one sub-query fails (e.g., table not found)
**When** partial results are available
**Then** system returns available data with a note: "Không thể lấy đủ thông tin về [phần thiếu]"

---

### Story 3.3: Source Citation in Responses

As a **user**,
I want each response to clearly cite which data tables and RAG Sources were used,
So that I can verify the answer, understand where the data came from, and build trust in the system.

**Acceptance Criteria:**

**Given** a response is generated from NL2SQL
**When** the response is returned to APEX
**Then** it includes `sources` array listing each Oracle table queried (e.g., `["LSX_HEADER", "INV_BALANCE"]`)
**And** it includes `rag_sources` array listing RAG Source names used in context (e.g., `["LSX_HEADER - Mô tả lệnh sản xuất"]`) (FR4)

**Given** a response is generated from Golden Query Library
**When** the response is returned
**Then** `sources` lists the tables in the Golden Query SQL
**And** `source_type="golden_query"` with the query name/ID

**Given** a response is generated from Query Decomposition
**When** the response is returned
**Then** `sources` includes all tables used across all sub-queries (deduplicated)
**And** each sub-query contribution is traceable in the `sql_trace` field

**Given** APEX renders the response
**When** sources are displayed
**Then** confidence badge (HIGH/MEDIUM/LOW) và source list được hiển thị cùng nhau trong chat UI

---

### Story 3.4: Conversation History in Session

As a **user**,
I want to see my previous questions and answers within the current working session,
So that I can reference earlier information, avoid repeating questions, and build on previous context.

**Acceptance Criteria:**

**Given** a user has sent multiple queries in the same session (`session_id`)
**When** the APEX chat UI loads or user scrolls up
**Then** previous question-answer pairs from `CONVERSATION_MESSAGES` for that `session_id` are displayed in chronological order (FR5)

**Given** previous messages are loaded
**When** they are displayed
**Then** each message shows: query text, response text, confidence level, and timestamp
**And** only messages belonging to the current user's `company_id` and `user_id` are returned (tenant isolation enforced)

**Given** a session has more than 20 messages
**When** the history is loaded
**Then** the most recent 20 messages are returned by default (pagination supported via `offset` param)

**Given** a user starts a new session (new `session_id`)
**When** they open the chat
**Then** conversation history shows empty — prior sessions are not mixed into current view


## Epic 4: RAG Knowledge Base Management *(Phase 1)*

Module Owner (Chị Mai) có thể tạo, chỉnh sửa, xóa RAG Sources trên APEX, upload file, trigger embedding — xây dựng và duy trì knowledge base của agent mà không cần can thiệp kỹ thuật.

**FRs covered:** FR22, FR23, FR24, FR25, FR26, FR27
**NFRs addressed:** NFR-P3, NFR-SC3

---

### Story 4.1: Embedding Service — bge-m3 Wrapper

As a **developer**,
I want a dedicated Embedding Service wrapping the bge-m3 model,
So that all services can generate consistent Vietnamese-capable embedding vectors via a single REST endpoint.

**Acceptance Criteria:**

**Given** text content được gửi tới `POST http://embedding:8010/api/v1/embed` với body `{"text": "...", "company_id": "..."}`
**When** Embedding Service xử lý request
**Then** trả về `{"embedding": [float, ...], "dimension": 1024, "model": "bge-m3"}` trong vòng 5 giây
**And** embedding vector có dimension 1024 (chuẩn của bge-m3)

**Given** `POST /api/v1/index` được gọi với `{"text": "...", "metadata": {...}, "company_id": "..."}`
**When** Embedding Service nhận request
**Then** nó embed text, sau đó lưu vector + metadata vào `RAG_EMBEDDINGS` trên Oracle 23ai
**And** record có `COMPANY_ID` để đảm bảo tenant isolation

**Given** Embedding Service nhận nhiều request đồng thời
**When** bge-m3 model đang xử lý
**Then** CPU-bound inference chạy trong `ThreadPoolExecutor` — không block async event loop
**And** `GET /health` vẫn respond < 100ms ngay cả khi đang inference

---

### Story 4.2: RAG Source CRUD — Tạo và Quản lý trên APEX

As a **Module Owner (Chị Mai)**,
I want to create, view, edit, and delete RAG Sources for my module directly on an APEX page,
So that I can maintain the agent's knowledge base without needing developer intervention.

**Acceptance Criteria:**

**Given** Module Owner truy cập trang RAG Management trên APEX
**When** họ nhấn "Tạo mới RAG Source"
**Then** form hiện ra cho phép nhập: tên RAG Source, module (dropdown), nội dung text (textarea), và mô tả (FR22)

**Given** RAG Source được tạo mới
**When** form được submit qua ORDS `POST /api/v1/rag-sources`
**Then** record được lưu vào bảng `RAG_SOURCES` trên Oracle 19c với `COMPANY_ID` và `MODULE_NAME`
**And** status ban đầu là `PENDING_EMBEDDING`

**Given** Module Owner muốn chỉnh sửa nội dung một RAG Source
**When** họ click Edit và submit changes qua `PUT /api/v1/rag-sources/{id}`
**Then** nội dung được cập nhật trong `RAG_SOURCES`
**And** status tự động chuyển về `PENDING_EMBEDDING` (cần re-embed) (FR23)

**Given** Module Owner muốn xóa một RAG Source
**When** họ xác nhận xóa qua `DELETE /api/v1/rag-sources/{id}`
**Then** record bị xóa khỏi `RAG_SOURCES`
**And** embedding vector tương ứng bị xóa khỏi `RAG_EMBEDDINGS` trên Oracle 23ai (FR23)

**Given** Module Owner chỉ có quyền trên module mình phụ trách
**When** họ truy cập API
**Then** chỉ RAG Sources thuộc `company_id` và `module_name` của họ được trả về — không thấy RAG Sources của module khác (FR22, FR27)

---

### Story 4.3: File Upload làm RAG Source

As a **Module Owner (Chị Mai)**,
I want to upload a file (PDF, Word, Markdown) as a RAG Source,
So that I can quickly add existing documentation to the knowledge base without retyping content.

**Acceptance Criteria:**

**Given** Module Owner upload file qua APEX form `POST /api/v1/rag-sources/upload`
**When** file được nhận (hỗ trợ: `.pdf`, `.docx`, `.md`, `.txt`)
**Then** file content được extract thành plain text
**And** text được chunked thành đoạn ≤ 500 tokens mỗi chunk
**And** mỗi chunk được lưu thành một RAG Source record riêng với `parent_file` reference (FR25)

**Given** file không thuộc định dạng hỗ trợ
**When** upload được submit
**Then** system trả về `ErrorResponse(error_code="RAG_002", message="Định dạng file không được hỗ trợ. Vui lòng dùng PDF, DOCX, MD, hoặc TXT")`

**Given** file được upload thành công
**When** chunks được tạo
**Then** tất cả chunks có status `PENDING_EMBEDDING` và được liên kết với `company_id` của Module Owner
**And** Module Owner thấy thông báo: "Đã tạo N chunks từ file [tên file]. Nhấn 'Trigger Embedding' để kích hoạt."

---

### Story 4.4: Trigger Embedding & Indexing

As a **Module Owner (Chị Mai)**,
I want to trigger the embedding process for RAG Sources after creating or editing them,
So that the agent immediately uses the latest knowledge when answering questions.

**Acceptance Criteria:**

**Given** một hoặc nhiều RAG Sources có status `PENDING_EMBEDDING`
**When** Module Owner nhấn "Trigger Embedding" trên APEX (gọi `POST /api/v1/rag-sources/{id}/embed` hoặc `POST /api/v1/rag-sources/embed-all`)
**Then** Embedding Service được gọi cho từng RAG Source text
**And** vector được lưu/cập nhật vào `RAG_EMBEDDINGS` trên Oracle 23ai (FR24)
**And** status của RAG Source chuyển thành `EMBEDDED` sau khi hoàn tất

**Given** embedding process đang chạy
**When** Module Owner xem APEX page
**Then** status hiển thị `EMBEDDING_IN_PROGRESS` với progress indicator
**And** khi hoàn tất, status chuyển `EMBEDDED` với timestamp cuối cùng

**Given** Embedding Service không khả dụng
**When** trigger embedding được gọi
**Then** status chuyển về `EMBEDDING_FAILED` với error message
**And** Module Owner có thể retry bằng cách nhấn "Trigger Embedding" lại

**And** RAG Sources có status `EMBEDDED` mới được dùng cho vector search — status `PENDING_EMBEDDING` hoặc `EMBEDDING_FAILED` bị bỏ qua trong retrieval

---

### Story 4.5: RAG Source Search, Filter & Admin View

As a **Module Owner / Admin**,
I want to search and filter RAG Sources by module and status, and Admins can see all modules,
So that I can quickly find specific sources and monitor the knowledge base health.

**Acceptance Criteria:**

**Given** Module Owner truy cập trang RAG Management
**When** họ dùng filter trên APEX
**Then** có thể lọc theo: module (dropdown), status (`EMBEDDED`/`PENDING_EMBEDDING`/`EMBEDDING_FAILED`), và tìm kiếm theo tên (FR26)
**And** kết quả chỉ hiển thị RAG Sources thuộc `company_id` và module của họ

**Given** Admin truy cập trang RAG Management
**When** họ xem danh sách
**Then** có thể thấy RAG Sources của TẤT CẢ modules trong cùng `company_id` (FR27)
**And** có thể filter thêm theo `module_name` để focus vào module cụ thể

**Given** `GET /api/v1/rag-sources?module=san-xuat&status=EMBEDDED` được gọi
**When** API trả về kết quả
**Then** response là danh sách RAG Sources với pagination (mặc định 20 records/page)
**And** mỗi record gồm: `id`, `name`, `module`, `status`, `chunk_count`, `last_embedded_at`, `created_by`


## Epic 5: Admin Observability & System Management *(Phase 1)*

Admin (Gia Huy) có thể xem conversation logs với SQL trace đầy đủ cho từng response, thêm module agents mới, và cấu hình LLM provider — mà không cần thay đổi application code.

**FRs covered:** FR15, FR16, FR30
**NFRs addressed:** NFR-S3, NFR-R3, NFR-SC2

---

### Story 5.1: Conversation Log Viewer với SQL Trace

As an **Admin (Gia Huy)**,
I want to view all conversation logs with full SQL trace (generated SQL, execution plan context, confidence, result preview) for each response,
So that I can audit system behavior, debug failures, and ensure data quality.

**Acceptance Criteria:**

**Given** Admin truy cập trang Conversation Logs trên APEX
**When** họ xem danh sách
**Then** hiển thị tất cả conversations của `company_id` với: `session_id`, `user_id`, `question`, `answer_summary`, `confidence_level`, `agent_routed`, `response_time_ms`, `timestamp` (FR30)
**And** data chỉ hiển thị records thuộc `company_id` của admin — row-level isolation được enforce (NFR-S1)

**Given** Admin click vào một conversation record
**When** mở detail view
**Then** hiển thị đầy đủ: câu hỏi gốc, câu trả lời đầy đủ, SQL generated (nếu có), RAG sources used, sub-queries (nếu decomposed), confidence breakdown per source, error message (nếu failed)
**And** SQL trace không bao gồm giá trị bind variables của user input — chỉ hiển thị SQL template với placeholder (NFR-S3)

**Given** Admin muốn tìm failed responses
**When** họ dùng filter
**Then** có thể lọc theo: `confidence_level` (HIGH/MEDIUM/LOW), `status` (SUCCESS/FAILED/FALLBACK), `agent_name`, date range, `user_id`
**And** failed responses hiển thị error category và error message rõ ràng

**Given** một request xảy ra lỗi ở bất kỳ bước nào
**When** system ghi log
**Then** Conversation Store vẫn ghi nhận record với `status=FAILED` và error details — audit trail không bao giờ bị mất (NFR-R3)

---

### Story 5.2: Module Agent Management — Thêm Agent Mới Zero-Downtime

As an **Admin (Gia Huy)**,
I want to register a new module agent via configuration (APEX UI + YAML/JSON descriptor) without changing core framework code or restarting existing agents,
So that the system scales to new ERP modules without disruption to running services.

**Acceptance Criteria:**

**Given** Admin muốn thêm module agent mới (ví dụ: `agent-ke-toan`)
**When** họ tạo service config qua APEX Admin UI
**Then** có thể nhập: `agent_name`, `service_url`, `module_description`, `capabilities[]`, `routing_keywords[]` — và save vào database
**And** sau khi save, Orchestrator tự động nhận diện agent mới trong routing table mà không cần restart (NFR-SC2) (FR15)

**Given** agent config mới được đăng ký
**When** Orchestrator nhận câu hỏi tiếp theo
**Then** routing engine include agent mới trong candidate list và có thể route đến agent đó nếu phù hợp
**And** các agents đang chạy không bị ảnh hưởng — zero downtime

**Given** Admin xem danh sách agents
**When** họ truy cập trang Agent Management
**Then** hiển thị tất cả registered agents với: `agent_name`, `service_url`, `status` (ACTIVE/INACTIVE/UNHEALTHY), `last_health_check`, `module_description`
**And** Admin có thể disable/enable agent bằng toggle mà không cần xóa config

**Given** một agent service bị down
**When** Orchestrator thực hiện health check
**Then** agent đó được đánh dấu `UNHEALTHY` và bị loại khỏi routing cho đến khi health check pass lại
**And** Admin thấy alert trên Agent Management page

---

### Story 5.3: LLM Provider Configuration — Swap via Config

As an **Admin (Gia Huy)**,
I want to configure LLM provider (local Ollama vs cloud API) via APEX Admin UI without changing application code or redeploying services,
So that I can switch between local and cloud LLM for testing, failover, or cost management.

**Acceptance Criteria:**

**Given** Admin truy cập trang LLM Configuration trên APEX
**When** họ xem cấu hình hiện tại
**Then** hiển thị: `provider` (LOCAL/CLOUD), `model_name`, `api_endpoint`, `timeout_seconds`, `max_tokens`, `temperature` — và trạng thái kết nối hiện tại

**Given** Admin muốn chuyển từ LOCAL sang CLOUD
**When** họ update config và nhấn Save
**Then** system validate endpoint bằng test request trước khi save
**And** nếu validation pass, config được save và tất cả services reload config mà không restart container (FR16)
**And** nếu validation fail, hiển thị error rõ ràng và rollback về config cũ

**Given** LLM config được cập nhật
**When** request tiếp theo đến
**Then** LLM Abstraction Layer (`llm/base.py`) sử dụng provider mới ngay lập tức
**And** log entry được tạo với: `config_changed_by`, `old_provider`, `new_provider`, `timestamp` — để audit trail

**Given** Admin muốn test LLM config mới trước khi áp dụng
**When** họ nhấn "Test Connection"
**Then** system gửi test prompt và hiển thị response time + sample output
**And** không ảnh hưởng đến production traffic trong quá trình test

---


## Epic 6: Analytics, Smart Monitoring & Write Operations *(Phase 2)*

Admin và Module Owner có thể theo dõi system health tự động qua analytics dashboard, nhận alert khi agent cần cải thiện, và user có thể thực hiện WRITE operations qua hội thoại với confirmation step.

**FRs covered:** FR12, FR31, FR32, FR33
**NFRs addressed:** NFR-P1, NFR-P2, NFR-SC1

---

### Story 6.1: Analytics Dashboard — Agent Performance & Confidence Distribution

As an **Admin (Gia Huy)**,
I want to view an analytics dashboard showing agent performance metrics, failure rates, and confidence distribution over time,
So that I can monitor system health and identify which agents need RAG improvement.

**Acceptance Criteria:**

**Given** Admin truy cập Analytics Dashboard trên APEX
**When** họ xem tổng quan
**Then** hiển thị các metrics: tổng số queries trong 7/30 ngày, failure rate theo agent, confidence distribution (% HIGH/MEDIUM/LOW), average response time per agent, top 10 câu hỏi thường gặp nhất (FR31)
**And** tất cả data chỉ thuộc `company_id` của admin — isolation được enforce

**Given** Admin muốn drill down vào một agent cụ thể
**When** họ chọn agent từ dropdown
**Then** hiển thị: success/failure trend chart (7 ngày), confidence level breakdown, top failed query patterns, average SQL execution time
**And** có thể export data ra CSV cho mỗi section

**Given** data trong Conversation Store
**When** Analytics Dashboard được render
**Then** data được aggregate từ `CONVERSATION_MESSAGES` table — không cần bảng analytics riêng (giữ đơn giản, Phase 2)
**And** dashboard refresh tự động mỗi 5 phút hoặc khi Admin nhấn Refresh

---

### Story 6.2: Smart Failure Pattern Mining

As a **Module Owner (Chị Mai)**,
I want the system to automatically group failed queries by pattern and suggest RAG improvements,
So that I know exactly what content to add to improve my agent's accuracy.

**Acceptance Criteria:**

**Given** system có ít nhất 10 failed queries trong 24 giờ qua
**When** failure pattern job chạy (cron mỗi 6 giờ)
**Then** system dùng LLM để cluster failed queries thành nhóm pattern (ví dụ: "câu hỏi về tồn kho theo lô", "câu hỏi về công suất máy") (FR32)
**And** mỗi pattern được lưu với: `pattern_label`, `example_queries[]`, `frequency`, `suggested_rag_topic`

**Given** patterns được tạo
**When** Module Owner xem trang Failure Insights
**Then** thấy danh sách patterns được group theo module, sorted by frequency
**And** mỗi pattern có "Suggested RAG Content" — gợi ý nội dung cần thêm vào RAG Source
**And** Module Owner có thể click "Create RAG Source" từ suggestion để trực tiếp tạo RAG Source mới (link đến Epic 4 workflow)

**Given** Module Owner dismiss một pattern
**When** pattern được processed
**Then** pattern đó không xuất hiện lại trong cùng cycle — Admin/Module Owner có thể manage danh sách

---

### Story 6.3: Fail Rate Notification & Alert System

As a **Module Owner (Chị Mai)**,
I want to receive notifications when my agent's failure rate exceeds a threshold,
So that I can take action proactively before users experience significant degradation.

**Acceptance Criteria:**

**Given** Admin đã cấu hình threshold (mặc định: fail rate > 20% trong 1 giờ)
**When** monitoring job kiểm tra metrics (mỗi 15 phút)
**Then** nếu fail rate của một agent vượt ngưỡng, system tạo Alert record và gửi notification (FR33)
**And** notification được gửi đến Module Owner của agent đó qua: in-app APEX notification + (optional) email nếu được cấu hình

**Given** notification được gửi
**When** Module Owner nhận notification trên APEX
**Then** notification chứa: tên agent, fail rate hiện tại, threshold đã set, link trực tiếp đến Failure Insights của agent đó
**And** notification có trạng thái READ/UNREAD — Module Owner có thể mark as read

**Given** Admin muốn cấu hình threshold
**When** họ truy cập Alert Settings
**Then** có thể set threshold riêng cho từng agent: `fail_rate_threshold` (%), `window_minutes`, `notification_channels` (in-app/email)
**And** Admin có thể test notification bằng nút "Send Test Alert"

**Given** agent tự hồi phục (fail rate giảm xuống dưới ngưỡng)
**When** monitoring job check tiếp theo
**Then** system gửi "Recovery Notification" để Module Owner biết agent đã ổn định lại

---

### Story 6.4: Conversational WRITE Operations với Confirmation Step

As a **user (Anh Tuấn)**,
I want to perform WRITE operations (INSERT/UPDATE) through conversational interface with a clear confirmation step before any data is committed,
So that I can update ERP data via chat while ensuring I don't accidentally commit wrong changes.

**Acceptance Criteria:**

**Given** user gửi câu hỏi WRITE dạng: "Cập nhật trạng thái lệnh sản xuất LP001 thành HOÀN_THÀNH"
**When** Orchestrator nhận request
**Then** system identify đây là WRITE intent và activate WRITE workflow — tách biệt với SELECT workflow
**And** system generate SQL dự kiến và hiển thị cho user review: "Tôi sẽ thực thi: `UPDATE LENH_SAN_XUAT SET TRANG_THAI = 'HOAN_THANH' WHERE MA_LENH = 'LP001' AND COMPANY_ID = :company_id`" (FR12)

**Given** user xem confirmation step
**When** họ review SQL preview
**Then** hiển thị rõ ràng: bảng sẽ bị thay đổi, số records ước tính bị ảnh hưởng, và 2 nút: "Xác nhận thực thi" và "Hủy"
**And** company_id được inject tự động — user không thể bypass isolation (NFR-S1)

**Given** user nhấn "Xác nhận thực thi"
**When** WRITE query được gửi đến Oracle 19c
**Then** query dùng bind variables — không interpolate user input (NFR-S2)
**And** transaction được commit và system trả về kết quả: số records bị ảnh hưởng + confirmation message
**And** WRITE operation được log vào Conversation Store với `operation_type=WRITE`, SQL template, affected rows, và user_id

**Given** user nhấn "Hủy" hoặc session timeout
**When** WRITE workflow bị cancel
**Then** không có gì được commit vào database
**And** system trả về: "Đã hủy thao tác. Bạn có muốn thử lại không?"

**Given** WRITE SQL sau khi generate thiếu `company_id` filter
**When** SQL Guardrail kiểm tra
**Then** SQL bị block hoàn toàn — system trả về error và log security violation (NFR-S1)

---


## Epic 7: Document Knowledge Assistant *(Phase 3)*

User có thể hỏi câu hỏi về quy trình và chính sách nội bộ từ tài liệu PDF/Word thông qua Document RAG pipeline, và nhận suggested follow-up questions thông minh.

**FRs covered:** FR28, FR36
**NFRs addressed:** NFR-P2, NFR-P3, NFR-SC3

---

### Story 7.1: Document Upload & Processing Pipeline

As a **Module Owner (Chị Mai)**,
I want to upload internal policy/procedure documents (PDF, Word) and have them automatically chunked and embedded into the knowledge base,
So that users can query document content using natural language.

**Acceptance Criteria:**

**Given** Module Owner truy cập trang RAG Management và chọn "Upload Document"
**When** họ upload file PDF hoặc Word (`.pdf`, `.docx`, `.doc`)
**Then** system accept file tối đa 50MB, hiển thị tên file và size trước khi confirm
**And** file được lưu vào storage (local filesystem hoặc Oracle BLOB) với `company_id` isolation (FR28)

**Given** file được upload thành công
**When** Module Owner nhấn "Process Document"
**Then** pipeline LlamaIndex + Unstructured.io xử lý: extract text → clean → chunk (512 tokens, overlap 50) → embed qua `bge-m3`
**And** mỗi chunk được lưu vào Oracle 23ai `RAG_EMBEDDINGS` với metadata: `source_file`, `page_number`, `chunk_index`, `module`, `company_id`
**And** status hiển thị `PROCESSING` → `EMBEDDED` khi hoàn tất, hoặc `FAILED` với error message nếu lỗi

**Given** file đã được process
**When** Module Owner xem RAG Source detail
**Then** hiển thị: tổng số chunks, file size, processing time, và sample chunks đầu tiên để verify chất lượng

---

### Story 7.2: Document Q&A — Trả Lời Từ Tài Liệu Nội Bộ

As a **user (Anh Tuấn)**,
I want to ask questions about internal processes and policies in Vietnamese and receive answers sourced directly from uploaded documents,
So that I can find policy information without manually searching through PDF files.

**Acceptance Criteria:**

**Given** user gửi câu hỏi về quy trình: "Quy trình phê duyệt lệnh sản xuất khẩn cấp như thế nào?"
**When** Orchestrator nhận request và detect DOC_QA intent
**Then** system thực hiện vector search trên `RAG_EMBEDDINGS` để lấy top-5 relevant chunks từ documents của module đó (FR28)
**And** vector retrieval hoàn thành trong < 3 giây (NFR-P3)

**Given** relevant chunks được retrieve
**When** LLM generate câu trả lời
**Then** câu trả lời dựa chính xác trên nội dung document — không hallucinate
**And** response bao gồm source citation: tên file gốc + số trang/section (FR4)
**And** confidence level phản ánh mức độ relevance của chunks tìm được

**Given** câu hỏi không tìm được chunks liên quan (similarity score < threshold)
**When** system check kết quả retrieval
**Then** trả về: "Tôi không tìm thấy thông tin về chủ đề này trong tài liệu hiện có. Bạn thử hỏi cụ thể hơn hoặc Module Owner cần upload tài liệu liên quan."
**And** failed query được log để hỗ trợ failure pattern mining (Epic 6)

**Given** user hỏi câu hỏi kết hợp cả DB data và document
**When** Orchestrator nhận request
**Then** có thể kết hợp: SQL result từ Oracle 19c + document chunks từ Oracle 23ai vào một câu trả lời tổng hợp (cross-source, kết hợp với Epic 3)

---

### Story 7.3: Smart Follow-up Question Suggestions

As a **user**,
I want to see 2-3 relevant follow-up questions after each answer,
So that I can explore related information naturally without having to think of what to ask next.

**Acceptance Criteria:**

**Given** system vừa trả lời xong một câu hỏi
**When** response được gửi về APEX UI
**Then** kèm theo 2-3 suggested follow-up questions liên quan đến context của câu trả lời vừa rồi (FR36)
**And** suggestions được hiển thị dưới dạng clickable chips trên APEX Chat UI

**Given** user click vào một suggested question
**When** APEX UI xử lý click
**Then** câu hỏi đó được tự động điền vào input box và submit — user không cần gõ lại
**And** conversation tiếp tục tự nhiên với context được giữ nguyên

**Given** LLM generate suggestions
**When** suggestions được tạo
**Then** mỗi suggestion phải: liên quan đến câu trả lời hiện tại, khác nhau (không trùng ý), và phù hợp với scope của module agent đang được dùng
**And** nếu LLM không thể generate suggestions (timeout, error), response vẫn được trả về bình thường mà không có suggestions — không block main flow

**Given** câu hỏi thuộc loại WRITE operation (Epic 6)
**When** suggestions được generate
**Then** suggestions không gợi ý thêm WRITE operations — chỉ gợi ý READ queries liên quan để tránh vô tình trigger thêm WRITE workflow

---

