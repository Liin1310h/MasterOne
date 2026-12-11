# Hướng dẫn phát triển

Dành cho lập trình viên và QA. Giới thiệu sản phẩm: [README](../README.md). Cấu hình và triển khai: [OPERATIONS.md](OPERATIONS.md).

## 1. Yêu cầu

- [uv](https://docs.astral.sh/uv/) (cài Python 3.11 trong `.venv`, không cần Python toàn hệ thống), Node.js 22+ và npm (CI dùng Node 22).
- PostgreSQL 16 (local hoặc Neon). SQLite chỉ dùng cho test cô lập.
- Docker Desktop nếu chạy Compose.

## 2. Thiết lập

Luôn chạy từ **thư mục gốc repo** (PowerShell); `.env`, `backend/alembic.ini` và đường dẫn tương đối đều đọc từ đó.

```powershell
uv venv --python 3.11 .venv
uv pip install --python .venv -r requirements.txt     # shim trỏ tới backend/pyproject.toml
npm --prefix frontend ci
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Sửa `.env`:

1. Chọn database: `MDM_DATABASE_PROFILE=local` + `MDM_DATABASE_URL_LOCAL=postgresql+psycopg://masterone:***@localhost:5432/masterone` (tạo role/DB bằng `psql`: `CREATE ROLE masterone LOGIN PASSWORD '…'; CREATE DATABASE masterone OWNER masterone;`) hoặc `neon` + `MDM_DATABASE_URL`.
2. Bật luồng phiên (không có trong `.env.example`): `SESSION_WORKFLOW_ENABLED=true`, `MATCHING_PROFILE_REGISTRY_ENABLED=true`, `WORKFLOW_AUTO_PROCESS=true`, `PAIR_ASSESSMENT_AUTO_ENABLED=true`, tùy chọn `DEMO_ENABLED=true`. Danh sách đầy đủ: [OPERATIONS §2](OPERATIONS.md#2-cấu-hình).
3. AI là tùy chọn: không đặt khóa thì giải thích AI và embedding không dùng được nhưng mọi luồng còn lại chạy bình thường.

```powershell
uv run --python .venv python -m masterone.mdm.migrate                                  # schema lên revision mới nhất
uv run --python .venv python -m uvicorn masterone.main:app --reload --port 8001       # API
uv run --python .venv python -m masterone.mdm.resolution_worker                       # worker (terminal riêng)
npm --prefix frontend run dev                                                          # UI, thường :3000
```

Ghi chú:

- Mở UI và API bằng cùng tên host (`localhost`); cookie phiên bị bỏ nếu lẫn `localhost` với `127.0.0.1`.
- Frontend tự gọi API cùng hostname ở cổng 8001; đặt `NEXT_PUBLIC_API_BASE_URL` (trong `frontend/.env.local`) nếu khác.
- Next.js 16 có thay đổi phá vỡ so với kiến thức cũ; đọc `frontend/node_modules/next/dist/docs/` trước khi sửa cấu trúc route (xem `frontend/AGENTS.md`).
- Docker frontend (`:3000`) là bản production build, không hot reload; Docker backend chạy code đã đóng gói (không mount source), sửa backend phải `docker compose up -d --build backend worker`.
- Tài khoản: đăng ký trên `/register` rồi nâng quyền bằng `masterone.auth.manage_role` (xem README). Phiên demo không cần tài khoản.

## 3. Cấu trúc repo

| Đường dẫn | Nội dung |
|---|---|
| `backend/src/masterone/` | Mã backend (xem [ARCHITECTURE §2](../ARCHITECTURE.md#2-cấu-trúc-mã-nguồn)) |
| `backend/migrations/` | Alembic; mỗi revision additive, test ở `test_migrations.py` và `test_workflow_migrations.py` |
| `backend/tests/` | Pytest: `test_mdm/` (phần lớn), `test_api/`, `test_llm/`, `test_pg/` (PostgreSQL), `fixtures/` |
| `backend/encoder/` | Runtime encoder E5 Linux **tùy chọn**, không dùng khi `AI_API_ONLY=true` (xem `backend/encoder/README.md`) |
| `frontend/app/` | Route Next.js; `frontend/src/components`, `frontend/src/lib` là phần lớn logic UI; `frontend/e2e/` Playwright |
| `scripts/` | Công cụ kiểm chứng, benchmark, QA và hook log AI (mục 5) |
| `benchmark/` | CLI benchmark độc lập với ứng dụng (`benchmark/README.md`) |
| `eval/` | Dữ liệu và kết quả đánh giá offline, bằng chứng thủ công |
| `masterone_test/` | CSV demo của Linh (3 file × 7.000 dòng, `pairs.csv` nhãn) |
| `deploy/` | `Caddyfile`, `check_runtime.py` cho production |
| `docs/advanced-matching/` | Bằng chứng thô (JSON, SVG) của các lượt đánh giá |
| `data/` | Dữ liệu chạy cục bộ (upload, artifact, cache); Git bỏ qua |
| `supabase/masterone_schema.sql` | Schema sinh từ model (`scripts/generate_supabase_schema.py`); không phải nguồn sự thật, Alembic mới là nguồn |
| `presentation/` | Tài liệu và video giới thiệu (xem `presentation/README.md`) |
| `artifacts/`, `out/`, `scratch/`, `eval/results/` | Đầu ra cục bộ, Git bỏ qua; không phụ thuộc vào chúng |

## 4. Kiểm thử

```powershell
# Backend: chạy theo file; bộ đầy đủ thu thập rất chậm (hơn 5 phút) và dễ làm kẹt shell
uv run --python .venv python -m pytest backend/tests/test_mdm/test_workflow_contract.py -q
uv run --python .venv python -m ruff check backend/src backend/tests backend/migrations
uv run --python .venv python -m ruff format backend/src backend/tests backend/migrations   # tùy chọn

# Frontend
npm --prefix frontend test            # vitest
npm --prefix frontend run lint        # tsc --noEmit
npm --prefix frontend run build
npm --prefix frontend run test:e2e    # Playwright; cần backend + worker + frontend đang chạy
```

`pytest.ini` đặt `testpaths=backend/tests`; CI chạy `pytest backend/tests/ -v` với `APP_ENV=test`, `ruff`, và `npm test && npm run lint && npm run build`. Test cô lập dùng SQLite và tắt dịch vụ ngoài; không test nào gọi nhà cung cấp AI thật (dùng transport giả). `Makefile` có `make test/lint/format/check`.

Nhóm test nên chạy khi sửa:

| Khi sửa… | Chạy |
|---|---|
| Workflow, trạng thái, idempotency | `test_workflow_contract.py`, `test_workflow_regressions.py`, `test_workflow_publication_fences.py` |
| Phân loại cặp, taxonomy | `test_pair_assessment.py`, `test_review_taxonomy.py`, `test_review_recovery.py` |
| Duyệt hàng loạt, nhóm | `test_workflow_group_approvals.py`, `test_bulk_group_approvals.py`, `test_cluster_queue.py`, `test_safe_clustering.py` |
| Candidate/blocking | `test_candidate_engine.py`, `test_candidate_recall_v2.py`, `test_sparse_tfidf.py` |
| Golden/xuất | `test_workflow_golden.py`, `test_golden_selection_export.py`, `test_export_stream.py` |
| Auth/RBAC/Demo | `test_auth.py`, `test_rbac.py`, `test_product_demo.py` |
| LLM | `backend/tests/test_llm/`, `test_workflow_explanation_stream.py` |
| Migration | `test_migrations.py`, `test_workflow_migrations.py` |

Quy ước khi viết code:

- Mọi lệnh ghi workflow phải đi qua `begin_operation`/`new_operation`, có `request_id`, kiểm tra revision và ghi audit; không ghi trực tiếp từ router.
- Không thêm đường gọi LLM mới ngoài `llm/policy.py` và `llm/gateway.py`; payload qua `allowed_payload` (danh sách khóa cố định).
- Thay đổi hành vi engine phải đi sau cờ cấu hình và được ghim theo run, để phiên cũ không đổi kết quả.
- Không đưa nhãn `entity_id`/`ground_truth` vào bất kỳ đầu vào của scorer, prompt hoặc coordinator.
- Giao diện: toàn bộ chữ hiển thị là tiếng Việt, qua `lib/uiLabels.ts`, `lib/mvpReview.ts`, `lib/userFacingError.ts`; có e2e kiểm tra copy (`vietnamese-copy.spec.ts`).

## 5. Scripts

Chạy từ gốc repo bằng `.venv\Scripts\python.exe -X utf8 scripts\<tên>.py`. Hầu hết cần stack/`.env` phù hợp; đọc đầu file trước khi chạy.

| Nhóm | Script tiêu biểu |
|---|---|
| Đánh giá thuật toán | `evaluate_linh_resolution.py` (bộ Linh, nhãn không vào sản phẩm), `m0_evaluation.py`, `m2b_evaluation.py`, `benchmark_candidate_recall_v2.py`, `benchmark_sparse_tfidf.py`, `benchmark_person_recovery.py` |
| Nghiệm thu đầu-cuối | `qa_full10k.py`, `report_full10k.py`, `qa_full10k_embedding_quality.py`, `run_final_mvp_tc.py`, `run_final_mvp_live_tc.py`, `check_e2e_acceptance.py`, `report_api_only_acceptance.py` |
| Hồi quy engine | `run_merge_baseline.py --suite all --timeout 600` (SQLite cô lập), `merge_shadow_validation.py`, `capture_*_baseline.py` (trừ `capture_mdm_baseline.py` đã bỏ vì phụ thuộc module cũ) |
| QA stack Docker | `qa_run_tests.py`, `qa_live_system.py`, `qa_browser.mjs`, `qa_permissions.py`, `qa_operations.py`, `qa_report.py` (ghi `docs/qa/` nếu chạy) |
| Xác minh theo miền | `verify_pair_*.py`, `verify_cluster_*.py`, `verify_data_overview.py`, `verify_session_workflow_*.py` |
| Mô hình bằng chứng mềm | `train_pair_review_model.py`, `pair_automation_certificate.py` |
| Kích hoạt cấu hình | `activate_api_matching_defaults.py`, `activate_four_ai_defaults.py` |
| Dọn dẹp | `artifact_retention.py` (xem [OPERATIONS](OPERATIONS.md#5-chạy-hằng-ngày)) |
| Log AI cho chương trình | `setup_hooks.ps1`/`setup_hooks.sh`, `log_hook.py`, `log_antigravity.py`, `log_codex_sessions.py`, `log_manual.py`, `submit_log.py` |


## 6. Log việc dùng công cụ AI (yêu cầu của chương trình)

Mỗi thành viên đặt `AI_LOG_API_KEY` (khác `GEMINI_API_KEY` của ứng dụng) trong `.env`, rồi cài hook một lần:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup_hooks.ps1     # macOS/Linux: bash scripts/setup_hooks.sh
```

Claude Code, Cursor, Codex, Copilot, Gemini CLI và Antigravity được ghi tự động (`.ai-log/session.jsonl`, hook trong `.github/hooks`, `.agents/`, `.codex/`, `.cursor/`, `.claude/`, `.gemini/`); không chạy lệnh log thủ công. Chỉ với công cụ web không có hook (ChatGPT, Gemini Web, Claude.ai...) mới dùng `scripts/log_manual.py` (xem `.agents/workflows/log.md`). Quy tắc cho agent: `.agents/rules/ai-log-hook.md`.

## 7. Quy trình đóng góp

Xem [CONTRIBUTING.md](../CONTRIBUTING.md): nhánh từ `main`, commit theo `feat/fix/docs/chore/refactor/test`, chạy ruff + pytest liên quan + lệnh frontend trước khi mở PR, không commit dữ liệu thật hay `.env`. Mọi thay đổi hành vi cần cập nhật tài liệu tương ứng trong `docs/` và README.
