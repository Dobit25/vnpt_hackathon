# PHÁC THẢO Ý TƯỞNG GIẢI PHÁP — VNPT AI HACKATHON 2026
## Track 1: The Dreamer · Topic 01 (BFSI) — *"Sovereign Intelligence, NOW!"*

> **Tên giải pháp đề xuất:** **FinVeritas AI** — *Nền tảng Trí tuệ Nhân tạo có Chủ quyền Thẩm định Sao kê Đa ngân hàng, Phát hiện Rủi ro Dòng tiền & Tự động hóa Đối soát – Kiểm duyệt 4 Mắt cho Tổ chức BFSI.*
>
> **Đề bài mục tiêu (Topic 01 — BFSI):** Xây dựng giải pháp AI giúp tổ chức BFSI (*Banking, Financial Services, and Insurance* — Ngân hàng, Dịch vụ Tài chính, Bảo hiểm) nâng cao hiệu quả vận hành, quản trị rủi ro, gia tăng năng suất lao động và tối ưu trải nghiệm khách hàng.
>
> **Cấu trúc tài liệu:** Trình bày liền mạch theo 1 luồng storytelling từ Bối cảnh & Nỗi đau → Bài toán Nghiệp vụ theo **đủ 3 Hướng đặt bối cảnh BFSI** → Triết lý & Kiến trúc Giải pháp AI trên hệ sinh thái VNPT AI → 16 Hard Cases thực chiến → Metrics & Giá trị kinh doanh → Khả năng triển khai Production → **Bảng trả lời chi tiết cho 6 nhóm tiêu chí chấm điểm (100 điểm) của Ban Giám khảo cho cả 3 hướng**.

---

## CHƯƠNG 1 · BỐI CẢNH NGÀNH BFSI VIỆT NAM & NỖI ĐAU THỰC TẾ (THE PAIN POINT)

### 1.1 "Sao kê ngân hàng" — Nguồn sự thật dòng tiền (Financial Ground Truth) nhưng vẫn là điểm nghẽn thủ công lớn nhất của ngành BFSI
Trong hệ sinh thái **BFSI (Ngân hàng, Công ty Tài chính, Công ty Bảo hiểm, Chứng khoán, Trung gian thanh toán)** tại Việt Nam, sao kê ngân hàng là chứng từ pháp lý gốc phản ánh trung thực nhất dòng tiền vào – ra thực tế. Tuy nhiên, tại hầu hết các tổ chức BFSI hiện nay, việc tiếp nhận, đọc hiểu, kiểm chứng và đối soát sao kê đa ngân hàng vẫn đang là một "nút thắt cổ chai" tốn kém và đầy rủi ro:

1. **Phân mảnh dữ liệu đa ngân hàng & chưa có Open Banking toàn diện:**
   * Một doanh nghiệp SME hoặc một tổ chức BFSI đa chi nhánh thường vận hành đồng thời **3–8 tài khoản tại nhiều ngân hàng khác nhau** (Vietcombank, BIDV, Techcombank, VietinBank, HSBC Việt Nam…), giao dịch song song cả **VND và ngoại tệ (USD)**.
   * Dữ liệu gửi về tổ chức BFSI không phải định dạng chuẩn API mà là **hàng trăm đến hàng nghìn tệp PDF điện tử trộn lẫn bản scan đóng dấu đỏ, chữ ký, nghiêng mờ** với cấu trúc cột, nhãn ngôn ngữ (Việt/Anh/song ngữ) và quy ước phân trang hoàn toàn khác nhau.
2. **Độ phức tạp cực cao về bố cục & ngữ nghĩa kế toán – tài chính Việt Nam:**
   * **Bẫy định dạng số & dấu:** Cùng một chuỗi `1.250.000` hay `1,250,000.00` hay số âm trong ngoặc `(500,000)` mang ý nghĩa hoàn toàn khác nhau tùy ngân hàng và loại tiền tệ; diễn giải giao dịch ngắt 3–5 dòng, lặp tiêu đề đầu trang, xen kẽ dòng số dư chuyển trang (`BF/CF`).
   * **Bẫy ngược chiều hạch toán:** Trên sao kê ngân hàng, *Ghi Nợ (Debit) = tiền RA* và *Ghi Có (Credit) = tiền VÀO* — ngược hoàn toàn với sổ kế toán doanh nghiệp (`TK 112`).
   * **Ngôn ngữ thực tế khó nhằn:** Nội dung chuyển khoản tiếng Việt thường viết tắt, không dấu, chôn sâu các khóa đối chiếu quan trọng (số hóa đơn, PO, hợp đồng, MST 10–13 chữ số, mã tài khoản ảo VA).
3. **Rủi ro tài chính, gian lận và áp lực tuân thủ pháp lý ngày càng siết chặt:**
   * **Rủi ro làm giả / sai sót âm thầm:** Chỉ một dòng bị chỉnh sửa số tiền, đảo cột Nợ/Có, lặp giao dịch hoặc bị xóa bớt trong PDF là đủ làm sai lệch bức tranh dòng tiền thẩm định tín dụng hoặc báo cáo đối soát — nhưng mắt thường kiểm tra thủ công trên sao kê 50–100 trang gần như không thể phát hiện hết.
   * **Áp lực pháp lý mới từ năm 2026:** Tổ chức BFSI và khách hàng doanh nghiệp phải tuân thủ đồng thời **Thông tư 99/2025/TT-BTC** (thay thế Thông tư 200 từ 01/01/2026), **Luật Thuế GTGT & Nghị định 181/2025** (bắt buộc chứng từ không dùng tiền mặt với giao dịch `≥ 5.000.000 VNĐ`), **VAS 24** (Báo cáo lưu chuyển tiền tệ) và **Chuẩn mực kiểm toán VSA 505**.
   * **Yêu cầu kiểm soát nội bộ nghiêm ngặt:** Mọi quyết định phê duyệt tín dụng hay chốt sổ đối soát đều bắt buộc cơ chế **4 mắt (`Maker ≠ Checker`)**, truy vết ngược tới từng tọa độ trên chứng từ gốc và lưu nhật ký kiểm toán chống sửa đổi.

### 1.2 Vì sao các cách tiếp cận hiện tại đều thất bại?

| Cách tiếp cận hiện tại | Điểm gãy (Failure Mode) trong môi trường BFSI |
| :--- | :--- |
| **Nhập liệu & đối soát thủ công trên Excel** | Chậm (nhiều ngày để thẩm định 1 bộ hồ sơ vay 6–12 tháng hoặc chốt sổ cuối tháng), tốn nhân sự cấp cao cho việc sao chép cơ học, dễ sai sót âm thầm, không có dấu vết tọa độ kiểm toán. |
| **OCR truyền thống / Rule cứng theo mẫu** | Vỡ hoàn toàn khi ngân hàng đổi nhẹ bố cục, gặp diễn giải đa dòng, scan nghiêng có dấu đỏ, hoặc cần hiểu ngữ nghĩa dòng tiền (vay ngoài, dòng tiền vòng vo, phân loại nghiệp vụ). |
| **Dùng thuần LLM / VLM đọc trực tiếp toàn bộ PDF** | **3 rủi ro chết người với BFSI:** (1) **Ảo giác số học (Hallucination)** — AI dễ "tự làm tròn/bịa số" cho khớp số dư; (2) **Chi phí & độ trễ không kiểm soát** khi xử lý lô hàng trăm trang cuối tháng; (3) **Mất chủ quyền dữ liệu** nếu gửi sao kê nhạy cảm ra mô hình công cộng ở nước ngoài. |

> **Chân lý thiết kế dẫn tới giải pháp:** Ngành BFSI không cần một chatbot "đọc hộ PDF" hay một công cụ OCR đơn thuần. Ngành BFSI cần một hệ thống **AI có Chủ quyền (Sovereign AI)** kết hợp **Chứng minh Số học Tuyệt đối (Zero-Hallucination Deterministic Core)** với **AI Ngữ nghĩa & Đa tác tử Có kiểm soát (Governed Agentic AI)**.

---

## CHƯƠNG 2 · ĐỊNH NGHĨA BÀI TOÁN NGHIỆP VỤ & 3 HƯỚNG ĐẶT BỐI CẢNH BFSI

Vì cụm từ **"tổ chức BFSI"** bao phủ toàn bộ 3 khối *Banking – Financial Services – Insurance*, cùng một nền tảng lõi **FinVeritas AI** có thể định vị theo **3 hướng bối cảnh nghiệp vụ** khác nhau. Dưới đây là phân tích chi tiết cả 3 hướng để nhóm có thể chọn chiến lược sắc nét nhất cho Proposal Vòng 1 và Demo Vòng 2.

---

### HƯỚNG 1 · NGÂN HÀNG THƯƠNG MẠI / CÔNG TY TÀI CHÍNH
#### *Bài toán: Thẩm định Tín dụng Doanh nghiệp (SME/Corporate) & Quản trị Rủi ro Dòng tiền*

* **Bối cảnh vận hành:** Khi doanh nghiệp SME hoặc doanh nghiệp vừa nộp hồ sơ xin cấp hạn mức tín dụng / vay vốn lưu động tại Ngân hàng A, họ buộc phải cung cấp **sao kê 6–12 tháng gần nhất của toàn bộ các tài khoản đang mở tại nhiều ngân hàng khác nhau** (VCB, BIDV, TCB, VietinBank, HSBC…).
* **Quy trình hiện trạng (As-Is) & Nỗi đau:**
  * Chuyên viên Quan hệ Khách hàng (RM) và Chuyên viên Thẩm định Tín dụng phải gõ tay hoặc dùng công cụ rời rạc để tổng hợp hàng nghìn dòng giao dịch từ nhiều file PDF/scan.
  * Không có cơ chế toán học tự động kiểm tra xem khách hàng có **chỉnh sửa file PDF sao kê (tampering)** để thổi phồng doanh thu/số dư hay không.
  * Rất khó phát hiện nhanh các dấu hiệu rủi ro ẩn trong diễn giải tiếng Việt không dấu như: **dòng tiền vòng vo (tự chuyển qua lại giữa các TK của cùng chủ sở hữu để tạo doanh số ảo), trả lãi vay tín dụng đen/vay ngoài, rút tiền mặt bất thường hoặc chi tiêu cá nhân của giám đốc**.
  * Thời gian từ lúc nhận hồ sơ đến lúc trình Hội đồng Tín dụng mất **3–5 ngày**, làm giảm trải nghiệm khách hàng vay vốn và tăng nguy cơ mất khách vào tay đối thủ.
