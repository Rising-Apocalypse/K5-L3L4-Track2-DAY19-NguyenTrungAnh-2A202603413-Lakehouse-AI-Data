# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Trung Anh
- MSSV: 2A202603413
- Lớp: K5 · L3/L4 · Track2
- Repo: [Bài làm Lab 19](https://github.com/Rising-Apocalypse/K5-L3L4-Track2-DAY19-NguyenTrungAnh-2A202603413-Lakehouse-AI-Data)
- Commit nộp: commit mới nhất trên nhánh `main` của repo trên.
- Môi trường chạy: macOS ARM64, Python 3.12.16, NumPy 2.0.2, pytest 8.4.2.

## 2. Cách làm

Hoàn thiện 7 TODO trong [template.py](../../lab/src/template.py), gồm M1–M5 và S1. Dùng snapshot để đọc phiên bản cũ, manifest để ghi cấu hình lần chạy, catalog để ghi bảng, và hash nội dung để tránh embed lại chunk không đổi. Giữ nguyên engine, dữ liệu và test.

## 3. Kết quả và bằng chứng

Các số liệu dưới đây lấy từ lần chạy thật trong [drill-results.json](../../lab/results/drill-results.json).

| Phần | Kết quả |
|---|---|
| M1 | Snapshot 1001 chứa COD 1,5%; snapshot 1002 chứa 2%. Đọc bản cũ xong, current vẫn là 1002. [Run manifest](../../lab/results/run_manifest.json) ghim snapshot, model, dimension, prompt và index. |
| M2 | Direct path đọc 8 dòng và chặn ghi. Qua catalog ghi được dòng thứ 9, snapshot tăng. |
| M3 | Sau xóa logic, chunk thu hồi mất ở latest nhưng còn ở snapshot cũ và trên đĩa. Sau expire không đọc được snapshot cũ; sau cleanup file mới bị xóa. |
| M4 | Embed lần đầu 8 chunk; cập nhật chỉ embed lại 2 chunk đổi; chuyển sang 128 chiều embed thêm 8 chunk. Tổng 18 bản ghi vector, giữ cả 64 và 128 chiều. |
| M5 | Có 4 file, chỉ đọc 1 và bỏ qua 3. Trả đúng `CHUNK-COD-01A` và `CHUNK-COD-01B`. |
| S1 | Nâng định dạng v2 lên v3. Snapshot cũ có 8 dòng, bản mới sau xóa có 7 dòng; có row ID và sidecar JSON mô phỏng deletion vector. |

Các lệnh kiểm tra từ root:

```bash
.venv/bin/python lab/tools/check_frozen.py
.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
.venv/bin/python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q
.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m stretch
```

Kết quả: FROZEN **17/17**; [core](../../lab/results/pytest-core.txt) **8 passed**; [edge/FROZEN](../../lab/results/pytest-edge.txt) **20 passed**; [stretch](../../lab/results/pytest-stretch.txt) **2 passed**.

## 4. Quyết định kỹ thuật và giới hạn

Dùng khóa `(chunk_hash, model_id, dimension)` để kiểm tra vector đã có. Khi một chunk đổi, toàn bộ chunk đó được embed lại; các chunk không đổi dùng vector cũ. Giữ các bản ghi cũ để có thể đối chiếu và chuyển cấu hình.

Engine dùng JSON/JSONL để mô phỏng Iceberg, không tạo bảng Iceberg chuẩn. Embedder tạo vector từ hash, không chạy model Qwen thật. Manifest ghi lại đầu vào và cấu hình, chưa đủ để bảo đảm mọi thành phần AI thực tế đều tái lập hoàn toàn.

## 5. Khó khăn và xử lý

Python mặc định là 3.15, nên tạo môi trường riêng bằng Python 3.12 để dùng dependency của đề. Lần tải dependency đầu bị lỗi DNS trong sandbox; đã tải lại khi được cấp quyền và chạy test thành công.

## 6. Tự đánh giá và sử dụng AI

Bằng chứng hiện có đáp ứng các tiêu chí chức năng M1–M5 và S1; điểm chính thức do TA đánh giá. Đã commit và push lên GitHub.

Đã dùng Codex để triển khai code, chạy kiểm thử, giải thích khái niệm và soạn báo cáo này theo yêu cầu. Log được tạo từ chương trình chạy thật. Học viên cần tự chạy lại, kiểm tra và xác nhận nội dung trước khi nộp; báo cáo này không khẳng định học viên đã tự viết code hoặc tự chạy các lệnh.

## 7. Tài liệu tham khảo

[Student Guide](../../docs/student_guide.md), [bài tập](../../docs/exercises.md), [rubric](../../docs/RUBRIC.md) và [quy định](../../docs/RULES.md) trong repo. Không dùng nguồn ngoài.
