# Phân tích và thiết kế: khung giờ đông chuyến của Be

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem số chuyến từng giờ** | `choice = "1"` (`str`) | `<giờ>h: <số> chuyến` (0h–23h), cuối cùng `Có 24 giờ` | Bẫy 4: chỉ đọc, không sửa `trips`. Kho rỗng: `Có 0 giờ` |
| **2. Khung giờ đông nhất** | `choice = "2"`, số giờ `k` (`str`, nguyên `1`–`24`) | `Đông nhất: <khung>, <tổng> chuyến` (vd `k = 3`: `Đông nhất: 17h-19h, 1410 chuyến`) | Bẫy 1 (`k = 1`, giờ 8 và giờ 18 cùng `510`): chọn `8h-8h, 510 chuyến`. Bẫy 2 (`k = 24`): `0h-23h, 5550 chuyến`. Bẫy 3 (`0`, `25`, chữ): `Lỗi: Số giờ phải là số nguyên từ 1 đến 24` (`busiest` trả `None`, không lỗi chỉ số). Bẫy 5 (`300.000` giờ, `k = 100.000`): xong trong < 2 giây |
| **3. Khung giờ vắng nhất** | `choice = "3"`, số giờ `k` (`str`, nguyên `1`–`24`) | `Vắng nhất: <khung>, <tổng> chuyến` (vd `k = 3`: `Vắng nhất: 2h-4h, 45 chuyến`) | Bẫy 1: bằng nhau chọn khung sớm nhất. Bẫy 2 (`k = 24`): `0h-23h, 5550 chuyến`. Bẫy 3: `Lỗi: Số giờ phải là số nguyên từ 1 đến 24` (`quietest` trả `None`) |
| **4. Trung bình trượt** | `choice = "4"`, số giờ `k` (`str`, nguyên `1`–`24`) | `Trung bình trượt <k> giờ (<m> khung): <các giá trị làm tròn 1 chữ số thập phân, cách nhau 1 dấu cách>` | Bẫy 2 (`k = 1` → `24` khung; `k = 24` → `1` khung `231.2`). Bẫy 3: `Lỗi: Số giờ phải là số nguyên từ 1 đến 24` (`moving_average` trả `[]`) |
| **5. Thoát** | `choice = "5"` (`str`) | `Tạm biệt!` | Chọn menu ngoài `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (không dừng chương trình) |

## 2. Luồng chương trình

```text
Khởi tạo:
    trips = make_trips()
    total_hours = len(trips)

Lặp vô hạn:
    Gọi show_menu()
    Trong khối try:
        Đọc choice = input("Chọn chức năng (1-5): ").strip()
        - Nếu choice == "1": duyệt (hour, count) -> in "<hour>h: <count> chuyến"; in "Có <total_hours> giờ"
        - Nếu choice == "2": k = check_window(..., total_hours); start, total = busiest(trips, k); in "Đông nhất: <span(start, k)>, <total> chuyến"
        - Nếu choice == "3": k = check_window(..., total_hours); start, total = quietest(trips, k); in "Vắng nhất: <span(start, k)>, <total> chuyến"
        - Nếu choice == "4": k = check_window(..., total_hours); averages = moving_average(trips, k); in "Trung bình trượt <k> giờ (<len>) khung: ..."
        - Nếu choice == "5": in "Tạm biệt!" và thoát vòng lặp
        - Khác: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
    Bắt ValueError as error:
        In "Lỗi: " + str(error)
    Bắt (EOFError, KeyboardInterrupt):
        In "Tạm biệt!" và thoát vòng lặp
