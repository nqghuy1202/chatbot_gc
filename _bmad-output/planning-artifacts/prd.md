---
stepsCompleted: ['step-01-init', 'step-02-discovery', 'step-02b-vision', 'step-02c-executive-summary', 'step-03-success', 'step-04-journeys', 'step-05-domain', 'step-06-innovation', 'step-07-project-type', 'step-08-scoping', 'step-09-functional', 'step-10-nonfunctional', 'step-11-polish']
inputDocuments: ['brainstorming-session-2026-03-06-163432.md']
workflowType: 'prd'
classification:
  projectType: 'saas_b2b'
  domain: 'Enterprise ERP / Business Intelligence'
  complexity: 'high'
  projectContext: 'greenfield'
---

# Product Requirements Document - chatbot_gc

**Author:** Gia Huy
**Date:** 2026-03-07

## Executive Summary

`chatbot_gc` là một AI-powered conversational middleware tích hợp vào hệ thống ERP Oracle APEX, cho phép người dùng cuối truy vấn dữ liệu nghiệp vụ và tra cứu quy trình vận hành bằng ngôn ngữ tự nhiên tiếng Việt — không cần biết hệ thống, không cần mở báo cáo, không cần gọi support.

**Target users:** Người dùng cuối của các công ty khách hàng mua phần mềm ERP — bao gồm kế toán, nhân viên kho, nhân viên kinh doanh, nhân viên mua hàng, quản lý cấp trung, và giám đốc điều hành — những người cần câu trả lời nghiệp vụ nhanh chóng mà không có kỹ năng kỹ thuật để tra cứu trực tiếp trên hệ thống.

**Vấn đề đang giải quyết:** Người dùng ERP hiện tại phải tra cứu thông tin qua nhiều báo cáo rời rạc (10 câu hỏi = mở 10 báo cáo, filter, đọc hàng trăm dòng) và phải gọi support để hiểu quy trình nghiệp vụ. Điều này tạo ra hai loại friction: *information fragmentation* (dữ liệu rải rác) và *knowledge dependency* (phụ thuộc vào người khác để hiểu hệ thống). Chatbot giải quyết cả hai trong một giao diện hội thoại duy nhất.

### What Makes This Special

**Hai vai trò cốt lõi trong một sản phẩm:**

1. **Data Query AI** — Sinh SQL từ câu hỏi tự nhiên (Text-to-SQL) dựa trên schema các bảng ERP được cung cấp làm RAG Sources. Tổng hợp dữ liệu từ nhiều module thành một câu trả lời duy nhất. Pre-built SQL queries cho các câu hỏi thường gặp hoạt động như "câu lệnh nâng cao" đảm bảo độ chính xác tối đa.

2. **Knowledge Assistant** — Thay thế vai trò support bằng cách trả lời câu hỏi về quy trình và nghiệp vụ từ tài liệu nội bộ (PDF, Word) thông qua Retrieval-Augmented Generation.

**Core Insight:** Dữ liệu ERP đã đúng và đã đầy đủ — điểm yếu là friction tiếp cận. Người dùng không cần biết data nằm ở đâu hay quy trình được ghi ở tài liệu nào — họ chỉ cần hỏi. Chatbot xóa toàn bộ friction đó mà không cần rebuild hệ thống hiện có.

**Lợi thế cạnh tranh cho nhà cung cấp ERP:** On-premise deployment (data không ra ngoài), hỗ trợ tiếng Việt native, tích hợp sâu với schema ERP cụ thể — không phải generic chatbot. Đây là tính năng chiến lược giúp acquire khách hàng mới, giảm chi phí support, và giữ chân khách hàng hiện tại trong thị trường ERP ngày càng AI-centric.

**Ưu tiên tối thượng:** Độ chính xác > Tốc độ phản hồi — vì người dùng báo cáo sếp dựa trên kết quả chatbot, sai số là không thể chấp nhận.

## Project Classification

| Tiêu chí | Phân loại |
|---|---|
| **Project Type** | Enterprise B2B Platform (saas_b2b) |
| **Domain** | ERP / Business Intelligence |
| **Complexity** | High — NL2SQL, RAG, Dual DB, Local LLM, multi-tenant |
| **Project Context** | Greenfield — middleware hoàn toàn mới |
| **Deployment** | On-premise (Local LLM, data isolation bắt buộc) |

## Success Criteria

### User Success

