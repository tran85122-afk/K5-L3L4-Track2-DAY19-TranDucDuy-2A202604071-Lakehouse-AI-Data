# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Trần Đức Duy
- MSSV: 2A202604071
- Lớp: K5-L3L4-Track2
- Repo bài nộp: K5-L3L4-Track2-DAY19-TranDucDuy-2A202604071-Lakehouse-AI-Data
- Commit được nộp: `3894bb1`
- Môi trường thực tế: Python `3.12.10`, Windows (`win32`), `pytest==8.4.2`, `numpy==2.5.5`

## 2. Tóm tắt cách làm

- **Tiến độ:** Hoàn thiện toàn bộ 5 checkpoint Core (CP1–CP5) và Stretch S1 (`v2 → v3`) trong [template.py](../../lab/src/template.py); kiểm tra khóa đạt `FROZEN OK: 17/17`.
- **Cách tiếp cận:** Ghim `snapshot_id` cùng cấu hình model/dimension/prompt/index vào `run_manifest.json` để Time Travel không rollback; ghi atomic qua Catalog thay vì direct path; xóa dữ liệu thu hồi qua đủ 3 bước (xóa logic → `expire_snapshots` → `remove_orphan_files`); cập nhật vector tăng dần theo khóa `(chunk_hash, model_id, dimension)` và lọc file bằng phân vùng `bucket` + `truncate`.
- **Giới hạn mô phỏng:** Engine lưu JSON/JSONL cục bộ mô phỏng khái niệm Iceberg (không tạo Parquet/Puffin nhị phân chuẩn cho DuckDB/Spark); embedder là hash test double xác định, không phải model Qwen tạo embedding ngữ nghĩa.

## 3. Kết quả và bằng chứng

- **Mã nguồn:** [lab/src/template.py](../../lab/src/template.py)
- **Bằng chứng chạy thật:** [pytest-core.txt](../../lab/results/pytest-core.txt) (`8 passed`), [pytest-stretch.txt](../../lab/results/pytest-stretch.txt) (`2 passed`), [pytest-edge.txt](../../lab/results/pytest-edge.txt) (`20 passed`), [run_manifest.json](../../lab/results/run_manifest.json).

### M1 — Time Travel và Run Manifest

- **Kiểm tra & bằng chứng:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` → 2/2 test M1 đạt ([pytest-core.txt](../../lab/results/pytest-core.txt)); manifest tại [run_manifest.json](../../lab/results/run_manifest.json).
- **Kết quả & giải thích:** Nạp v1 (`snap_v1 = 1001`) rồi cập nhật v2 (`snap_v2 = 1002`), đọc ngược `snapshot_id` từ `run_manifest.json` thu được `CHUNK-COD-01A` bản `1.5%` (đủ 8 `chunk_hash`), còn `latest` là `2.0%`, `current_snapshot_id` vẫn giữ ở `1002` (`read_did_not_rollback = True`). Time Travel chỉ đọc lại manifest list bất biến của snapshot cũ nên không làm rollback bảng.

### M2 — Direct Path và Catalog

- **Kiểm tra & bằng chứng:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` → 1/1 test M2 đạt ([pytest-core.txt](../../lab/results/pytest-core.txt)).
- **Kết quả & giải thích:** `DirectPathTableReader` đọc được `8` dòng và ném `PermissionError` khi thử ghi (`direct_write_blocked = True`), trong khi `LocalIcebergCatalog` ghi thành công dòng thứ `9` và tăng snapshot. Direct path chỉ đọc file `metadata.json` tĩnh nên phải read-only để tránh ghi đè; Catalog kiểm soát phiên bản bằng CAS và đổi con trỏ nguyên tử qua `os.replace`.

### M3 — Delete-But-Still-There

