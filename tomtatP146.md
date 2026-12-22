# Tóm tắt Context Project P-146 (StatementReader — NLKPRMT v2.6)

> **Mục đích tài liệu:** Đóng gói toàn bộ ngữ cảnh kỹ thuật, nghiệp vụ, kết quả kiểm thử và khả năng tái sử dụng của project **P-146** (`d:\Coding\Project\P-146`) để làm nền tảng tham khảo/chuyển hóa cho cuộc thi **VNPT AI Hackathon 2026 — "Sovereign Intelligence, NOW!"**.

---

## 1. Tổng quan sản phẩm

* **Tên dự án:** StatementReader (IDP-13 / NLKPRMT) — Phiên bản hiện tại **v2.6**
* **Đường dẫn mã nguồn:** `d:\Coding\Project\P-146`
* **Live Production:** `https://nolookprompt.online` (AWS `ap-southeast-1`, EC2 `t3.medium`, Docker Compose)
* **Bài toán giải quyết:** Hệ thống Xử lý Tài liệu Thông minh (IDP) và Quản trị Ngân quỹ cho doanh nghiệp Việt Nam — chuyển đổi mọi sao kê ngân hàng (PDF có lớp văn bản hoặc PDF scan) thành bảng giao dịch chuẩn hóa có bằng chứng tọa độ PDF (bounding box), được kiểm toán số học 100% bằng `Decimal`, làm giàu ngữ nghĩa theo chuẩn kế toán Việt Nam và phê duyệt 4 mắt (`Maker ≠ Checker`).
* **Phạm vi ngân hàng nội địa (5 ngân hàng tại VN):** Vietcombank (VND), BIDV (VND), Techcombank (VND), VietinBank (VND), HSBC Việt Nam (USD).
* **Chuẩn nghiệp vụ Việt Nam tích hợp:**
  * Thông tư 200 & Thông tư 99/2025/TT-BTC (VAS), VAS 24 (Lưu chuyển tiền tệ).
  * Luật Thuế GTGT & Nghị định 181/2025 (ngưỡng thanh toán không dùng tiền mặt ≥ 5 triệu VND).
  * Chuẩn mực Kiểm toán VSA 505.
  * Đối chiếu Sổ phụ/Sổ tiền gửi MISA (`TK 112` / `S08-DN`) & Sổ chi tiết 9 phòng ban (`Mẫu 05-TT`).

---

## 2. Nguyên tắc kiến trúc & Bất biến cứng (Hard Invariants)

1. **Deterministic Financial Integrity (`0` Silent False-Pass):**
   * Toàn bộ số tiền dùng Python `Decimal` và SQL `NUMERIC(18,2)` — **tuyệt đối không dùng `float`**.
   * **LLM không bao giờ được sửa hoặc bịa số liệu Layer-1** (`posting_date`, `debit`, `credit`, `balance`).
   * Mọi dòng đều trải qua **Gate-4 Running Balance Audit** (`opening + credit - debit == closing`).
2. **Bằng chứng trên từng trường (Field-Level Evidence):**
   * Lưu bất biến `raw_text`, số trang, bounding box chuẩn hóa và `source_token_ids` từ hình học OCR/PDF (không tin tọa độ do VLM tự đoán).
   * Giá trị suy diễn được gắn nhãn rõ là `derived`.
3. **Human-in-the-Loop (HITL) & Four-Eyes Governance (`Maker ≠ Checker`):**
   * Tách biệt trách nhiệm (SoD) ở cả tầng Service (`src/idp/review/service.py`) và tầng Database (`chk_statements_four_eyes`).
   * Chuỗi kiểm toán chỉ thêm mới (append-only) có **SHA-256 hash chaining** (`src/idp/storage/audit.py`).
4. **Template không cần mã nguồn (Zero-Code YAML Bank Templates):**
   * Thêm ngân hàng mới chỉ cần thêm file YAML; khi Maker gắn cờ lỗi trích xuất lặp lại ≥ 3 lần, hệ thống tự sinh đề xuất cập nhật template YAML có dry-run và rollback.
5. **Ports & Adapters / Cloud & Provider Portability:**
   * Hạ tầng truy cập qua `src/idp/infra/` (Storage, Redis Streams Queue, DB, Cache, Locks, RateLimiter).
   * Tầng AI dùng adapter chuẩn OpenAI-compatible cấu hình qua `.env`, có Circuit Breaker + Failover + chế độ `mock` offline tất định.