Người dùng ERP coi chatbot thành công khi:
- **Câu trả lời chính xác** — data trả về khớp với thực tế trong database và đúng với ý định câu hỏi. Đây là tiêu chí tối thượng, ưu tiên trên tốc độ.
- **Câu hỏi cross-module được trả lời trong một lần** — thay vì phải mở 10 báo cáo riêng lẻ, người dùng nhận được câu trả lời tổng hợp từ nhiều module trong một câu hỏi duy nhất.
- **Không cần biết hệ thống** — người dùng hỏi bằng ngôn ngữ nghiệp vụ tự nhiên (tiếng Việt), không cần biết tên bảng, tên báo cáo, hay menu nào.
- **Quy trình nghiệp vụ được giải đáp ngay** — câu hỏi về quy trình, chính sách, hướng dẫn được trả lời từ tài liệu nội bộ mà không cần liên hệ support.

### Business Success

**KPI chính — Support Deflection Rate:**
Tỷ lệ % câu hỏi thuộc loại *data query* và *quy trình nghiệp vụ* được chatbot xử lý thành công thay vì escalate đến support team.

> Accuracy và adoption là hệ quả tự nhiên: chatbot chính xác → khách hàng tin tưởng và dùng nhiều hơn → support giảm.

**Lộ trình mục tiêu:**

| Milestone | Support Deflection | Mốc thời gian |
|---|---|---|
| Early Adoption | 10% | Tháng 1-3 |
| Traction | 30% | Tháng 4-6 |
| Mature | 50% | Tháng 7-9 |
| Target | **70%** | Tháng 10-12 |

**KPI phụ:**
- Customer adoption: organic — chất lượng quyết định, không đặt target cứng nhắc.
- Số module được cover bởi agents: tăng dần theo roadmap.

### Technical Success

- **SQL Correctness:** Data trả về khớp với thực tế trong Oracle 19c — đo bằng golden test set (50-100 câu hỏi chuẩn với kết quả expected đã verify).
- **Agent Routing Accuracy:** Câu hỏi được route đến đúng module agent ≥ 95% trường hợp.
- **System Availability:** ≥ 99% uptime trong giờ làm việc.
- **Response Time:** Mục tiêu thứ hai sau accuracy — câu hỏi đơn giản < 10 giây, câu hỏi phức tạp (multi-module decomposition) < 30 giây.

### Measurable Outcomes

- **Năm 1:** 70% support deflection rate cho data/process queries.
- **Ongoing:** Mỗi module agent mới ra mắt → mở rộng coverage → tăng deflection rate tự nhiên.
- **Quality gate:** Mỗi module agent phải pass 50+ golden questions trước khi deploy cho khách hàng.

## User Journeys

### Journey 1: Anh Tuấn — Quản lý Sản Xuất (Primary User — Happy Path)

**Persona:** Anh Tuấn, 42 tuổi, Quản lý xưởng sản xuất. Làm việc thực tế, ít ngồi máy tính. Mỗi sáng cần nắm nhanh toàn cảnh sản xuất trước khi xuống xưởng giao việc cho công nhân.

**Opening Scene:** 7:30 sáng. Anh Tuấn cần biết ba thứ trước khi xuống xưởng lúc 8 giờ: lệnh nào đang chạy hôm nay, lệnh nào đang trễ, và có thiếu nguyên vật liệu gì không. Hiện tại: mở Page Lệnh Sản Xuất → lọc ngày → đọc danh sách → mở Nhật Ký Sản Xuất → tra từng lệnh → mở trang nguyên vật liệu → check tồn kho → check định mức. Bốn bước, bốn trang, 25-30 phút mỗi sáng.

**Rising Action:** Lần đầu dùng chatbot, Anh Tuấn hỏi: *"Hôm nay có lệnh sản xuất nào đang chạy và lệnh nào trễ tiến độ?"* — nhận danh sách tổng hợp ngay. Hỏi tiếp: *"Lệnh LSX-2024-089 còn thiếu nguyên vật liệu gì không?"* — chatbot trả về: thiếu 50kg thép tấm CT3, tồn khả dụng chỉ 15kg (đã trừ đặt giữ cho 3 lệnh khác).

**Climax:** Giám đốc gọi 7:45 hỏi về lệnh giao hàng ngày mai. Anh Tuấn hỏi một câu cross-module: tiến độ + vật tư + định mức cho lệnh đó — nhận câu trả lời đầy đủ trong 30 giây. Trả lời giám đốc ngay tại chỗ, chính xác, tự tin.