* **Quy trình mục tiêu với FinVeritas AI (To-Be):**
  1. **Định danh & Nạp hồ sơ:** Khách hàng/RM xác thực đại diện pháp luật qua **VNPT eKYC** và tải đồng loạt 6–12 tháng sao kê đa ngân hàng (hàng đợi bất đồng bộ không khóa giao diện).
  2. **Kiểm định tính toàn vẹn (Anti-Tampering Gate-4):** Hệ thống bóc tách số liệu bằng `Decimal` 100%, kiểm tra cân đối từng dòng (`opening + credit - debit == closing`). Mọi sao kê bị sửa số, xóa dòng, đảo Nợ/Có hoặc nhân đôi dòng bị chặn đỏ tức thì, định vị chính xác mã lỗi và tô sáng tọa độ ô trên PDF gốc.
  3. **Chấm điểm Dòng tiền & Forensic AI:** Hợp nhất đa tài khoản (tự triệt tiêu chuyển khoản nội bộ, bảo toàn nguyên tệ VND/USD), tính ngay **Dòng tiền thuần HĐKD (VAS 24), Số dư bình quân ngày (ADB), Độ tập trung đối tác (HHI), Rò rỉ phí & Dự báo dòng tiền 30–60–90 ngày**; kích hoạt **Agent Thẩm định 8 trụ cột** soi dấu hiệu gian lận/rủi ro tín dụng.
  4. **Phê duyệt 4 mắt & Hỏi-đáp Copilot:** RM (Maker) xử lý ngoại lệ → Cấp phê duyệt Tín dụng (Checker) dùng **Checker AI Agent** & **Risk Copilot** (có trích dẫn `row_id` và hộp bao PDF) để ra quyết định trong vài phút thay vì nhiều ngày.
* **Tác động tới 4 trụ cột Topic 01:** Đánh cực mạnh vào **Quản trị rủi ro (chống gian lận sao kê & nợ xấu)**, **Tối ưu trải nghiệm khách hàng (duyệt vay nhanh)** và **Gia tăng năng suất RM/Thẩm định**.

---

### HƯỚNG 2 · CÔNG TY BẢO HIỂM / CÔNG TY TÀI CHÍNH / FINTECH ĐA CHI NHÁNH
#### *Bài toán: Tự động hóa Vận hành Thanh toán, Đối soát 3 Chiều & Kiểm toán Hậu kiểm 4 Mắt*

* **Bối cảnh vận hành:** Một Công ty Bảo hiểm phi nhân thọ/nhân thọ, Công ty Tài chính hoặc Tổ chức trung gian thanh toán vận hành **mạng lưới nhiều chi nhánh/khối phòng ban** (ví dụ: 9 đơn vị nghiệp vụ như Bồi thường, Khai thác đại lý, Kênh Bancassurance, Marketing, Vận hành, CNTT, Nhân sự, Thu mua, Tài chính) dùng chung hệ thống tài khoản tổng tại nhiều ngân hàng (VCB, BIDV, TCB, VietinBank, HSBC USD).
* **Quy trình hiện trạng (As-Is) & Nỗi đau:**
  * Cuối ngày/cuối tháng, phòng Ngân quỹ – Kế toán phải nhận hàng trăm sao kê ngân hàng (lô cao điểm 50–600 trang) và đối chiếu 3 chiều với bảng kê chứng từ (`Mẫu 05-TT`) do từng chi nhánh/phòng ban gửi lên cùng sổ tiền gửi kế toán (`TK 112` / `S08-DN`).
  * Liên tục phát sinh **3 nhóm xung đột hóc búa** chiếm 80% thời gian tra soát thủ công (15–25 phút/giao dịch):
    1. *Khai trùng liên đơn vị:* Hai phòng ban/chi nhánh cùng kê khai một khoản chi/thu trên tài khoản tổng → nguy cơ hạch toán trùng chi phí hoặc chi bồi thường trùng.
    2. *Lệch phí ngân hàng & lệch ngày cut-off:* Số tiền trên sao kê chênh phí chuyển khoản/VAT so với bảng kê chứng từ của đơn vị.
    3. *Giao dịch vô chủ (Unattributed):* Tiền vào/ra trên sao kê nhưng không đơn vị nào nhận trách nhiệm kê khai.
  * Không có cơ chế cô lập dữ liệu theo phòng ban khi nộp chứng từ, khó kiểm soát tuân thủ thuế GTGT (**NĐ 181/2025 ≥ 5 triệu**), và việc kiểm toán nội bộ/hậu kiểm cuối kỳ thiếu bằng chứng truy vết bất biến.
* **Quy trình mục tiêu với FinVeritas AI (To-Be):**
  1. **Cô lập nộp chứng từ theo đơn vị:** Nhân sự từng chi nhánh/phòng ban (`Uploader`) đăng nhập cổng cô lập (Row-Level Security, chặn `403` chéo phòng) để nộp bảng kê `Mẫu 05-TT`.
  2. **Nạp sao kê đa ngân hàng & Kiểm chứng Gate-4:** Chuyên viên Ngân quỹ (`Maker`) tải hàng loạt sao kê vào hàng đợi Dual-Lane (`fast`/`bulk`); hệ thống tự bóc tách, chuẩn hóa và xác minh cân đối số dư 100% `Decimal`.
  3. **Đối soát 3 chiều & Truy vết Chuỗi Nhân quả AI (Selective Causal Agent):** Tầng 1 xác định (`0 VNĐ`, `< 1s`) bắt sống toàn bộ ca trùng lặp liên đơn vị, lệch phí và giao dịch vô chủ; Tầng 2 AI chỉ kích hoạt cho đúng ~5% ca lệch để ghép bằng chứng đa nguồn (Sao kê ↔ Bảng kê 05-TT ↔ Mapping tài khoản ảo VA ↔ Lịch sử đối tác) và chỉ đích danh đơn vị/người phụ trách xử lý.
  4. **Học tri thức có kiểm soát (Governed Memory Lifecycle):** Phản hồi chỉnh sửa của Maker được ẩn danh chứng từ riêng → đưa vào `Pending` → Kế toán trưởng (`Checker`) duyệt `Promote` thành `Shared Signal` để tháng sau tự hạch toán chuẩn (không lặp cảnh báo thừa), kèm nút `Rollback` 1 chạm.
  5. **Phê duyệt 4 mắt & Hậu kiểm 3 vai trò:** `Checker` chạy **Checker AI 8 trụ cột**, ký duyệt 4 mắt, xuất file đối soát chuẩn **MISA `S08-DN` / VAS Thông tư 99/2025**, và gán đích danh Kiểm toán nội bộ (`Post-Auditor`) xuất Báo cáo Hậu kiểm Tháng có chữ ký toàn vẹn `X-Report-SHA256`.
* **Tác động tới 4 trụ cột Topic 01:** Đánh cực mạnh vào **Nâng cao hiệu quả vận hành**, **Gia tăng năng suất lao động (giảm 80–90% công sức đối soát/tra soát)** và **Quản trị rủi ro kiểm soát nội bộ / tuân thủ kiểm toán**.

---

### HƯỚNG 3 · NỀN TẢNG BFSI TOÀN DIỆN (DUAL-CORE SOVEREIGN PLATFORM — KẾT HỢP HƯỚNG 1 + HƯỚNG 2)
#### *Bài toán: Một hạ tầng lõi Sovereign AI duy nhất giải quyết cả Front/Middle-Office (Thẩm định Tín dụng) & Back-Office (Vận hành Đối soát – Kiểm toán 4 Mắt)*

* **Triết lý định vị:** Các tổ chức BFSI quy mô tập đoàn tài chính (Ngân hàng có công ty con Tài chính/Bảo hiểm/Chứng khoán) thực chất đang phải giải quyết **cùng một bài toán dữ liệu lõi** ở hai đầu chuỗi giá trị:
  * **Phân hệ A — Credit & Cashflow Risk Intelligence (Front/Middle-Office):** Tiếp nhận sao kê đa ngân hàng từ khách hàng doanh nghiệp/SME → chống giả mạo Gate-4 → phân tích dòng tiền VAS 24 / ADB / HHI / Forensic Red Flags → hỗ trợ RM & Hội đồng Tín dụng phê duyệt nhanh.
  * **Phân hệ B — Treasury Reconciliation & 4-Eyes Audit Hub (Back-Office):** Tiếp nhận sao kê vận hành của chính tổ chức BFSI → đối soát 3 chiều đa chi nhánh/phòng ban → truy vết chuỗi nhân quả AI → quản trị bộ nhớ `Pending/Promote/Rollback` → hậu kiểm 3 vai trò & xuất sổ chuẩn VAS/ERP.
* **Giá trị kiến trúc dùng chung:** Cả hai phân hệ dùng chung **100% động cơ lõi** (Tiered Extraction Engine, Deterministic Gate-4, VNPT AI Gateway Adapter, 8-Pillar Checker Agent, Governed Memory, 6-Role RBAC/RLS & SHA-256 Audit Chain) — giúp tổ chức BFSI đầu tư 1 nền tảng nhưng giải quyết trọn vẹn cả **4/4 mục tiêu của Topic 01**.

### Bảng so sánh chiến lược 3 hướng (để nhóm chốt phương án trình bày)