6. **Observability Isolation:**
   * Chặn hoàn toàn internal logs đối với người dùng cuối; giám sát qua `ops-observer` (`:9095`), CloudWatch Logs Insights, AWS X-Ray và Langfuse OTLP.

---

## 3. Công nghệ & Kiến trúc hệ thống (Tech Stack & Services)

| Thành phần | Công nghệ / Chi tiết |
| :--- | :--- |
| **Frontend** | Next.js 14 App Router, PDF.js evidence overlay, `/audit-hub`, `/operations`, `/governance` (`:3000`) |
| **Core API** | Python 3.11+, FastAPI, Pydantic v2, JWT/OIDC, 6-role RBAC + RLS (`:8000`) |
| **Workers (Microservices)** | `extract-worker` (`:8002`), `ai-worker` (`:8003`), `export-worker` (`:8004`), `ops-observer` (`:9095`) |
| **Queue & Async** | Redis 7 Streams chia 2 làn: `fast` (≤ 8 trang) và `bulk` (> 8 trang) tránh nghẽn đầu hàng đợi dịp chốt sổ 600 trang |
| **Database & Storage** | PostgreSQL 16 (partitioned + Row-Level Security) + PgBouncer; AWS S3 / MinIO |
| **Extraction Engine** | Pre-Gate G2 Classifier → PyMuPDF / `pdfplumber` + Universal IR (Digital PDF: `0 VNĐ/trang`); Direct-Image AI + 5-column ink-band detector + RapidOCR ONNX cropped-strip verifier + 300-DPI re-verification (Scanned PDF: `~22 VNĐ/trang`) |
| **LLM / AI Stack (hiện tại)** | Primary: Aliyun Bailian / DashScope (`deepseek-v4.1-flash`, failover `qwen`) → Failover: Vertex AI (`gemini-2.5-flash`) / OpenAI → Offline deterministic fallback |
| **Observability** | PII-masked JSONL, OpenTelemetry, Langfuse OTLP (GenAI FinOps), AWS CloudWatch Logs Insights (`free_tier`), AWS X-Ray |

---

## 4. Bản đồ các module cốt lõi trong `src/idp/`

### 4.1 Extraction & Validation (Layer 1 — Số học & Bằng chứng)
* `src/idp/extraction/`:
  * `page_classifier.py`: Phân loại trang Pre-Gate G2 (text-layer vs scanned).
  * `text_layer.py`, `universal_ir.py` (~98 KB): Parser đa mỏ neo xử lý diễn giải nhiều dòng, lặp tiêu đề trang, dòng `BF/CF`, định dạng số VN/US, số âm ngoặc đơn.
  * `ocr_adapter.py`: Tích hợp RapidOCR / xác minh bản scan.
  * `attributes.py` (~64 KB): Trích xuất thuộc tính nghiệp vụ bằng regex/rule.
* `src/idp/validation/balance.py`: Kiểm toán số dư lũy kế `Decimal` (Gate-4) và thuật toán **Lookahead-1** khoanh vùng 5 loại lỗi: `ERR_SIGN_FLIP`, `ERR_AMOUNT`, `ERR_BALANCE`, `ERR_DECIMAL`, `ERR_MISSING_ROW` kèm gợi ý sửa 1-click.

### 4.2 AI & Agent Modules (`src/idp/ai/` — Layer 2 Ngữ nghĩa & Thẩm định)
* `client.py`: Unified AI provider adapter tích hợp **Circuit Breaker**, **Multi-provider Failover**, **Token Bucket**, **SSE Streaming** và **Cost Estimator**.
* `circuit_breaker.py`: Ngắt mạch tự động khi provider AI gặp lỗi/timeout.
* `enricher.py` (~49 KB): Làm giàu ngữ nghĩa LM-Primary — phân loại 6 nhóm nghiệp vụ, 14 mã `NV-01..NV-14`, trích khóa đối chiếu 1-N (HĐ/PO/SO/UNC), gợi ý tài khoản đối ứng Thông tư 200/99 (`TK 131/331/334/333/642/...`), phát hiện rủi ro ngữ nghĩa.
* `checker_agent.py` (~38 KB): **8-Pillar Deterministic + AI Checker 4-Eyes Audit Review Agent** — tổng hợp gói thẩm định trước khi Checker bấm Duyệt/Từ chối dựa trên 8 trụ cột:
  1. Gate-4 & Bảo toàn số dư / Chống scan rỗng
  2. Mapping tài khoản & Liên tục kỳ trước
  3. Sửa tay Maker & Tắt cảnh báo `Normal`
  4. Phân loại VAS TT 99/2025 & Khoản treo `NV-99`
  5. Tuân thủ Thuế GTGT & NĐ 181/2025 (≥ 5 triệu)
  6. Dấu hiệu Gian lận & Bất thường (Forensic Red Flags: chi cá nhân giám đốc, vay ngoài, dòng tiền vòng vo...)
  7. Đối soát Sổ phụ `S08-DN` & Chứng từ phòng ban (`Mẫu 05-TT`)
  8. Chuỗi bằng chứng SHA-256 & 4 mắt (SoD)