**Resolution:** Vào xưởng lúc 7:45 thay vì 8:15. 5 phút chatbot thay vì 30 phút lướt nhiều trang. Không còn gọi support để hỏi "vào page nào để xem định mức".

**Requirements revealed:**
- Cross-module query (Lệnh SX + Nhật ký + Kho + Định mức)
- Query Decomposition cho câu hỏi spans nhiều bảng
- Agent Sản Xuất với RAG Sources 4-Layer
- Semantic Layer: tồn kho thực = tồn kho - đặt giữ
- Confidence Scoring + Source traceability

---

### Journey 3: Gia Huy — Admin/IT & Product Builder

**Persona:** Gia Huy, lập trình viên và người chịu trách nhiệm toàn bộ sản phẩm chatbot — từ kiến trúc, triển khai, vận hành, đến cải thiện liên tục. Mục tiêu tối thượng: sản phẩm hoàn thiện phục vụ tốt nhất cho khách hàng.

**Opening Scene:** Chatbot vừa deploy cho khách hàng pilot. Gia Huy mở Admin Dashboard, nhìn conversation logs ngày đầu: 47 câu hỏi, 38 confidence HIGH, 9 fail. *"9 câu fail — cần biết tại sao."*

**Rising Action:** Trace 9 failed queries — phát hiện pattern: 6/9 hỏi về BOM version, RAG Source chưa mô tả khái niệm này. 3 câu còn lại: cross-module Sản Xuất + Kho, cần cấu hình Orchestrator routing. Gia Huy fix, deploy lại — hôm sau fail rate giảm từ 19% xuống 6%.

**Climax:** Tuần 3, khách hàng báo: chatbot hiển thị tồn kho thép 200kg nhưng thực tế chỉ 80kg. Gia Huy trace SQL — query đang tính cả hàng STATUS = 'IN_TRANSIT'. RAG Source thiếu constraint này. Sửa RAG Source, verify 10 câu test, deploy fix trong 2 giờ. *Đây là lý do accuracy phải trước tốc độ.*

**Resolution:** Sau 3 tháng, Gia Huy có analytics rõ ràng: module nào yếu, câu nào fail nhiều, confidence theo từng agent. Vòng lặp tuần: review logs → identify gaps → assign RAG fix → verify → deploy. Support deflection tháng 3: 28%.

**Requirements revealed:**
- Conversation Analytics Dashboard
- SQL trace per conversation (debug đến tận câu SQL)
- Confidence Score per response (HIGH/MEDIUM/LOW)
- RAG Source versioning & update không downtime
- Agent config management (thêm agent, chỉnh routing)
- Failure Pattern Mining — tự động group failed queries

---

### Journey 4: Chị Mai — Module Owner, Chuyên viên Nghiệp vụ Sản Xuất

**Persona:** Chị Mai, 35 tuổi, chuyên viên nghiệp vụ tại công ty Gia Huy — phụ trách module Sản Xuất. 8 năm kinh nghiệm triển khai ERP. Kiến thức nằm trong đầu và tài liệu đào tạo nội bộ.

**Opening Scene:** Gia Huy giao viết RAG Sources theo template 4-Layer. Chị Mai mở database schema — hàng chục bảng. Bắt đầu từ `LSX_HEADER`, mở tài liệu đào tạo nội bộ, mở cửa sổ query kiểm tra data thực, bắt đầu viết markdown.

**Rising Action:** Viết file markdown theo template (tên bảng, mô tả nghiệp vụ, ý nghĩa cột, công thức tính, relationship). Xong thì upload lên hệ thống hoặc paste vào trang APEX RAG Management CRUD, lưu lại. Gia Huy trigger embedding → vào Oracle 23ai. Lặp lại cho 4 bảng tiếp theo — 3-4 giờ cho 5 bảng cốt lõi.

**Climax:** Gia Huy notify: *"Agent fail 6 câu về BOM version."* Chị Mai mở APEX RAG Management, tìm RAG Source `BOM_HEADER`, edit thêm: *"Phiên bản hiện hành là IS_CURRENT = 'Y'. Khi tính định mức, chỉ dùng BOM version hiện hành."* Re-embed — fail rate giảm ngay hôm sau.

**Resolution:** Sau 2 tháng, module Sản Xuất có 15 RAG Sources. Chatbot hiểu nghiệp vụ sản xuất sâu hơn bất kỳ tài liệu nào từng được viết. Kiến thức 8 năm của Chị Mai trở thành tài sản công ty — có thể tra cứu, có thể chia sẻ.

