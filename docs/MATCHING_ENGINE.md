# Engine matching, nhóm và Golden Record

Tài liệu mô tả hành vi **đã triển khai** của `backend/src/masterone/mdm/pipeline/` và `matching_agents/`. Đặc tả thiết kế rộng hơn (một phần chưa làm) ở [reference/ENTITY_RESOLUTION_SPEC_v3.1.md](reference/ENTITY_RESOLUTION_SPEC_v3.1.md). Số đo chất lượng: [EVALUATION.md](EVALUATION.md).

## 1. Nguyên tắc

1. **An toàn trước, recall sau**: ràng buộc cứng luôn thắng điểm số; sai gộp tốn kém hơn bỏ sót.
2. **Người quyết định**: engine chỉ *đề xuất* và phân loại. Gộp tự động (`PAIR_AUTOMATION_ENABLED`) tắt mặc định và cần chứng chỉ riêng. LLM và embedding không bao giờ cấp quyền gộp (`auto_allowed=false`, `LLM_ALLOW_AUTO_MERGE_EVIDENCE=false`).
3. **Điểm không phải xác suất**: `match_weight` là trọng số rule có điều chỉnh tần suất; `calibrated_probability` luôn `null`.
4. **Giải thích được và truy vết được**: mỗi cặp lưu so sánh từng trường, bằng chứng, nhóm/nhóm con, lý do định tuyến; raw không bị ghi đè.
5. **Tái lập**: cấu hình, mã nguồn và dữ liệu vào được băm và ghim theo run (`ResolutionEngineSelection`, `MatchingBinding`); thay đổi giữa chừng bị từ chối (`WORKFLOW_CONFIG_CHANGED`).
6. **Mỗi phiên độc lập**: chỉ đối chiếu bản ghi trong cùng phiên (cùng nguồn và giữa các nguồn), không với phiên cũ. `entity_id` trong CSV không bao giờ đi vào quyết định.

## 2. Pipeline

```mermaid
flowchart LR
    A[Bản ghi nguồn] --> B[Chuẩn hóa + cờ chất lượng]
    B --> C[Sinh ứng viên - blocking]
    C --> D[SCORE: so sánh trường + trọng số rule]
    D --> E[DECIDE: ràng buộc cứng + policy person-v3]
    E --> F[Bằng chứng embedding - tùy chọn]
    F --> G[Coordinator R1 + review taxonomy]
    G --> H[Người duyệt từng cặp]
    H --> I[CLUSTER: nhóm + guard]
    I --> J[Golden: survivorship + người chọn]
```

### 2.1 Chuẩn hóa (`pipeline/standardization.py`)

Tên tiếng Việt (bỏ dấu để so sánh, tách họ/tên đệm/tên, nhận diện đảo thứ tự), điện thoại (đưa về dạng quốc gia, nhận `+84`), email, ngày sinh (đầy đủ hoặc một phần, đa định dạng), địa chỉ (tách số nhà, phường/xã, quận/huyện, tỉnh), giấy tờ (suy loại CCCD 12 số / CMND 9 số). Mỗi trường nhận cờ chất lượng `VALID | PARTIAL | UNKNOWN | SHARED | INVALID | PLACEHOLDER | MISSING`. Tần suất toàn snapshot (điện thoại/email dùng chung bởi > 5 bản ghi) đánh dấu `SHARED` và loại khỏi vai trò điểm neo. Metadata xác minh (`*_verified`, `*_verification_status`) chỉ được tin khi là `true` hoặc đúng `verified`; không suy diễn từ định dạng.

### 2.2 Sinh ứng viên (`pipeline/candidate_engine.py`)

Một `CandidateEngine` duy nhất cho mọi kích thước dữ liệu, chỉ mục toàn snapshot (không chia theo nguồn hay chunk), cặp chuẩn tắc `(min id, max id)`:

| Pass | Điều kiện | Block tối đa |
|---|---|---|
| `exact_phone`, `exact_email` | mọi liên hệ `VALID`, kể cả liên hệ phụ | 20 |
| `exact_gov_id` | giấy tờ `VALID` | 20 |
| `exact_name` | tên chuẩn hóa không rỗng | 60 |
| `name_gram`, `address_gram` | trigram | 15 |
| `name_prefix_year`, `surname_year`, `phone_suffix_year` | tiền tố tên / họ / 4 số cuối điện thoại + 4 ký tự đầu ngày sinh | 30 |
| `name_province` | tên + tỉnh | 40 |
| `tfidf_name` | TF-IDF ký tự theo partition DOB/tỉnh (hoặc `sparse_tfidf` toàn cục, opt-in) | theo cấu hình |
| `person_token_full_dob`, `person_tokens_month_day` | **Candidate Recall V2** (`CANDIDATE_RECALL_V2=true`, mặc định tắt): DOB đầy đủ + một token tên; ngày/tháng + hai token; chỉ PERSON, block ≤ 30 | 30 |

