# Báo cáo cá nhân — Lab 19

Đổi tên thành MSSV_HoTen.md. Thay hướng dẫn bằng phần trình bày của bạn; không dùng AI viết thay báo cáo hoặc tạo kết quả.

## 1. Thông tin

- Họ và tên: Phạm Hoàng Đức Minh
- MSSV: 2A202604114
- Lớp:
- Repo bài nộp: https://github.com/PH31M/K5-L3L4-Track2-DAY19-PhamHoangDucMinh-2A202604114-Lakehouse-AI-Data
- Commit được nộp:
- Python, hệ điều hành và phiên bản dependency thực tế:

## 2. Tóm tắt cách làm

- M1 — Time Travel: Dựng lại đầu vào của câu trả lời cũ sai chính sách COD bằng manifest ghim snapshot. Đọc được phí cũ 1,5% trong khi bảng hiện tại giữ mức 2,0%.
- M2 — Catalog: Kiểm tra quyền ghi. Direct path chỉ cho đọc, còn catalog thực hiện commit và cập nhật snapshot.
- M3 — Xóa dữ liệu: Theo dõi chunk thu hồi qua ba bước xóa logic, hết hạn snapshot và dọn file vật lý.
- M4 — Re-embed: Tái sử dụng vector đã có, chỉ tính vector cho khóa (chunk_hash, model_id, dimension) mới và giữ đồng thời vector 64d và 128d.
- M5 — Partition Pruning: Dùng metadata phân vùng để bỏ qua các file chắc chắn không khớp bộ lọc trước khi đọc dữ liệu.

Tiến độ. Đã hoàn thành CP1–CP5, với 8/8 test core đạt.
Giới hạn. Engine mô phỏng Iceberg bằng các file JSON/JSONL. Embedder sinh vector xác định từ hash để kiểm thử luồng xử lý. Qwen chỉ xuất hiện dưới dạng mã model trong cấu hình.

## 3. Kết quả và bằng chứng

Core M1–M5 đạt 8/8 test. Các hàm dưới đây nằm trong ../../lab/src/template.py. Log dùng chung là ../../lab/results/pytest-core.txt, được tạo từ lần chạy lại toàn bộ core. Mở code · Mở log

### M1 — Time Travel và Run Manifest

- Làm gì · build_run_manifest ghim snapshot v1 và cấu hình lượt chạy. run_time_travel_proof cập nhật bảng lên v2 rồi đọc lại manifest từ đĩa để dựng lại đầu vào của câu trả lời COD cũ.
- Lệnh kiểm tra · python lab/tools/test_lab.py lab/tests/autograder -k m1 -q. Log ở ../../lab/results/pytest-core.txt.
- Kết quả thật · 2/2 test đạt. Snapshot 1001 đọc ra 1.5%, latest 1002 đọc ra 2.0%. Sau time travel, current_snapshot=1002.
- Vì sao đúng · Đọc từ đĩa chứng minh một lượt khác có thể dùng manifest đã lưu để tìm lại snapshot, miễn snapshot ấy còn được giữ. read_rows(snapshot_id=...) chọn phiên bản để đọc và giữ nguyên con trỏ hiện hành của catalog.

### M2 — Direct Path và Catalog

- Làm gì · run_direct_vs_catalog_drill đọc trực tiếp từ đường dẫn metadata, thử ghi qua direct reader, rồi thêm một chunk qua catalog.
- Lệnh kiểm tra · python lab/tools/test_lab.py lab/tests/autograder -k m2 -q. Log ở ../../lab/results/pytest-core.txt.
- Kết quả thật · 1/1 test đạt. Direct path đọc 8 dòng và báo PermissionError khi ghi. Ghi qua catalog tạo snapshot mới với 9 dòng.
- Vì sao đúng · Ghi thẳng vào metadata có thể bỏ qua kiểm tra phiên bản và làm mất cập nhật của writer khác. Catalog so phiên bản mà writer đã đọc với phiên bản hiện hành, từ chối commit dựa trên phiên bản cũ và cập nhật con trỏ một cách nguyên tử khi phiên bản khớp.

### M3 — Xóa logic, expire và cleanup

- Làm gì · run_delete_but_still_there_drill ghi CHUNK-RECALL-01 vào file riêng rồi theo dõi chunk, snapshot cũ và file qua ba bước.
- Lệnh kiểm tra · python lab/tools/test_lab.py lab/tests/autograder -k m3 -q. Log ở ../../lab/results/pytest-core.txt.
- Kết quả thật · 2/2 test đạt. Sau delete, latest mất chunk nhưng snapshot cũ vẫn đọc được và file vẫn còn. Sau expire, đọc snapshot cũ báo KeyError và file vẫn còn. Cleanup xóa đúng 1 file part-….jsonl.
- Vì sao đúng · Xóa logic thay đổi dữ liệu nhìn thấy từ latest, trong khi snapshot cũ vẫn tham chiếu file. Expire gỡ tham chiếu lịch sử. Cleanup mới xóa file khi hết snapshot sống tham chiếu tới nó. Với yêu cầu gỡ dữ liệu trong phạm vi warehouse của lab, cần đủ ba bước.