**Requirements revealed:**
- RAG Source template 4-Layer chuẩn (markdown format)
- File upload cho RAG Source
- APEX CRUD page — RAG Management (view, edit, delete)
- Embedding trigger (manual/auto) sau upload/edit
- Notification alert Module Owner khi agent fail
- RAG Source search & filter theo module

---

### Journey Requirements Summary

| Capability | Revealed by Journey |
|---|---|
| Multi-Agent Orchestrator + routing | J1 (Tuấn), J3 (Gia Huy) |
| Cross-module Query Decomposition | J1 (Sản Xuất + Kho) |
| Conversation Analytics & SQL Trace | J3 (Gia Huy debug) |
| APEX RAG Management CRUD page | J4 (Chị Mai) |
| File upload + Embedding trigger | J4 (Chị Mai) |
| Confidence Scoring + Source Citation | J1, J3 |
| Failure Pattern Mining + Notification | J3, J4 |
| SQL Guardrails (status filter) | J3 (bug IN_TRANSIT) |
| Semantic Layer (tồn kho thực) | J1 (Tuấn tồn kho - đặt giữ) |

## Domain-Specific Requirements

### Compliance & Data Security

- **Multi-tenant Data Isolation (CRITICAL):** Mọi SQL query được generate phải chứa `company_id` filter — đây là hard constraint, không thể bypass bởi bất kỳ lý do nào. SQL Guardrail layer kiểm tra độc lập với AI logic.
- **On-premise Deployment Bắt buộc:** Toàn bộ hệ thống — LLM, embedding model, middleware, database — chạy trên server nội bộ. Data không được rời khỏi server dưới bất kỳ hình thức nào. Không dùng cloud LLM API (OpenAI, Gemini, Claude API...).
- **Parameterized Queries:** Chatbot không bao giờ sinh SQL với giá trị hardcode — luôn dùng bind variables. `company_id` và `user_id` inject từ APEX session, không phải từ LLM output.

### Technical Constraints

- **Oracle 19c (ERP):** Toàn bộ ERP data và Conversation Store. SQL phải tương thích Oracle 19c syntax — không dùng features của 21c/23ai trên DB này.
- **Oracle 23ai (AI Layer):** Vector Store, Semantic Cache, Verified Answers. Dùng DBMS_VECTOR và Vector Search native.
- **Oracle APEX 24.2 + ORDS:** Integration layer duy nhất giữa APEX và FastAPI middleware. APEX session context (user, company) phải được truyền sang FastAPI qua ORDS headers.
- **Local LLM Only:** Qwen2.5-Coder 32B cho SQL generation, bge-m3 cho embedding — cả hai chạy on-premise GPU server. Không có dependency vào external AI API.

### Vietnamese Language Requirements

- LLM và embedding model phải hỗ trợ tiếng Việt tốt — cả câu hỏi lẫn câu trả lời đều bằng tiếng Việt.
- RAG Sources được viết bằng tiếng Việt — thuật ngữ nghiệp vụ ERP nội bộ (lệnh sản xuất, phiếu nhập kho, công nợ, định mức...).
- Query Rewriting phải xử lý được: viết tắt nội bộ, lỗi chính tả tiếng Việt, câu không đầy đủ.

### Integration Requirements

- FastAPI ↔ Oracle 19c: cx_Oracle driver
- FastAPI ↔ Oracle 23ai: cx_Oracle driver (separate connection pool)
- APEX ↔ FastAPI: REST via ORDS, session context trong request headers
- Embedding pipeline: bge-m3 → Oracle 23ai Vector Store

### Risk Mitigations

| Rủi ro | Mitigation |
|---|---|
| SQL trả về data sai công ty | SQL Guardrail hard block nếu thiếu company_id |
| LLM hallucinate SQL sai | Verified Answers + Explain Before Execute + Golden Test Set |
| RAG Sources lỗi thời | Module Owner notification khi agent fail, versioning |
| GPU server downtime | Circuit Breaker — graceful degradation, không treo indefinitely |
| Double-submit WRITE operations | Idempotency Keys bắt buộc cho mọi WRITE |

## Innovation & Novel Patterns

### Detected Innovation Areas

**1. Multi-Agent ERP Architecture**
Mỗi ERP module có một AI agent chuyên biệt riêng — thay vì chatbot monolithic cố gắng hiểu toàn bộ hệ thống. Multi-Agent Orchestrator nhận câu hỏi, phân loại module, route đến đúng agent. Kiến trúc này cho phép scale từng module độc lập, maintain chất lượng từng agent riêng biệt, và phát triển song song. Khác biệt căn bản với hầu hết ERP chatbot hiện tại — thường là một LLM duy nhất với prompt lớn.