Block quá lớn hoặc vượt `max_pairs_per_block` (1.770) bị loại và ghi log hash/kích thước, **không cắt cụt**. Vượt ngân sách tổng (`ADVANCED_MATCHING_CANDIDATE_CAP`, mặc định 200.000, hoặc 50 triệu cặp duy nhất của engine) thì lỗi rõ ràng, không công bố kết quả thiếu. Số cặp ứng viên chỉ chứng minh recall của *truy hồi*, không phải recall của quyết định gộp.

### 2.3 Chấm điểm và policy (`pipeline/scoring_engine.py`, `matching.py`, `policy_engine.py`)

- So sánh từng trường cho ra **trạng thái**: `EX` giống hệt, `NX` giống sau chuẩn hóa, `NA` giống sau bỏ dấu, `HS`/`MS`/`WS` tương đồng cao/trung bình/yếu, `CL` gần, `CF` mâu thuẫn có bằng chứng loại trừ, `DF` khác nhưng chưa đủ loại trừ, `MI` thiếu, `IV` không hợp lệ, `SH` dùng chung đáng ngờ, `NC` không so sánh được.
- `match_weight` cộng trọng số theo trường (điều chỉnh tần suất, đơn vị cũ của P-119).
- **Policy `person-v3`** (`mdm/config/policy_person_v3.yaml`) phân cặp thành nhóm chính:

| Nhóm | Ý nghĩa | Nhóm con (ngưỡng trọng số gộp) |
|---|---|---|
| **A** | Có điểm neo mạnh, tên phù hợp | `A3` tên + điện thoại + ngày sinh (≥ 12,0), `A3_NAME_GOV_ID` tên + giấy tờ, `A1` tên + điện thoại (≥ 10,5), `A2` tên + email (≥ 10,5) |
| **C** | Neo yếu hoặc thiếu, luôn qua người duyệt (ngưỡng 999 = không bao giờ tự gộp) | `C1` email + ngày sinh, `C2` điện thoại + tên, `C3` giấy tờ đơn lẻ, `C_MULTI`, `C_NAME_ANCHOR_MISSING` |
| **D** | Mâu thuẫn mềm, cần Senior Steward | `D1` điện thoại, `D2` tên, `D3` email/giấy tờ, `D4` ngày sinh, `D_MULTI` |
| **BLOCKED** | Vi phạm ràng buộc cứng | xem 2.4 |

Cặp không đủ neo nhận `INSUFFICIENT_EVIDENCE`: được giữ để xem và đánh giá lại nhưng **không bắt buộc duyệt**.

### 2.4 Ràng buộc cứng (`pipeline/hard_constraints.py`)

Luôn chạy trước phân nhóm; không điểm số hay policy nào ghi đè được:

1. PERSON với ORGANIZATION khác loại.
2. Hai giấy tờ cùng loại, cùng phạm vi cấp, đã xác minh, danh tính duy nhất và đơn trị nhưng khác giá trị.
3. Quyết định âm của người duyệt: `Deny` / cannot-link (kể cả gián tiếp qua nhóm).
4. Điện thoại/email/ngày sinh **đã xác minh ở cả hai bên** mà mâu thuẫn. Khác giá trị chưa xác minh chỉ là `DF` hoặc `CF` mềm (nhóm D), không chặn cứng.

`Không gộp` (REJECTED) chỉ **phủ quyết việc gộp**, không tạo cannot-link và không kết luận NON_MATCH; `Deny` mới tạo ràng buộc lâu dài.

### 2.5 Embedding và Coordinator (`matching_agents/`)

Tùy chọn theo từng phiên (`use_embedding`, cần `ADVANCED_MATCHING_AGENTS_ENABLED` và key OpenRouter). Profile hợp lệ: `RULE_ONLY`, `RULE_WITH_EMBEDDING_EVIDENCE`, `RULE_HYBRID_DETERMINISTIC`.