| Tiêu chí so sánh | Hướng 1 (Ngân hàng — Thẩm định Tín dụng SME) | Hướng 2 (Bảo hiểm / Tài chính — Vận hành & Đối soát 4 mắt) | Hướng 3 (Dual-Core BFSI Platform — Kết hợp) |
| :--- | :--- | :--- | :--- |
| **Mức độ "gây ấn tượng" tức thì với BGK** | Rất cao (gắn trực tiếp tăng trưởng tín dụng & chống nợ xấu) | Cao (chiều sâu vận hành & kiểm soát nội bộ cực thực tế) | Cao nhất nếu kể mạch lạc theo mô hình "1 Lõi — 2 Ứng dụng" |
| **Độ phủ 4 mục tiêu Topic 01** | 3.5 / 4 (mạnh nhất Rủi ro & Trải nghiệm KH) | 3.5 / 4 (mạnh nhất Vận hành, Năng suất & Kiểm soát) | **4 / 4 toàn diện** |
| **Mức độ trưng bày hết chiều sâu kỹ thuật** | Trưng bày mạnh Extraction, Gate-4, Analytics, Forensic, Checker 8 trụ cột, Copilot, eKYC | Trưng bày **100% mọi tính năng** (gồm cả Đối soát 3 chiều, Truy vết nhân quả & Memory Lifecycle) | Trưng bày **100% tính năng** theo 2 kịch bản demo nối tiếp |
| **Rủi ro cần kiểm soát khi viết Proposal** | Dễ bỏ phí điểm sáng "Truy vết nhân quả 3 chiều" nếu không gắn vào đối soát hồ sơ vay | Cần nhấn rõ bối cảnh là *Tổ chức Bảo hiểm / Tài chính đa chi nhánh* (không nhầm sang DN thương mại) | Cần khung trình bày gọn gàng (1 kiến trúc lõi, 2 luồng nghiệp vụ) để không bị cảm giác ôm đồm |

> **Khuyến nghị chiến lược:** Trong Proposal Vòng 1, định vị sản phẩm theo **Hướng 3 (Nền tảng lõi Dual-Core BFSI)** để ăn trọn 4/4 mục tiêu Topic 01 và chứng minh khả năng mở rộng toàn ngành, nhưng **chọn 1 câu chuyện dẫn dắt chủ lực (Hero Use-case)** tùy thế mạnh đội khi Demo Vòng 2 (ví dụ: *Ngân hàng/Tài chính dùng Phân hệ A thẩm định sao kê SME chống giả mạo & Phân hệ B đối soát vận hành đa chi nhánh 4 mắt*).

---

## CHƯƠNG 3 · ĐỀ XUẤT GIẢI PHÁP & TRIẾT LÝ CÔNG NGHỆ ("SOVEREIGN AI-FIRST, ZERO-HALLUCINATION BY DESIGN")

### 3.1 Nguyên lý bất biến của giải pháp (6 Hard Invariants)
Để AI có thể đi vào vận hành thật (Production) trong môi trường BFSI có mức độ nhạy cảm cao nhất, **FinVeritas AI** được xây dựng trên 6 nguyên tắc kiến trúc bất biến:

1. **Tách cứng Layer-1 Số học (`Decimal`) và Layer-2 Ngữ nghĩa AI:** Mọi giá trị tiền tệ sử dụng kiểu `Decimal` (Python) và `NUMERIC(18,2)` (PostgreSQL) — **tuyệt đối không dùng `float`**. Mô hình ngôn ngữ (LLM) **không bao giờ được phép tự sửa hoặc bịa số liệu Layer-1** (`posting_date`, `debit`, `credit`, `balance`).
2. **Không bỏ sót âm thầm (`0` Silent False-Pass):** Mọi trang tài liệu, mọi dòng giao dịch và mọi dòng loại trừ cấu trúc (`BF/CF`, tiêu đề lặp) đều được hạch toán đầy đủ. Mọi sao kê đều phải vượt qua cổng kiểm toán số dư **Gate-4**; tệp rỗng/scan hỏng 0 giao dịch bị chặn cứng, không thể auto-pass.
3. **Bằng chứng truy vết cấp ô (Field-Level Evidence):** Mỗi giá trị trích xuất giữ bất biến văn bản gốc (`raw_text`), số trang (`page`), tọa độ hộp bao hình học (`bbox`) và `source_token_ids` lấy từ lớp hình học PDF/OCR (không tin tọa độ do VLM tự đoán). Giá trị suy diễn được gắn nhãn minh bạch là `derived`.
4. **Học tập có kiểm soát (Governed AI Memory):** AI chỉ được phép tái sử dụng tri thức nghiệp vụ sau khi đã ẩn danh thông tin nhạy cảm và vượt qua cổng phê duyệt của con người (`Checker`) — đồng thời hỗ trợ thu hồi (`Rollback`) tức thì.
5. **Tách biệt trách nhiệm 4 mắt & 3 lớp con người (Segregation of Duties):** Chặn tự phê duyệt (`Maker ≠ Checker`) đồng thời ở tầng Service API, tầng ràng buộc cơ sở dữ liệu (`CHECK constraint`) và tầng kiểm thử tự động; phân định rõ `Maker` – `Checker` – `Post-Auditor`.
6. **Chủ quyền dữ liệu & Độc lập hạ tầng (Sovereign by Design):** 100% dữ liệu tài chính lưu trữ và xử lý trong lãnh thổ Việt Nam trên **VNPT Cloud / On-Premise**; toàn bộ năng lực AI khai thác hệ sinh thái **VNPT AI APIs** qua kiến trúc Ports & Adapters.

### 3.2 Sáu trụ cột công nghệ lõi trong FinVeritas AI

#### Trụ cột 1: Định tuyến Suy luận Phân tầng (Tiered Inference Routing — Tiết kiệm 83–91% chi phí)
Thay vì đẩy mọi trang PDF qua mô hình VLM tốn kém, hệ thống sử dụng bộ phân loại **Pre-Gate G2** để định tuyến thông minh theo từng trang:
* **Làn Digital Text-Layer (~70–85% khối lượng thực tế):** Xử lý bằng lớp trích xuất xác định (PyMuPDF / `pdfplumber` + bộ phân tích **Universal IR đa mỏ neo**). Xử lý gọn diễn giải ngắt 3–5 dòng, lặp tiêu đề đầu trang, dòng `BF/CF`, định dạng số Việt Nam (`1.250.000,00`), chuẩn Anh (`1,250,000.00`), số âm trong ngoặc đơn `(500,000)`. **Chi phí AI = `0 VNĐ/trang`, độ trễ `< 1 giây`.**
* **Làn Scan / Nghiêng / Đóng dấu đỏ:** Định tuyến qua **VNPT SmartReader OCR API** kết hợp bộ phát hiện 5 cột dựa trên dải mật độ mực (*5-column ink-band detector*) + xác minh cắt dải cục bộ (*cropped-strip OCR verifier*) + tái xác minh độ phân giải cao 300-DPI tại đúng vùng có bất thường số học. **Chi phí ước tính chỉ ~`22 VNĐ/trang`** nhưng vẫn bảo toàn hộp bao tọa độ chính xác cho từng ô dữ liệu.

#### Trụ cột 2: Cổng Kiểm chứng Số học Gate-4 & Định vị 6 Mã Lỗi Kinh điển (Lookahead-1 Fault Localization)
Sau khi chuẩn hóa Layer-1, động cơ tất định chạy kiểm tra chuỗi số dư lũy kế trên từng dòng:
$$\text{Balance}_{i} = \text{Balance}_{i-1} + \text{Credit}_{i} - \text{Debit}_{i}$$
Khi phát hiện sai lệch dù chỉ `1 VNĐ` (hoặc `0.01 USD`), thuật toán **Lookahead-1** phân tích bước nhảy giữa dòng $i$ và dòng $i+1$ để định vị chính xác dòng lỗi và phân loại vào **6 mã lỗi chuẩn**:
1. `ERR_DUPLICATE_TX`: Dòng giao dịch bị nhân đôi liền kề (trùng ngày/diễn giải/số tiền) làm lệch số dư chạy → gợi ý hủy dòng lặp.
2. `ERR_SIGN_FLIP`: Đảo cột Nợ ↔ Có (độ lệch bằng đúng $2 \times \text{số tiền}$) → gợi ý đảo chiều.
3. `ERR_DECIMAL`: Lệch dấu thập phân lũy thừa 10 ($10\times$, $100\times$) → đề xuất giá trị chính xác.
4. `ERR_MISSING_ROW`: Bỏ sót giao dịch giữa chừng gây bước nhảy số dư → khoanh vùng vị trí thiếu.
5. `ERR_AMOUNT`: Sai chữ số trong cột phát sinh (do dấu đỏ/nhòe scan hoặc chỉnh sửa PDF).
6. `ERR_BALANCE`: Sai chữ số tại cột số dư lũy kế.

Người dùng click vào dòng lỗi → **PDF Viewer tự động cuộn đúng trang và tô sáng ô tọa độ gốc (`?row=rXXX`)** → xác nhận sửa kèm lý do → Gate-4 kiểm toán lại tức thì về lệch `0` và lưu lịch sử phiên bản `v1 → v2`. Các lỗi mức `critical` bị **khóa nút Mark Normal**, ngăn chặn hành vi "tắt đại cảnh báo".

#### Trụ cột 3: Hệ Đa tác tử AI Chọn lọc trên Hệ sinh thái VNPT AI (Selective Multi-Agent AI)
Chỉ sau khi Layer-1 đảm bảo toàn vẹn, hệ thống mới kích hoạt các tác vụ AI giàu giá trị gia tăng thông qua **VNPT AI API Gateway**:

| Tác tử / Mô-đun AI | API VNPT AI tích hợp | Nhiệm vụ chuyên sâu & Cơ chế kiểm soát |
| :--- | :--- | :--- |
| **1. Document Scan & OCR Adapter** | **VNPT SmartReader API** | Bóc tách văn bản + tọa độ hình học từ PDF scan nghiêng (`±2°`), ảnh mờ, dấu đỏ; bảo toàn bằng chứng tọa độ cho mọi trường. |
| **2. Identity Trust Gate** *(Hướng 1 & 3)* | **VNPT eKYC / IDCheck API** | Xác thực danh tính đại diện pháp luật/chủ hồ sơ tín dụng khi nộp bộ sao kê vay vốn, khép kín chuỗi tin cậy khách hàng ↔ dòng tiền. |
| **3. Layer-2 Semantic Enricher** | **VNPT LLM API** | Xử lý diễn giải tiếng Việt không dấu/viết tắt: gán 6 nhóm nghiệp vụ, 14 mã `NV-01..NV-14`, trích mảng khóa đối chiếu 1-N (HĐ/PO/SO/UNC/MST), gợi ý hạch toán **Thông tư 99/2025** (`TK 131/331/334/333/642/...`), phát hiện rủi ro ngữ nghĩa. |
| **4. Selective Causal Chain Agent** *(Hướng 2 & 3)* | **VNPT LLM API** *(+ Offline Fallback)* | **Không chạy trên 95% dòng sạch**; chỉ kích hoạt cho đúng **~5% ca xung đột** sau đối soát 3 chiều (`cross_department_duplicate`, `amount_date_fee_variance`, `unattributed_transaction`). Dựng chuỗi nhân quả từng bước có trích dẫn `row_id` & `submission_id` (qua Citation Sanitizer chống bịa mã), chỉ rõ đơn vị/email phụ trách; tự động fallback sang `causal-rule-engine-v1` khi offline. |
| **5. 8-Pillar Checker Audit Agent** | **VNPT LLM API** *(grounded 100% trên JSON `Decimal`)* | Tổng hợp báo cáo thẩm định cho Checker theo **8 trụ cột bắt buộc**: (1) Gate-4 & chống scan rỗng; (2) Mapping & liên tục kỳ trước; (3) Sửa tay Maker & tắt cảnh báo; (4) Phân loại VAS TT 99/2025 & khoản treo `NV-99`; (5) Tuân thủ Thuế GTGT & **NĐ 181/2025 (`≥ 5 triệu`)**; (6) **Forensic Red Flags** (chi cá nhân lãnh đạo, vay ngoài, dòng tiền vòng vo); (7) Đối soát 3 chiều `S08-DN` / `05-TT`; (8) Chuỗi bằng chứng SHA-256 & 4 mắt SoD. Trả khuyến nghị: `APPROVE_RECOMMENDED` / `CONDITIONAL_REVIEW` / `REJECT_RECOMMENDED`. |
| **6. BFSI Risk & CFO Copilot** | **VNPT LLM API** *(+ tùy chọn VNPT SmartBot / SmartVoice)* | Hỏi-đáp phân tích dòng tiền thuần HĐKD (VAS 24), ADB, HHI đối tác, rò rỉ phí, dự báo 30–60–90 ngày, hợp nhất đa ngân hàng (triệt tiêu chuyển khoản nội bộ, bảo toàn nguyên tệ). Mọi con số bám 100% `Decimal` kèm link mở tọa độ PDF. Tích hợp **Policy Guardrail** chặn câu hỏi ngoài phạm vi & prompt injection ở chi phí **`0 VNĐ` (`$0.00`)**. |

#### Trụ cột 4: Vòng đời Bộ nhớ AI Có kiểm soát (Governed Memory Lifecycle)
Giải quyết bài toán kinh điển *"AI càng tự học càng dễ nhiễm lỗi dây chuyền"* bằng cơ chế quản trị 4 trạng thái:
1. **Sanitize & Pending:** Khi Maker chỉnh sửa phân loại hoặc đánh dấu bình thường, bộ lọc `strip_sensitive_entities` tự động bóc sạch số hóa đơn (`<inv>`), số tài khoản (`<acct>`), mã số thuế (`<mst>`) để chống nhiễm chéo, rồi đưa mẫu tổng quát vào hàng chờ `Pending`.
2. **Risk-Blocked Guard:** Các mẫu dính lỗi Gate-4, dấu hiệu Forensic hoặc giao dịch rủi ro thuế `≥ 5 triệu` (NĐ 181/2025) bị gắn cờ `risk_blocked` — **cấm tuyệt đối tự động Promote**.
3. **Checker Governance (`Promote`):** Maker bị chặn (`403`) không thể tự kích hoạt tri thức lên toàn tổ chức. Chỉ khi đạt ngưỡng lặp qua nhiều chứng từ sạch (`hit_count ≥ 3`) hoặc được `Checker/Admin` bấm duyệt `Promote`, mẫu mới trở thành **Shared Signal** (ghi nhật ký SHA-256).
4. **Zero-Repeat & 1-Click Rollback:** Kỳ tiếp theo, giao dịch tương tự (dù khác số hóa đơn/STK mới) tự động nhận diện chuẩn mà **không tốn thêm lượt gọi LLM** và không lặp cảnh báo thừa; khi chính sách thay đổi, Checker có thể bấm **Rollback 1 chạm** thu hồi ngay lập tức.

#### Trụ cột 5: Zero-Code Adaptive YAML Templates & Natural-Language Rule Studio
* **Mẫu ngân hàng không cần mã nguồn:** Bố cục từng ngân hàng được định nghĩa bằng tệp YAML tách biệt; khi ngân hàng cập nhật mẫu mới hoặc bổ sung ngân hàng mới, Quản trị viên chỉ cần nạp YAML + chạy cổng kiểm thử hồi quy. Nếu Maker gắn cờ lỗi bố cục lặp `≥ 3` lần, hệ thống tự sinh bản đề xuất vá YAML có dry-run và rollback.
* **Soạn quy tắc nghiệp vụ bằng ngôn ngữ tự nhiên:** Nghiệp vụ viên mô tả luật phân loại/cảnh báo bằng tiếng Việt → hệ thống biên dịch sang rule cấu trúc và chạy **Dry-Run Simulation** hiển thị trực quan diff trước/sau trên tập dữ liệu lịch sử trước khi Checker bấm lưu chính thức.

#### Trụ cột 6: Quản trị 6 Vai trò RBAC, Cô lập Dữ liệu RLS & Hậu kiểm 3 Lớp
* **6 vai trò tách bạch:** `Uploader` (chỉ nộp & xem đúng chi nhánh/phòng ban của mình), `Maker` (RM / Chuyên viên Ngân quỹ), `Checker` (Kế toán trưởng / Cấp phê duyệt Tín dụng), `Post-Auditor` (Kiểm toán nội bộ — 100% chỉ đọc & xác nhận hậu kiểm), `Risk/Business Analyst` (phân tích FP&A/tín dụng chỉ đọc), `Admin` (quản trị hạ tầng/ACL/YAML, bị cấm phê duyệt tài chính & xuất ERP).
* **Hậu kiểm Tháng 3 vai trò & Nhật ký bất biến:** Mỗi hồ sơ gắn đích danh 3 cá nhân (**Người lập · Người duyệt · Người hậu kiểm**); toàn bộ hành động (xem, sửa, duyệt, promote, rollback, export) được nối chuỗi băm **SHA-256 append-only** kèm IP và `trace_id`, báo cáo xuất ra mang header kiểm chứng toàn vẹn `X-Report-SHA256`.

---

## CHƯƠNG 4 · KIẾN TRÚC HỆ THỐNG END-TO-END & HẠ TẦNG SOVEREIGN AI TRÊN VNPT CLOUD

### 4.1 Sơ đồ Kiến trúc Tổng thể (Sovereign Cloud / On-Premise Ready)

```mermaid
flowchart TB
    subgraph Users["Người dùng Tổ chức BFSI (6-Role RBAC + RLS)"]
        U1["Uploader / Chi nhánh (Cô lập RLS)"]
        U2["Maker (RM Tín dụng / Ngân quỹ)"]
        U3["Checker (Phê duyệt Tín dụng / KTT)"]
        U4["Post-Auditor & Risk Analyst (Read-only)"]
    end

    subgraph FE["Presentation Layer — Next.js 14 App Router"]
        WB["Workbench 2 cột (PDF.js BBox <-> Bảng GD)"]
        HUB["Audit Hub (8-Pillar Checker + Memory + Hậu kiểm)"]
        REC["Trung tâm Đối soát 3 chiều & Truy vết Nhân quả"]
        CFO["Dashboard Dòng tiền VAS 24 / Tín dụng & Copilot"]
    end

    subgraph API["Application Layer — FastAPI Microservices"]
        CORE["core-api (JWT/OIDC + RBAC + Validation + Guardrails)"]
        Q["Redis 7 Streams Dual-Lane (fast <= 8 trang | bulk > 8 trang)"]
        W1["extract-worker (Pre-Gate G2 + Universal IR + Gate-4 Decimal)"]
        W2["ai-worker (Enricher + Causal Agent + 8-Pillar Checker + Memory)"]
        W3["export-worker (MISA S08-DN / VAS XLSX / Credit Report / SHA-256)"]
        OBS["ops-observer (Isolated Telemetry — PII Masked)"]
    end

    subgraph VNPTAI["Hệ sinh thái VNPT AI (Sovereign AI Gateway)"]
        SR["VNPT SmartReader OCR API"]
        LLM["VNPT LLM / GenAI API (Circuit Breaker + Token Bucket)"]
        EKYC["VNPT eKYC / IDCheck API"]
        BOT["VNPT SmartBot / SmartVoice (Tùy chọn mở rộng)"]
    end

    subgraph Data["Sovereign Data Layer (VNPT Cloud / On-Premise VN)"]
        PG["PostgreSQL 16 (Partitioned + RLS + PgBouncer + NUMERIC 18,2)"]
        S3["VNPT Object Storage (S3-Compatible — PDF & Artifacts)"]
        AUD["Append-Only SHA-256 Hash-Chained Audit Trail"]
    end

    Users --> FE
    FE --> CORE
    CORE --> Q
    CORE --> PG
    CORE --> S3
    CORE --> EKYC
    Q --> W1
    Q --> W2
    Q --> W3
    W1 --> SR
    W1 --> PG
    W1 --> S3
    W2 --> LLM
    W2 --> BOT
    W2 --> PG
    W3 --> PG
    W3 --> S3
    CORE --> AUD
    W2 --> AUD
    CORE -.-> OBS
    W1 -.-> OBS
    W2 -.-> OBS
```

