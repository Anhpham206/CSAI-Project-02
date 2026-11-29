# Hướng dẫn cài đặt và chạy mã nguồn (`Source/`)

Thư mục này chứa toàn bộ mã nguồn của đồ án **Griductive Solver** — trò chơi suy luận logic dạng lưới kết hợp mã hóa CNF tự động, bộ giải SAT DPLL tự cài đặt và giao diện Web HTML cục bộ.

---

## 1. Yêu cầu hệ thống & Cài đặt môi trường

- **Python 3.10 trở lên** (Windows có thể dùng `py` hoặc `python`).
- **Không phụ thuộc thư viện bên ngoài cho chương trình chính:** Game Engine, Web GUI (`http.server.ThreadingHTTPServer` + `gui/index.html` tự chứa, chạy offline), chế độ CLI, `CNFEncoder`, `DPLLSolver`, `DeductiveAgent`, `validate_puzzles.py` và `benchmark.py` đều chạy hoàn toàn bằng thư viện chuẩn Python.
- Tạo môi trường ảo (khuyến nghị) và cài các thư viện tùy chọn (phục vụ vẽ biểu đồ/kiểm thử) từ `requirements.txt`:

```bash
# Tạo & kích hoạt virtual environment (từ thư mục gốc repo hoặc từ Source/)
python -m venv .venv

# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1

# Linux / macOS
source .venv/bin/activate

# Cài đặt phụ thuộc tùy chọn
pip install -r Source/requirements.txt
# (hoặc `pip install -r requirements.txt` nếu đang đứng bên trong thư mục Source/)
```

---

## 2. Chạy giao diện đồ họa (Web GUI)

Có thể khởi chạy từ **thư mục gốc repo** hoặc từ **bên trong thư mục `Source/`**:

```bash
# Từ thư mục gốc repo (CSAI-Project-02/)
python Source/main.py
# Windows: py Source/main.py

# Hoặc từ bên trong thư mục Source/
cd Source
python main.py
# Windows: py main.py
```

Chương trình sẽ tự động kết nối pipeline **`CNFEncoder + DPLLSolver + DeductiveAgent`**, khởi động máy chủ Web cục bộ tại `http://127.0.0.1:8000` (nếu cổng `8000` đang bận sẽ tự chọn cổng trống khác và in URL ra terminal) và mở trình duyệt mặc định. Nhấn `Ctrl+C` trong terminal để dừng máy chủ.

### Các tùy chọn dòng lệnh cho Web GUI
```bash
# Nạp sẵn một màn chơi cụ thể (3x3, 4x4 hoặc 5x5)
python Source/main.py --puzzle Source/data/puzzles/5x5_02_medium.json
# hoặc từ bên trong Source/:
python main.py --puzzle data/puzzles/sample_4x4.json

# Đổi cổng lắng nghe hoặc không tự động mở trình duyệt
python Source/main.py --host 127.0.0.1 --port 8080 --no-browser
```

> Mặc định khi không truyền `--puzzle`, ứng dụng sẽ nạp `Source/data/puzzles/sample_3x3.json`.

### Các chức năng trên Web GUI
- **Load**: mở hộp thoại chọn bất kỳ màn nào trong **19 bộ puzzle** có sẵn tại `Source/data/puzzles/` ($3\times 3$, $4\times 4$, $5\times 5$, màn mơ hồ và màn mâu thuẫn) hoặc tải tệp `.json` cục bộ từ máy tính.
- **Restart**: đưa bàn cờ về đúng tập thẻ mở ban đầu (`initial_revealed`), xóa vùng tô sáng và nhật ký suy diễn.
- **Hint**: gọi `POST /api/hint` (`agent.hint(public_state)`) dùng DPLL tìm 1 ô đang bị ép buộc chắc chắn (tô sáng vàng ô đích + các manh mối kích hoạt `active_clue_ids`) mà tuyệt đối không đọc đáp án ẩn.
- **Auto Solve / Stop**: tự động gọi `POST /api/step` mỗi ~400 ms để lật dần từng thẻ và cập nhật **Deduction Trace** theo thời gian thực cho đến khi đạt `SOLVED`, `UNKNOWN`, `INCONSISTENT` hoặc nhấn **Stop**.
- **Chơi thủ công (Luật Không Đoán Mò)**: chọn ô úp rồi nhấn **Call CRIMINAL (`C`)** hoặc **Call INNOCENT (`I`)**; banner phân biệt rõ `ACCEPTED`, `NOT_PROVABLE`, `CONTRADICTED` và `INCONSISTENT`.
- **Tô sáng vùng manh mối**: nhấp vào bất kỳ thẻ đã mở nào (`GET /api/highlight?coord=...`) để tô sáng xanh dương toàn bộ các ô thuộc phạm vi manh mối (kể cả vùng mở rộng `BOUNDARY`, `INTERSECTION`, `COMPARE`, `PARITY`...); nhấn lại hoặc bấm **Clear Highlight** (`Esc`) để tắt.

---

## 3. Chạy chế độ dòng lệnh (CLI)

Chạy vòng lặp suy luận không đoán mò và in chi tiết **Deduction Trace** ra terminal:

```bash
# Từ thư mục gốc repo:
python Source/main.py --cli --puzzle Source/data/puzzles/sample_3x3.json
python Source/main.py --cli --puzzle Source/data/puzzles/sample_4x4.json
python Source/main.py --cli --puzzle Source/data/puzzles/5x5_02_medium.json
python Source/main.py --cli --puzzle Source/data/puzzles/ambiguous_3x3.json
python Source/main.py --cli --puzzle Source/data/puzzles/inconsistent_3x3.json

# Hoặc từ bên trong thư mục Source/:
python main.py --cli --puzzle data/puzzles/sample_3x3.json
```

---

## 4. Kiểm chứng toàn bộ bộ puzzle (Validation Pipeline)

Kiểm tra tự động toàn bộ **19 màn chơi** trong `Source/data/puzzles/` qua 5 bước (schema JSON, `SemanticEvaluator`, `CNFEncoder`, `check_uniqueness` và giải không đoán mò bằng `DeductiveAgent + DPLLSolver`):

```bash
# Kiểm tra tất cả puzzle trong Source/data/puzzles/
python Source/tools/validate_puzzles.py

# Kiểm tra chế độ nghiêm ngặt (coi cảnh báo là lỗi) hoặc kiểm tra riêng 1 tệp
python Source/tools/validate_puzzles.py --strict
python Source/tools/validate_puzzles.py Source/data/puzzles/5x5_02_medium.json
```

---

## 5. Chạy thực nghiệm đánh giá hiệu năng (Benchmark)

Chạy đo đạc tự động đầy đủ 6 nhóm chỉ số (biến chính/phụ, mệnh đề CNF, số lần gọi SAT, decisions/propagations/backtracks, số bước suy diễn, thời gian thực thi) và xuất kết quả ra `Source/data/csv/benchmark_results.csv`:

```bash
# Chạy mặc định trên toàn bộ Source/data/puzzles/ (timeout 60s/màn, chế độ mã hóa auto)
python Source/experiments/benchmark.py

# Tùy chọn chế độ mã hóa (auto | direct | counter), giới hạn thời gian và file xuất
python Source/experiments/benchmark.py --mode auto --timeout 60 --output Source/data/csv/benchmark_results.csv
```