- **Rule agent** chuyển kết quả SCORE/DECIDE sang bằng chứng, không chấm lại.
- **Embedding agent** (`openai/text-embedding-3-small`, 1536 chiều, lô 32 văn bản đã khử trùng lặp) tính cosine cục bộ cho tên và địa chỉ trên *ứng viên đã có*; vector được cache theo owner/run/model/tiền xử lý; có ngân sách theo run (`EMBEDDING_MAX_REQUESTS_PER_RUN`, `_MAX_TOKENS_PER_RUN`, `_BUDGET_USD`) và checkpoint theo lô. `AI_API_ONLY=true` cấm encoder E5 cục bộ.
- **Coordinator R1** (`decision_coordinator.py`, ngưỡng `high=0,85`, `low=0,50`): rule báo khớp tốt (`EX/NX/NA/HS`) mà cosine ≤ `low`, hoặc rule báo `CF` mà cosine ≥ `high` thì gắn `AGENT_DISAGREEMENT` và chuyển cặp sang **REVIEW**. Coordinator không bao giờ nâng cặp lên MERGEABLE.

### 2.6 Phân loại hiển thị (`review_taxonomy.py`)

Từ nhóm chính, nhóm con và lý do, mỗi cặp nhận nhóm hiển thị (chỉ để trình bày, không đổi quyết định):

| Nhóm UI | Ý nghĩa | Nguồn |
|---|---|---|
| `A_STRONG` Trùng giấy tờ hoặc nhiều thông tin | tên phù hợp cùng giấy tờ, hoặc điện thoại + ngày sinh | A_IDENTIFIER, A_MULTI_SIGNAL |
| `A_CONTACT` Trùng thông tin liên hệ | tên phù hợp cùng điện thoại hoặc email | A_CONTACT |
| `B_SUPPORT` Có căn cứ cần xác minh thêm | có bằng chứng bổ sung, cần đối chiếu | A khác, B_RECOVERED_SUPPORT, B_PARTIAL_EVIDENCE |
| `B_CONFLICT` Có thông tin mâu thuẫn | mâu thuẫn mềm hoặc agent bất đồng | B_SOFT_CONFLICT (nhóm D), B_AGENT_DISAGREEMENT |
| `C` Chưa đủ căn cứ | thiếu dữ liệu / không có neo; xem được, không bắt buộc duyệt | C_MISSING_DATA, C_NO_ANCHOR, C_INSUFFICIENT_EVIDENCE |
| `BLOCKED` | ràng buộc cứng | BLOCKED |

Một cặp **bắt buộc duyệt** khi quyết định hiện tại là `DEFERRED`, hoặc chưa quyết định mà kết luận engine chưa phải trạng thái cuối (`MERGEABLE`, `NON_MATCH`, `NOT_MERGEABLE`, `BLOCKED`, `INSUFFICIENT_EVIDENCE`), hoặc `MERGEABLE` nhưng cần triage `REVIEW`. `review_recovery.py` thêm "hỗ trợ duyệt" (ví dụ cùng địa chỉ có số nhà + tên gần) để đưa cặp thiếu neo sang B_SUPPORT mà không hạ tiêu chuẩn neo.

### 2.7 Quyết định của người duyệt

`merge | no_merge | deny | defer`, lưu cùng `revision` từng cặp, lý do (bắt buộc với Accept cặp nhóm D hoặc khi sửa quyết định), và (khi bật `STEWARD_FEEDBACK_CAPTURE_ENABLED`) ghi `StewardFeedback` có băm đặc trưng để làm nhãn học sau này. Duyệt hàng loạt: chọn theo trang, theo bộ lọc (nhóm/nhóm con/trạng thái) hoặc toàn bộ kết quả trừ danh sách loại trừ (≤ 1.000 ID); luôn **xem trước** số cặp đủ điều kiện và gắn `preview_token`; cặp bị chặn được giữ nguyên.

Học ngưỡng từ phản hồi chỉ ở mức **kiểm tra điều kiện** (`matching_learning.py`, fail-closed: không đủ nhãn `TRAINABLE` thì `BLOCKED`); hệ thống **không tự đổi ngưỡng**.

## 3. Tạo nhóm (`pipeline/clustering.py`, `workflow_cluster_engine.py`)

- Cấu hình `clustering_person_v2.yaml`: nhóm tối đa **20** thành viên; guard tối đa 190 lượt kiểm tra cặp mỗi lần hợp nhất, 1.000.000 mỗi lần chạy; luồng nhóm lớn đã duyệt cho phép **21–100** thành viên (tối đa 4.950 lượt kiểm tra); vượt ngân sách thì chuyển cạnh sang review.
- Cạnh được xử lý theo thứ tự `match_weight` giảm dần rồi ID tăng dần (xác định, không phụ thuộc thứ tự lô).
- Mỗi thành phần được kiểm tra **mọi cặp thành viên** theo ràng buộc cứng, cannot-link và Deny; liên kết gián tiếp A–B, B–C không đủ để gộp A–C nếu A–C bị chặn.
- Chỉ liên kết `ACCEPTED` bởi người duyệt mới có quyền xác nhận thủ công; cùng nguồn được phép trùng trong nhóm đã xác nhận.
- Công bố **một phần (PARTIAL)** được: thành phần an toàn được công bố, vùng còn cặp chưa duyệt hoặc xung đột được cô lập (`workflow_partial.py`); bản ghi chưa vào nhóm nào là *singleton ảo* và vẫn xuất đúng một lần.
- Xung đột (`WorkflowConflict`) ghi rõ mã (ví dụ `CLUSTER_SIZE_LIMIT`) và cặp liên quan; tab Nhóm hiển thị **nhóm dự kiến** đã qua kiểm tra song song với danh sách xung đột.
- Tự xử lý xung đột (`GOLDEN_RESOLVE`): đề xuất tách các liên kết MERGE vi phạm thành `KEEP_SEPARATE`, có xem trước, áp dụng và hoàn tác; không đổi Deny và baseline, mọi thay đổi tạo revision mới.

