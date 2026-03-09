---
stepsCompleted: [1, 2, 3]
inputDocuments: []
session_topic: 'Xây dựng middleware chatbot tích hợp Oracle APEX 24.2 ERP'
session_goals: 'Giai đoạn 1: Trả lời câu hỏi dựa trên dữ liệu ERP. Giai đoạn 2: Thực thi tác vụ qua hội thoại (tạo đơn hàng, phê duyệt). Giai đoạn 3: RAG - nhập file PDF/Word và hỏi đáp nội dung. Ưu tiên: Độ chính xác > Tốc độ phản hồi.'
selected_approach: 'ai-recommended'
techniques_used: ['First Principles Thinking', 'Cross-Pollination', 'Morphological Analysis']
ideas_generated: [39]
context_file: ''
---

# Brainstorming Session Results

**Facilitator:** Gia Huy
**Date:** 2026-03-06

## Session Overview

**Topic:** Xây dựng middleware chatbot tích hợp Oracle APEX 24.2 ERP
**Goals:**
- Giai đoạn 1: Chatbot trả lời câu hỏi dựa trên dữ liệu ERP (tra cứu, báo cáo)
- Giai đoạn 2: Thực thi tác vụ qua hội thoại (tạo đơn hàng, phê duyệt)
- Giai đoạn 3: Nhập file PDF/Word và hỏi đáp nội dung tài liệu (RAG)
- Ưu tiên tối thượng: Độ chính xác → Tốc độ phản hồi

### Session Setup

Người dùng là lập trình viên đang xây dựng hệ thống chatbot middleware cho ERP Oracle APEX 24.2. Đây là dự án kỹ thuật phức tạp với lộ trình phát triển rõ ràng theo 3 giai đoạn. Cần brainstorm về kiến trúc, công nghệ, và các phương án triển khai.

## Technique Selection

**Phương pháp tiếp cận:** AI-Recommended Techniques
**Ngữ cảnh phân tích:** Middleware chatbot ERP Oracle APEX 24.2 — ưu tiên độ chính xác > tốc độ

**Chuỗi kỹ thuật được đề xuất:**

- **First Principles Thinking:** Xây dựng nền tảng bằng cách loại bỏ giả định, định nghĩa ràng buộc thực sự và nguyên tắc kiến trúc bất biến
- **Cross-Pollination:** Khai thác giải pháp từ các ngành khác (ngân hàng, y tế, pháp lý) đã giải quyết bài toán tương tự — chatbot trên CSDL có cấu trúc, RAG, tự động hóa quy trình
- **Morphological Analysis:** Ma trận hệ thống ánh xạ tất cả thành phần x tất cả lựa chọn để tìm tổ hợp tối ưu cho yêu cầu độ chính xác cao

**Cơ sở lý luận AI:** Chuỗi kỹ thuật này phù hợp với mục tiêu kỹ thuật phức tạp, ngôn ngữ chuyên nghiệp của người dùng, và ưu tiên độ chính xác — tiến từ nền tảng → đa dạng hóa → quyết định hệ thống.

## Technique Execution Results

### Kỹ thuật 1: First Principles Thinking

**Interactive Focus:** Pipeline kiến trúc chatbot ERP từ identity đến response, bài toán RAG Sources, và knowledge capture problem.

**Ý tưởng được tạo ra:**