* `analyst.py` (~51 KB): **AI Copilot (Maker/CFO)** hỏi-đáp phân tích tài chính, trích dẫn trực tiếp mã dòng (`row_id`) và hộp bao PDF.
* `guardrails.py`: Bộ lọc phòng thủ chặn câu hỏi ngoài phạm vi tài chính với chi phí `$0.00` (`Guardrail Blocked`) và làm sạch đầu ra Copilot.
* `pattern_adapter.py` (~41 KB), `normal_patterns.py`, `memory_lifecycle.py`, `memo_knowledge.py`: Cơ chế học mẫu lặp lại từ phản hồi Maker (HITL adaptation), đề xuất YAML và quản lý bộ nhớ ngữ cảnh.

### 4.3 Nghiệp vụ Tài chính, Quản trị & Xuất dữ liệu
* `src/idp/analytics/`: `cashflow.py` (KPI dòng tiền thuần HĐKD, ADB, HHI đối tác, rò rỉ phí), `consolidation.py` (hợp nhất đa tài khoản, triệt tiêu chuyển khoản nội bộ, bảo toàn nguyên tệ), `forecast.py`, `fx_rates.py`.
* `src/idp/reconciliation/`: `matcher.py`, `company_ledger_db.py`, `department_compare.py` (đối soát `TK 112` & 9 phòng ban).
* `src/idp/rules/`: `engine.py` + `business_rules.yaml` (soạn luật định khoản bằng ngôn ngữ tự nhiên + mô phỏng Dry-Run).
* `src/idp/auth/` & `src/idp/review/`: **6 vai trò RBAC** (`uploader`, `treasury_operator` Maker, `accountant` Checker, `auditor`, `business_analyst`, `admin`) + Document-Level ACL (RLS) + Optimistic Locking.
* `src/idp/export/`: Xuất CSV UTF-8 BOM, multi-sheet VAS XLSX, MISA `S08-DN`.
* `src/idp/synthetic/` & `scripts/authentic_vn_renderer.py`: Bộ sinh PDF sao kê 5 ngân hàng Việt Nam chân thực (logo, bảng viền, tiếng Việt chuẩn) kèm ground-truth phục vụ benchmark và stress test.

---

## 5. Kết quả kiểm thử thực tế & Điểm tồn đọng (Tính đến 09/12/2026)

Nguồn: `Báo cáo test StatementReader v2.5.1 2.6 - 09 12 2026.md` (40 PDF mới hoàn toàn, 4 Tier × 10 file, 5 ngân hàng, VND & USD):

* **Kết quả đạt được:**
  * **40/40 file** khớp số dòng 100% và cho kết quả Gate-4 đúng kỳ vọng.
  * **30/30 file sạch** (Tier 1 sạch, Tier 2 bố cục khó/ngắt dòng/BF-CF, Tier 3 scan nghiêng `±1.5°..2.1°`) + **2 file nặng** (96–106 dòng, 6–7 trang): **100% Xanh** (lệch 0).
  * **8/8 file cài lỗi (Tier 4):** **100% bị chặn Đỏ**, chẩn đoán chính xác cả loại lỗi lẫn dòng ở **6/8 file**.
  * Sửa 1-click, chống tải trùng SHA-256, popup cảnh báo scan, **Checker Agent 8 tiêu chí**, **Copilot AI + Guardrail (`$0.00`)**, phân quyền 3 vai trò (Maker/Checker/Admin) và chuỗi SHA-256 (633 sự kiện) đều hoạt động ổn định.
