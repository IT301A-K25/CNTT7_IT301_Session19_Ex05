# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

Với `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` (độ dài ban đầu `6`):

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | "Q1-07" | `"Q1-07" < "TD-11"` → `lo = mid = 2` | 6 (sau vòng: 4) |
| 2 | 2 | 5 | 3 | "Q3-02" | `"Q3-02" < "TD-11"` → `lo = mid = 3` | 4 (sau vòng: 3) |
| 3 | 3 | 5 | 4 | "TD-05" | `"TD-05" < "TD-11"` → `lo = mid = 4` | 3 (sau vòng: 2) |
| 4 | 4 | 5 | 4 | "TD-05" | `"TD-05" < "TD-11"` → `lo = mid = 4` | 2 (sau vòng: 2) |
| 5 | 4 | 5 | 4 | "TD-05" | `"TD-05" < "TD-11"` → `lo = mid = 4` | 2 (sau vòng: 2) |

## 2. Câu hỏi soát lỗi trả lời "không"

- Câu hỏi soát lỗi trả lời **"không"**: Câu hỏi 3 — *"Đoạn có ngắn đi ít nhất một phần tử sau mỗi vòng không?"*
- Bắt đầu từ **vòng 4**: khi đoạn còn 2 phần tử (`lo = 4`, `hi = 5`), `mid = (4 + 5) // 2 = 4` đúng bằng `lo`. Độ dài đoạn trước và sau vòng đều là `2`.
- Dòng lệnh gây ra: `lo = mid` (dòng 10 trong `gom_tuyen.py`). Vì `routes[mid]` đã được xét và khác `route`, cần gán `lo = mid + 1` để loại bỏ `mid`.

## 3. Lỗi thứ hai (tra AA-00)

Chỉ sửa `lo = mid` thành `lo = mid + 1`, giữ nguyên `hi = mid`, chạy tay `find_route(routes, "AA-00")`:

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | "Q1-07" | `"Q1-07" > "AA-00"` → `hi = mid = 2` | 6 (sau vòng: 3) |
| 2 | 0 | 2 | 1 | "Q1-01" | `"Q1-01" > "AA-00"` → `hi = mid = 1` | 3 (sau vòng: 2) |
| 3 | 0 | 1 | 0 | "BT-02" | `"BT-02" > "AA-00"` → `hi = mid = 0` | 2 (sau vòng: 1) |
| 4 | 0 | 0 | 0 | "BT-02" | `"BT-02" > "AA-00"` → `hi = mid = 0` | 1 (sau vòng: 1) |
| 5 | 0 | 0 | 0 | "BT-02" | `"BT-02" > "AA-00"` → `hi = mid = 0` | 1 (sau vòng: 1) |

- Hàm **không dừng**.
- Dòng lỗi thứ hai: `hi = mid` (dòng 12 trong `gom_tuyen.py`). Khi đoạn chỉ còn 1 phần tử (`lo = hi = mid = 0`), việc gán `hi = mid` giữ nguyên `hi = 0`, khiến `lo <= hi` luôn đúng. Cần sửa thành `hi = mid - 1`.

## 4. Vì sao Q1-07, BT-02, Q1-01 không bị treo

- `Q1-07` (vị trí `2`): ngay vòng 1 (`lo = 0, hi = 5, mid = 2`) đã khớp `routes[2] == "Q1-07"` và `return 2`.
- `BT-02` (vị trí `0`): vòng 1 (`mid = 2`, `hi = 2`), vòng 2 (`mid = 1`, `hi = 1`), vòng 3 (`mid = 0`) khớp `routes[0] == "BT-02"` và `return 0` trước khi rơi vào vòng lặp vô hạn tại `lo = hi = 0`.
- `Q1-01` (vị trí `1`): vòng 1 (`mid = 2`, `hi = 2`), vòng 2 (`mid = 1`) khớp `routes[1] == "Q1-01"` và `return 1`.

Cả ba mã đều được tìm thấy đúng lúc `routes[mid] == route` nên thoát hàm sớm, không chạm tới trạng thái lặp vô hạn (`lo = mid` khi `hi - lo == 1` hoặc `hi = mid` khi `lo == hi`).

## 5. Vì sao hàm sau khi sửa luôn dừng

- Ở đầu mỗi vòng lặp `while lo <= hi`, độ dài đoạn là `L = hi - lo + 1 ≥ 1`.
- Chỉ số giữa `mid = (lo + hi) // 2` luôn thỏa `lo ≤ mid ≤ hi`.
- Nếu `routes[mid] != route`:
  - Trường hợp `routes[mid] < route`: gán `lo' = mid + 1`. Độ dài mới là `hi - (mid + 1) + 1 = hi - mid ≤ hi - lo = L - 1`.
  - Trường hợp `routes[mid] > route`: gán `hi' = mid - 1`. Độ dài mới là `(mid - 1) - lo + 1 = mid - lo ≤ hi - lo = L - 1`.
- Do đó sau mỗi vòng chưa tìm thấy, độ dài đoạn giảm ít nhất `1`. Vì `L` ban đầu hữu hạn (`len(routes)`) và nguyên dương, sau hữu hạn vòng `L` sẽ giảm xuống `≤ 0` (tức `lo > hi`), vòng lặp dừng và trả về `None`.

## 6. Số vòng nhiều nhất với 500 tuyến

- Nhiều nhất **9 vòng** (`floor(log2(500)) + 1 = 8 + 1 = 9`).
- Giải thích: mỗi vòng chưa tìm thấy loại bỏ phần tử ở `mid` và một nửa đoạn còn lại, nên số phần tử còn lại giảm ít nhất một nửa. Vì `2^8 = 256 < 500 < 512 = 2^9`, sau tối đa 9 vòng đoạn tìm kiếm sẽ hết phần tử.

## 7. Độ phức tạp

- **Thời gian:** `O(log n)` (trường hợp xấu nhất và trung bình); `O(1)` (trường hợp tốt nhất khi tìm thấy ngay ở `mid` đầu tiên).
- **Bộ nhớ phụ:** `O(1)` (chỉ dùng các biến `lo`, `hi`, `mid`).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `find_route([], "Q1-01")` | `None` | `None` |
| Một tuyến (nhỏ hơn / lớn hơn): `find_route(["Q1-01"], "AA-00")`, `find_route(["Q1-01"], "ZZ-99")` | `None`, `None` | `None`, `None` |
| Hai tuyến (tìm từng tuyến): `find_route(["Q1-01", "Q1-07"], "Q1-01")`, `find_route(["Q1-01", "Q1-07"], "Q1-07")` | `0`, `1` | `0`, `1` |
| Tuyến đầu: `find_route(routes, "BT-02")` | `0` | `0` |
| Tuyến cuối: `find_route(routes, "TD-11")` | `5` | `5` |
| Mã không có: `find_route(routes, "Q2-04")`, `find_route(routes, "AA-00")` | `None`, `None` | `None`, `None` |