**2. Oracle Dual DB AI Pattern**
Oracle 19c (ERP data + Conversation Store) + Oracle 23ai (Vector Store + Semantic Cache + Verified Answers) — tận dụng hoàn toàn Oracle infrastructure sẵn có. Không cần external vector database (Qdrant, Pinecone, Chroma). AI state sống trong cùng hệ sinh thái Oracle — đơn giản hóa operations, backup, và security model.

**3. Local LLM NL2SQL On-premise cho ERP**
Chạy Qwen2.5-Coder 32B locally cho NL2SQL — data isolation hoàn toàn, không có cloud API dependency. Hầu hết ERP AI integration hiện tại dùng OpenAI/Azure API, tạo ra rủi ro data leakage và vendor lock-in. Local LLM on-premise là differentiator cho thị trường ERP yêu cầu bảo mật dữ liệu cao.

**4. Knowledge Capture as Core Architecture (Module Owner Pattern)**
RAG Sources không phải "config file" — đây là "living knowledge base" được maintain bởi domain experts (Module Owners). Biến quy trình capture domain knowledge thành workflow tích hợp sản phẩm: viết → upload/edit trên APEX → embed → monitor → improve. Knowledge của domain experts trở thành tài sản công ty có thể tra cứu và scale.

### Validation Approach

- **Agent accuracy:** Mỗi module agent phải pass golden test set (50+ câu hỏi) trước khi deploy — validation bởi domain expert, không phải AI self-evaluation.
- **Support deflection tracking:** Đo support deflection rate từng tháng — đây là validation thực tế của toàn bộ kiến trúc.
- **Multi-agent routing accuracy:** Test routing với 100+ câu hỏi across modules, target ≥ 95% correct routing.

### Risk Mitigation cho Innovation

| Rủi ro Innovation | Mitigation |
|---|---|
| Multi-agent routing sai module | Fallback: nếu confidence routing thấp → hỏi user xác nhận module |
| Local LLM chất lượng kém hơn cloud | Golden Query Library (Verified Answers) bù đắp cho common queries |
| Module Owner không maintain RAG | Failure notification + analytics dashboard thúc đẩy cải thiện |
| Oracle 23ai Vector Search chưa ổn định | Fallback vector search library nếu cần |

## Enterprise B2B SaaS Specific Requirements

### Project-Type Overview

`chatbot_gc` là một Enterprise B2B SaaS middleware được **bundled** vào gói license ERP mới — không phải add-on tính phí riêng. Sản phẩm phục vụ nhiều công ty khách hàng trên cùng một infrastructure deployment (multi-tenant), trong đó mỗi tenant hoàn toàn cách ly về dữ liệu. Phân quyền người dùng **kế thừa trực tiếp** từ Oracle APEX/ERP hiện tại — chatbot không tạo lớp phân quyền riêng biệt.

### Technical Architecture Considerations

#### Tenant Model

| Tiêu chí | Chi tiết |
|---|---|
| **Tenant discriminator** | `company_id` — inject từ APEX session vào mọi SQL query |
| **Isolation method** | SQL Guardrail hard block — mọi query thiếu `company_id` bị từ chối |
| **Shared resources** | LLM, embedding model, FastAPI — dùng chung |
| **Isolated resources** | Conversation Store, Vector Store, RAG Sources — phân vùng theo `company_id` |
| **Cross-tenant risk** | Xử lý tại SQL Guardrail layer, độc lập với AI logic |

Đây là shared-infrastructure multi-tenancy: tất cả khách hàng chạy trên cùng FastAPI + LLM server, nhưng mọi data operation đều có hard tenant boundary.

#### RBAC Matrix

**Nguyên tắc cốt lõi:** Chatbot không tự quản lý phân quyền — nó kế thừa 100% từ Oracle APEX/ERP session.

| Role ERP | Phạm vi Chatbot |
|---|---|
| **User thông thường** | Hỏi data thuộc phạm vi quyền ERP của họ |
| **Quản lý / Supervisor** | Hỏi data rộng hơn (theo quyền ERP) |
| **Giám đốc / Director** | Full visibility theo quyền ERP |
| **Module Owner** | Thêm quyền: CRUD RAG Sources trong module mình phụ trách |
| **Admin / IT** | Full access: config agents, xem analytics, debug |

