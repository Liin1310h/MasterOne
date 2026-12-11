# Vận hành MasterOne

Dành cho người dựng, triển khai và trực hệ thống. Cài đặt cho lập trình viên: [DEVELOPMENT.md](DEVELOPMENT.md). Kiến trúc: [ARCHITECTURE.md](../ARCHITECTURE.md).

## 1. Ba kiểu triển khai

| Kiểu | Tệp | Dùng khi |
|---|---|---|
| Local không Docker | `.env` + `uvicorn` + worker + `next dev` | Phát triển |
| Compose dev/QA | `docker-compose.yml` (project `p119-session-qa`), env từ `.env.qa` (mẫu `.env.qa.example`) | Kiểm thử và demo nội bộ: backend, worker, frontend, `database` tùy chọn (profile `local-db`) |
| Compose production | `docker-compose.production.yml` + `deploy/Caddyfile` + `.env.production` (mẫu `.env.production.example`) | Triển khai có HTTPS: database, migrate, backend, worker, frontend, gateway Caddy |

**Không** gộp hai file Compose với nhau: production có stack độc lập (volume và mạng riêng).

Tài nguyên Compose dev: backend 1 CPU/1 GiB, worker 1 CPU/8 GiB (production 2 CPU/8 GiB), frontend 0,5 CPU/512 MiB, database 1,5 CPU/3 GiB. Mọi `*_WORKERS` đặt 1 và `HEAVY_JOBS_SERIALIZED=true`. Trên Windows nên giới hạn WSL bằng `docs/advanced-matching/wslconfig.example`; đổi giới hạn container đang chạy bằng `scripts/limit-local-resources.ps1`.

## 2. Cấu hình

Cấu hình đọc từ biến môi trường / `.env` (`backend/src/masterone/config.py`; file khác qua `MASTERONE_ENV_FILE`). Giá trị **không bí mật** nằm ở `.env*.example`; bí mật tuyệt đối không commit.

### 2.1 Lõi

| Biến | Mặc định | Ghi chú |
|---|---|---|
| `APP_ENV` | `development` | `production` bật kiểm tra bắt buộc và cookie `Secure` |
| `AUTH_CSRF_SECRET` | rỗng | ≥ 32 ký tự khi production, sai thì backend không khởi động |
| `CORS_ORIGINS` | `http://localhost:3000` | Danh sách phân tách phẩy; development tự chấp nhận loopback mọi cổng |
| `MDM_DATABASE_PROFILE` | `neon` | `local` dùng `MDM_DATABASE_URL_LOCAL`, `neon` dùng `MDM_DATABASE_URL`; đổi rồi khởi động lại; không sao chép dữ liệu giữa hai database |
| `WORK_DIR`, `HEAVY_JOB_LOCK_PATH` | `./data/work` | Khóa file tuần tự hóa tác vụ nặng; API và worker phải chung một filesystem |

### 2.2 Cờ tính năng luồng phiên

Các cờ này mặc định **tắt** trong code; `.env.example` chưa đặt chúng, còn `.env.qa.example` và Compose đã đặt sẵn.

| Biến | Cần để |
|---|---|
| `SESSION_WORKFLOW_ENABLED=true` | Tạo và dùng phiên `workflow_version=2` (luồng bốn bước) |
| `MATCHING_PROFILE_REGISTRY_ENABLED=true` | Gắn matching profile cho từng phiên (bắt buộc để xử lý) |
| `WORKFLOW_AUTO_PROCESS=true` | Tự chạy `DECIDE` sau `PREPARE` |
| `PAIR_ASSESSMENT_AUTO_ENABLED=true` | Tự đánh giá cặp bằng luật khi nhập phiên mới |
| `ENTITY_STRUCTURE_ENABLED=true` | Ràng buộc cấu trúc thực thể (tách/gộp có kiểm soát) |
| `DEMO_ENABLED=true` | Nút Demo sản phẩm; kèm `DEMO_MAX_ACTIVE_SESSIONS` (12), `DEMO_SESSION_SECONDS` (7200), `DEMO_IDLE_SECONDS` (3600), `DEMO_FAST_MODE` (bỏ bước tư vấn AI cho demo nhanh) |
| `ADVANCED_MATCHING_AGENTS_ENABLED`, `ADVANCED_MATCHING_INTEGRATION_ENABLED` | Tùy chọn embedding khi tạo phiên |
| `CANDIDATE_RECALL_V2` | Hai pass truy hồi PERSON bổ sung; mặc định tắt, ghim theo run |
| `STEWARD_FEEDBACK_CAPTURE_ENABLED` | Ghi nhãn phản hồi của người duyệt (kèm băm đặc trưng) cho học ngưỡng sau này |
| `PAIR_AUTOMATION_ENABLED` (+ `PAIR_AUTOMATION_CERTIFICATE_*`) | Gộp tự động có chứng chỉ; **giữ tắt** |
| `WORKFLOW_PARQUET_ENABLED`, `STREAM_*_ENABLED`, `MDM_ENGINE_V2_ENABLED`, `DECISION_SEMANTICS_V2_ENABLED`, `CLUSTER_SAFETY_V2_ENABLED`, `GENERATION_STAGING_ENABLED`, `PIPELINE_RESUME_ENABLED` | Nhánh thử nghiệm; giữ mặc định tắt khi chưa có chỉ dẫn |

