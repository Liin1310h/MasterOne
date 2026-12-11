# MasterOne — Tài liệu yêu cầu sản phẩm (PRD/BRD)

Phiên bản phản ánh sản phẩm tại nhánh `MVP_LNTT`, 18/10/2026. Đề tài **DATA-17** — Agent phát hiện dữ liệu trùng lặp và quản lý Master Data; nhóm T119 (LNTT.exe). Tài liệu này thay thế bản PRD đề xuất ban đầu (`baocao.md`), đề bài (`DE_BAI.md`) và đặc tả đăng nhập; phần chưa làm được chuyển sang [mục 9](#9-backlog-và-lộ-trình).

## 1. Tóm tắt

| | |
|---|---|
| **Vấn đề** | Một khách hàng tồn tại thành nhiều bản ghi khác nhau nhỏ ở CRM, ERP, Billing và file CSV chăm sóc khách hàng → đếm trùng, báo cáo 360° sai, chăm sóc lặp, Data Steward phải dò thủ công và dễ gộp nhầm |
| **Giải pháp** | Ứng dụng web nhận nhiều CSV, phát hiện cặp nghi trùng bằng luật + (tùy chọn) embedding, **giải thích bằng chứng**, để Data Steward duyệt cặp, rà soát nhóm, chọn giá trị đúng cho **Golden Record**, rồi xuất CSV có truy vết nguồn |
| **Giá trị** | Giảm thời gian dò tay; giảm rủi ro gộp sai nhờ ràng buộc cứng và người quyết định; mỗi giá trị trong Golden có nguồn gốc; mọi bước có nhật ký kiểm toán |
| **Định vị** | Công cụ HITL có kiểm soát, **không** phải bộ gộp tự động. AI chỉ gợi ý/giải thích |
| **Trạng thái** | MVP chạy đầu-cuối: upload → chuẩn bị → duyệt cặp → nhóm → Golden → chốt → xuất; có chế độ demo có hướng dẫn. Chất lượng đo trên dữ liệu synthetic, chưa kiểm thử với dữ liệu thật |

## 2. Mục tiêu và chỉ số thành công

| Mục tiêu | Chỉ số | Hiện trạng (xem [EVALUATION](EVALUATION.md)) |
|---|---|---|
| Không gộp sai | False merge sau khi người duyệt đồng ý | 0 trên TC1/TC3 synthetic khi replay duyệt theo truth qua API (không phải người thật); chưa đo trên dữ liệu thật |
| Tìm đủ ứng viên | Candidate recall (truy hồi) | TC1 100%; TC3 66,98% → 100% khi bật Candidate Recall V2 (tùy chọn) |
| Giảm tải duyệt | Số cặp bắt buộc duyệt so với số ứng viên (cặp "chưa đủ căn cứ" và "chưa được phép gộp" không bắt buộc, BR-06) | Chưa đo trên người dùng thật; TC3 có 90.128 ứng viên, 12.826 cặp bị chặn cứng và không có cặp nhóm A |
| Giải thích được | % cặp có bằng chứng từng trường + lý do | 100% cặp có so sánh từng trường; giải thích AI theo yêu cầu |
| Truy vết | Mọi quyết định có người, thời điểm, lý do, revision | Có (audit append-only) |
| Thời gian | Upload → CSV cho 10.000 bản ghi | TC3 có replay duyệt qua API: 8 phút 37 giây (Round 3) và 11 phút 14 giây khi bật Candidate Recall V2; một lượt, không phải p95, chưa gồm thời gian người đọc |
| Chi phí AI | Chi phí embedding/LLM trên mỗi phiên | Bị chặn bởi ngân sách theo run (mặc định embedding 0,20 USD) |

Chỉ số chưa đo được và cần thu thập khi có người dùng thật: thời gian duyệt trung bình mỗi cặp, tỉ lệ đồng ý/từ chối theo nhóm, tỉ lệ sửa quyết định, độ đúng từng trường Golden.

## 3. Đối tượng sử dụng

| Persona | Vai trò hệ thống | Nhu cầu chính | Quyền |
|---|---|---|---|
| **Data Steward** | `STEWARD` | Nạp dữ liệu, duyệt cặp, chọn Golden, xuất | Toàn bộ thao tác trên phiên của mình |
| **Senior Steward / Data Approver** | `SENIOR_STEWARD` | Duyệt ca rủi ro cao (mâu thuẫn), tách bản ghi đã gộp | Steward + `approve_d_subgroup`, `selective_unmerge` |
| **Viewer** | `VIEWER` | Xem kết quả, không thao tác | `read` |
| **Auditor** | `AUDITOR` | Tra nhật ký kiểm toán | `read`, `read_audit` |
| **Policy Admin** | `POLICY_ADMIN` | Quản lý policy | `read`, `read_audit`, `edit_policy`, `simulate_policy` (chưa có màn hình sửa) |
| **Khách demo** | `STEWARD` giới hạn | Trải nghiệm có hướng dẫn trong 2 giờ | Tập quyền thao tác, dữ liệu giả lập, tự hủy |

Quy tắc: đăng ký luôn là `VIEWER`; nâng quyền do quản trị viên thực hiện offline (CLI `masterone.auth.manage_role`, dry-run mặc định).

## 4. Phạm vi

**Trong phạm vi (đã triển khai):** dữ liệu khách hàng PERSON từ 1–10 CSV mỗi phiên; đối chiếu trong cùng nguồn và giữa các nguồn trong một phiên; chuẩn hóa tiếng Việt; blocking nhiều pass; luật + policy; embedding tùy chọn; duyệt cặp thủ công và hàng loạt; tạo nhóm có guard; Golden Record có provenance; chốt và xuất CSV; nhật ký kiểm toán; giải thích AI (MasterBot) có kiểm soát chi phí và quyền riêng tư; RBAC; chế độ demo.

**Ngoài phạm vi hiện tại:** thực thể ORGANIZATION/nhà cung cấp (nhận diện nhưng chặn gộp); đối chiếu giữa các phiên hoặc với kho master lâu dài; xử lý thời gian thực; Identity Graph; kết nối trực tiếp CRM/ERP (chỉ nhận file CSV); SSO/MFA/quên mật khẩu/xác minh email.

## 5. Truy vết yêu cầu so với đề bài

Trạng thái: **Đạt** (có chạy được và có test), **Một phần**, **Chưa**, **Thay đổi** (làm khác thiết kế ban đầu, có chủ đích).

### 5.1 Yêu cầu cơ bản của đề bài

| Yêu cầu đề bài | Trạng thái | Thực tế triển khai |
|---|---|---|
| Triển khai ứng dụng web | Đạt | Next.js + FastAPI, Docker Compose, Caddy |
| Vai trò Steward và Viewer | Đạt | Thêm Senior Steward, Auditor, Policy Admin; backend kiểm tra capability |
| Kết nối nguồn dữ liệu | Một phần | Nạp CSV nhiều file (CRM/ERP/BILL/CSV); chưa có connector trực tiếp |
| Agent phát hiện cặp có khả năng trùng | Đạt | Candidate engine + rule + policy |
| Hiển thị độ tin cậy và giải thích | Một phần | Hiển thị nhóm bằng chứng, trạng thái từng trường, lý do; **cố ý không hiện "xác suất"** vì điểm chưa hiệu chỉnh |
| HITL duyệt gộp | Đạt | Mọi cặp bắt buộc đều qua người duyệt; gộp tự động tắt mặc định |
| Sinh Golden Record sau khi được duyệt | Đạt | Survivorship + chọn thủ công + xác nhận + chốt |
| Sinh khóa so khớp | Đạt | Các pass blocking (`exact_*`, composite keys) |
| Fuzzy + semantic matching | Đạt | Rule/fuzzy cục bộ; embedding OpenRouter làm bằng chứng bổ sung |
| Giải thích lý do trùng | Đạt | Bằng chứng từng trường + MasterBot (Gemini) |
| Duy trì master sau hợp nhất | Một phần | Golden được lưu và xuất theo phiên; chưa có kho master liên phiên |

### 5.2 Ràng buộc

| Ràng buộc | Trạng thái | Ghi chú |
|---|---|---|
| Steward duyệt từng cặp trước khi gộp | Đạt | Có duyệt hàng loạt có xem trước để xử lý khối lượng lớn |
| Giữ nguồn gốc dữ liệu | Đạt | `raw_fields` bất biến, provenance từng trường Golden |
| Hỗ trợ tách bản ghi đã gộp | Một phần | Tách chọn lọc trên snapshot đã xuất (Senior Steward); tự xử lý xung đột có hoàn tác. Chưa có "rollback toàn bộ merge" |
| Audit toàn bộ lịch sử gộp | Đạt | `mdm_resolution_audit_events` append-only, tab Lịch sử |
| Theo dõi precision/recall | Một phần | Script/benchmark offline và báo cáo; chưa có dashboard trong ứng dụng |
| Tối ưu blocking cho dữ liệu lớn | Đạt | Giảm > 99,8% so với NxN; guard block lớn; ngân sách ứng viên |
| Kiểm soát chi phí | Đạt | Ngân sách embedding/LLM theo run, người dùng, toàn cục; cổng chính sách fail-closed |

### 5.3 Phạm vi nâng cao và kiến trúc gợi ý

| Hạng mục | Trạng thái | Ghi chú |
|---|---|---|
| Multi-agent: embedding + rule + hợp nhất quyết định | Thay đổi | Rule agent, embedding agent và **Coordinator R1 bảo thủ** (bất đồng → chuyển review, không nâng lên gộp) thay cho "Decision Arbiter" tính trọng số |
| Đánh giá P/R/F1 trên tập có nhãn | Một phần | Có harness và số đo offline (TC1/TC3, Linh); chưa có tập human-gold độc lập |
| Tối ưu chiến lược blocking | Đạt | Candidate Recall V2 nâng recall TC3 từ 66,98% lên 100% (tùy chọn) |
| Học ngưỡng từ phản hồi Steward | Một phần | Thu feedback có băm đặc trưng và kiểm tra đủ điều kiện; **không tự đổi ngưỡng** |
| Tách/gộp lại | Một phần | Xem trên |
| LangGraph | Chưa | Điều phối bằng hàng đợi DB + worker, không dùng LangGraph |
| Vector DB (Qdrant) | Chưa | Vector lưu cache theo run, cosine tính cục bộ |
| Data warehouse | Chưa | PostgreSQL + R2 |
| recordlinkage / dedupe / Splink | Một phần | Splink 5 cho mô hình bằng chứng mềm trên dữ liệu synthetic đã xác nhận phạm vi; tắt khi `AI_API_ONLY` |
| Cloud Run | Chưa | Docker Compose + Caddy (tự quản) |

### 5.4 Khác với bản PRD đề xuất ban đầu

| Đề xuất ban đầu | Quyết định hiện tại | Lý do |
|---|---|---|
| Standardization Agent có HITL duyệt rule trước/sau | Chuẩn hóa tự động, xác định, giữ raw song song; không có luồng duyệt rule | Giảm một cổng duyệt; chuẩn hóa không bao giờ ghi đè raw nên rủi ro thấp |
| Governance RAG đề xuất Golden | Quy tắc survivorship xác định + người chọn | Dễ kiểm chứng, không phụ thuộc LLM |
| Active Learning chỉnh ngưỡng định kỳ | Chỉ thu nhãn và kiểm tra điều kiện | Chưa đủ nhãn độc lập; tránh tự đổi hành vi hệ thống |
| 2 nguồn CRM/ERP | 4 nguồn (CRM, ERP, BILL, CSV) và tối đa 10 file | Theo thực tế dữ liệu của Tập đoàn X |
| Luồng job IMPORTED → … → MERGED | Bốn bước theo phiên (xem [ARCHITECTURE](../ARCHITECTURE.md#3-máy-trạng-thái-của-một-phiên)) | Tách duyệt cặp, nhóm, Golden để người dùng kiểm soát từng quyết định |

## 6. Yêu cầu chức năng

Mức ưu tiên theo MoSCoW. Tất cả FR "Must" đã đạt trừ ghi chú.

| Mã | Yêu cầu | Ưu tiên | Tiêu chí chấp nhận chính |
|---|---|---|---|
| FR-01 | Đăng ký, đăng nhập, đăng xuất; phiên bằng cookie; chống brute force | Must | Sai mật khẩu nhiều lần bị giới hạn theo email/IP; thông báo lỗi chung, không lộ email tồn tại |
| FR-02 | Phân quyền theo capability ở backend | Must | Viewer không ghi được; người dùng khác nhận 404 khi truy cập phiên không phải của mình |
| FR-03 | Tải 1–10 CSV, tiếp tục được khi gián đoạn, thay/thêm file | Must | Kiểm tra header theo hợp đồng `p119_input_v1`, ID trùng, nguồn hợp lệ; báo lỗi theo từng file |
| FR-04 | Chuẩn hóa tên, điện thoại, email, ngày sinh, địa chỉ, giấy tờ; giữ raw | Must | Raw không đổi; mỗi trường có cờ chất lượng |
| FR-05 | Tổng quan dữ liệu | Should | Số hồ sơ theo nguồn, độ đầy đủ, điểm cần kiểm tra |
| FR-06 | Sinh ứng viên và đánh giá cặp, phân nhóm A/B/C/Bị chặn | Must | Cặp vi phạm ràng buộc cứng không thể gộp bằng bất kỳ đường nào |
| FR-07 | Duyệt từng cặp: Đồng ý gộp / Không gộp / Deny / Hoãn, có lý do, sửa lại được | Must | Mỗi quyết định có revision, tác nhân, thời điểm; Deny tạo cannot-link lâu dài |
| FR-08 | Duyệt hàng loạt với xem trước | Must | Hiển thị số cặp đủ điều kiện/bị chặn trước khi áp dụng; chạy nền, tiếp tục duyệt được; phát lại cùng `request_id` không nhân đôi |
| FR-09 | So sánh hai hồ sơ cạnh nhau | Must | Giá trị khác nhau được làm nổi |
| FR-10 | Giải thích AI theo yêu cầu (streaming) | Should | Chỉ gửi dữ liệu tối thiểu; sai schema/lỗi không ảnh hưởng quyết định |
| FR-11 | Embedding tùy chọn theo phiên | Could | Có ngân sách; không thay đổi quyền gộp |
| FR-12 | Tạo/cập nhật nhóm tự động từ liên kết đã đồng ý; nhóm ≤ 20 (luồng riêng ≤ 100) | Must | Kiểm tra mọi cặp thành viên; xung đột liệt kê mã và cặp liên quan; nhóm dự kiến xem được |
| FR-13 | Golden Record: đề xuất, chọn nguồn/nhập tay, xác nhận, chốt | Must | Mỗi trường có provenance; lựa chọn thủ công thắng quy tắc tự động |
| FR-14 | Tự xử lý xung đột nhóm có xem trước/áp dụng/hoàn tác | Should | Không đổi Deny/baseline; tạo revision mới |
| FR-15 | Xuất CSV: (a) nhanh các hồ sơ đại diện đã chọn; (b) chốt phiên, xem trước và xuất snapshot đầy đủ, mỗi hồ sơ nguồn đúng một lần | Must | Bản (b): preview hết hạn sau 15 phút và phải tạo lại khi dữ liệu đổi; cả hai chống chèn công thức |
| FR-16 | Lịch sử xuất, tải lại, so sánh trước/sau, tách chọn lọc | Should | Chỉ Senior Steward tách; cặp tách thành Không gộp |
| FR-17 | Nhật ký kiểm toán theo phiên | Must | Append-only; Auditor đọc được |
| FR-18 | Quản lý phiên: liệt kê, tìm, đổi tên, thao tác hàng loạt | Should | Chỉ phiên của chủ sở hữu |
| FR-19 | Chế độ demo có hướng dẫn, dữ liệu giả lập, tự hết hạn | Could | Giới hạn số phiên đồng thời; không dùng dữ liệu thật |
| FR-20 | Tự động gộp có chứng chỉ (shadow → apply) | Won't (hiện tại) | Có mã và cờ, tắt mặc định |

## 7. Quy tắc nghiệp vụ

| Mã | Quy tắc |
|---|---|
| BR-01 | Hệ thống không bao giờ tự gộp nếu thiếu quyết định của người duyệt. AI, embedding và Splink không có quyền gộp |
| BR-02 | Ràng buộc cứng luôn thắng điểm số: khác loại thực thể; giấy tờ cùng loại đã xác minh nhưng khác; điện thoại/email/ngày sinh đã xác minh ở cả hai bên và mâu thuẫn; Deny/cannot-link |
| BR-03 | Điện thoại/email dùng chung nhiều bản ghi (> 5) bị xem là *dùng chung* và không đủ làm điểm neo |
| BR-04 | `VALID` chỉ là đúng định dạng, không phải đã xác minh. Thiếu metadata xác minh nghĩa là chưa xác minh |
| BR-05 | Chỉ PERSON được gộp. ORGANIZATION và loại khác bị chặn |
| BR-06 | Cặp "chưa đủ căn cứ" và "bị chặn" không bắt buộc duyệt; cặp Hoãn bắt buộc cho đến khi quyết định |
| BR-07 | Accept cặp thuộc nhóm có mâu thuẫn mềm (D) cần ghi lý do đối chiếu |
| BR-08 | Nhóm tối đa 20 hồ sơ; 21–100 chỉ qua luồng duyệt riêng có xem trước niêm phong; trên 100 bị chặn, không tự chia nhỏ |
| BR-09 | Golden chọn theo: đã xác minh → chất lượng → ưu tiên nguồn (CRM > ERP > BILL) → thời điểm cập nhật nguồn → thứ tự ổn định; lựa chọn của người dùng thắng |
| BR-10 | Mỗi hồ sơ nguồn xuất hiện đúng một lần trong CSV; bản ghi không thuộc nhóm nào là singleton |
| BR-11 | Mỗi phiên độc lập; nhãn `entity_id`/`ground_truth` trong CSV không đi vào thuật toán |
| BR-12 | Mọi lời gọi LLM phải được phê duyệt (provider, model, retention, giá) và nằm trong ngân sách; mặc định bị từ chối |
| BR-13 | Mọi thay đổi ghi vào audit; audit và quyết định không bị xóa (trừ dữ liệu demo hết hạn) |

## 8. Yêu cầu phi chức năng

| Nhóm | Yêu cầu | Hiện trạng |
|---|---|---|
| Hiệu năng | 10.000 bản ghi từ upload đến CSV trong ~12 phút ở cấu hình API 1 CPU/1 GiB, worker 2 CPU/8 GiB | Đạt trên TC3 (8–11 phút, có replay duyệt); chưa đo 100k+ |
| Mở rộng | Một worker, tác vụ nặng tuần tự | Chưa chứng nhận đồng thời nhiều phiên hoặc dữ liệu hàng trăm nghìn dòng |
| Bảo mật | Argon2id, CSRF, Origin, cookie HttpOnly, RBAC, không gửi PII thừa cho LLM | Đạt; thiếu xác minh email, MFA, khôi phục mật khẩu |
| Quyền riêng tư | Không dùng dữ liệu thật ở demo; payload LLM tối thiểu | Đạt theo thiết kế; chưa có đánh giá pháp lý |
| Độ tin cậy | Idempotency theo `request_id`, revision fence, lease + heartbeat, retry | Đạt; đã diễn tập khôi phục ở môi trường QA |
| Quan sát | `/health`, `/ready`, telemetry thao tác, accounting chi phí AI | Đạt; chưa có cảnh báo production |
| Khả năng truy cập | Giao diện tiếng Việt, hỗ trợ bàn phím/aria cơ bản, giao diện sáng/tối | Có kiểm thử e2e cho copy tiếng Việt, bố cục và theme; chưa audit WCAG đầy đủ |
| Chi phí | Ngân sách AI theo run/người dùng/toàn cục | Đạt |

## 9. Backlog và lộ trình

| Ưu tiên | Hạng mục | Lý do |
|---|---|---|
| P0 | Đánh giá trên dữ liệu thật đã ẩn danh với nhãn người độc lập | Mọi số đo hiện là synthetic |
| P0 | Xác minh email, khôi phục mật khẩu, MFA, chống đăng ký tự động | Điều kiện để mở Internet công khai |
| P1 | Luồng yêu cầu nâng quyền Viewer → Steward do Admin duyệt, kèm audit | Hiện chỉ có CLI offline |
| P1 | Màn hình quản lý/mô phỏng policy cho Policy Admin | Mới có API (`simulate` hiện bị chặn bởi capability `write` không thuộc vai trò nào) |
| P1 | Rollback toàn bộ một lần merge đã xuất | Đề bài có "rollback/split"; mới có split |
| P2 | Dashboard precision/recall/False Merge Rate trong ứng dụng | Đang chỉ có báo cáo offline |
| P2 | Mở rộng thực thể ORGANIZATION/nhà cung cấp với hợp đồng miền riêng | Đề bài nêu cả nhà cung cấp |
| P2 | Kho master liên phiên (đối chiếu bản ghi mới với golden đã chốt) | Hiện mỗi phiên độc lập |
| P3 | Học ngưỡng từ phản hồi khi đủ nhãn độc lập | Cần dữ liệu nhãn chất lượng |
| P3 | Connector trực tiếp CRM/ERP/Billing | Hiện chỉ CSV |
| P3 | Source Trust → Identity Graph → xử lý thời gian thực | Lộ trình gốc V2–V6 |

## 10. Rủi ro và giả định

| Rủi ro | Tác động | Giảm thiểu hiện có |
|---|---|---|
| Gộp nhầm hai người khác nhau | Rất cao | Ràng buộc cứng, người duyệt bắt buộc, Deny vĩnh viễn, tách chọn lọc, audit |
| Điểm số bị hiểu là xác suất | Cao | Không hiển thị xác suất; tài liệu và UI nhắc rõ |
| Số điện thoại/email dùng chung trong gia đình/công ty | Cao | Nhận diện `SHARED`, không làm điểm neo |
| Chất lượng dữ liệu thật khác synthetic | Cao | Ghi rõ giới hạn; cần P0 ở mục 9 |
| Chi phí hoặc rò rỉ dữ liệu qua LLM | Trung bình | Cổng chính sách, payload tối thiểu, ngân sách, mặc định tắt |
| Tải lớn làm hết bộ nhớ worker | Trung bình | Tuần tự hóa tác vụ nặng, ngân sách ứng viên, guard RSS khi xuất; từng OOM khi xuất CSV 10k ở lượt đo sớm ngày 17/10, đã khắc phục ở các vòng tối ưu sau (xem [EVALUATION](EVALUATION.md)) |
| Phụ thuộc nhà cung cấp AI | Trung bình | Fallback Gemini → OpenRouter; thiếu AI vẫn dùng được bằng luật |

Giả định: người dùng đọc tiếng Việt; dữ liệu vào là CSV UTF-8 đã được chủ dữ liệu cho phép; một tổ chức vận hành một triển khai riêng.
