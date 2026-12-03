# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Phạm Hồng Khánh Huy
- MSSV: 2A202603588
- Lớp: K5 - L3/L4 - Track2
- Repo bài nộp: `https://github.com/khanhhuy1714-hue/K5-L3L4-Track2-DAY19-PhamHongKhanhHuy-2A202603588-Lakehouse-AI-Data`
- Commit được nộp: *(cập nhật hash commit sau khi chạy `git commit`, base trước khi làm bài là `928a42e`)*
- Python, hệ điều hành và phiên bản dependency thực tế:
  - Hệ điều hành: Windows (`Microsoft Windows NT 10.0.26300.0`)
  - Python: `3.12.10`
  - `numpy`: `2.0.2`
  - `pytest`: `8.4.2`

## 2. Tóm tắt cách làm

Bài lab hoàn thiện 7 hàm TODO trong [`lab/src/template.py`](../../lab/src/template.py) trên dữ liệu tổng hợp LogiX-VN:

1. **Ghim run manifest và time travel (M1):** `build_run_manifest` tạo hợp đồng tái lập JSON gồm `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`. `run_time_travel_proof` nạp `logix_corpus_v1.json` (tính `chunk_hash` bằng `compute_chunk_hash`) để tạo `snap_v1`, ghi `run_manifest.json`, sau đó cập nhật `logix_corpus_v2_update.json` qua `replace_rows_by_key` tạo `snap_v2`. Khi đọc lại `run_manifest.json` và gọi `table.read_rows(snapshot_id=...)`, hệ thống dựng lại đúng nội dung v1 mà `current_snapshot_id` vẫn giữ nguyên ở `snap_v2`.
2. **Phân tách đọc trực tiếp và ghi qua Catalog (M2):** `DirectPathTableReader` chỉ đọc metadata để truy xuất dữ liệu và ném `PermissionError` khi ghi; `LocalIcebergCatalog` kiểm soát phiên bản metadata và commit nguyên tử (atomic CAS) để tiến lên snapshot mới.
3. **Xóa logic, hết hạn snapshot và dọn file mồ côi (M3):** `logical_delete` chỉ ẩn dòng khỏi snapshot mới nhưng giữ nguyên snapshot cũ và file vật lý; `expire_snapshots(keep_last=1)` loại bỏ snapshot cũ khỏi metadata; `remove_orphan_files()` mới xóa vật lý file không còn được snapshot sống nào tham chiếu.
4. **Tính lại vector gia tăng theo content hash (M4):** `reembed_incremental` dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` để bỏ qua các chunk đã có vector và giữ lại toàn bộ hàng cũ khi chuyển đổi chiều MRL từ 64d sang 128d.
5. **Partition pruning (M5):** Phân nhóm dữ liệu theo `depot_id` với `partition_spec={"depot_buckets": 4, "region_truncate": 2}` để `explain_pruning` bỏ qua các file không khớp ở tầng manifest.
6. **Nâng cấp v2 → v3 (Stretch S1):** `upgrade_to_v3()` bật `_row_id` và ghi sidecar JSON mô phỏng Puffin deletion vector (`puffin/dv-*.json`) khi xóa logic.

**Giới hạn mô phỏng:**
- Engine sử dụng cấu trúc JSON/JSONL cục bộ và cơ chế khóa file + `os.replace` để mô phỏng Iceberg v2/v3, không tạo bảng Iceberg chuẩn hay file Puffin nhị phân cho DuckDB/Spark mở trực tiếp.
- `DeterministicMrlEmbedder` tạo vector xác định từ hash token để kiểm đếm số lần gọi API/model, không phải model embedding ngữ nghĩa thực tế (như Qwen).

## 3. Kết quả và bằng chứng

- Code bài làm: [`lab/src/template.py`](../../lab/src/template.py)
- Manifest M1: [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json)
- Log kiểm thử core: [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt) (`8 passed, 2 deselected in 1.03s`)
- Log kiểm thử biên & FROZEN: [`lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt) (`20 passed in 3.75s`)
- Log kiểm thử stretch: [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (`2 passed, 8 deselected in 0.45s`)

### M1 — Time Travel và Run Manifest

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2 test M1 passed).
- **Kết quả quan sát được:** `run_manifest.json` ghim `snapshot_id: 1001`, `model_id: "Qwen3-Embedding-0.6B-LocalZeroKey"`, `dimension: 64`, `prompt_version: "ops-assistant-v2.3"`, `index_version: "cosine-mrl64-v1"`. Khi đọc `CHUNK-COD-01A` ở `snap_v1` thu được mức phí `1.5%`, ở latest (`snap_v2`) thu được `2.0%`, và `read_did_not_rollback=True` (con trỏ `current_snapshot_id` vẫn là `snap_v2`).
- **Bằng chứng:** [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json), [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt).

### M2 — Direct Path và Catalog

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (test M2 passed).
- **Kết quả quan sát được:** `DirectPathTableReader` đọc được 8 dòng và chặn thao tác ghi (`direct_write_blocked=True` với `PermissionError`). Khi thao tác qua `LocalIcebergCatalog`, lệnh `append_rows` ghi thành công chunk thứ 9 (`catalog_count_after_write=9`) và tăng snapshot (`catalog_snapshot_advanced=True`).
- **Bằng chứng:** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt).