### 4.2 Điểm ưu việt trong thiết kế vận hành Production
* **Chống nghẽn cổ chai bằng Dual-Lane Async Queue:** Redis Streams tách 2 làn riêng biệt — làn `fast` (`≤ 8 trang`) ưu tiên phản hồi tức thời cho sao kê ngắn/khách hàng tại quầy, làn `bulk` (`> 8 trang`) xử lý song song các bộ sao kê 50–600 trang dịp chốt sổ cuối tháng mà không khóa UI hay làm đứng các yêu cầu nhỏ.
* **Khả năng chịu lỗi AI (Resilience & Graceful Degradation):** Tầng gọi API VNPT AI được bọc bởi **Circuit Breaker**, **Token Bucket** và **Deterministic Offline Fallback** — nếu API LLM quá tải hoặc mất kết nối tạm thời, các luồng cốt lõi (trích xuất text-layer, kiểm chứng số dư Gate-4, đối soát 3 chiều Tầng 1 và truy vết nhân quả theo luật) vẫn vận hành liên tục không gián đoạn.
* **Chuyển đổi VNPT Cloud ↔ On-Premise bằng cấu hình (Ports & Adapters):** Toàn bộ tài nguyên hạ tầng (Database, Object Storage, Queue, Cache, Lock, RateLimiter, AI Provider) đi qua lớp giao diện trừu tượng (*Ports & Adapters*), cho phép triển khai nhanh trên **VNPT Cloud** hoặc đóng gói chạy hoàn toàn **On-Premise trong nội mạng Ngân hàng** không cần sửa mã nguồn.
* **Tách biệt Giám sát & Bảo mật dữ liệu (Observability Isolation):** Mọi nhật ký kỹ thuật được che giấu dữ liệu nhạy cảm (PII masking), chặn hoàn toàn từ giao diện người dùng cuối (`401`/`403`) và quan sát độc lập qua `ops-observer` + OpenTelemetry (theo dõi độ trễ, RAM/CPU, hàng đợi và GenAI FinOps token/cost theo từng lần gọi).

---

## CHƯƠNG 5 · KỊCH BẢN XỬ LÝ 16 HARD CASES & CORNER CASES THỰC CHIẾN

Để chứng minh giải pháp không dừng ở "happy-path demo", hệ thống được thiết kế để xử lý triệt để **16 ca khó và ca biên** thường gặp nhất trong BFSI:

| Nhóm | Hard Case / Corner Case | Cơ chế xử lý của FinVeritas AI |
| :--- | :--- | :--- |
| **1. Tiếp nhận & OCR** | 1. Dấu thập phân ngược chuẩn VN (`1.234.567,89`) vs Anh (`1,234,567.89`) | Tự nhận diện quy ước ngân hàng & tiền tệ, chuẩn hóa `Decimal` |
| | 2. Số âm đặt trong ngoặc đơn `(500,000)` / ký hiệu `DR`/`CR` | Bóc tách đúng chiều Nợ/Có theo ngữ cảnh sao kê |
| | 3. PDF scan nghiêng `±2°`, mờ, đóng dấu đỏ đè lên số | Định tuyến VNPT SmartReader + 5-column ink-band + 300-DPI re-verify |
| | 4. PDF rỗng / scan hỏng 0 giao dịch / file tải trùng | Chặn cứng Gate-4 FAIL (`empty_extraction`) & chống trùng `O(1)` bằng SHA-256 |
| | 5. Nạp đồng loạt lô 50–600 trang cao điểm | Dual-Lane Queue (`fast`/`bulk`) + Background Drawer chạy nền không khóa UI |
| **2. Gate-4 Số học** | 6. Dòng giao dịch bị nhân đôi liền kề (`ERR_DUPLICATE_TX`) | Nhận diện trùng ngày/diễn giải/số tiền gây lệch số dư, gợi ý hủy dòng lặp |
| | 7. Nhầm cột Nợ ↔ Có (`ERR_SIGN_FLIP`) | Bắt độ lệch bằng đúng `2 × số tiền`, gợi ý đảo chiều 1-click |
| | 8. Sai thập phân `10x`/`100x` (`ERR_DECIMAL`) | Khoanh vùng sai số lũy thừa 10 và đề xuất con số khớp số dư |
| | 9. Bỏ sót dòng giữa chừng (`ERR_MISSING_ROW`) | Phát hiện bước nhảy số dư bất thường, định vị vị trí thiếu |
| **3. Đối soát & Nhân quả** | 10. 2 chi nhánh/phòng ban khai trùng 1 giao dịch trên TK tổng | Tầng 1 bắt `cross_department_duplicate`; Tầng 2 AI dựng chuỗi nhân quả chỉ rõ đơn vị chịu trách nhiệm |
| | 11. Giao dịch vô chủ (0 đơn vị kê khai) | Tra ngược bảng Mapping TK/VA + lịch sử đối tác để khoanh vùng đơn vị nghi vấn |
| | 12. Lệch phí ngân hàng / cut-off ngày giữa sao kê & chứng từ | Tự phân loại nguyên nhân (`bank_fee_or_vat_diff`, `date_cutoff_shift`) để tách bút toán phí |
| | 13. Mất kết nối API LLM / chạy chế độ tiết kiệm `0 VNĐ` | Fallback tức thời sang `causal-rule-engine-v1` (deterministic), vẫn dựng đủ chuỗi bằng chứng |
| **4. Bộ nhớ & Quản trị** | 14. Nhiễm chéo số hóa đơn/STK riêng khi AI học mẫu | `strip_sensitive_entities` tự ẩn danh `<inv>`, `<acct>`, `<mst>` trước khi lưu `Pending` |
| | 15. Cố tình tắt lỗi Gate-4 / tự Promote / tự Duyệt | Khóa nút `Mark Normal` với lỗi `critical`, `risk_blocked` cấm auto-promote, RBAC `403` + ràng buộc DB 4 mắt + `Rollback` 1 chạm |
| **5. Bảo mật & Copilot** | 16. Truy cập chéo phòng ban / Prompt Injection vào Copilot | Cô lập RLS (`403` chéo phòng), Policy Guardrail chặn prompt độc hại/ngoài lề ở chi phí `$0.00`, ghi audit SHA-256 + IP/`trace_id` |

---

## CHƯƠNG 6 · CHỈ SỐ ĐO LƯỜNG (METRICS) & Ý NGHĨA KINH DOANH CỦA GIẢI PHÁP

### 6.1 Bộ chỉ số Kỹ thuật & Chất lượng AI (Technical & AI SLOs)

| Nhóm chỉ số | Thước đo mục tiêu (SLO / Benchmark) | Ý nghĩa đối với Tổ chức BFSI |
| :--- | :--- | :--- |
| **Độ chính xác trích xuất & Số học** | **100%** chặn sai lệch số dư (`0` Silent False-Pass); độ chính xác trường số tiền `≥ 98%`; tỷ lệ "tự tin nhưng sai" `≤ 2%`; tỷ lệ bỏ sót giao dịch `= 0%` | Đảm bảo dữ liệu đầu vào thẩm định tín dụng và hạch toán kế toán đạt chuẩn kiểm toán |
| **Độ chính xác Ngữ nghĩa & Phân loại** | Độ chính xác thuộc tính nghiệp vụ (HĐ/PO/MST/Đối tác) `≥ 90%`; phân loại nghiệp vụ VAS `≥ 90%`; phân tách đa tài khoản/đa tiền tệ `= 100%` | Khai thác được ngữ nghĩa dòng tiền thực mà không cộng gộp nhầm VND với USD |
| **Tối ưu Chi phí AI (FinOps)** | Giảm **83–91% chi phí suy luận** so với Pure-LLM: Digital PDF **`0 VNĐ/trang`**, Scan ~**`22 VNĐ/trang`** (mục tiêu tổng `≤ 0,02 USD/trang`) | Đảm bảo bài toán kinh tế khả thi khi xử lý hàng trăm nghìn trang/năm |
| **Hiệu năng & Chịu tải Production** | Text-layer `< 1s/trang` (P50 `≤ 20s`/file); chịu tải đồng thời **500 hồ sơ (~27.000 trang, 350.000 giao dịch) đạt `0` lỗi `5xx`**; độ phủ kiểm thử luồng UI `100%` | Sẵn sàng cho các đợt cao điểm chốt sổ cuối tháng/cuối quý và mùa cao điểm tín dụng |
| **An toàn & Tuân thủ AI** | `0` lần tự phê duyệt thành công; `100%` hành động lưu chuỗi SHA-256; `100%` prompt ngoài lề/injection bị chặn ở chi phí `$0.00` | Đáp ứng tiêu chuẩn quản trị rủi ro mô hình và kiểm toán nội bộ ngành BFSI |