**Cơ chế thực thi:**
- APEX session context (`user_id`, `company_id`, `role`, `dept_id`) được truyền vào FastAPI qua ORDS request headers
- FastAPI inject context này vào SQL query — không dùng LLM-generated values cho security-sensitive fields
- Chatbot không có logic check quyền riêng — nếu Oracle APEX session không cho phép user xem data đó, SQL sẽ tự nhiên trả về rỗng hoặc Oracle sẽ từ chối

#### Subscription Tiers

| Tier | Trạng thái Chatbot |
|---|---|
| **Gói ERP mới** | Bundled — chatbot included, không phí thêm |
| **Khách hàng ERP cũ** | Upgrade path chưa xác định — quyết định sau |
| **Trial / Demo** | Chưa xác định — không thiết kế cho MVP |

**Không có per-user hay per-query pricing.** Đơn giản: mua ERP gói mới → có chatbot.

#### Integration List

| System | Role | Protocol |
|---|---|---|
| Oracle APEX 24.2 | UI host, session provider | ORDS REST |
| Oracle ORDS | API gateway duy nhất | HTTP REST |
| Oracle 19c | ERP data + Conversation Store | cx_Oracle |
| Oracle 23ai | Vector Store + Semantic Cache + Verified Answers | cx_Oracle + DBMS_VECTOR |
| Python FastAPI | AI middleware core | HTTP REST |
| Qwen2.5-Coder 32B | NL2SQL generation | Local API |
| bge-m3 | Vietnamese embedding | Local API |

Không có external API dependencies — toàn bộ tích hợp nằm trong infrastructure on-premise của từng khách hàng.

#### Compliance Requirements

Data sovereignty, on-premise enforcement, và multi-tenant isolation được định nghĩa đầy đủ trong `Domain-Specific Requirements`. Bổ sung cho SaaS B2B context:

| Yêu cầu | Trạng thái |
|---|---|
| **Audit trail** | Conversation Store lưu mọi query + SQL + response + timestamp |
| **Vietnamese language** | Native support — bge-m3 multilingual, Qwen2.5 Vietnamese capable |
| **Personal data (GDPR/etc.)** | Governed by ERP compliance policy hiện tại — chatbot kế thừa |

### Implementation Considerations

- **Session propagation** là điểm tích hợp quan trọng nhất — APEX session context phải được truyền đầy đủ và đúng format sang FastAPI trên mọi request
- **Tenant onboarding**: Mỗi khách hàng mới cần seed `company_id` + cấu hình agents + upload RAG Sources ban đầu — cần APEX admin workflow cho quá trình này
- **Module Owner workflow** là P0 cho adoption: nếu domain experts không có tool dễ dùng để viết RAG Sources, product chất lượng thấp và chatbot sẽ fail

## Project Scoping & Phased Development

### MVP Strategy & Philosophy

**MVP Approach:** Platform Foundation MVP — xây dựng toàn bộ technical framework (Orchestrator, NL2SQL, RAG, Guardrails, Conversation Store, APEX UI) và validate end-to-end với **một module duy nhất: Module Sản Xuất**. Framework đúng trước; thêm module sau không cần rebuild.

**Resource:** Solo developer (Gia Huy) — mọi scope decision phải pass filter: *"1 người có thể build và maintain không?"*

### MVP Feature Set (Phase 1) — Module Sản Xuất

**Core User Journeys Supported:**
- Journey 1: Anh Tuấn (Quản lý Sản Xuất) — cross-module queries, daily operations
- Journey 3: Gia Huy (Admin/IT) — conversation analytics, debug, RAG management
- Journey 4: Chị Mai (Module Owner) — RAG Sources CRUD, embedding trigger

**Must-Have Capabilities:**

| Capability | Ghi chú |
|---|---|
| Multi-Agent Orchestrator | Single-agent routing trong MVP (chỉ Sản Xuất) — framework ready cho multi-agent |
| NL2SQL Engine | Text-to-SQL cho Oracle 19c, Qwen2.5-Coder 32B |
| Golden Query Library | 50+ verified queries cho Module Sản Xuất — accuracy baseline |
| RAG Sources 4-Layer | 5-10 bảng Sản Xuất core (LSX_HEADER, BOM, v.v.) |
| SQL Guardrails | `company_id` hard check, parameterized queries only |
| Confidence Scoring | HIGH/MEDIUM/LOW per response |
| Conversation Store | Oracle 19c — lưu query + SQL + response + confidence |
| APEX Chat UI | Via ORDS REST, session context propagation |
| APEX RAG Management | CRUD page cho RAG Sources + embedding trigger |
| LLM Abstraction Layer | **Swap-ready**: local Qwen2.5-Coder ↔ cloud API (OpenAI/Claude) không cần đổi architecture |

