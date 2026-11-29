# Bộ puzzle trong `Source/data/puzzles/`

Thư mục này chứa **19 tệp JSON** được `GameEngine.load_from_file`, Web GUI (`Load`), `tools/validate_puzzles.py` và `experiments/benchmark.py` đọc trực tiếp. Không đặt `manifest.json` hay tệp JSON phụ trợ ở đây vì GUI liệt kê mọi tệp `.json` trong thư mục.

## Danh sách 19 puzzle hiện có

### 1. Bộ màn mẫu & kiểm tra biên (4 màn)
- `sample_3x3.json`: Màn $3\times 3$ giải hoàn toàn không đoán mò (phủ đủ 6 mẫu manh mối cơ bản và 4 loại vùng).
- `sample_4x4.json`: Màn $4\times 4$ giải hoàn toàn không đoán mò.
- `ambiguous_3x3.json`: Màn $3\times 3$ mơ hồ (`MULTIPLE_SOLUTIONS`) để kiểm tra trạng thái dừng `UNKNOWN`.
- `inconsistent_3x3.json`: Màn $3\times 3$ mâu thuẫn (`NO_SOLUTION`) để kiểm tra trạng thái `INCONSISTENT`.

### 2. Bộ màn thực nghiệm đa độ khó & manh mối mở rộng (15 màn)
- **Lưới $3\times 3$ (7 màn):** `3x3_01_easy.json`, `3x3_02_easy.json`, `3x3_03_easy.json`, `3x3_04_easy.json`, `3x3_05_easy.json`, `3x3_06_medium.json` (`PARITY`, `COMPARE`, `BOUNDARY`, `INTERSECTION`), `3x3_07_medium.json` (`PARITY`).
- **Lưới $4\times 4$ (5 màn):** `4x4_01_easy.json`, `4x4_02_medium.json`, `4x4_03_medium.json`, `4x4_04_medium.json`, `4x4_05_medium.json` (`PARITY`, `COMPARE`, `BOUNDARY`, `INTERSECTION`).
- **Lưới $5\times 5$ — Stress test (3 màn):** `5x5_01_easy.json`, `5x5_02_medium.json` (`PARITY`, `COMPARE`, `BOUNDARY`, `INTERSECTION`), `5x5_03_hard.json` (`PARITY`, mức phân nhánh cao).

## Tự kiểm tra khi thêm puzzle mới
Chạy công cụ kiểm tra toàn diện (schema, ngữ nghĩa, CNF, uniqueness và khả năng giải không đoán mò):

```bash
python Source/tools/validate_puzzles.py
# Hoặc kiểm tra riêng 1 file mới tạo:
python Source/tools/validate_puzzles.py Source/data/puzzles/<ten_file>.json
```