### 6.2 Giá trị Kinh doanh định lượng theo từng Hướng BFSI
* **Với Hướng 1 (Ngân hàng — Tín dụng SME):** Rút ngắn thời gian đọc, kiểm định chống giả mạo và phân tích dòng tiền 1 bộ hồ sơ vay 6–12 tháng từ **1–3 ngày làm việc xuống còn 5–15 phút**; phát hiện sớm rủi ro dòng tiền vòng vo / vay ngoài / chỉnh sửa PDF trước khi giải ngân, góp phần giảm tỷ lệ nợ xấu (NPL) và tăng tỷ lệ chốt khách hàng SME.
* **Với Hướng 2 (Bảo hiểm / Tài chính — Vận hành & Đối soát):** Giảm thời gian rà soát xuống **< 1 phút/trang** với sao kê sạch, tiết kiệm **15–25 phút tra soát thủ công cho mỗi ca xung đột liên đơn vị**, triệt tiêu rủi ro hạch toán trùng chi phí và vi phạm ngưỡng thuế NĐ 181/2025, rút ngắn chu kỳ chốt sổ tháng từ nhiều ngày xuống vài giờ.
* **Với Hướng 3 (Tập đoàn BFSI Dual-Core):** Chuẩn hóa một nền tảng **Sovereign AI** duy nhất cho cả khối Tín dụng lẫn khối Vận hành – Kiểm toán, cắt giảm chi phí mua sắm phần mềm rời rạc và đảm bảo 100% chủ quyền dữ liệu tài chính quốc gia.

---

## CHƯƠNG 7 · TÍNH THỰC TẾ, LỘ TRÌNH MVP & KHẢ NĂNG DEPLOY LÊN PRODUCTION

### 7.1 Tính thực tế & Lộ trình hiện thực hóa trong Hackathon (Vòng 1 → Vòng 2 → Chung kết)

| Giai đoạn | Mốc thời gian | Sản phẩm bàn giao (Deliverables) |
| :--- | :--- | :--- |
| **Vòng 1 — Heat It Up** | 22/12 – 26/12/2026 | Proposal song ngữ Việt–Anh hoàn chỉnh, kiến trúc tích hợp chi tiết từng API VNPT AI, bản thiết kế luồng UX/UI và kịch bản kiểm thử các ca khó BFSI. |
| **Vòng 2 — Hack It Up (MVP)** | 29/12/2026 – 02/01/2027 | Bản **MVP chạy thật end-to-end** triển khai trên môi trường Cloud: tích hợp trực tiếp **VNPT SmartReader + VNPT LLM (+ VNPT eKYC)**; demo trực tiếp trên bộ sao kê đa ngân hàng (5 NH VN, VND/USD, Hard Layout, Scan nghiêng, 6 mã lỗi Gate-4), Đối soát 3 chiều & Truy vết nhân quả, Memory Lifecycle (`Promote`/`Rollback`), Checker AI 8 trụ cột, CFO/Risk Copilot Guardrail và Nhật ký SHA-256. |
| **Vòng Chung kết** | 07/01/2027 | Live demo trực tiếp đa vai trò (Uploader / Maker / Checker / Post-Auditor), trình diễn kết quả benchmark độ chính xác – độ trễ – chi phí AI và phản biện trước Hội đồng Giám khảo. |

### 7.2 Khả năng triển khai lên Production thực tế (Production Readiness Roadmap)
1. **Triển khai chuẩn Sovereign & Bảo vệ dữ liệu (NĐ 13/2023/NĐ-CP):** Đóng gói hoàn chỉnh bằng Docker / Kubernetes (Helm) sẵn sàng chạy trên **VNPT Private Cloud** hoặc **On-Premise trong Trung tâm Dữ liệu của Ngân hàng/Công ty Bảo hiểm**, không đưa dữ liệu khách hàng ra khỏi lãnh thổ Việt Nam.
2. **Tích hợp mượt vào hạ tầng BFSI hiện hữu:** Xuất dữ liệu chuẩn hóa qua REST API / Webhook / CSV UTF-8 BOM / multi-sheet VAS XLSX / **MISA `S08-DN`** để đổ thẳng vào hệ thống **LOS (Loan Origination System)** của Ngân hàng hoặc **ERP / Core Accounting** của Công ty Tài chính – Bảo hiểm.
3. **Mở rộng không gián đoạn (Scale-out Path):**
   * *Giai đoạn 1 (0–3 tháng):* Pilot tại 1 khối Tín dụng SME hoặc 1 Trung tâm Vận hành Tài chính – Bảo hiểm với 5 ngân hàng lớn tại VN (bổ sung ngân hàng thứ 6..35 bằng YAML không cần sửa code).
   * *Giai đoạn 2 (3–9 tháng):* Mở rộng sang hệ sinh thái chứng từ số VNPT — đối chiếu tự động **Sao kê ngân hàng ↔ Hóa đơn điện tử (VNPT Invoice) ↔ Báo cáo tài chính ↔ Hợp đồng/PO** trên cùng một lõi kiểm chứng `Decimal` & Multi-Agent.
   * *Giai đoạn 3 (9–18 tháng):* Thương mại hóa theo mô hình **B2B Enterprise License + VNPT AI API Consumption** đóng gói sẵn trên hệ sinh thái giải pháp số của VNPT cho ngành BFSI.

---

## CHƯƠNG 8 · BẢNG TRẢ LỜI CHI TIẾT TỪNG ĐẦU MỤC TIÊU CHÍ CỦA BAN GIÁM KHẢO (TỔNG 100 ĐIỂM)

> Đối chiếu trực tiếp theo **6 nhóm tiêu chí chấm điểm (100 điểm)** của **Track 1 – The Dreamer** tại `vnptai.io/sovereign-intelligence-now`, chi tiết hóa cho **cả 3 Hướng đặt bối cảnh BFSI**.

### 8.1 Tiêu chí 1 — Tính phù hợp (**20 điểm**)
*Trọng tâm BGK: Mức độ phù hợp với đề bài Topic 01 (BFSI), xác định đúng đối tượng mục tiêu, mức độ am hiểu bối cảnh, vấn đề và nhu cầu thực tế cần giải quyết.*

| Đầu mục câu hỏi BGK | Trả lời cho Hướng 1 (Ngân hàng — Tín dụng SME) | Trả lời cho Hướng 2 (Bảo hiểm / Tài chính — Vận hành & Đối soát) | Trả lời cho Hướng 3 (Dual-Core BFSI Platform) |
| :--- | :--- | :--- | :--- |
| **1. Đối tượng mục tiêu trong tổ chức BFSI là ai?** | Khối Tín dụng Doanh nghiệp/SME tại Ngân hàng & Công ty Tài chính: Chuyên viên QHKH (`RM/Maker`), Chuyên viên Thẩm định & Phê duyệt Tín dụng (`Checker`), Quản trị Rủi ro & Kiểm toán nội bộ (`Post-Auditor`). | Khối Vận hành Thanh toán, Ngân quỹ & Kiểm toán nội bộ tại Công ty Bảo hiểm / Tài chính / Fintech đa chi nhánh: Nhân sự chi nhánh (`Uploader`), Ngân quỹ (`Maker`), Kế toán trưởng (`Checker`), Kiểm toán (`Post-Auditor`). | Phục vụ đồng bộ cả Khối Tín dụng/Rủi ro (Front/Middle-Office) và Khối Vận hành Thanh toán – Kế toán – Kiểm toán (Back-Office) trong các Tập đoàn BFSI. |
| **2. Bối cảnh & nỗi đau thực tế đặc thù tại Việt Nam?** | Khách hàng SME nộp sao kê 6–12 tháng từ 3–8 tài khoản ở nhiều ngân hàng khác nhau (PDF + scan dấu đỏ); chưa có Open Banking liên thông; nguy cơ khách hàng chỉnh sửa PDF sao kê hoặc tạo dòng tiền vòng vo; mất 3–5 ngày thẩm định thủ công. | Tổ chức thu phí/chi trả/giải ngân qua nhiều TK ngân hàng & nhiều chi nhánh; cuối tháng đối soát thủ công hàng trăm trang sao kê với `Mẫu 05-TT` & `S08-DN`; tắc nghẽn ở các ca khai trùng liên đơn vị, lệch phí NH, giao dịch vô chủ; áp lực tuân thủ **TT 99/2025** & **NĐ 181/2025 (`≥ 5 triệu`)**. | Hợp nhất hai nỗi đau chung một gốc dữ liệu: sao kê đa ngân hàng tại VN cực kỳ phân mảnh về định dạng (VN/EN, ngoặc đơn, đa dòng, ngược chiều Nợ/Có, scan nghiêng) nhưng lại là nguồn sự thật tài chính bắt buộc phải chính xác tuyệt đối và có kiểm soát 4 mắt. |
| **3. Khớp với 4 mục tiêu Topic 01 ra sao?** | Trực diện vào **Quản trị rủi ro** (chặn sao kê giả + phát hiện dòng tiền rủi ro), **Trải nghiệm khách hàng** (duyệt vay nhanh) và **Năng suất lao động** (RM/Thẩm định). | Trực diện vào **Hiệu quả vận hành** (tự động hóa 95% dòng sạch, dual-lane async), **Năng suất lao động** (giảm 15–25 phút/ca lệch) và **Quản trị rủi ro** (4 mắt, hậu kiểm 3 lớp, tuân thủ thuế/kiểm toán). | **Bao phủ 4/4 mục tiêu Topic 01** trên cùng một lõi công nghệ, không bị dàn trải vì dùng chung động cơ dữ liệu & quản trị. |

---

### 8.2 Tiêu chí 2 — Giá trị đề xuất và tiềm năng ứng dụng (**15 điểm**)
*Trọng tâm BGK: Giá trị cốt lõi giải quyết nỗi đau, lợi ích định lượng thiết thực, phạm vi triển khai và tác động thực tế.*