**Definition of Done cho Phase 1:** Pass 50+ golden questions trên Module Sản Xuất, validated bởi domain expert.

### Post-MVP Features

**Phase 2 — Growth (Mở rộng module):**
- Thêm agents: Module Kho → Module Kinh Doanh → Module Kế Toán (từng module theo priority)
- Semantic Cache (Oracle 23ai) — tránh re-query LLM cho câu hỏi giống nhau
- Admin Analytics Dashboard — conversation logs, failure patterns, agent performance
- Failure Pattern Mining — tự động group failed queries để guide RAG improvement
- WRITE Operations — tạo/phê duyệt qua hội thoại (Slot Filling + Confirmation Loop)

**Phase 3 — Expansion (Vision):**
- Knowledge Assistant — Document RAG trên PDF/Word (quy trình, nghiệp vụ, chính sách)
- Full module coverage toàn bộ ERP
- Dynamic Few-Shot từ conversation history
- Chatbot-Native Approval Workflow tích hợp ERP workflow engine
- Suggested Follow-ups thông minh

### Risk Mitigation Strategy

**Technical Risk — NL2SQL accuracy với local LLM:**
Mitigation: LLM Abstraction Layer được thiết kế từ ngày đầu — swap Qwen2.5-Coder 32B sang cloud API (OpenAI GPT-4o, Claude API) chỉ cần đổi config, không đổi architecture. Golden Query Library bù đắp cho common queries bất kể LLM nào.

**Market Risk — User không tin chatbot:**
Mitigation: Confidence Scoring hiển thị rõ HIGH/MEDIUM/LOW. Source citation (câu trả lời từ bảng nào, RAG nào). Golden test set validate trước khi deploy — không ra mắt nếu chưa đạt baseline accuracy.

**Resource Risk — Solo developer:**
Mitigation: 1 module tại một thời điểm, không parallel development. Framework phải generic ngay từ đầu để thêm module sau mà không refactor core. Không build feature nào chưa có validated use case từ Journeys.

## Functional Requirements

### Conversational Query

- **FR1:** User có thể gửi câu hỏi nghiệp vụ bằng tiếng Việt tự nhiên và nhận câu trả lời bằng tiếng Việt
- **FR2:** User có thể hỏi câu hỏi cross-module và nhận câu trả lời tổng hợp từ nhiều nguồn data trong một response duy nhất
- **FR3:** System trả về confidence level (HIGH/MEDIUM/LOW) kèm theo mỗi câu trả lời
- **FR4:** System trả về source citation (bảng nào, RAG nào được dùng) kèm theo câu trả lời
- **FR5:** User có thể xem lại conversation history trong phiên làm việc
- **FR6:** System xử lý được viết tắt nội bộ, câu không đầy đủ, và lỗi chính tả tiếng Việt trong câu hỏi
- **FR7:** System trả về thông báo rõ ràng khi câu hỏi nằm ngoài scope của agents hiện có

### NL2SQL Engine

- **FR8:** System có thể sinh SQL từ câu hỏi tiếng Việt tự nhiên dựa trên RAG Sources được cung cấp
- **FR9:** System có thể trả lời câu hỏi trực tiếp từ Golden Query Library khi câu hỏi khớp với verified query
- **FR10:** System có thể decompose câu hỏi phức tạp thành nhiều sub-queries và tổng hợp kết quả thành một câu trả lời
- **FR11:** System chỉ thực thi SELECT queries — không thực thi INSERT/UPDATE/DELETE *(MVP)*
- **FR12:** User có thể thực hiện WRITE operations qua hội thoại với confirmation step trước khi commit *(Phase 2)*

### Agent Orchestration

- **FR13:** System tự động phân loại câu hỏi và route đến đúng module agent
- **FR14:** System fallback yêu cầu user xác nhận module khi routing confidence thấp
- **FR15:** Admin có thể thêm và cấu hình module agents mới mà không cần thay đổi core framework
- **FR16:** Admin có thể cấu hình LLM provider mà không cần thay đổi application code

### Data Security & Tenant Isolation