```

## 3. Các bước, lưu đồ của window_sums; chạy tay k = 3

**Các bước của `window_sums(trips, k)`:**

- **B1**: Lấy `total_hours = len(trips)`. Nếu `k <= 0` hoặc `k > total_hours` thì trả về `[]`.
- **B2**: Tính tổng khung đầu tiên: `current_sum = sum(trips[:k])`, khởi tạo `sums = [current_sum]`.
- **B3**: Duyệt chỉ số bên phải `right_index` từ `k` đến `total_hours - 1`.
- **B4**: Trượt cửa sổ sang phải 1 giờ: `current_sum += trips[right_index] - trips[right_index - k]` (thêm giờ mới bên phải, bỏ giờ cũ bên trái).
- **B5**: Thêm `current_sum` vào `sums`, quay lại B3.
- **B6**: Trả về `sums` (gồm `total_hours - k + 1` phần tử).

**Lưu đồ:**

```mermaid
flowchart TD
    A(["Bắt đầu: trips, k"]) --> B{"B1: k <= 0 hoặc k > len(trips)?"}
    B -- "Có" --> C(["Trả về []"])
    B -- "Không" --> D["B2: current_sum = sum(trips[:k])<br/>sums = [current_sum]<br/>right_index = k"]
    D --> E{"B3: right_index < total_hours?"}
    E -- "Không" --> H(["B6: Trả về sums"])
    E -- "Có" --> F["B4: current_sum += trips[right_index] - trips[right_index - k]"]
    F --> G["B5: sums.append(current_sum)<br/>right_index += 1"]
    G --> E
```

**Bảng chạy tay với `k = 3` (5 khung đầu):**

Dữ liệu đầu ngày: `trips[:7] = [40, 25, 15, 10, 20, 60, 180]`.

| Khung | Giờ thêm vào | Giờ bỏ ra | Tổng |
|---|---|---|---|
| `0h-2h` | `0h (40), 1h (25), 2h (15)` | — | `40 + 25 + 15 = 80` |
| `1h-3h` | `3h (10)` | `0h (40)` | `80 + 10 - 40 = 50` |
| `2h-4h` | `4h (20)` | `1h (25)` | `50 + 20 - 25 = 45` |
| `3h-5h` | `5h (60)` | `2h (15)` | `45 + 60 - 15 = 90` |
| `4h-6h` | `6h (180)` | `3h (10)` | `90 + 180 - 10 = 260` |

## 4. Số khung; dấu so sánh trong busiest

- **Số khung khi có `n` giờ và khung `k` giờ:**
  Chỉ số bắt đầu `s` thỏa `0 <= s` và `s + k - 1 <= n - 1` $\iff$ `0 <= s <= n - k`, nên có đúng:
  $$m = n - k + 1 \text{ khung}$$
  Khi `k > n`, ta có `n - k < 0` nên không tồn tại `s` hợp lệ (không thể chọn `k` giờ liên tiếp từ ít hơn `k` giờ) → không có khung nào (`m = 0`, trả `[]` hoặc `None`).

- **Dấu so sánh trong `busiest`:** dùng **`>`** (không dùng `>=`) để giữ khung **sớm nhất** khi bằng nhau.
  - Ví dụ `k = 1`, giờ `8` và giờ `18` cùng có `510` chuyến:
    - Tại giờ `8`: `510 > 420` (đúng) → `best_start = 8`, `best_sum = 510`.
    - Tại giờ `18`:
      - Với **`>`**: `510 > 510` (sai) → giữ nguyên **`8h-8h, 510 chuyến`** (**đúng**).
      - Với **`>=`**: `510 >= 510` (đúng) → ghi đè thành `18h-18h, 510 chuyến` (**sai**).

## 5. Số phép cộng và Big-O

Với `n = 300.000`, `k = 100.000`, số khung là $m = n - k + 1 = 200.001$.

| Cách làm | Số phép cộng (trường hợp `n = 300.000, k = 100.000`) | Big-O thời gian | Big-O bộ nhớ phụ |
|---|---|---|---|
| **Bản cũ (cộng lại từng khung)** | `200.001 × 99.999 = 19.999.899.999` phép cộng *(hoặc `200.001 × 100.000 = 20.000.100.000` nếu cộng từ `0`)* — xấp xỉ **20 tỷ** | $O(n \cdot k)$ *(xấu nhất $O(n^2)$ khi $k \approx n/2$)* | $O(n - k + 1)$ |
| **Bản mới (cửa sổ trượt)** | Khung đầu: `99.999` phép cộng *(hoặc `100.000` từ `0`)*. `200.000` khung sau: mỗi khung `1` phép cộng + `1` phép trừ → **`299.999` phép cộng + `200.000` phép trừ** (~`5 × 10^5` phép toán) | $O(n)$ | $O(n - k + 1)$ *(tức $O(n)$)* |

Bản mới tái sử dụng tổng của khung liền trước nên nhanh hơn khoảng **40.000 lần** ở kích thước `n = 300.000, k = 100.000`.