### 2.3 AI

| Biến | Ghi chú |
|---|---|
| `AI_API_ONLY` | `true` cấm encoder E5 và Splink cục bộ (Compose luôn `true`); khi đó `EMBEDDING_PROVIDER` phải là `openrouter` |
| `EMBEDDING_OPENROUTER_API_KEY`, `EMBEDDING_MODEL` (`openai/text-embedding-3-small`), `EMBEDDING_DIMENSIONS` (1536), `EMBEDDING_BATCH_SIZE` (≤ 32) | Embedding; khóa riêng, không dùng khóa Gemini |
| `EMBEDDING_MAX_REQUESTS_PER_RUN` (512), `EMBEDDING_MAX_TOKENS_PER_RUN` (2.000.000), `EMBEDDING_BUDGET_USD` (0,20), `EMBEDDING_USD_PER_MILLION_TOKENS` (0,02) | Ngân sách theo run; vượt thì dừng, không gọi tiếp |
| `LLM_ENABLED`, `LLM_EXPLANATION_ENABLED`, `LLM_PAIR_ASSESSMENT_ENABLED`, `LLM_APPROVED_PROVIDERS` (`gemini`, `openrouter`), `LLM_APPROVED_MODELS` | **Mọi** điều kiện phải đạt mới có lời gọi LLM; thiếu một là từ chối |
| `GEMINI_API_KEY` (hoặc `_1`..`_3`), `GEMINI_MODEL`, `GEMINI_RETENTION_VERIFIED`, `GEMINI_RETENTION_CONTRACT`, `GEMINI_TOKEN_PRICE_MICROUSD` | Retention và giá phải khai báo, giá `0` = chưa xác minh = bị từ chối |
| `OPENROUTER_API_KEY`, `OPENROUTER_MODEL`, `OPENROUTER_RETENTION_*`, `OPENROUTER_TOKEN_PRICE_MICROUSD` | Chỉ dùng khi Gemini hết quota (HTTP 429) hoặc đang cooldown |
| `LLM_MAX_EXPLANATION_CALLS_PER_RUN`, `LLM_GLOBAL_CALL_CAP`, `LLM_USER_CALL_CAP`, `LLM_TOKEN_CAP`, `LLM_COST_CAP_MICROUSD`, `LLM_CALLS_PER_MINUTE`, `LLM_MAX_CONCURRENCY` | Trần số lời gọi, token, chi phí |
| `SEMANTIC_ADDRESS_ENABLED` | Đối chiếu địa chỉ bằng Gemini (tắt mặc định) |

**Công tắc toàn cục trong database**: bảng `llm_policy_control`, hàng `id='global'`, cột `enabled` (mặc định `false` sau migration). Chỉ bật bằng quyết định có chủ ý, ví dụ `UPDATE llm_policy_control SET enabled=true, revision=revision+1 WHERE id='global';`. `deploy/check_runtime.py` kiểm tra công tắc này.

### 2.4 Lưu trữ và tài nguyên