- **Kiểm tra & bằng chứng:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` → 2/2 test M3 đạt ([pytest-core.txt](../../lab/results/pytest-core.txt)).
- **Kết quả & giải thích:** Sau `logical_delete(["CHUNK-RECALL-01"])`: `latest` không còn chunk nhưng snapshot cũ vẫn đọc được và `recall_file` vẫn còn trên đĩa. Sau `expire_snapshots(keep_last=1)`: đọc snapshot cũ báo `KeyError`, nhưng file vật lý vẫn tồn tại. Sau `remove_orphan_files()`: file thu hồi mới bị xóa khỏi đĩa (`exists() == False`). Cần đủ cả 2 bước bảo trì vì xóa logic chỉ ẩn khỏi snapshot mới nhất để giữ tính bất biến cho Time Travel.

### M4 — Hash-Keyed Incremental Re-Embed

- **Kiểm tra & bằng chứng:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` → 2/2 test M4 đạt ([pytest-core.txt](../../lab/results/pytest-core.txt)).
- **Kết quả & giải thích:** Số lần gọi embedder qua 3 lượt lần lượt là `8` (v1 @ 64d) → `2` (v2 @ 64d, chỉ 2 chunk đổi nội dung) → `8` (cutover @ 128d), tạo tổng `18` hàng vector có song song cả `64d` và `128d`. Khóa `(chunk_hash, model_id, dimension)` giúp tránh nhúng lại các chunk không đổi và giữ vector cũ để chuyển đổi chiều MRL không downtime.

### M5 — Partition Pruning

- **Kiểm tra & bằng chứng:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` → 1/1 test M5 đạt ([pytest-core.txt](../../lab/results/pytest-core.txt)).
- **Kết quả & giải thích:** Chia 8 chunk thành `4` file theo 4 `depot_id`; khi lọc `region_prefix="HN"` và `depot_id="HN-CG"`, `explain_pruning` bỏ qua `3` file (`files_pruned = 3 >= 2`), chỉ quét `1` file (`files_scanned = 1`) và trả đúng `["CHUNK-COD-01A", "CHUNK-COD-01B"]`. Tóm tắt `bucket(4, depot_id)` và `truncate(2, region)` trong manifest giúp loại bỏ file không khớp trước khi đọc dữ liệu.

### Stretch S1: v2 → v3 (tùy chọn, +5)

- **Kiểm tra & bằng chứng:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "stretch"` → 2/2 test đạt ([pytest-stretch.txt](../../lab/results/pytest-stretch.txt)).
- **Kết quả & giải thích:** Nâng bảng từ `format-version = 2` lên `3` (`upgrade_to_v3()`) rồi xóa logic `CHUNK-SLA-04B`; Time Travel vẫn đọc được snapshot v2 (`8` dòng) và v3 (`7` dòng), mọi dòng đều có `_row_id` và sinh sidecar `puffin/dv-*.json` mô phỏng Puffin Deletion Vector. Phần thưởng `+5` được ghi riêng ngoài 100 điểm core.

## 4. Quyết định kỹ thuật

- **Quyết định:** Trong M4 (`reembed_incremental`), giữ lại toàn bộ `existing_embeddings` (append-only) và định danh bằng khóa tổ hợp `(chunk_hash, model_id, dimension)` thay vì ghi đè theo `chunk_id`.
- **Đầu vào / Đầu ra:** Nhận danh sách `chunks` và bảng `existing_embeddings` hiện có; trả về danh sách hợp nhất giữ nguyên các bản ghi cũ và chỉ bổ sung vector mới cho các khóa chưa tồn tại (18 dòng chứa cả 64d và 128d).
- **Đánh đổi:** Tốn thêm dung lượng lưu trữ tạm thời khi tồn tại song song 2 phiên bản chiều vector, đổi lại giảm 75% lượt gọi embedder khi cập nhật nhẹ (`2/8` ở v2) và cho phép cutover/rollback không downtime.
- **Phân biệt Production vs Engine mô phỏng:**