| Đầu mục câu hỏi BGK | Trả lời cho Hướng 1 (Tín dụng SME) | Trả lời cho Hướng 2 (Vận hành & Đối soát BFSI) | Trả lời cho Hướng 3 (Dual-Core BFSI) |
| :--- | :--- | :--- | :--- |
| **1. Giá trị cốt lõi khác biệt (Unique Value Proposition)?** | Biến hàng chục file sao kê đa ngân hàng rời rạc thành **Hồ sơ dòng tiền đã chứng minh số học (`Decimal` lệch = 0) + cảnh báo giả mạo/rủi ro tín dụng + bằng chứng tọa độ PDF** trong vài phút. | Biến quy trình đối soát đa ngân hàng – đa chi nhánh thủ công thành **Chuỗi vận hành tự động 3 chiều có Truy vết Nhân quả AI, Bộ nhớ tự học có kiểm soát và Hậu kiểm 4 mắt chuẩn kiểm toán**. | Một khoản đầu tư duy nhất cho hạ tầng **Sovereign Financial Document & Risk Intelligence** dùng chung toàn tổ chức BFSI. |
| **2. Lợi ích định lượng cụ thể?** | • Rút thời gian tổng hợp & thẩm định dòng tiền từ **1–3 ngày → 5–15 phút**.<br>• **100%** chặn sai lệch số dư / nghi vấn chỉnh sửa sao kê (`0` Silent False-Pass).<br>• Tiết kiệm **83–91% chi phí AI** (`0 VNĐ/trang` text-layer, `~22 VNĐ/trang` scan). | • Thời gian rà soát sao kê sạch **< 1 phút/trang**.<br>• Tiết kiệm **15–25 phút tra soát thủ công** cho mỗi ca xung đột liên đơn vị.<br>• Giảm **83–91% chi phí AI** & triệt tiêu cảnh báo lặp ở kỳ sau nhờ `Shared Signal`. | Cộng hưởng đầy đủ chỉ số tiết kiệm chi phí vận hành, tăng tốc độ giải ngân và giảm thiểu tổn thất do gian lận/nợ xấu/sai phạm thuế. |
| **3. Tiềm năng nhân rộng & thương mại hóa?** | Áp dụng ngay cho **35+ ngân hàng thương mại & các công ty tài chính SME** tại VN; dễ mở rộng thêm ngân hàng mới bằng YAML không cần sửa code. | Áp dụng rộng cho **công ty bảo hiểm, tài chính tiêu dùng, chứng khoán, ví điện tử, công ty kiểm toán/dịch vụ kế toán** có khối lượng 100–500+ sao kê/tháng. | Mở rộng tự nhiên sang gói chứng từ BFSI toàn diện (Sao kê + HĐĐT VNPT Invoice + BCTC + Hợp đồng) theo mô hình B2B License + VNPT Cloud/API. |

---

### 8.3 Tiêu chí 3 — Tính đổi mới sáng tạo (**15 điểm**)
*Trọng tâm BGK: Sự khác biệt, tính mới và tính sáng tạo của cách tiếp cận so với các công cụ OCR/IDP hoặc LLM hiện có trên thị trường.*

| Đầu mục câu hỏi BGK | Trả lời cho Hướng 1 (Tín dụng SME) | Trả lời cho Hướng 2 (Vận hành & Đối soát BFSI) | Trả lời cho Hướng 3 (Dual-Core BFSI) |
| :--- | :--- | :--- | :--- |
| **1. Đột phá công nghệ so với OCR & LLM thông thường là gì?** | **Tách cứng Layer-1 Tất định & Layer-2 Ngữ nghĩa AI:** Dùng `Decimal` Gate-4 + thuật toán **Lookahead-1** định vị **6 mã lỗi** (gồm cả `ERR_DUPLICATE_TX` và `ERR_SIGN_FLIP`) để **phát hiện sao kê bị chỉnh sửa/làm giả** — điều mà OCR thường hay Pure-LLM đều bỏ lọt hoặc tự làm tròn số. | **Selective Causal Chain Agent + Governed Memory Lifecycle:** Không đốt LLM vào 95% dòng sạch mà tập trung AI truy vết chuỗi nhân quả cho đúng 5% ca xung đột liên đơn vị; kết hợp cơ chế AI học có kiểm soát (`Pending → Risk-Blocked → Checker Promote → 1-Click Rollback`) chống nhiễm bẩn tri thức. | **Bộ 4 đột phá đồng bộ:** (1) Zero-Hallucination Gate-4 (`6` mã lỗi + tọa độ PDF); (2) Selective Multi-Agent (Causal Agent + 8-Pillar Checker Agent); (3) Governed Memory Lifecycle có Rollback; (4) Zero-Code Adaptive YAML Templates tự đề xuất bản vá khi lặp lỗi `≥ 3` lần. |
| **2. Khác biệt với VNPT SmartReader có sẵn ở điểm nào?** | SmartReader làm tốt vai trò động cơ OCR/đọc tài liệu nền tảng; **FinVeritas AI xây tầng trí tuệ nghiệp vụ BFSI chuyên sâu đứng trên SmartReader + VNPT LLM** (chứng minh số học đa ngân hàng, chống tampering, phân tích ADB/HHI/Forensic tín dụng và thẩm định 8 trụ cột). | Xây trọn vẹn lớp **nghiệp vụ đối soát 3 chiều, truy vết nhân quả liên phòng ban, quản trị bộ nhớ Promote/Rollback và kiểm soát 4 mắt/hậu kiểm SHA-256** đứng trên nền tảng OCR & LLM của VNPT AI — hai bên cộng hưởng chứ không trùng lặp. | Biến các API nguyên tử của VNPT AI (SmartReader, LLM, eKYC, SmartBot) thành một **giải pháp dọc (Vertical Sovereign AI Application)** sẵn sàng thương mại cho ngành BFSI. |

---

### 8.4 Tiêu chí 4 — Tính phù hợp của phương pháp AI (**25 điểm — Trọng số cao nhất**)
*Trọng tâm BGK: Lựa chọn mô hình/thuật toán/phương pháp AI có chính xác, tối ưu, giải quyết đúng trọng tâm kỹ thuật không; khai thác hiệu quả danh mục API VNPT AI.*

| Đầu mục câu hỏi BGK | Trả lời cho Hướng 1 (Tín dụng SME) | Trả lời cho Hướng 2 (Vận hành & Đối soát BFSI) | Trả lời cho Hướng 3 (Dual-Core BFSI) |
| :--- | :--- | :--- | :--- |
| **1. Vì sao Hybrid Tiered AI tối ưu hơn Pure-LLM và Pure-Rule?** | Trong thẩm định tín dụng, **Pure-Rule** không hiểu được diễn giải tiếng Việt không dấu/viết tắt để nhận diện dòng tiền vòng vo hay vay ngoài; **Pure-LLM** lại đắt, chậm trên sao kê 12 tháng và dính ảo giác số học. **Hybrid Tiered AI** giao con số cho `Decimal` + Gate-4 (`0%` hallucination), chỉ dùng AI cho OCR trang scan và suy luận ngữ nghĩa rủi ro. | Trong đối soát vận hành, 95% dòng sạch có thể xử lý xác định dưới 1 giây (`0 VNĐ`); **Hybrid Tiered AI** dồn 100% sức mạnh LLM vào đúng 5% ca xung đột liên đơn vị cần xâu chuỗi đa nguồn, đồng thời giữ fallback tất định (`causal-rule-engine-v1`) để hệ thống không bao giờ tê liệt. | Tối ưu đồng thời **3 trục kỹ thuật khó nhất của BFSI**: Độ chính xác tuyệt đối (Deterministic Core) + Chiều sâu hiểu ngôn ngữ tài chính Việt (VNPT LLM) + Kinh tế vận hành (tiết kiệm 83–91% chi phí suy luận). |
| **2. Bản đồ tích hợp cụ thể từng API VNPT AI?** | • **VNPT eKYC / IDCheck:** Xác thực người đại diện nộp hồ sơ vay.<br>• **VNPT SmartReader:** OCR trang sao kê scan dấu đỏ kèm tọa độ hình học.<br>• **VNPT LLM:** Layer-2 Enricher (14 mã NV, TT 99/2025) + **8-Pillar Checker/Forensic Agent** + **Credit Risk Copilot** (trích dẫn `row_id` & tọa độ PDF).<br>• **VNPT SmartBot/Voice *(mở rộng)*:** Tương tác hỏi-đáp nhanh cho RM. | • **VNPT SmartReader:** OCR bản scan sao kê & chứng từ kèm bounding box.<br>• **VNPT LLM:** Layer-2 Enricher + **Selective Causal Chain Agent** (truy vết xung đột 3 chiều) + **8-Pillar Checker Agent** + **Natural-Language Rule Drafting** + **CFO Copilot**.<br>• **VNPT SmartBot *(mở rộng)*:** Tự động nhắc việc/hỏi xác nhận đơn vị phụ trách ca lệch. | Khai thác đồng bộ **4 trụ API của VNPT AI** (SmartReader + VNPT LLM + eKYC + SmartBot/Voice) trong một pipeline chặt chẽ, mỗi API giải quyết đúng 1 nút thắt kỹ thuật không thừa không thiếu. |
| **3. Cơ chế kiểm soát chất lượng & giới hạn AI?** | Tách cứng Layer-1, **Citation Sanitizer** kiểm chứng mọi `row_id` AI nhắc tới, **Policy Guardrail** chặn ngoài lề/prompt injection (`$0.00`), chấm điểm độ chính xác trên tập kiểm thử 4 tầng (sạch, bố cục khó, scan nghiêng, 6 lỗi cài sẵn). | Bổ sung cơ chế **Memory Risk-Blocked** (chặn auto-promote ca rủi ro), **Dry-Run Simulation** cho luật AI sinh ra, **Circuit Breaker + Offline Fallback** và giám sát GenAI FinOps (token/cost từng request). | Kiểm soát AI toàn vòng đời: trước khi gọi (Pre-Gate G2 + Guardrail), trong khi gọi (Circuit Breaker + Token Bucket + Structured JSON) và sau khi gọi (Decimal Gate-4 + Citation Sanitizer + HITL 4 mắt). |

---

### 8.5 Tiêu chí 5 — Thiết kế và kiến trúc giải pháp (**15 điểm**)
*Trọng tâm BGK: Tính đồng bộ, khả năng mở rộng, kết nối mượt giữa hạ tầng – dữ liệu – AI – ứng dụng, và tính chủ quyền (Sovereignty).*