### M4 — Incremental Re-Embed

- Làm gì · reembed_incremental giữ vector cũ và chỉ tính thêm khi gặp khóa mới (chunk_hash, model_id, dimension). run_hash_keyed_reembed_drill chạy ba lượt v1/64d, v2/64d và v2/128d.
- Lệnh kiểm tra · python lab/tools/test_lab.py lab/tests/autograder -k m4 -q. Log ở ../../lab/results/pytest-core.txt.
- Kết quả thật · 2/2 test đạt. Số lần gọi embedder là 8 → 2 → 8, tổng 18 hàng và có cả vector 64d lẫn 128d.
- Vì sao đúng · chunk_hash nhận diện nội dung, model_id nhận diện model, còn dimension xác định kích thước vector. Nếu chỉ dùng chunk_id, hai chunk COD đã sửa vẫn giữ ID cũ và có thể bị gán lại vector của nội dung cũ. Khóa đó cũng bỏ sót thay đổi model hoặc dimension.

### M5 — Partition Pruning

- Làm gì · run_partition_pruning_drill ghi bốn nhóm bưu cục vào bốn file rồi lọc region_prefix="HN" và depot_id="HN-CG".
- Lệnh kiểm tra · python lab/tools/test_lab.py lab/tests/autograder -k m5 -q. Log ở ../../lab/results/pytest-core.txt.
- Kết quả thật · 1/1 test đạt. Có 4 file, đọc 1 file, bỏ qua 3 file và trả đúng CHUNK-COD-01A, CHUNK-COD-01B.
- Vì sao đúng · Manifest lưu bucket và tiền tố vùng của từng file. Engine bỏ qua file khi một trong hai giá trị chắc chắn không khớp, rồi lọc chính xác từng dòng trong file còn lại để xử lý khả năng trùng bucket. Lab tính bucket bằng MD5, còn Iceberg quy định Murmur3 x86 32-bit với seed 0, nên cùng một giá trị có thể rơi vào bucket khác nhau. Đặc tả Apache Iceberg

### S1 — Stretch

Bỏ qua S1.

## 4. Quyết định kỹ thuật

### Quyết định kỹ thuật M4 — Giữ vector cũ khi chuyển từ 64d sang 128d

- Đầu vào và đầu ra. reembed_incremental nhận danh sách chunk, các hàng vector đã có, embedder, model_id và dimension. Hàm dùng seen_keys để kiểm tra khóa (chunk_hash, model_id, dimension) rồi trả về toàn bộ hàng cũ cùng các vector mới tính. Code M4
- Đánh đổi. Bài lab giữ 18 hàng so với 8 hàng nếu chỉ giữ bộ 128d mới nhất. Việc giữ cả hai bộ cho phép tiếp tục phục vụ truy vấn bằng 64d trong khi chuẩn bị 128d, rồi quay về 64d nếu cần.
- Trong production. Dùng model embedding thật và lưu hai bộ vector vào các index hoặc collection tương ứng trong vector store. Chuyển truy vấn sang 128d sau khi bộ mới đã sẵn sàng, rồi dọn vector 64d khi hết thời gian giữ để rollback.

### Lựa chọn khác — M5 ghi mỗi bưu cục vào một file

Ghi riêng giúp manifest mô tả phạm vi của từng file. Khi lọc HN-CG, engine đọc 1 file và bỏ qua 3 file. Nếu gộp cả bốn bưu cục vào một file, file đó vẫn chứa các dòng HN-CG, nên engine phải mở và đọc file để lọc

## 5. Khó khăn và cách xử lý

### 1. Lỗi cài dependency trước khi kiểm tra M1

Lệnh cài requirements vào .venv báo ERROR: No matching distribution found for pytest==8.4.2. Mình chạy lại lệnh cài với PyPI được chỉ định rõ và quyền truy cập mạng. Lần đó cài thành công pytest==8.4.2 và numpy==2.0.2.

.venv/bin/python -m pip --disable-pip-version-check install --no-cache-dir --retries 0 --timeout 10 --index-url https://pypi.org/simple -r lab/config/requirements.txt
.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -k m1

Kết quả chạy lại M1 là 2 passed, 8 deselected.

Đối chiếu từng CP với docs/RUBRIC.md, nêu phần chưa đạt. Ghi công cụ AI, mục đích sử dụng và việc bạn đã tự kiểm chứng.

### 6.1. Đối chiếu với rubric