| Khía cạnh | Engine mô phỏng (Lab 19) | Production (Iceberg + DuckDB/Spark) |
|---|---|---|
| Lưu trữ & Catalog | JSON/JSONL cục bộ, lock file + `os.replace` | Parquet + Avro manifest + REST Catalog |
| Embedder | `DeterministicMrlEmbedder` bằng hash | Model embedding thật (VD: Qwen3-Embedding) |
| Bucket & Deletion Vector | MD5 4 byte & JSON sidecar `puffin/dv-*.json` | Murmur3 chuẩn Iceberg & file Puffin nhị phân |

## 5. Khó khăn và cách xử lý

- **Lỗi thực tế & tái hiện:** Khi chạy `python lab/tools/test_lab.py lab/tests/autograder -k m1 -v` sau khi viết bước 1–5 của `run_time_travel_proof`, test fail `1/2` với `AssertionError: M1 must return the path of the generated run_manifest.json` (`Path("")` trở thành `WindowsPath('.')` nên `is_file()` là `False`) do quên thay khối `return` mặc định của starter.
- **Sửa đổi & kiểm tra lại:** Bổ sung trích xuất `historical_cod_text`, `latest_cod_text`, `current_snap = table.current_snapshot_id` và trả đủ 8 khóa thực tế; chạy lại đạt `2/2 PASSED` cho M1, tổng cộng đạt `8` core, `2` stretch, `20` edge+frozen và `FROZEN OK: 17/17`.

## 6. Tự đánh giá và sử dụng AI

### Tự đánh giá theo [RUBRIC.md](../../docs/RUBRIC.md)

| Tiêu chí | Điểm tối đa | Tự đánh giá | Ghi chú |
|---|---:|---:|---|
| CP1 / M1 — Time Travel & Run Manifest *(Bắt buộc)* | 25 | 25 | Đủ 2/2 test + `run_manifest.json` |
| CP2 / M2 — Direct Path & Catalog | 10 | 10 | Đủ 1/1 test |
| CP3 / M3 — Delete-But-Still-There *(Bắt buộc)* | 25 | 25 | Đủ 2/2 test |
| CP4 / M4 — Hash-Keyed Incremental Re-Embed *(Bắt buộc)* | 25 | 25 | Đủ 2/2 test |
| CP5 / M5 — Partition Pruning | 15 | 15 | Đủ 1/1 test (`files_pruned=3`) |
| **Tổng điểm chính** | **100** | **100** | Đạt điều kiện `≥ 75` và đủ M1, M3, M4 |
| Stretch S1 — v2 → v3 *(tách riêng)* | +5 | +5 | Đủ 2/2 test stretch |

- **Phần chưa đạt / lưu ý:** không có test nào fail ở phần tự kiểm; điểm cuối cùng phụ thuộc vào kiểm tra code và vấn đáp với TA.

### Khai báo sử dụng AI

- **Công cụ AI:** Antigravity
- **Mục đích sử dụng:** giải thích khái niệm & kiến trúc engine, gợi ý code cho TODO 1–7, chẩn đoán lỗi fail M1.
- **Cách tự kiểm chứng:** tự viết code theo hướng dẫn vào lab/src/template.py, tự chạy check_frozen.py, template.py và toàn bộ pytest lưu log thật vào lab/results/, tự kiểm tra run_manifest.json và tự viết lại giải thích bằng lời của mình.

## 7. Tài liệu tham khảo

- Tài liệu trong repo đề bài: `README.md`, `docs/student_guide.md`, `docs/exercises.md`, `docs/CHECKPOINTS.md`, `docs/RUBRIC.md`, `docs/RULES.md`, [iceberg_duckdb_reference.sql](../../docs/references/duckdb/iceberg_duckdb_reference.sql).
- Slide buổi học: `Day 19 Lakehouse and AI Data Management.pdf`.
- Không sử dụng nguồn code bên ngoài repo đề bài.