* **Các điểm tồn đọng đã biết (cần xử lý nếu tái sử dụng/demo):**
  1. Chưa có mã lỗi riêng cho **giao dịch nhân đôi (`ERR_DUPLICATE_ROW`)** (hiện báo thành `ERR_AMOUNT`).
  2. Chỉ số đếm **token & chi phí LLM trên `/operations`** bị hiện `0`.
  3. Độ trễ chờ file scan **p95 ~128 giây** trên EC2 nhỏ.
  4. Một số lỗi hiển thị UI nhỏ: tên ngân hàng chưa đồng nhất (`Hsbc` vs `HSBC Vietnam`), cột `Dòng GD` hiện 0 ở tab Tiến độ, đồng bộ số đếm chip Đã duyệt và trạng thái hàng đợi `bulk`, bảng audit 4 cột ở `/governance` chưa deploy lên site.

---

## 6. Kho tài sản tài liệu sẵn có trong P-146

Có thể tham khảo trực tiếp để tăng tốc viết Proposal song ngữ Việt–Anh và dựng kiến trúc:
* **Tài liệu song ngữ (VI/EN):** `docs/submission/01_ONE_PAGE_BRIEF.{vi,en}.md`, `02_PRD.{vi,en}.md`, `03_UI_FLOW.{vi,en}.md`, `04_BRD.{vi,en}.md`, `05_SAD.{vi,en}.md`
* **Kiến trúc & DB:** `docs/submission/DATABASE_ERD_AND_RBAC_DESIGN.md`, `CLOUD_SYSTEM_FLOWS_AND_ARCHITECTURE_VI.md`, `SYSTEM_ARCHITECTURE_INTERACTIVE.html`, `docs/submission/diagrams/`
* **Tài sản Demo Day:** `demo_day/StatementReader_Presentation_Deck_v2.6_VI.pdf`, `StatementReader_Intro_60s_24fps_Full.mp4`, `StatementReader_RealLive_Demo_24fps_Full.mp4`, `demo_day.md`

---

## 7. Đánh giá chuyển hóa sang VNPT AI Hackathon 2026 ("Sovereign Intelligence, NOW!")

### 7.1 Mức độ phù hợp theo Track
* **Track 1 – The Dreamer (Phù hợp nhất — Lĩnh vực BFSI & AI Agent):**
  * Khớp trực tiếp định hướng **AI có chủ quyền (Sovereign AI)** cho dữ liệu tài chính/ngân hàng đặc thù Việt Nam.
  * Nổi bật vượt trội ở 3 tiêu chí: giải quyết bài toán thật + tích hợp AI có kiểm chứng số học (`Decimal` Gate-4) + quản trị rủi ro & chống hallucination (Guardrails, Checker Agent 8 trụ cột, Four-Eyes SoD, SHA-256 audit).
* **Track 2 – The Builder (Ít phù hợp trực tiếp):**
  * Track 2 chấm **AI Agent Harness** giải 100 task tổng quát trong Docker (shell, file, PDF, web, GUI). Chỉ có thể tái sử dụng một số pattern kỹ thuật (`circuit_breaker.py`, `guardrails.py`, `memory_lifecycle.py`, xử lý PDF/OCR).

### 7.2 Checklist bắt buộc khi chuyển hóa sang Track 1
1. **Thay thế tầng AI/OCR sang hệ sinh thái API của VNPT AI:**
   * Viết provider adapter mới trong `client.py` (thay Aliyun Bailian / Vertex AI bằng VNPT LLM / SmartBot / SmartVoice theo danh mục API BTC cấp).
   * Tích hợp VNPT SmartReader / OCR API vào `ocr_adapter.py` và triển khai trên hạ tầng VNPT Cloud (thay AWS).
2. **Đảm bảo tính mới & mở rộng phạm vi (Originality):**
   * Đối chiếu kỹ điều lệ BTC về dự án đã phát triển trước.
   * Định vị sản phẩm mới theo hướng **mở rộng vượt khỏi P-146**: ví dụ chuyển từ "đọc sao kê" sang **Nền tảng Sovereign BFSI Multi-Agent** (đối chiếu chéo đa chứng từ: sao kê + hóa đơn điện tử/VNPT Invoice + hợp đồng/PO; thẩm định tín dụng SME tự động cho ngân hàng; hoặc CFO Voice/Chat Agent trên nền VNPT AI).
3. **Hoàn thiện các lỗ hổng kỹ thuật trước khi demo Vòng 2:**
   * Bổ sung `ERR_DUPLICATE_ROW`, sửa metric đếm token/cost thực tế cho API VNPT AI, tối ưu latency xử lý scan.