| Tiêu chí | Điểm tối đa | Tự đánh giá | Bằng chứng | Ghi chú |
|---|---:|---:|---|---|
| CP1 / M1 — Time Travel và Run Manifest | 25 | 25 | `pytest-core.txt`, `lab/results/run_manifest.json` | snap_v1 = 1001 đọc ra 1.5%, latest đọc
 ra 2.0%; `current_snapshot` vẫn là 1002 sau khi đọc |
| CP2 / M2 — Direct Path và Catalog | 10 | 10 | `pytest-core.txt` | Direct path đọc 8 dòng, ghi bị chặn; ghi qua catalog lên 9 dòng, snapshot ti
ến lên |
| CP3 / M3 — Delete-But-Still-There | 25 | 25 | `pytest-core.txt` | Đủ 3 bước: delete → expire (file vẫn còn) → remove_orphan_files (xóa 1 file)
 |
| CP4 / M4 — Hash-Keyed Incremental Re-Embed | 25 | 25 | `pytest-core.txt` | Gọi embed 8 / 2 / 8 lần, tổng 18 hàng, có cả 64d và 128d |
| CP5 / M5 — Partition Pruning | 15 | 15 | `pytest-core.txt` | 4 file, chỉ đọc 1, bỏ qua 3; trả về CHUNK-COD-01A, CHUNK-COD-01B |
| **Tổng điểm chính** | **100** | **100** | | Tự đánh giá theo test, điểm chính thức do TA chấm sau khi đối chiếu code và vấn đáp |
| S1 — Stretch v2→v3 (bonus) | +5 | 0 | — | **Chưa làm.** `run_v2_to_v3_upgrade_drill` vẫn là starter, 2 test stretch không đạt |

- Điều kiện đạt bài (≥ 75/100 và M1, M3, M4 đạt đủ): **đã đáp ứng** theo kết quả tự kiểm.
- `python lab/tools/check_frozen.py` báo `FROZEN OK: 17/17`. Em không sửa engine, raw-data, test hay manifest FROZEN.
- Kết quả tự kiểm: autograder core **8 passed, 2 deselected**; test biên và FROZEN **20 passed** (`lab/results/pytest-core.txt`, `lab/results/py
test-edge.txt`).
- Phần chưa đạt: S1 không làm nên không tính điểm cộng.

### 6.2. Sử dụng AI

| Công cụ | Mục đích | Cách em tự kiểm chứng |
|---|---|---|
| Claude Code (Claude Opus 5.5) | Kiểm tra repo đã đủ sản phẩm nộp theo `docs/SUBMISSION.md` chưa; chạy FROZEN check và các bộ test; gợi ý khung
 các mục báo cáo; soạn nháp mục 6 và 7 | Tự chạy lại `check_frozen.py`, autograder core, test biên và đọc log; đối chiếu số liệu trong báo cáo v
ới output thật của các hàm M1–M5 |
| [Bổ sung: công cụ AI dùng khi viết code, nếu có] | [Bổ sung: ví dụ hỏi khái niệm snapshot/expire, gợi ý code hàm nào] | [Bổ sung: ví dụ chạy `
-k m1`… sau mỗi lần sửa, đọc `lakehouse_engine.py`] |

AI không được dùng để tạo hoặc sửa log kiểm thử. Toàn bộ log trong `lab/results/` sinh ra từ lệnh chạy thật. Các mục 2–5 của báo cáo do em tự vi
ết.

## 7. Tài liệu tham khảo

Liệt kê nguồn và phần tham khảo, hoặc ghi không dùng nguồn ngoài.
**Tài liệu trong repo đề bài**

- `docs/student_guide.md`: các bước từng milestone và lệnh lưu log.
- `docs/CHECKPOINTS.md`, `docs/RUBRIC.md`, `docs/SUBMISSION.md`, `docs/RULES.md`: tiêu chí hoàn thành, chấm điểm và quy định nộp bài.
- `docs/references/README.md`: phạm vi mô phỏng của engine (JSON/JSONL, sidecar JSON thay cho Puffin, bucket bằng MD5, embedder bằng hash).
- `lab/src/lakehouse_engine.py`: API `LocalIcebergCatalog`, `DirectPathTableReader`, `DeterministicMrlEmbedder`, `compute_chunk_hash` mà bài làm
 gọi tới.

**Nguồn ngoài**

- Apache Iceberg Table Spec: https://iceberg.apache.org/spec/ (snapshot, time travel, format v2/v3, partition transform `bucket`/`truncate`).
- Apache Iceberg Puffin Spec: https://iceberg.apache.org/puffin-spec/ (deletion vector, để phân biệt với sidecar JSON mô phỏng trong lab).
- [Bổ sung nếu có: tài liệu về `expire_snapshots` / `remove_orphan_files`, Matryoshka embedding (MRL), v.v.]
