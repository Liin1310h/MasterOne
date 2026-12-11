# Tham chiếu API

Nguồn chính xác nhất là Swagger tại `http://localhost:8001/docs` (hợp đồng request/response) và mã trong `backend/src/masterone/api/`. Tài liệu này là bản đồ endpoint và quy ước chung. Mọi đường dẫn dưới đây nằm sau tiền tố `/api/v1`, trừ `/health` và `/ready`.

## Quy ước chung

| Chủ đề | Quy ước |
|---|---|
| Xác thực | Cookie phiên `HttpOnly` do `POST /auth/login` (hoặc `/auth/demo`) đặt; `GET /auth/me` trả `csrf_token`, `role`, `capabilities` |
| Request ghi | Cần `Origin` nằm trong danh sách cho phép và header `X-CSRF-Token`; thiếu thì `403` |
| Quyền | Mỗi endpoint khai báo một capability (cột *Quyền*); sai quyền `403`; không phải chủ run `404` |
| Lệnh bất đồng bộ | Trả `202` + `OperationRead` (`operation_id`, `status`, `stage`, `progress`, `error_code`, `result`); đọc lại bằng `GET /mdm/runs/{run}/workflow/operations/{id}` hoặc `/workflow/requests/{request_id}` |
| Idempotency | Mọi lệnh ghi workflow có `request_id` (≤ 128 ký tự). Gửi lại cùng `request_id` + cùng payload trả lại kết quả cũ; khác payload `409 REQUEST_ID_PAYLOAD_MISMATCH` |
| Revision fence | `expected_workflow_revision` (luôn có) cùng `expected_decision_revision`, `expected_pair_revision`, `expected_cluster_revision`, `expected_golden_revision` tùy lệnh. Lệch revision trả `409` để client tải lại |
| Mã lỗi | `detail` là chuỗi hoặc `{code, ...}`; lỗi schema CSV: `422` với `error_report` (`code`, `message`, `resolver_version`, `details`) |
| Phân trang | `limit`/`offset` hoặc `cursor`/`next_cursor` tùy endpoint; danh sách cặp mặc định 10 mỗi trang ở UI |
| Streaming | `POST .../explanation/stream` trả Server-Sent Events; `GET /mdm/runs/{run}/overview/ws` là WebSocket (legacy) |