| Đầu mục câu hỏi BGK | Trả lời cho Hướng 1 (Tín dụng SME) | Trả lời cho Hướng 2 (Vận hành & Đối soát BFSI) | Trả lời cho Hướng 3 (Dual-Core BFSI) |
| :--- | :--- | :--- | :--- |
| **1. Kiến trúc hệ thống có đồng bộ & chịu tải mở rộng được không?** | Kiến trúc Microservices tách `core-api`, `extract-worker`, `ai-worker`, `export-worker`, `ops-observer`; **Redis Streams Dual-Lane** (`fast ≤ 8 trang` vs `bulk > 8 trang`) giúp RM tại quầy không bị chậm dù Hội sở đang nạp lô hồ sơ vay 600 trang; **PostgreSQL 16** (Partitioned + PgBouncer + `NUMERIC(18,2)`). | Bổ sung kiến trúc **Row-Level Security (RLS)** cô lập dữ liệu từng chi nhánh/phòng ban ngay tầng CSDL, khóa **Optimistic Locking** khi nhiều người cùng rà soát và **Zero-Code YAML Templates** giúp mở rộng ngân hàng mới không cần deploy lại code. | Kiến trúc **1 Lõi — 2 Phân hệ** dùng chung toàn bộ tầng dữ liệu, hàng đợi, AI Gateway và Audit Engine; thiết kế đáp ứng tải đồng thời **500 hồ sơ (27.000 trang, 350.000 dòng) với `0` lỗi `5xx`**. |
| **2. Thể hiện tinh thần "Sovereign Intelligence" thế nào?** | 100% dữ liệu hồ sơ tín dụng & sao kê khách hàng xử lý tại Việt Nam qua **VNPT AI API Gateway** và lưu trữ trên **VNPT Cloud / On-Premise Ngân hàng**; không rò rỉ dữ liệu tài chính nhạy cảm sang hạ tầng nước ngoài. | Áp dụng mẫu **Ports & Adapters** giúp chuyển đổi linh hoạt giữa **VNPT Cloud** và **On-Premise nội mạng** chỉ qua biến môi trường; PII masking trên toàn bộ log/telemetry và cô lập hoàn toàn `ops-observer`. | Đạt chuẩn **Full-Stack Sovereignty**: Chủ quyền Mô hình (VNPT AI) + Chủ quyền Hạ tầng (VNPT Cloud / On-Premise) + Chủ quyền Tri thức Nghiệp vụ (Chuẩn kế toán/thuế/ngân hàng Việt Nam). |

---

### 8.6 Tiêu chí 6 — Tính khả thi và quản trị rủi ro (**10 điểm**)
*Trọng tâm BGK: Khả năng hoàn thiện MVP đúng hạn, lộ trình thực tế, kiểm soát rủi ro AI (hallucination, bias, bảo mật, pháp lý, Human-in-the-Loop).*

| Đầu mục câu hỏi BGK | Trả lời cho Hướng 1 (Tín dụng SME) | Trả lời cho Hướng 2 (Vận hành & Đối soát BFSI) | Trả lời cho Hướng 3 (Dual-Core BFSI) |
| :--- | :--- | :--- | :--- |
| **1. Tính khả thi xây MVP Vòng 2 & triển khai thực tế?** | Pipeline trích xuất, Gate-4 và bộ kiểm thử tổng hợp đa ngân hàng (5 NH VN, VND/USD) hoàn toàn khả thi xây MVP chạy thật trong khung thời gian Vòng 2; tích hợp thẳng với hệ thống LOS ngân hàng qua REST API/JSON/XLSX. | Rất khả thi nhờ thiết kế mô-đun hóa cao (Dual-lane Queue, Đối soát 3 chiều, Memory Lifecycle, Xuất MISA `S08-DN`); có chế độ `mock` xác định giúp kiểm thử tự động CI/CD không phụ thuộc API key bên ngoài. | Khả thi triển khai theo lộ trình phân pha rõ ràng: Vòng 2 bàn giao MVP đầy đủ lõi + 2 kịch bản demo đại diện; Production triển khai Pilot 1 đơn vị rồi nhân rộng không gián đoạn. |
| **2. Ma trận quản trị rủi ro AI & Tuân thủ pháp lý?** | • *Hallucination số liệu:* Khóa cứng bằng `Decimal` Gate-4 + Citation Sanitizer.<br>• *Giả mạo/sai lệch tín dụng:* Chặn nút `Mark Normal` ở lỗi `critical`, bắt buộc 4 mắt `RM ≠ Approver`.<br>• *Bảo mật dữ liệu khách hàng (NĐ 13/2023):* RLS, PII masking, Sovereign Cloud/On-Premise. | • *AI học bậy (Memory Poisoning):* Ẩn danh thực thể (`<inv>`, `<acct>`, `<mst>`) + `risk_blocked` + chỉ Checker được `Promote`/`Rollback`.<br>• *Gian lận nội bộ (SoD):* 6-role RBAC + ràng buộc DB 4 mắt + Hậu kiểm 3 vai trò (`Post-Auditor`) + chuỗi băm **SHA-256** (`X-Report-SHA256`). | **Phòng thủ 5 lớp toàn diện:** (1) Deterministic Guard (Gate-4); (2) Prompt & Output Guardrail (`$0.00` block); (3) Memory Governance (`Promote`/`Rollback`); (4) Enterprise SoD & RLS (`403` chéo đơn vị); (5) Immutable SHA-256 Audit & Circuit Breaker Fallback. |

---

### 8.7 Phụ lục Q&A — 6 Câu hỏi Phản biện Khó nhất từ Ban Giám khảo & Cách Trả lời

1. **BGK:** *"Ngân hàng đã có Core Banking và kết nối Open API, vì sao vẫn cần AI đọc sao kê PDF?"*
   * **Trả lời:** Core Banking chỉ thấy giao dịch tại **chính ngân hàng đó**, trong khi doanh nghiệp SME tại Việt Nam dùng trung bình 3–8 tài khoản ở nhiều ngân hàng khác nhau và hạ tầng Open Banking liên ngân hàng chưa đồng bộ. Bản sao kê PDF/scan có dấu đỏ từ ngân hàng khác vẫn là chứng từ pháp lý bắt buộc trong cả thẩm định tín dụng lẫn đối soát chi hộ của công ty bảo hiểm/tài chính.
2. **BGK:** *"Nếu LLM bị ảo giác và làm sai 1 con số tiền thì ai chịu trách nhiệm trong ngành BFSI?"*
   * **Trả lời:** Trong kiến trúc của chúng tôi, **LLM không bao giờ được quyền sửa hay sinh số liệu tài chính Layer-1**. Mọi con số tiền đều xử lý bằng `Decimal`, chứng minh bằng phương trình số dư lũy kế Gate-4 và gắn tọa độ hộp bao trên PDF gốc. Nếu lệch dù `1 VNĐ`, hệ thống chặn đỏ để con người (`Maker`) đối chiếu trực tiếp trên PDF và `Checker` duyệt 4 mắt.
3. **BGK:** *"Lỡ API VNPT LLM bị chậm hoặc quá tải vào ngày cao điểm cuối tháng thì hệ thống có đứng hình không?"*
   * **Trả lời:** Không. Nhờ thiết kế **Dual-Lane Queue** (`fast`/`bulk`), **Circuit Breaker** và **Offline Deterministic Fallback**: 70–85% trang PDF text-layer vẫn trích xuất `0 VNĐ` dưới 1 giây, Gate-4 và Đối soát 3 chiều Tầng 1 + Truy vết nhân quả theo luật (`causal-rule-engine-v1`) vẫn vận hành bình thường để đảm bảo tiến độ nghiệp vụ không bị gián đoạn.
4. **BGK:** *"Sản phẩm của bạn khác gì khi VNPT đã có sẵn VNPT SmartReader?"*
   * **Trả lời:** VNPT SmartReader là nền tảng OCR/Document AI tổng quát xuất sắc; **FinVeritas AI không thay thế mà đứng trên SmartReader + VNPT LLM** để giải quyết lớp bài toán dọc cực khó của BFSI: kiểm chứng số dư `Decimal` 6 mã lỗi, phát hiện giả mạo sao kê, đối soát 3 chiều & truy vết nhân quả, thẩm định 8 trụ cột chuẩn TT 99/2025 – NĐ 181/2025 và vòng đời bộ nhớ có kiểm soát.
5. **BGK:** *"Làm sao đảm bảo nhân viên không lạm dụng tính năng tự học (Memory) để dạy AI bỏ qua giao dịch gian lận?"*
   * **Trả lời:** Hệ thống khóa 4 lớp bảo vệ: (1) Tự ẩn danh số hóa đơn/STK/MST để tránh học lệch; (2) Gắn cờ `risk_blocked` cấm tự động promote mọi ca dính Gate-4, Forensic hoặc VAT `≥ 5 triệu`; (3) Chặn `403` không cho Maker tự promote, bắt buộc Checker/Admin duyệt; (4) Hỗ trợ `Rollback` 1 chạm kèm nhật ký chuỗi băm SHA-256.
6. **BGK:** *"Ngân hàng yêu cầu dữ liệu tuyệt đối không được ra ngoài mạng nội bộ (On-Premise), giải pháp có đáp ứng được không?"*
   * **Trả lời:** Hoàn toàn đáp ứng. Toàn bộ hạ tầng lưu trữ, hàng đợi và kết nối AI đều đi qua lớp **Ports & Adapters**; việc chuyển từ **VNPT Cloud** sang **On-Premise nội mạng** chỉ cần đổi cấu hình kết nối (PostgreSQL, Redis, Object Storage nội bộ, endpoint VNPT AI Private), đảm bảo 100% chủ quyền dữ liệu tài chính theo chuẩn Sovereign AI.