| Biến | Ghi chú |
|---|---|
| `R2_ENDPOINT_URL`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET`, `R2_PRESIGN_ENDPOINT_URL` | Bật R2 khi đủ bốn biến đầu. Bucket **private**, trình duyệt tải bằng presigned URL. Bỏ trống thì dùng `UPLOAD_STAGING_DIR` và `WORKFLOW_ARTIFACT_DIR` |
| `PAIR_CACHE_R2_*` | Bucket riêng cho cache tóm tắt phân loại (tùy chọn) |
| `UPLOAD_DOWNLOAD_WORKERS`, `IMPORT_JOBS_CONCURRENCY`, `IMPORT_JOBS_INLINE` | Song song khi validate/commit upload |
| `EXPORT_BATCH_ROWS`, `EXPORT_MAX_GROUP_RECORDS`, `EXPORT_DISK_BYTES`, `EXPORT_MAX_RSS_BYTES`, `EXPORT_TIMEOUT_SECONDS`, `EXPORT_ARTIFACT_DIR` | Ngân sách xuất CSV (stream) |
| `STREAM_*` | Kích thước phân vùng, hàng đợi, đĩa, timeout của pipeline stream |

CORS cho bucket R2: thêm **chính xác** origin của frontend (không dùng wildcard) với phương thức `GET`, `HEAD`, `PUT`, header `content-type`, `x-amz-checksum-sha256`, expose `ETag`, `x-amz-checksum-sha256`. Lưu cấu hình chưa đủ chứng minh PASS: cần một lần tải thật từ trình duyệt rồi validate/commit và tải lại để đối chiếu checksum.

## 3. Cơ sở dữ liệu và migration

- Schema do Alembic quản lý (`backend/migrations`, head `0039_optional_embedding`); app **không tự tạo hay sửa schema**. Khi schema chưa ở head, API từ chối khởi động; production gọi `validate_current`.
- Quy trình nâng cấp: dừng backend và worker → **sao lưu database** → `python -m masterone.mdm.migrate` (hoặc service `migrate` của Compose production) → khởi động lại. Migration mới là additive; không downgrade xóa lịch sử.
- PostgreSQL 16. SQLite chỉ cho test cô lập.
- Mỗi database có tài khoản, run và dữ liệu riêng; đổi `MDM_DATABASE_PROFILE` chỉ đổi nơi đọc/ghi.
- Nâng vai trò người dùng: `python -m masterone.auth.manage_role --user-email … --expected-role VIEWER --role STEWARD [--apply]` (dry-run mặc định, compare-and-set).

## 4. Triển khai production

1. Chuẩn bị máy có Docker, tên miền trỏ về máy, cổng 80/443 mở.
2. `Copy-Item .env.production.example .env.production` và điền: `APP_DOMAIN`, `ACME_EMAIL`, `POSTGRES_PASSWORD`, `AUTH_CSRF_SECRET` (≥ 32 ký tự ngẫu nhiên), khóa embedding, thông tin LLM đã được phê duyệt, R2. Cổng kiểm tra ở bước 4 hiện yêu cầu `DEMO_ENABLED=true`, `WORKFLOW_AUTO_PROCESS=true` và `DEMO_FAST_MODE=false`, vì cấu hình production mẫu được thiết kế cho bản demo công khai.
3. Chạy:

```powershell
docker compose --env-file .env.production -f docker-compose.production.yml up -d --build
```

Thứ tự khởi động: `database` → `migrate` (một lần) → `backend` (`/ready`) → `worker` → `frontend` → `gateway` (Caddy xin chứng chỉ). Frontend build với `NEXT_PUBLIC_API_BASE_URL=same-origin`; Caddy định tuyến `/api/*`, `/health`, `/ready` về backend (tắt buffer để SSE chạy), còn lại về frontend. Chỉ gateway công bố cổng.

4. Cổng kiểm tra trước khi mở cho người dùng (không gửi request AI, không in bí mật):

```powershell
docker compose --env-file .env.production -f docker-compose.production.yml run --rm --no-deps -T backend python - < deploy/check_runtime.py
```

Kiểm tra: production + CSRF secret, các cờ luồng phiên bật, `DEMO_FAST_MODE` tắt, khóa embedding, origin HTTPS, LLM được bật và phê duyệt, thư mục artifact ghi được, database ở head, công tắc LLM toàn cục.

**Chưa đủ điều kiện mở Internet công khai** cho đến khi có: xác minh email, khôi phục mật khẩu, MFA, chống đăng ký tự động, cảnh báo/giám sát production, RPO/RTO đã duyệt và kiểm tra tải với hồ sơ thật.

## 5. Chạy hằng ngày

| Việc | Cách |
|---|---|
| Kiểm tra sống / sẵn sàng | `GET /health`, `GET /ready` (database + R2); healthcheck Compose đã dùng |
| Xem thao tác chậm/lỗi | `GET /api/v1/mdm/runs/{run}/workflow/telemetry`, `operations/{id}`; log JSON của worker |
| Thao tác lỗi tạm thời | `POST .../workflow/operations/{id}/retry` (quyền `start_run`); worker tự retry attempt hết lease |
| Phiên kẹt | Kiểm tra worker còn chạy (`docker compose ps worker`) và khóa `heavy-job.lock`; khởi động lại worker, attempt hết hạn được fence và công bố lại an toàn |
| Cập nhật code | Build lại image, dừng job đang chạy, migrate, `up -d --no-deps backend worker`. Backend docker chạy code đã đóng gói (không mount source), nên sửa code phải build lại |
| Dọn phiên demo | Tự động: hết hạn/nhàn rỗi thì grant chuyển `EXPIRED`, người dùng bị vô hiệu, task bị hủy; dữ liệu demo hết hạn được dọn theo `mdm/demo_cleanup.py` |
| Dọn artifact benchmark | `scripts/artifact_retention.py` (dry-run mặc định; `--apply --include-failed --include-caches --min-age-days 7`); không xóa file Git đang theo dõi và không đi qua symlink/junction |

Mã lỗi thường gặp:

| Mã | Ý nghĩa / xử lý |
|---|---|
| `409 REQUEST_ID_PAYLOAD_MISMATCH` | Cùng `request_id` nhưng payload khác; tạo `request_id` mới |
| `409` revision | Dữ liệu đã đổi; client tải lại |
| `409 USE_WORKFLOW_API` | Gọi API legacy trên phiên v2; dùng `/workflow/*` |
| `WORKFLOW_CONFIG_CHANGED` | Cấu hình/mã nguồn đổi sau khi artifact được ghim; tạo phiên mới hoặc profile mới, không nới fence |
| `WORKFLOW_AUTHORIZATION_CHANGED` | Người dùng/demo hết quyền hoặc hết hạn trong lúc job chạy |
| `API_ONLY_LOCAL_MODEL_DENIED` | Yêu cầu dùng model cục bộ khi `AI_API_ONLY=true` |
| `MVP_EMBEDDING_PROFILE_REQUIRED`, `MVP_EMBEDDING_FEATURE_DISABLED` | Phiên đòi embedding nhưng profile/cờ chưa sẵn sàng |
| `MATCHING_WORKER_TIMEOUT` | DECIDE vượt thời gian; hàng đợi tự retry và dùng lại cache embedding |
| `PolicyDenied` / `LLM_*` | Cổng LLM từ chối (chưa phê duyệt, hết ngân sách, cooldown); quy trình luật vẫn chạy |

## 6. Sao lưu và khôi phục

Đã diễn tập trên môi trường QA (dữ liệu synthetic nhỏ; **không phải cam kết RTO production**):

1. Dừng job đang chạy; `pg_dump` dạng custom của database.
2. Khôi phục sang database mới và so băm bảng nghiệp vụ.
3. Sao chép chỉ các đối tượng R2 của phiên cần thiết sang prefix mới và đọc lại checksum.
4. Chạy ứng dụng với database/prefix khôi phục, kiểm tra đăng nhập, cặp, nhóm, Golden, lịch sử và tải CSV bất biến.

Giữ mọi bản backup và manifest đối tượng trong thời hạn lưu trữ; không dùng `docker compose down -v`, `prune` hay quét toàn bucket dùng chung. Cần quyết định RPO/RTO, người trực và lịch backup trước khi chạy thật.

## 7. Bảo mật vận hành

- Không commit `.env`, `.env.qa`, `.env.production`, khóa API, thông tin R2. Khóa embedding tách khỏi khóa Gemini.
- Cookie `Secure` chỉ bật khi `APP_ENV=production`; production phải chạy sau HTTPS (Caddy).
- Dữ liệu khách hàng thật chỉ nạp khi đã có chính sách retention với nhà cung cấp AI; `*_RETENTION_VERIFIED=false` làm cổng LLM từ chối.
- Phiên demo dùng tài khoản `@example.test` tạm; không chia sẻ dữ liệu thật.
- Audit/feedback có trigger chặn xóa; không xóa tay để "dọn" sai lệch.