Vai trò ↔ capability: xem [README](../README.md#vai-trò-và-quyền) và `backend/src/masterone/auth/security.py`.

## Hạ tầng và xác thực

| Phương thức | Đường dẫn | Mô tả |
|---|---|---|
| GET | `/health` | Liveness, không cần đăng nhập |
| GET | `/ready` | Readiness: database ở revision mới nhất và R2 (nếu bật); `503` khi chưa sẵn sàng |
| POST | `/auth/register` | Tạo tài khoản `VIEWER` (mật khẩu 12–128 ký tự); `409` nếu email đã có |
| POST | `/auth/login` | Đăng nhập, giới hạn tốc độ theo email/IP; kết thúc phiên demo đang mở nếu có |
| GET | `/auth/me` | Người dùng hiện tại, capability hiệu lực, thông tin demo |
| POST | `/auth/demo` | Tạo tài khoản demo tạm (cần `DEMO_ENABLED=true`, giới hạn `DEMO_MAX_ACTIVE_SESSIONS`) |
| POST | `/auth/logout` | Thu hồi phiên |

## Upload (`/mdm/upload-sessions`) — quyền `create_run` (đọc: `read`)

| Phương thức | Đường dẫn | Mô tả |
|---|---|---|
| POST / GET | `` | Tạo / liệt kê phiên tải lên |
| GET / PATCH / DELETE | `/{id}` | Chi tiết, đổi tên, hủy |
| POST | `/{id}/files` | Khai báo thêm file |
| PUT | `/{id}/files/{file}/replace` | Thay file |
| POST | `/{id}/files/{file}/presign` | Lấy presigned URL R2 cho một phần |
| PUT | `/{id}/files/{file}/parts/{n}` | Tải một phần qua API (8 MiB, tối đa 16 MiB) khi không dùng R2 |
| POST | `/{id}/files/{file}/parts/{n}/commit` | Xác nhận phần đã tải |
| POST | `/{id}/validate` | Kiểm tra header theo `p119_input_v1`, ID trùng, nguồn; chạy nền |
| POST | `/{id}/commit?workflow_version=2&use_embedding=` | Tạo run từ dữ liệu đã kiểm tra; trả `run_id`; mặc định `workflow_version=1` nếu bỏ tham số, giao diện luôn gửi `2`; `409 SESSION_WORKFLOW_DISABLED` nếu cờ chưa bật |

## Phiên (`/mdm/runs`)

| Phương thức | Đường dẫn | Quyền | Mô tả |
|---|---|---|---|
| GET | `` | read | Lịch sử phiên của tài khoản (lọc, `cursor`) |
| GET | `/{run}` | read | Chi tiết run |
| PATCH | `/{run}` | manage_run | Đổi tên / lưu trữ |
| POST | `/bulk` | manage_run | Thao tác hàng loạt trên nhiều run |
| POST | `/{run}/start`, `/{run}/cancel` | start_run | Chỉ cho run legacy v1 |
| GET | `/tasks/{task}` | read | Trạng thái task nền |

## Workflow v2 (`/mdm/runs/{run}/workflow/...`)

Đây là API của luồng bốn bước. `GET /workflow` trả `WorkflowRead` (`workflow_state`, các revision, operation đang chạy, KPI).

| Nhóm | Phương thức & đường dẫn | Quyền |
|---|---|---|
| Trạng thái | `GET ''`, `GET /requests/{id}`, `GET /operations/{id}`, `GET /telemetry` | read |
| Điều khiển | `POST /start-decide`, `POST /process`, `POST /operations/{id}/retry` | start_run |
| Dữ liệu | `GET /data` (tổng quan + danh sách hồ sơ), `GET /unresolved-records` | read |
| Cặp (đọc) | `GET /pairs` (lọc theo `taxonomy`, `group`, `subgroup`, `resolution`), `GET /pairs/summary`, `GET /pairs/{pair}`, `GET /pairs/{pair}/review-cluster`, `GET /conflicts` | read |
| Cặp (ghi) | `POST /pairs/{pair}/decision`, `POST /pairs/{pair}/amend` | approve_pair |
| Hàng loạt | `POST /bulk-decisions/preview`, `POST /bulk-decisions` (tối đa 1.000 ID chọn/loại trừ; có thể kèm `preview_token` từ bước xem trước, lệch dữ liệu trả `409 BULK_PREVIEW_CHANGED`) | approve_pair |
| Đánh giá lại | `POST /reassess`, `POST /pair-advice` (≤ 100 cặp), `POST /automation/{shadow,apply,stop}` | approve_pair |
| Giải thích | `POST /pairs/{pair}/explanation`, `POST /pairs/{pair}/explanation/stream` | explain |
| Hàng đợi nhóm | `GET /cluster-queue`, `POST /cluster-queue` | read / approve_pair |
| Tạo nhóm | `POST /finalize-decisions` (`queue_mode` `pending|all`, `allow_partial`, kèm preview), `POST /cluster-preview` | approve_pair |
| Nhóm | `GET /clusters`, `GET /clusters/{id}`, `GET /cluster-preview/{op}/groups`, `GET /cluster-previews/{op}/review-groups/{fingerprint}/{kind}` | read |
| Duyệt nhóm | `POST /group-approvals` (2–100 thành viên, bắt buộc lý do), `POST /group-approvals/bulk` (≤ 50 nhóm), `POST /group-annotations` | approve_pair |
| Golden (đọc) | `GET /clusters/{id}/golden`, `GET /golden`, `GET /golden/index` | read |
| Golden (ghi) | `PUT /clusters/{id}/golden` (chọn nguồn / nhập tay / bỏ qua), `POST /golden/auto-select`, `POST /clusters/{id}/golden/confirm`, `POST /golden/confirm-selected` | edit_golden |
| Tự xử lý xung đột | `POST /golden/resolve` (edit_golden), `GET /golden/resolution`, `GET /golden/resolution/changes`, `POST /golden/resolution/apply`, `POST /golden/resolution/undo` (approve_pair) | như ghi chú |
| Hoàn tất | `POST /finalize-golden` (edit_golden), `POST /reopen-decisions` (approve_pair) | |
| Xuất nhanh | `POST /golden/export` — CSV Golden đã lưu của các hồ sơ được chọn, vô hiệu hóa công thức, không cần chốt phiên | export_data |

## Xuất, lịch sử, legacy (`/mdm/runs/{run}/...`)

Các endpoint này phục vụ tab *Tiện ích* (xem trước/xuất, lịch sử, so sánh, tách) cho cả run v2 đã `FINALIZED` và các run legacy v1. Với run v2, mọi lệnh ghi ngoài nhóm xuất bị chặn bởi `legacy_mutation_guard` (`409 USE_WORKFLOW_API`).

| Đường dẫn | Quyền | Mô tả |
|---|---|---|
| `POST /export-readiness`, `POST /previews`, `POST /previews/{id}/execute`, `POST /exports` | export_data | Kiểm tra điều kiện, xem trước (hạn 15 phút), tạo snapshot CSV |
| `GET /exports`, `GET /exports/{id}/download`, `GET /exports/{id}/compare`, `GET /source-records.csv` | export_data / read | Lịch sử, tải CSV, so sánh trước/sau, CSV nguồn tái dựng |
| `GET /exports/{id}/merges`, `.../split-preview`, `POST .../split` | selective_unmerge | Tách bản ghi khỏi nhóm đã xuất; cặp vừa tách thành Không gộp |
| `GET /overview`, `GET /analytics`, `GET /audit`, `GET /categories`, `GET /pair-categories` | read / read_audit | Tổng quan, phân tích, nhật ký kiểm toán, nhóm review |
| `GET /items/{bucket}`, `GET /items/{bucket}/{id}`, `GET /separate-records`, `POST /review-items/transition`, `POST /review-pairs/{pair}/decision`, `POST /merge-items/{id}/resolve-conflict` | read / approve_pair | Luồng review v1 (chỉ run legacy) |
| `POST /categories/{hash}/explanation`, `POST /items/{bucket}/{id}/explanation` | explain | Giải thích AI (legacy) |
| `GET/PUT /proposals/{id}/golden-record` | read / edit_golden | Golden v1 |
| `GET /entities/{id}`, `GET /entities/{id}/history` | read | Thực thể ổn định và lịch sử |
| `POST /benchmark`, `GET /mdm/runs/runs/policies/current`, `POST /mdm/runs/policies/simulate` | read / `write` | Đo benchmark, xem và mô phỏng policy. **Lưu ý**: `simulate` đòi capability `write` không thuộc vai trò nào nên hiện luôn `403`; đường dẫn `runs/policies/current` là tên route nguyên văn trong mã |

## Dữ liệu demo (`/mdm/demo`)

| Phương thức | Đường dẫn | Mô tả |
|---|---|---|
| GET | `/catalog` | Danh mục bộ dữ liệu mẫu `customer-demo-v1` (4 file × 500 hồ sơ, giả lập) |
| GET | `/files/{name}` | Tải từng file CSV hoặc `masterone-du-lieu-mau.zip` |
| POST | `/start` | Chỉ phiên demo: tạo run từ dữ liệu mẫu (`use_embedding` tùy chọn), idempotent |
| POST | `/examples` | Chỉ phiên demo: chuẩn bị các nhóm ví dụ đã duyệt sẵn |

## Matching foundation (`/mdm/matching`)

Quản lý hồ sơ matching (profile), mặc định theo owner, ràng buộc cấu trúc thực thể và nhãn đánh giá. Cần `MATCHING_PROFILE_REGISTRY_ENABLED=true` (và `ENTITY_STRUCTURE_ENABLED` cho phần cấu trúc).

| Đường dẫn | Quyền |
|---|---|
| `POST/GET /profiles`, `GET /profiles/{id}`, `POST /profiles/{id}/validate` | learn_match_profile / read |
| `POST /profiles/{id}/retire`, `PUT /defaults/{scope}`, `POST /runs/{run}/rebuild-candidates` | apply_match_profile |
| `GET /defaults/{scope}`, `GET /runs/{run}/binding`, `GET /runs/{run}/agents`, `GET /runs/{run}/evaluations` | read |
| `GET /runs/{run}/feedback` | read_audit |
| `POST /runs/{run}/learn-thresholds`, `POST /datasets`, `POST /evaluations` | learn_match_profile (kiểm tra điều kiện, không tự đổi ngưỡng) |
| `GET /runs/{run}/structure[/bridges]`, `POST /runs/{run}/structure/{kind}/preview`, `POST /runs/{run}/structure/execute` | read / manage_entity_structure |