- **FR17:** System tự động inject `company_id` từ session vào mọi SQL query
- **FR18:** System từ chối thực thi bất kỳ SQL query nào thiếu `company_id` filter
- **FR19:** System chỉ dùng parameterized queries — không hardcode giá trị business trong SQL
- **FR20:** System áp dụng phân quyền data của user theo đúng quyền ERP đã được cấu hình — không tạo lớp phân quyền riêng
- **FR21:** System xử lý gracefully khi LLM/GPU server không khả dụng — không treo indefinitely

### RAG Management

- **FR22:** Module Owner có thể tạo mới RAG Source cho module mình phụ trách
- **FR23:** Module Owner có thể xem, chỉnh sửa, và xóa RAG Sources trong module mình phụ trách
- **FR24:** Module Owner có thể trigger embedding cho RAG Source sau khi tạo hoặc chỉnh sửa
- **FR25:** Module Owner có thể upload file làm RAG Source
- **FR26:** Module Owner có thể tìm kiếm và lọc RAG Sources theo module
- **FR27:** Admin có thể quản lý RAG Sources của tất cả modules
- **FR28:** System trả lời câu hỏi về quy trình và chính sách từ tài liệu nội bộ (PDF, Word) *(Phase 3)*

### Conversation Store & Observability

- **FR29:** System lưu toàn bộ conversation (câu hỏi, SQL generated, kết quả, confidence, timestamp) cho mọi request
- **FR30:** Admin có thể xem conversation logs với SQL trace đầy đủ cho từng response
- **FR31:** Admin có thể xem analytics dashboard với agent performance, failure rate, confidence distribution *(Phase 2)*
- **FR32:** System tự động nhóm failed queries theo pattern để guide cải thiện RAG *(Phase 2)*
- **FR33:** System gửi notification đến Module Owner khi fail rate của agent vượt ngưỡng *(Phase 2)*

### System Integration

- **FR34:** System nhận APEX session context (user identity, company, role) trên mọi request và sử dụng để enforce isolation
- **FR35:** System expose REST API cho APEX UI thông qua ORDS
- **FR36:** System gợi ý câu hỏi follow-up liên quan đến câu trả lời hiện tại *(Phase 3)*

## Non-Functional Requirements

### Performance

- **NFR-P1:** Simple queries (single-module, không decomposition) phải trả về kết quả trong **< 10 giây** từ lúc user submit
- **NFR-P2:** Complex queries (cross-module, Query Decomposition) phải trả về kết quả trong **< 30 giây**
- **NFR-P3:** RAG vector retrieval phải hoàn thành trong **< 3 giây** (không tính LLM inference time)
- **NFR-P4:** APEX Chat UI không được block user input trong khi chờ response — phải có loading indicator

### Security

- **NFR-S1:** `company_id` filter phải có mặt trong 100% SQL queries thực thi — enforced tại SQL Guardrail layer, **độc lập** với AI logic
- **NFR-S2:** Mọi SQL phải dùng bind variables — không interpolate giá trị user input trực tiếp vào SQL string
- **NFR-S3:** User input, session tokens, và credentials không được ghi vào application logs ở dạng plain text
- **NFR-S4:** Toàn bộ LLM inference và data storage phải on-premise trong production — không có outbound call đến external AI API trừ khi admin cấu hình rõ ràng failover

### Reliability

- **NFR-R1:** System availability **≥ 99%** trong giờ làm việc (7:00–18:00, ngày trong tuần)
- **NFR-R2:** Khi LLM/GPU server không khả dụng, system phải trả về error message trong **< 5 giây** — circuit breaker không để request treo indefinitely
- **NFR-R3:** Conversation Store phải ghi nhận mọi request kể cả khi response thất bại — audit trail không được mất

### Data Integrity

- **NFR-D1:** Mỗi module agent phải đạt **≥ 90% SQL correctness** trên golden test set (≥ 50 câu hỏi) trước khi deploy cho khách hàng — validated bởi domain expert, không phải AI self-evaluation
- **NFR-D2:** Agent routing accuracy **≥ 95%** trên test set 100+ câu hỏi cross-module
- **NFR-D3:** Golden Query Library (Verified Answers) phải trả về kết quả chính xác 100% cho các câu hỏi đã verify — không qua LLM reinterpretation

### Scalability

- **NFR-SC1:** System phải xử lý được **≥ 10 concurrent users** per company với response time không tăng quá 50% so với single-user baseline
- **NFR-SC2:** Thêm module agent mới không yêu cầu downtime cho các agents đang chạy
- **NFR-SC3:** Vector retrieval time phải **< 2 giây** khi RAG Store có ≤ 10,000 chunks per company