**[Kiến trúc #1]: Identity-First Pipeline**
_Concept:_ Chatbot phải xác định danh tính người dùng và phạm vi dữ liệu (công ty nào) trước khi làm bất cứ điều gì — đây là lớp tin cậy nền tảng. Sau đó mới đến schema resolution → query generation → data retrieval → AI response synthesis.
_Novelty:_ Đặt authorization không phải là "bước kiểm tra" mà là trục sống của toàn bộ pipeline — mọi bước đều inherit context từ tầng này.

**[Kiến trúc #2]: RAG-Powered Semantic Schema Layer**
_Concept:_ Chủ động thiết kế RAG Sources — tập hợp tài liệu mô tả schema, ánh xạ thuật ngữ nghiệp vụ ↔ tên bảng/cột — để AI có "bản đồ" tra cứu trước khi sinh SQL.
_Novelty:_ RAG không chỉ dùng cho Q&A văn bản mà trở thành "bộ nhớ kỹ thuật sống" của hệ thống — khi schema thay đổi, chỉ cần cập nhật RAG Sources thay vì retrain model.

**[Kiến trúc #3]: 4-Layer RAG Source Schema**
_Concept:_ Mỗi RAG Source cho một bảng ERP gồm 4 tầng: (1) Tên bảng + mô tả nghiệp vụ, (2) Tên cột + ý nghĩa, (3) Công thức tính cho cột số/tiền, (4) Mô tả relationship — bảng nào JOIN với bảng nào qua cột gì.
_Novelty:_ Không chỉ là "schema dump" kỹ thuật — đây là tri thức nghiệp vụ được mã hóa thành ngôn ngữ AI có thể lý luận, biến ERP documentation thành "não trái" của chatbot.

**[Kiến trúc #4]: Domain-Expert RAG Authoring Model**
_Concept:_ RAG Sources được viết bởi người nắm nghiệp vụ từng module — không phải AI, không phải DBA — vì chỉ họ mới biết ý nghĩa thực sự của từng cột generic trong từng ngữ cảnh.
_Novelty:_ Mô hình "tri thức phân tán → tập trung hóa" — biến expertise nằm trong đầu con người thành tài sản kỹ thuật có thể tra cứu tự động.

**[Kiến trúc #5]: Auto-Bootstrap RAG từ DB Metadata**
_Concept:_ Trích xuất ALL_TAB_COMMENTS + ALL_COL_COMMENTS + ALL_CONSTRAINTS (foreign keys) → feed vào LLM → tự sinh bản nháp RAG Source → module owners chỉ review, bổ sung công thức và business context.
_Novelty:_ Giảm công sức viết RAG từ "tạo từ đầu" xuống còn "review và bổ sung".
_Lưu ý:_ Hạn chế thực tế — hệ thống không có column comments sẵn có.

**[Kiến trúc #6]: Context-Dependent Column Semantics Problem**
_Concept:_ Cùng một cột vật lý có thể mang ý nghĩa nghiệp vụ hoàn toàn khác nhau tùy theo module sử dụng nó — RAG Sources không thể chỉ là "table-scoped" mà phải là "module-scoped".
_Novelty:_ Cùng một bảng cần nhiều RAG Source khác nhau tương ứng với từng ngữ cảnh module.

**[Kiến trúc #7]: APEX Metadata Mining** *(Anti-pattern — đã loại bỏ)*
_Concept:_ Khai thác APEX Application metadata — item labels, region SQL.
_Lý do loại bỏ:_ Dữ liệu quá nhiễu, region_source SQL quá dài, item labels không nhất quán. Đã thử và thất bại trong thực tế.

**[Kiến trúc #8]: Permission-Driven Auto Module Context**
_Concept:_ Dựa vào `group_functions` + `menus` đã có sẵn, Identity Layer tự động suy ra module context của user mà không cần hỏi lại — filter đúng RAG Source module-scoped ngay lập tức.
_Novelty:_ Module context là output được suy luận tự động từ permission system — transparent với người dùng cuối.

**[Kiến trúc #9]: APEX Item Label Mining (Lightweight)** *(Anti-pattern — đã loại bỏ)*
_Concept:_ Chỉ khai thác ánh xạ item_label → source_column từ APEX page items.
_Lý do loại bỏ:_ Thực tế đã thử nhiều lần, không hiệu quả vì dữ liệu quá đa dạng và nhiễu.

**[Quyết định Kiến trúc #1]: Manual RAG Source là Con đường Duy nhất Khả thi**
_Concept:_ Với hệ thống ERP phức tạp, dữ liệu schema nhiễu, không có documentation — RAG Sources phải được viết bởi con người nắm nghiệp vụ. Đây là nhận ra đúng bản chất bài toán: accuracy phụ thuộc knowledge, knowledge chỉ nằm trong đầu người.
_Novelty:_ Bài toán khó nhất không phải AI hay kỹ thuật, mà là knowledge capture.

**[Kiến trúc #10]: LLM-Assisted RAG Authoring Tool**
_Concept:_ Xây dựng trang APEX đơn giản — module owner trả lời câu hỏi của AI thay vì viết markdown thô → AI cấu trúc thành RAG Source hoàn chỉnh theo template chuẩn.
_Novelty:_ Biến "viết tài liệu" thành "trả lời câu hỏi" — dễ và tự nhiên hơn nhiều với domain experts.

**[Kiến trúc #11]: Test-Driven RAG Development**
_Concept:_ Định nghĩa trước 50-100 câu hỏi mẫu mà chatbot PHẢI trả lời đúng → viết RAG Sources cho đúng các bảng liên quan → đảm bảo coverage có mục tiêu rõ ràng.
_Novelty:_ "Coverage by intent" thay vì "coverage by table count" — 50 RAG Sources đúng mục tiêu tốt hơn 500 RAG Sources lan man.

**Pipeline kiến trúc đã xác lập:**
```
[User Query]
    ↓
[Identity + Module Context] ← group_functions + menus
    ↓
[RAG Retrieval — Module-Scoped] ← 4-Layer RAG Sources
    ↓
[SQL Generation]
    ↓
[Query Execution + Response]
    ↓
[Failed queries → Log → RAG Enrichment Loop]
```

**Key Breakthrough:** Bài toán khó nhất của chatbot ERP không phải là AI/kỹ thuật mà là knowledge capture — chất lượng RAG Sources quyết định tất cả.

### Kỹ thuật 2: Cross-Pollination

**Interactive Focus:** Khai thác patterns từ 9 ngành — Banking, Healthcare, BI/Analytics, Search, E-commerce, Logistics, Manufacturing, SaaS/Security, Gaming.

**Ý tưởng được tạo ra:**

**[Cross #1]: Entity Universe của ERP**
_Concept:_ Hàng chục thực thể nghiệp vụ cốt lõi trải khắp modules — đơn hàng, nhà cung cấp, hóa đơn, phiếu thu/chi, tồn kho, nhập/xuất kho, nhân viên, lệnh sản xuất. Đây là "từ điển nghiệp vụ sống" mà chatbot phải hiểu trước khi chạm vào SQL.
_Novelty:_ Foundation cho Entity Linking layer — không thể sinh SQL đúng nếu không có entity dictionary đầy đủ.

**[Cross #2]: Intent Classification Gate**
_Concept:_ Trước khi tra cứu RAG Sources, phân loại ý định — câu hỏi thuộc module nào? Kết hợp với group_functions của user → thu hẹp không gian tìm kiếm từ hàng ngàn bảng xuống vài chục bảng liên quan.
_Novelty:_ Intent Classification dùng permission context như prior mạnh, giảm ambiguity trước khi LLM làm việc.

**[Cross #3]: Verified Answers / Golden Query Library**
_Concept:_ Thư viện 50-200 câu hỏi vàng với SQL đã kiểm tra 100% chính xác. Chatbot ưu tiên khớp thư viện này trước, chỉ dùng NL2SQL khi câu hỏi thực sự mới.
_Novelty:_ "Accuracy by design" cho các câu hỏi quan trọng nhất — tồn kho cuối ngày, công nợ, doanh thu — không để AI đoán.

**[Cross #4]: Query Decomposition Engine**
_Concept:_ Câu hỏi phức tạp tự động phân tách thành sub-queries độc lập đơn giản hơn → thực thi từng cái → tổng hợp kết quả. Mỗi sub-query đơn giản hơn → SQL chính xác hơn.
_Novelty:_ Giải quyết điểm yếu lớn nhất NL2SQL — không bao giờ để AI sinh một SQL phức tạp, chỉ nhiều SQL đơn giản.

**[Cross #5]: Chatbot là Analytics Engine, không phải Lookup Tool**
_Concept:_ Người dùng chỉ hỏi chatbot khi câu hỏi quá phức tạp cho APEX page — so sánh, tổng hợp đa chiều, cross-module. Query Decomposition là tính năng cốt lõi số 1.
_Novelty:_ Thiết kế ngay từ đầu cho complex queries, không phải add-on.

**[Cross #6]: Semantic Layer — Tầng Metrics Nghiệp vụ**
_Concept:_ Định nghĩa trước các metrics nghiệp vụ chuẩn — "doanh thu", "tồn kho thực", "công nợ ròng". Chatbot kết hợp metrics này thay vì tự tính từ raw tables.
_Novelty:_ Chuẩn hóa logic tính toán một lần, dùng mãi — tránh "con số trông đúng nhưng tính sai".

**[Cross #7]: Explain Before Execute**
_Concept:_ Trước khi chạy SQL, chatbot giải thích bằng tiếng Việt những gì sắp làm. User xác nhận logic đúng → mới execute.
_Novelty:_ AI transparency như cơ chế kiểm soát chất lượng — user là reviewer, không chỉ là người nhận kết quả.

**[Cross #8]: Confidence-Tiered Response**
_Concept:_ Mỗi câu trả lời kèm mức tự tin — High/Medium/Low. Với Low confidence → gợi ý escalate cho admin bổ sung RAG Sources.
_Novelty:_ "Honest AI" — biết giới hạn của mình, escalate đúng lúc thay vì hallucinate.

**[Cross #9]: Scope-First Clarification cho Large Data**
_Concept:_ Khi query có thể trả về data khổng lồ hoặc nhiều cách diễn giải → hỏi thu hẹp phạm vi trước. Vừa là UX tốt, vừa là kiểm soát hiệu năng và độ chính xác.
_Novelty:_ Clarification là cơ chế kiểm soát đồng thời: accuracy + performance + UX.

**[Cross #10]: Query Rewriting — Chuẩn hóa câu hỏi**
_Concept:_ LLM nhỏ rewrite câu hỏi user thành dạng chuẩn hóa trước khi vào pipeline chính — xử lý viết tắt, tiếng lóng, lỗi chính tả, câu không đầy đủ.
_Novelty:_ Tách "hiểu người dùng" khỏi "sinh SQL" — mỗi bước làm tốt một việc.

**[Cross #11]: Suggested Follow-up Queries**
_Concept:_ Sau mỗi câu trả lời, gợi ý 2-3 câu hỏi tiếp theo có liên quan dựa trên context hiện tại.
_Novelty:_ Biến chatbot từ "công cụ trả lời" thành "trợ lý phân tích chủ động".

**[Cross #12]: Persistent Conversation Store**
_Concept:_ Bảng riêng lưu toàn bộ lịch sử hội thoại — user_id, company_id, module_context, câu hỏi gốc, câu rewritten, SQL, kết quả, confidence, timestamp.
_Novelty:_ Ba mục đích song song: context cho câu tiếp theo + analytics cải thiện hệ thống + audit trail.

**[Cross #13]: Rolling Conversation Summary**
_Concept:_ Sau mỗi N turns, tóm tắt turns cũ thành đoạn ngắn → chỉ gửi summary + N turns gần nhất vào LLM.
_Novelty:_ Infinite context với finite tokens — conversation kéo dài mà không tốn thêm chi phí.

**[Cross #14]: Failure Pattern Mining từ Conversation Logs**
_Concept:_ Analytics định kỳ trên conversation table — tìm patterns thất bại → tự động tạo danh sách ưu tiên bổ sung RAG Sources.
_Novelty:_ Hệ thống tự chẩn đoán điểm yếu — dữ liệu thực tế nói lên cần cải thiện đâu.

**[Cross #15]: Dynamic Few-Shot từ Successful Queries**
_Concept:_ Tự động tìm trong conversation history những câu hỏi tương tự đã xác nhận chính xác → đưa vào prompt như few-shot examples.
_Novelty:_ Hệ thống tự học từ chính mình — càng nhiều người dùng, SQL generation càng chính xác hơn.

**[Cross #16]: Command Confirmation Loop cho Write Operations**
_Concept:_ Phân biệt cứng READ vs WRITE. Mọi WRITE bắt buộc hiển thị bản tóm tắt đầy đủ và chờ explicit confirmation trước khi thực thi.
_Novelty:_ "Read-Write Asymmetry" — tốc độ cho READ, an toàn cho WRITE.

**[Cross #17]: Conversational Slot Filling cho Order Creation**
_Concept:_ Nhận diện "slots" còn thiếu khi tạo đơn → hỏi từng cái một cách tự nhiên → tự điền từ session những gì đã biết.
_Novelty:_ Biến "điền form 10 trường" thành "cuộc hội thoại 3-4 câu".

**[Cross #18]: Chatbot-Native Approval Workflow**
_Concept:_ Khi cần phê duyệt → notify người phê duyệt qua chat với options [Duyệt][Từ chối][Yêu cầu bổ sung] → xử lý ngay trong chat.
_Novelty:_ Toàn bộ vòng đời phê duyệt xảy ra trong một thread có thể audit.

**[Cross #19]: Pre-execution Validation Rules Engine**
_Concept:_ Trước mọi WRITE, chạy validation rules nghiệp vụ — tồn kho đủ không, hạn mức còn không, NCC còn active không. Báo lỗi cụ thể bằng ngôn ngữ người dùng trước khi confirm.
_Novelty:_ "Fail fast, fail informatively" — phát hiện vấn đề ở tầng chatbot thay vì DB exception.

**[Cross #20]: Conversational Transaction Templates**
_Concept:_ Pre-define workflows thường dùng như templates — user kích hoạt bằng một câu ngắn, chatbot tự fill context và chỉ hỏi những gì thực sự thiếu.
_Novelty:_ Power user shortcuts — giảm 80% thời gian cho tác vụ lặp lại.

**[Cross #21]: Document Grounding với Citation**
_Concept:_ Khi trả lời từ PDF/Word, luôn kèm trích dẫn nguồn cụ thể — trang, mục. User verify ngay mà không cần đọc lại toàn bộ file.
_Novelty:_ "Traceable answers" — giải quyết hallucination risk của RAG bằng citation bắt buộc.

**[Cross #22]: SQL Guardrails — Bảo vệ Data Isolation**
_Concept:_ Lớp post-processing bắt buộc kiểm tra mọi SQL được sinh — nếu thiếu company filter → từ chối execute. Chạy độc lập với AI logic.
_Novelty:_ Security là constraint không thể bypass, không phải tính năng.

**[Cross #23]: Parameterized Query Enforcement**
_Concept:_ Chatbot không bao giờ sinh SQL với giá trị hardcode — luôn dùng bind variables. company_id và user_id inject từ session.
_Novelty:_ Chống SQL Injection bằng kiến trúc, không phải validation.

**[Cross #24]: LLM Deployment Strategy — Cloud vs Local**
_Concept:_ Data-aware LLM routing — schema metadata có thể gửi cloud LLM, actual data values nhạy cảm dùng local LLM on-premise hoặc anonymization.
_Novelty:_ Không chọn một LLM cho tất cả — route theo mức độ nhạy cảm của data.

**[Cross #25]: Semantic Query Caching**
_Concept:_ Cache theo semantic similarity, không phải exact match. TTL phụ thuộc tính biến động của data — tồn kho 5 phút, danh mục 1 giờ.
_Novelty:_ Intelligent cache tăng hit rate đáng kể với câu hỏi semantically tương đương.

**[Cross #26]: Async Processing cho Heavy Queries**
_Concept:_ Complex queries ước tính chạy lâu → trả lời ngay "đang xử lý" → push notification khi xong. User không phải chờ.
_Novelty:_ Phân loại query theo estimated execution time — sync nhanh, async nặng.

**[Cross #27]: Idempotency Keys cho Write Operations**
_Concept:_ Mỗi WRITE gắn unique key — nếu user confirm nhiều lần hoặc retry sau timeout → không tạo record trùng.
_Novelty:_ Giải quyết double-submit problem đặc thù của giao diện chat.

**[Cross #28]: Circuit Breaker Pattern**
_Concept:_ Sau timeout threshold → trả lời gracefully "hệ thống đang bận, thử lại sau" thay vì treo indefinitely.
_Novelty:_ Chatbot luôn phản hồi trong thời gian hợp lý, dù là "thử lại sau".

**[Cross #29]: Progressive Onboarding**
_Concept:_ Gợi ý câu hỏi mẫu theo module của từng user khi mới dùng — không để user trước blank chat box.
_Novelty:_ Giải quyết nguyên nhân số 1 chatbot thất bại: user không biết có thể hỏi gì.

**[Cross #30]: Usage Analytics Dashboard cho Admin**
_Concept:_ Dashboard real-time — top câu hỏi, top failures, confidence score theo module, active users. Admin có data để quyết định đầu tư RAG Sources vào đâu.
_Novelty:_ Chatbot như một product cần được manage — không phải deploy xong là xong.

**Key Breakthrough từ Cross-Pollination:** Người dùng chỉ hỏi chatbot khi câu hỏi quá phức tạp cho APEX page → Query Decomposition là tính năng cốt lõi số 1, không phải optional.

### Kỹ thuật 3: Morphological Analysis ✅ Hoàn thành

**Interactive Focus:** Ma trận ánh xạ tất cả thành phần hệ thống × tất cả lựa chọn công nghệ → tìm tổ hợp tối ưu cho yêu cầu độ chính xác cao và môi trường on-premise.

---

#### 3.1 — Ma trận Morphological Analysis (Đầy đủ)

| # | Thành phần | Lựa chọn A | Lựa chọn B | Lựa chọn C | **Quyết định** |
|---|---|---|---|---|---|
| 1 | LLM Engine | **Qwen2.5-Coder 32B** | Llama3.1 70B | DeepSeek-Coder V2 | ✅ **Qwen2.5-Coder 32B** |
| 2 | NL2SQL Strategy | **Tiered** (Verified→Decomp→RAG+SQL) | RAG+SQL trực tiếp | Fine-tuned model | ✅ **Tiered strategy** |
| 3 | Vector Store | **Oracle 23ai Vector Search** | Qdrant | Chroma | ✅ **Oracle 23ai** |
| 4 | Middleware | **Python FastAPI** | Node.js Express | Java Spring | ✅ **Python FastAPI** |
| 5 | APEX Integration | **APEX → ORDS → FastAPI REST** | APEX Direct AJAX | APEX PL/SQL DB Link | ✅ **ORDS → FastAPI** |
| 6 | Caching | In-memory (Python) | **Oracle 23ai cache table** | Không cache | ✅ **Oracle 23ai table** |
| 7 | Conversation Store | **Oracle 19c table** | Oracle 23ai table | SQLite | ✅ **Oracle 19c** |
| 8 | DB Architecture | Single 19c | Single 23ai | **Dual: 19c ERP + 23ai AI** | ✅ **Dual DB** |
| 9 | Document Processing | **LlamaIndex + Unstructured.io** | Apache Tika + custom | PyMuPDF + LangChain | ✅ **LlamaIndex + Unst.** |
| 10 | Embedding Model | **bge-m3** (multilingual, Vietnamese) | multilingual-e5-large | Oracle built-in | ⬜ **Khuyến nghị bge-m3** |
| 11 | API Security | **API Key (shared secret)** | JWT | mTLS | ⬜ **Khuyến nghị API Key** |
| 12 | WRITE Safety | **Pre-validate + Confirm + Idempotency** | Manual confirm only | Approval workflow only | ✅ **Full safety stack** |

---

#### 3.2 — Breakthrough mới: Dual Database Architecture

**[Kiến trúc #36]: Dual DB — 19c ERP + 23ai AI**
_Concept:_ Tách biệt hoàn toàn workload: Oracle 19c giữ toàn bộ data ERP và conversation history (gắn liền với nghiệp vụ), Oracle 23ai chuyên về AI operations — Vector Store, Semantic Cache, Verified Answers store. FastAPI kết nối đồng thời cả hai qua cx_Oracle.
_Novelty:_ Không phải chỉ là "thêm một DB" — đây là **phân chia trách nhiệm theo tính chất workload**: transactional vs. vector/semantic. Scale 23ai độc lập. Experiment AI features trên 23ai mà không đụng production 19c.

**Phân chia responsibility rõ ràng:**
```
Oracle 19c (ERP Production):
    ├─ Toàn bộ data nghiệp vụ (đơn hàng, kho, công nợ...)
    ├─ Conversation Store (chat_history table)
    └─ Execution target cho SQL được generate

Oracle 23ai (AI Layer):
    ├─ Vector Store — RAG Source embeddings (bge-m3)
    ├─ Vector Store — Document embeddings (Phase 3)
    ├─ Semantic Cache table (với TTL per data type)
    └─ Verified Answers library (Golden Query store)
```

**[Kiến trúc #37]: Oracle 23ai làm Semantic Cache**
_Concept:_ Thay vì Redis, dùng Oracle 23ai table với cột VECTOR — cache bằng cách tìm câu hỏi tương tự (cosine similarity > threshold) thay vì exact string match. TTL implement bằng cột `expires_at`.
_Novelty:_ Tận dụng Vector Search sẵn có, không cần infra mới, cache thông minh hơn Redis exact-match.

**[Kiến trúc #38]: Verified Answers trên Oracle 23ai**
_Concept:_ Golden Query Library lưu trong Oracle 23ai: câu hỏi chuẩn hóa + SQL đã verify + embedding. Lookup bằng vector similarity — tìm câu hỏi "tương đương" thay vì exact match.
_Novelty:_ 200 golden queries cover được hàng nghìn biến thể cách hỏi nhờ semantic matching.

---

#### 3.3 — Embedding Model Decision

**[Kiến trúc #39]: bge-m3 làm Embedding Backbone**
_Concept:_ BAAI/bge-m3 — model embedding đa ngôn ngữ, hỗ trợ tiếng Việt tốt, dimension 1024, chạy local trên cùng GPU server với Qwen2.5-Coder 32B. Dùng cho cả RAG Source embeddings và Semantic Cache.
_Novelty:_ Một model embedding phục vụ tất cả vector operations — RAG, cache, verified answers — nhất quán về vector space.

---

#### 3.4 — Tổ hợp cuối cùng: Full Architecture Stack

**Quyết định kiến trúc cuối cùng đã xác lập:**

- **[QĐ #1]** Manual RAG Source là con đường duy nhất khả thi
- **[QĐ #2]** Local LLM bắt buộc — server có GPU, data không ra ngoài
- **[QĐ #3]** Full architecture từ ngày đầu — không iterative
- **[QĐ #4]** Dual DB: Oracle 19c (ERP) + Oracle 23ai (AI) — phân tách workload
- **[QĐ #5]** ORDS là Integration bridge — APEX không gọi FastAPI trực tiếp
- **[QĐ #6]** Oracle 23ai phục vụ cả 3 AI state: Vector Store + Cache + Verified Answers

**Pipeline kiến trúc tổng thể — FINAL:**
```
[APEX UI — Chatbot Page]
         ↓ APEX REST call
[ORDS — Oracle REST Data Services]
         ↓ HTTP REST
[FastAPI Middleware — Python]
    │
    ├─① Query Rewriting (Qwen nhỏ/local)
    ├─② Intent Classification → group_functions + menus (19c)
    ├─③ Scope Clarification (nếu data có thể quá lớn)
    ├─④ Semantic Cache lookup (Oracle 23ai — cosine similarity)
    │       └─ HIT → trả về ngay
    ├─⑤ Verified Answers lookup (Oracle 23ai — vector match)
    │       └─ MATCH → trả về SQL đã verify
    ├─⑥ Query Decomposition (nếu complex)
    │       └─ Sub-queries → parallel RAG + SQL cho từng phần
    ├─⑦ RAG Retrieval — Module-Scoped
    │       └─ Oracle 23ai Vector Search
    │           └─ 4-Layer RAG Sources + Dynamic Few-Shot
    ├─⑧ SQL Generation (Qwen2.5-Coder 32B — local GPU)
    ├─⑨ SQL Guardrails (company_id presence check — hard block)
    ├─⑩ Parameterized Query (bind variables — no hardcode values)
    ├─⑪ Pre-execution Validation Rules (tồn kho? hạn mức? NCC active?)
    ├─⑫ Explain Before Execute (tiếng Việt — user confirm logic)
    ├─⑬ Execute → Oracle 19c (ERP data)
    ├─⑭ Confidence Score + Response synthesis
    ├─⑮ Cache write (Oracle 23ai — nếu confidence HIGH)
    ├─⑯ Conversation log (Oracle 19c — chat_history)
    └─⑰ Suggested Follow-up queries (2-3 câu)

WRITE Operations thêm (bước ⑪ → ⑬):
    ├─ Slot Filling (hỏi từng field còn thiếu)
    ├─ Command Confirmation Loop (explicit YES bắt buộc)
    ├─ Idempotency Key (chống double-submit)
    └─ Chatbot-Native Approval Workflow (nếu cần phê duyệt)

Phase 3 thêm (bước ⑦ mở rộng):
    ├─ LlamaIndex + Unstructured.io (PDF/Word → chunks)
    ├─ Document embeddings vào Oracle 23ai
    └─ Citation bắt buộc (trang, mục) khi trả lời từ tài liệu

Infrastructure:
    ├─ GPU Server: Qwen2.5-Coder 32B + bge-m3 (local)
    ├─ Oracle 19c: ERP data + Conversation Store
    └─ Oracle 23ai: Vector Store + Cache + Verified Answers
```

**Key Breakthrough từ Morphological Analysis:** Dual DB không phải overhead — đây là **kiến trúc phân tách sạch nhất** có thể đạt được với infrastructure hiện có: 19c giữ business truth, 23ai giữ AI intelligence. FastAPI là tầng orchestration duy nhất biết cả hai.

---

#### 3.5 — Quyết định còn mở (Secondary — có thể quyết định khi implement)

| # | Quyết định | Khuyến nghị | Lý do hoãn |
|---|---|---|---|
| A | Embedding Model | **bge-m3** | Cần test benchmark với data thực |
| B | API Security (APEX→FastAPI) | **API Key** (đơn giản nhất) | Có thể upgrade lên JWT sau |
| C | Monitoring Stack | **APEX Admin Dashboard** trước | Build sau khi có production data |
| D | Conversation Store: 19c vs 23ai | **19c** (gần ERP data hơn) | Không quan trọng — migrate dễ |

---

## Session Synthesis — Tổng kết toàn bộ Brainstorming

### Số ý tưởng được tạo ra

| Kỹ thuật | Ý tưởng |
|---|---|
| First Principles Thinking | #1 → #11 (11 ý tưởng + 1 quyết định kiến trúc) |
| Cross-Pollination | #12 → #35 (30 ý tưởng) |
| Morphological Analysis | #36 → #39 (4 ý tưởng breakthrough mới) |
| **Tổng** | **39 ý tưởng + 6 quyết định kiến trúc chính** |

---

### 4 Key Breakthroughs của Session

**Breakthrough #1 — Knowledge Capture là bài toán khó nhất**
> Độ chính xác của chatbot phụ thuộc vào RAG Sources, RAG Sources phụ thuộc vào tri thức con người. Bài toán AI trở thành bài toán organizational: ai viết, viết gì, viết như thế nào, duy trì ra sao.

**Breakthrough #2 — Query Decomposition là tính năng cốt lõi số 1**
> Người dùng chỉ đến chatbot khi câu hỏi quá phức tạp cho APEX page → đây không phải edge case, đây là use case chính. Thiết kế ngay từ đầu, không phải add-on.

**Breakthrough #3 — Tiered NL2SQL Strategy**
> Verified Answers (exact confidence) → Query Decomposition (complex) → RAG + SQL (general) — mỗi tầng tối ưu cho một loại câu hỏi khác nhau. Không để AI xử lý mọi thứ như nhau.

**Breakthrough #4 — Dual DB: 19c (Business Truth) + 23ai (AI Intelligence)**
> Oracle 19c giữ data ERP và conversation. Oracle 23ai giữ toàn bộ AI state: Vector Store + Semantic Cache + Verified Answers. FastAPI là tầng duy nhất biết cả hai — phân tách sạch, scale độc lập, experiment an toàn.

---

### Tech Stack Confirmed

```
LLM Engine:          Qwen2.5-Coder 32B (local GPU)
Embedding:           bge-m3 (local GPU, multilingual)
Middleware:          Python FastAPI
APEX Integration:    ORDS → FastAPI REST
ERP Database:        Oracle 19c (ERP data + Conversation)
AI Database:         Oracle 23ai (Vector + Cache + Verified Answers)
Document Processing: LlamaIndex + Unstructured.io (Phase 3)
Caching:             Oracle 23ai table (semantic similarity + TTL)
```

---

### Roadmap Implementation (3 Phases)

**Phase 1 — Core Q&A (MVP)**
1. FastAPI skeleton + ORDS integration
2. Identity Layer (group_functions → module context)
3. Manual RAG Source authoring tool (APEX page)
4. 4-Layer RAG Sources cho 2-3 module pilot
5. Qwen2.5-Coder 32B NL2SQL (basic)
6. SQL Guardrails + Parameterized queries
7. Conversation Store (Oracle 19c)
8. 50 Verified Answers (Golden Query Library)
9. Confidence Score + "Explain Before Execute"

**Phase 2 — Advanced Q&A + WRITE Operations**
1. Query Decomposition Engine
2. Semantic Cache (Oracle 23ai)
3. Verified Answers với semantic lookup (Oracle 23ai Vector)
4. WRITE: Slot Filling + Confirmation + Idempotency
5. Pre-execution Validation Rules
6. Chatbot-Native Approval Workflow
7. Usage Analytics Dashboard (admin)
8. Failure Pattern Mining từ conversation logs

**Phase 3 — Document RAG**
1. LlamaIndex + Unstructured.io document ingestion
2. Document embeddings vào Oracle 23ai
3. Citation bắt buộc khi trả lời từ tài liệu
4. Hybrid search: DB data + Document content trong cùng câu trả lời

---

### Rủi ro Cao nhất cần Mitigate

| Rủi ro | Mức độ | Mitigation |
|---|---|---|
| RAG Sources chất lượng kém | CRITICAL | Test-Driven RAG: 50 câu hỏi vàng trước, viết RAG để pass |
| Module owners không chịu viết tài liệu | HIGH | LLM-Assisted Authoring Tool — trả lời câu hỏi thay vì viết markdown |
| NL2SQL hallucinate SQL sai | HIGH | Verified Answers + SQL Guardrails + Explain Before Execute |
| Data isolation bị break | HIGH | company_id Guardrail là hard block, không bypass được |
| Performance chậm với complex queries | MEDIUM | Query Decomposition parallel + Semantic Cache |

---

*Session hoàn thành: 2026-03-07*
*Tổng thời gian: 2 sessions*
*Trạng thái: ✅ DONE — Sẵn sàng chuyển sang Product Brief hoặc Architecture Document*