## 4. Golden Record (`pipeline/golden_v2.py`, `survivorship_policy.py`)

Sáu trường: `name`, `address`, `dob`, `government_id`, `phone`, `email`. Thứ tự chọn giá trị đề xuất:

1. đã xác minh rõ ràng;
2. chất lượng (`VALID` > `UNKNOWN` > `PARTIAL` > `SHARED`/`INVALID`/`PLACEHOLDER`/`MISSING`);
3. độ ưu tiên nguồn (`CRM` > `ERP` > `BILL`, cấu hình `source_priority`);
4. thời điểm cập nhật nguồn có múi giờ (không dùng thời điểm import; timestamp ngây thơ coi như chưa biết);
5. thứ tự ổn định theo nguồn / ID ngoài / ID snapshot / giá trị.

Điện thoại và email giữ mọi giá trị khác nhau cùng nguồn quan sát (kể cả cờ dùng chung). Các thành phần địa chỉ đi theo cùng một bản ghi nguồn. Lựa chọn của người dùng (`SOURCE_CHOICE`, `MANUAL_OVERRIDE`, `DISCARD_PENDING`) được lưu phía server theo revision nhóm và revision Golden, ghi audit, và thắng quy tắc tự động khi chạy lại. Trạng thái Golden: `DRAFT → CONFIRMED → FINALIZED`.

## 5. Vai trò của LLM

| Tính năng | Endpoint | Dữ liệu gửi | Quyền |
|---|---|---|---|
| Giải thích cặp (MasterBot, streaming SSE) | `POST /workflow/pairs/{id}/explanation[/stream]` | thống kê và trạng thái so sánh; không gửi `raw_fields`, nhãn | chỉ hiển thị, người dùng bấm mới gọi |
| Tư vấn cặp mơ hồ | `POST /workflow/pair-advice` (tối đa 100 cặp/đợt) | chỉ tên/địa chỉ cần đối chiếu, token tạm | 3 đề xuất + bằng chứng field/state; backend đối chiếu schema và tự render lý do |
| Giải thích cụm/nhóm review (legacy) | `POST /mdm/runs/{id}/categories/{hash}/explanation` | thống kê tổng hợp | chỉ hiển thị |
| Đối chiếu địa chỉ ngữ nghĩa | cờ `SEMANTIC_ADDRESS_ENABLED` (tắt) | chuỗi địa chỉ của cặp đủ điều kiện | không tự chuyển cặp sang gộp |

Mọi lời gọi qua `llm/policy.py`: phải được phê duyệt provider + model + retention + giá, nằm trong ngân sách theo run, theo người dùng và toàn cục (số lời gọi, token, chi phí, tốc độ) và còn trong cooldown. Gemini là nhà cung cấp chính; OpenRouter chỉ khi Gemini trả 429 hoặc đang cooldown (timeout và 5xx **không** chuyển nhà cung cấp để tránh tính tiền hai lần). Lỗi hoặc phản hồi sai schema chỉ làm mất phần gợi ý, không ảnh hưởng kết quả rule.

## 6. Giới hạn đã biết

- Chỉ PERSON được gộp; ORGANIZATION bị chặn bởi policy, cần hợp đồng miền riêng để mở rộng.
- Điểm số chưa hiệu chỉnh xác suất; mô hình Fellegi–Sunter/Splink chỉ áp dụng cho dữ liệu synthetic đã xác nhận phạm vi (`model_scope=synthetic-benchmark`) và bị tắt khi `AI_API_ONLY=true`.
- Truy hồi dùng bộ nhớ trong: chưa chứng minh giới hạn RSS cho mọi đầu vào; benchmark chạy trong worker 8 GiB.
- Chưa có học ngưỡng tự động, Source Trust, Identity Graph hay xử lý thời gian thực.
