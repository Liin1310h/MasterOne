# Đánh giá chất lượng, hiệu năng và bằng chứng

Tổng hợp các phép đo đã làm trên MasterOne, kèm phạm vi và giới hạn. **Không số nào dưới đây là cam kết chất lượng trên dữ liệu thật**: toàn bộ dữ liệu là synthetic do bộ sinh của mentor/nhóm tạo, nhãn là nhãn sinh (generator truth), chưa có nhãn người độc lập. Báo cáo chi tiết từng lượt đã được gộp vào đây; bằng chứng thô còn lại ở [`docs/advanced-matching/`](advanced-matching/); `eval/results/` là thư mục đầu ra cục bộ (Git bỏ qua), các tệp nhắc tới bên dưới chỉ có trên máy đã chạy đánh giá hoặc trong lịch sử Git.

## 1. Bộ dữ liệu

| Bộ | Quy mô | Dùng cho |
|---|---|---|
| `masterone_test/` (Linh) | CRM, ERP, BILL × 7.000 dòng = 21.000 bản ghi; `pairs.csv` 1.200 cặp nhãn | Đánh giá offline policy bằng `scripts/evaluate_linh_resolution.py`; thử upload |
| TC1_easy_match | 10.022 bản ghi, 4.894 cặp trùng | Ca dễ của mentor (tên/liên hệ ít nhiễu) |
| TC3_hard_match | 9.992 bản ghi, 5.128 thực thể (4.864 thực thể 2 bản ghi, 264 singleton), 4.864 cặp trùng: 4.135 PERSON + 729 ORGANIZATION | Ca khó: lệch tên/ngày sinh/địa chỉ; chính sách chỉ gộp PERSON nên mẫu số hợp lệ là 4.135 |
| `eval/data/` | `masterone_{dev,test}_records/pairs` (≈ 2.400 bản ghi, 2.700 cặp), kèm hard negatives | Đánh giá offline có tách dev/test |
| `customer-demo-v1` | 4 file × 500 hồ sơ giả lập | Demo và e2e, không có nhãn |

Nguyên tắc đánh giá: nhãn chỉ được mở **sau** retrieval, scoring và clustering; không đi vào scorer hay prompt; replay duyệt dùng nhãn để mô phỏng người duyệt nên **không phải độ chính xác tự động**.

## 2. Truy hồi ứng viên (candidate recall)

Đo trước bước chấm điểm. TC3, 90.128 ứng viên ban đầu:

| Cấu hình | Ứng viên | Cặp đúng tìm thấy | Recall |
|---|---:|---:|---:|
| Baseline | 90.128 | 3.258 / 4.864 | 66,98% (PERSON 61,16%) |
| Baseline + global fuzzy-name (thử, bỏ) | 139.818 | 3.698 | 76,03% |
| **Candidate Recall V2** (full DOB + 1 token tên; ngày/tháng + 2 token) | **93.656** | **4.864** | **100%** |

Nguyên nhân 1.606 cặp bị sót ở baseline: TF-IDF cắt DF làm similarity về 0 (74,84%), cặp sai năm sinh khác partition (24,60%), cắt top-k (0,56%). V2 chỉ tăng 3,91% số ứng viên, giữ nguyên quyết định và điểm của 90.128 cặp cũ (checksum giống hệt), giữ OFF mặc định (`CANDIDATE_RECALL_V2=false`). TC1: ứng viên 83.135 → 87.099, recall giữ 100%. Retrieval recall tăng **không** đồng nghĩa recall gộp tự động tăng.

## 3. Quyết định và nhóm

TC1/TC3 toàn bộ (run-02, 16/10, profile `RULE_WITH_EMBEDDING_EVIDENCE`):

| Phép đo | TC1 | TC3 |
|---|---:|---:|
| Phân bố nhóm cặp | A 4.166 · C 65.982 · BLOCKED 12.994 | D 8 · C 77.294 · BLOCKED 12.826 · A 0 |
| Rule nhóm A: precision / recall | 100% / 85,13% | n/a / 0% |
| Golden sau replay duyệt theo truth: P / R / F1 | 100% / 85,13% / 91,97% | 100% / 51,99% / 68,42% |
| Overmerge / undermerge sau replay | 0 / 728 | 0 / 2.335 |
| AUC embedding tên / địa chỉ | 0,765 / 0,955 | 0,457 / 0,455 |

Đọc kết quả: trên TC3, rule không đưa cặp nào lên nhóm A và embedding không phân biệt được trên tập ứng viên, nên **chất lượng đầu-cuối phụ thuộc người duyệt**; hệ thống chưa tự gộp được ca khó. 728/729 cặp còn thiếu là ORGANIZATION bị chặn theo chính sách; 1.606 cặp còn lại của TC3 là do truy hồi (đã xử lý bởi V2).

Sau Candidate Recall V2, replay duyệt truth qua API (TC3, run `f58e89ce`): TP 4.135 / FP 0 / FN 729; precision 100%, recall 85,01%, F1 91,90%; Golden 5.857 dòng; 9.992 bản ghi được bảo toàn; 0 false merge và 0 vi phạm policy. Cần 4.001 group approval thay vì 2.434.

Các số khác:

- Đánh giá offline policy trên bộ Linh (21.000 bản ghi): blocking tìm 100% cặp trùng cùng nguồn và 99,94% khác nguồn; cluster pair precision 100%, recall 84,59% (tắt kiểm tra địa chỉ bằng Gemini). Xem `eval/results/linh_policy_v2_selective.json`.
- `eval/results/pipeline_evaluation.md` (dev/test 2.400 bản ghi): blocking recall liên nguồn ≈ 0,991–0,993; chỉ 4 cặp tự gộp (precision 1,0, recall ≈ 0,0015); D2_NAME_CONFLICT chỉ ≈ 35% là cặp đúng, nên các cặp mâu thuẫn tên luôn phải duyệt tay.
- Các lượt kiểm tra API-only nhỏ (32 và 78 bản ghi): `API_ONLY_E2E_20261016.vi.json`, `TC3_TRUTH_RETEST_20261016.vi.json` — luồng upload → Golden chạy đủ và không có lời gọi local model.

## 4. Hiệu năng và tài nguyên

Cấu hình đo: Docker local, một worker; API 1 CPU/1 GiB, worker 2 CPU/8 GiB, database 1,5 CPU/3 GiB; embedding OpenRouter `text-embedding-3-small`; Gemini cho giải thích.

| Chặng | TC1 (10.022) | TC3 (9.992) |
|---|---:|---:|
| Upload → Golden (run-02, kèm instrumentation và replay duyệt) | 69,7 phút | 38,4 phút |
| Trong đó `DECIDE` (worker) | 14,9 phút | 13,6 phút |
| Trong đó embedding evidence | 13,8 phút | 12,0 phút |
| Request embedding / Gemini giải thích | 245 / 10 | 173 / 10 |

TC1 gặp một lần `MATCHING_WORKER_TIMEOUT` ở attempt DECIDE đầu (≈ 30 phút), hàng đợi tự retry và dùng lại cache embedding; thời gian lỗi nằm trong tổng. Sau các vòng tối ưu (cache embedding, batch quyết định và group approval, băm snapshot có giới hạn), TC3 upload → CSV còn **516,98 giây** (Round 3), **673,999 giây** khi bật Candidate Recall V2 (thêm 157 giây, chủ yếu ở review/cluster); backend đỉnh RSS lấy mẫu 668 MiB, worker 2.365 MiB, không OOM hay restart. Số liệu là **một lượt**, lấy mẫu RSS mỗi ~3 giây; không phải p95, không đại diện băng thông Internet. Thử ép toàn bộ SCORE vào 1 GiB đã OOM (exit 137), nên không khẳng định toàn pipeline chạy trong 1 GiB. Lượt đo sớm ngày 17/10 từng OOM khi xuất CSV; các vòng sau đã khắc phục.

Lượt benchmark 100k bản ghi/bộ (seed-7, ngày 10/10, **engine trước luồng workflow v2**, upload HTTPS → R2 → validate/commit → pipeline): chín lượt hoàn tất, thời gian upload → trước khi lưu kết quả từ 563 giây (TC3) đến 1.176 giây (TC13 có Gemini); hai bộ TC6 và TC8 ghi nhận ba request Gemini lỗi `SCHEMA_INVALID`. Lượt này dừng giữa chừng theo yêu cầu, chưa chạy lại bằng luồng hiện tại, nên chỉ là mốc tham khảo về khả năng mở rộng của engine; không cộng với các số ở trên.

Dự phóng giải thích Gemini cho 30% ứng viên (≈ 25–27 nghìn lời gọi) là không khả thi với hạn mức của môi trường QA (20 giải thích/run); vì vậy giải thích AI chỉ theo yêu cầu từng cặp.

## 5. Bằng chứng thao tác thủ công (luồng cũ)

`eval/results/report.md` (có trong lịch sử Git) ghi 5 ca thao tác ngày 04/10/2026 trên luồng **legacy v1** (Chờ gộp / Cần review) với 21.000 bản ghi: 5.992 item Chờ gộp, 1.747 Cần review; CSV 7.628 dòng gồm 5.992 `MERGED` + 1.636 `UNMERGED`, tổng 21.000 ID nguồn duy nhất. Luồng này đã được thay bằng quy trình bốn bước; báo cáo giữ làm bằng chứng lịch sử, không mô tả giao diện hiện tại.

## 6. Kiểm thử tự động

| Lớp | Công cụ | Vị trí |
|---|---|---|
| Backend | pytest (hơn 150 file trong `backend/tests/test_mdm`, cộng `test_api`, `test_llm`, `test_agents`, `test_pg`) | Hợp đồng workflow, engine, auth/RBAC, import, migration, demo, golden, cluster, LLM streaming |
| Frontend | vitest (`*.test.ts[x]`) | Component và `lib/` |
| End-to-end | Playwright (`frontend/e2e/`, 22 spec) | Luồng phiên, bố cục, theme, tiếng Việt, demo, MasterBot streaming |
| Benchmark | `benchmark/tests` | CLI benchmark độc lập (xem [benchmark/README.md](../benchmark/README.md)) |

## 7. Việc còn thiếu để kết luận chất lượng

1. Tập dữ liệu thật đã ẩn danh với nhãn do ít nhất hai người gán độc lập và đo đồng thuận.
2. Seed/generator mới cho TC3 để kiểm tra Candidate Recall V2 không bị học vẹt theo TC3 (pass cũ từng thử trên TC1).
3. Hiệu chỉnh xác suất (calibration) trước khi cân nhắc bật tự động gộp.
4. Đo thời gian người duyệt thật, tỉ lệ sửa quyết định và độ đúng từng trường Golden.
5. Thử tải nhiều phiên đồng thời và dữ liệu 100k+ (xem mục 4: lượt 100k mới dừng ở mốc trước lưu kết quả, chưa chạy lại trên luồng hiện tại).