### M3 — Delete-But-Still-There

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2 test M3 passed).
- **Kết quả quan sát được:**
  - Sau `logical_delete(["CHUNK-RECALL-01"])`: `present_in_latest=False`, nhưng `present_in_prior_snapshot=True` và file vật lý vẫn còn trên đĩa (`physical_file_exists_after_delete=True`).
  - Sau `expire_snapshots(keep_last=1)`: đọc `snap_before_delete` ném `KeyError` (`prior_snapshot_readable_after_expire=False`), nhưng file vật lý vẫn chưa bị xóa (`physical_file_exists_after_expire_before_orphan=True`).
  - Sau `remove_orphan_files()`: file thu hồi bị xóa khỏi đĩa (`physical_file_exists_after_orphan_cleanup=False`).
- **Bằng chứng:** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt).

### M4 — Hash-Keyed Incremental Re-Embed

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2 test M4 passed).
- **Kết quả quan sát được:** Số lần gọi `embedder.embed` lần lượt là `8` (lần đầu v1 ở 64d), `2` (cập nhật v2 ở 64d — chỉ nhúng 2 chunk thay đổi hash) và `8` (chuyển sang 128d). Tổng cộng có `18` hàng vector (`8 + 2 + 8`) và đồng thời tồn tại cả chiều `64` và `128` (`has_both_dim64_and_dim128=True`).
- **Bằng chứng:** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt).

### M5 — Partition Pruning

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (test M5 passed).
- **Kết quả quan sát được:** Bảng có 4 file theo 4 bưu cục (`total_files=4`). Khi lọc `region_prefix="HN"`, `depot_id="HN-CG"`, engine bỏ qua `3` file (`files_pruned=3`, `files_scanned=1`) và trả về đúng `["CHUNK-COD-01A", "CHUNK-COD-01B"]`.
- **Bằng chứng:** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt).

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -q -m stretch` (2 test stretch passed).
- **Kết quả quan sát được:** Sau `upgrade_to_v3()` (`format_version_after_upgrade=3`) và `logical_delete(["CHUNK-SLA-04B"])`, engine tạo sidecar JSON trong `puffin/dv-*.json` (`puffin_dv_created=True`). Time travel đọc snapshot v2 trả về `8` dòng, snapshot v3 trả về `7` dòng có trường `_row_id` (`row_ids_present=True`).
- **Bằng chứng:** [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt).

## 4. Quyết định kỹ thuật

- **Giữ nguyên các hàng vector cũ khi nâng cấp dimension trong `reembed_incremental`:**
  - *Đầu vào/đầu ra:* Nhận `chunks`, `existing_embeddings`, `embedder`, `model_id`, `dimension`; trả về danh sách hợp nhất `list(existing_embeddings)` cộng thêm các bản ghi mới cho khóa `(chunk_hash, model_id, dimension)` chưa tồn tại.
  - *Đánh đổi:* Tăng dung lượng lưu trữ vector (18 hàng thay vì 8 hàng sau cutover) nhưng đảm bảo zero-downtime cutover: index 64d cũ và 128d mới có thể phục vụ song song hoặc rollback nhanh mà không phải tính lại từ đầu.
- **So sánh mô phỏng với production:** Trong production (Apache Iceberg / Puffin / DuckDB), manifest là file Avro, deletion vector lưu dạng Roaring Bitmap nhị phân trong Puffin, và catalog dùng REST/HMS/Nessie giao dịch đa máy; trong lab, các thành phần được đơn giản hóa thành JSON/JSONL và file lock cục bộ để quan sát trực tiếp cấu trúc metadata.

## 5. Khó khăn và cách xử lý

- **Môi trường chưa có sẵn `numpy` và `pytest`, sandbox mặc định chặn mạng:** Khi chạy `pip install` lần đầu trong sandbox bị lỗi `NewConnectionError`. Đã tạo `.venv` riêng và cài đặt gói từ `lab/config/requirements.txt` với quyền mạng bên ngoài sandbox, sau đó chạy lại `check_frozen.py` và toàn bộ bộ test để xác nhận hoạt động ổn định.
- **Đảm bảo không làm hỏng file khóa `FROZEN.sha256`:** Luôn kiểm tra bằng `python lab/tools/check_frozen.py` trước và sau khi chỉnh sửa `lab/src/template.py`, giữ nguyên `lakehouse_engine.py`, `raw-data` và các file test.

## 6. Tự đánh giá và sử dụng AI

- **Đối chiếu [`docs/RUBRIC.md`](../../docs/RUBRIC.md):**
  - CP1 / M1 (25/25): Đạt đủ tiêu chí và điều kiện bắt buộc.
  - CP2 / M2 (10/10): Đạt đủ tiêu chí.
  - CP3 / M3 (25/25): Đạt đủ tiêu chí và điều kiện bắt buộc.
  - CP4 / M4 (25/25): Đạt đủ tiêu chí và điều kiện bắt buộc.
  - CP5 / M5 (15/15): Đạt đủ tiêu chí.
  - Tổng điểm core tự đánh giá: **100/100** (Stretch S1: **+5/5**).
  - Test biên & FROZEN: `20/20 passed`, `FROZEN OK: 17/17 protected files match`.
- **Sử dụng AI:** Có sử dụng trợ lý AI để hỗ trợ hoàn thiện mã nguồn các hàm TODO trong `lab/src/template.py` và tổng hợp cấu trúc báo cáo. Toàn bộ kết quả đã được tự kiểm chứng bằng cách chạy trực tiếp `check_frozen.py`, smoke test `template.py` và các bộ test `pytest` thật trên máy cục bộ.

## 7. Tài liệu tham khảo

- Tài liệu hướng dẫn và quy định của Lab 19 trong thư mục `docs/` (`student_guide.md`, `exercises.md`, `CHECKPOINTS.md`, `RUBRIC.md`, `RULES.md`, `SUBMISSION.md`).
- Mã nguồn engine mô phỏng [`lab/src/lakehouse_engine.py`](../../lab/src/lakehouse_engine.py).
