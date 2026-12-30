# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Khởi tạo: `total = sum(counts[:3]) = 165`, `result = [165]`.

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---|---|---|---|
| 3 | 120 | 285 | 245 |
| 4 | 90 | 375 | 280 |
| 5 | 60 | 435 | 270 |
| 6 | 30 | 465 | 180 |
| 7 | 85 | 550 | 175 |

## 2. Lỗi làm tổng chỉ tăng

- Dòng `total += counts[i]` thiếu `- counts[i - k]`, trái với bước B3 của giải thuật cửa sổ trượt (cộng giờ mới và trừ giờ vừa ra khỏi cửa sổ).
- Ở vòng `i = 3`, phần tử đáng lẽ phải được trừ là `counts[0] = 40`.

## 3. Vì sao k = 8 vẫn đúng

- Khi `k = len(counts) = 8`, `range(k, len(counts))` rỗng nên vòng lặp không chạy, hàm chỉ trả về `[sum(counts[:8])]`.
- Bài học kiểm thử: test duy nhất ở biên `k = n` không kích hoạt phần thân vòng lặp trượt, dễ che giấu lỗi thiếu trừ biên trái.

## 4. k lớn hơn số giờ

- Với `k = 9` trên dãy dài `8`, `counts[:9]` vẫn lấy toàn bộ 8 phần tử (`total = 550`), `range(9, 8)` rỗng nên trả `[550]` -> `moving_average` chia `9` ra `61.1`.
- Theo đặc tả phải trả `[]` để `average_line` in `(không đủ dữ liệu)`.
- Trả `[]` hợp lý hơn báo lỗi vì không có cửa sổ nào đủ độ dài `k` là trạng thái dữ liệu bình thường của biểu đồ, không phải lỗi đầu vào sai.

## 5. k = 0

- `ZeroDivisionError` phát sinh ở `moving_average` tại biểu thức `total / k` (sau khi `window_sums([40, ...], 0)` vô tình trả về `[0]` do `counts[:0]` là `[]`).
- Nên raise `ValueError("k phải lớn hơn 0")` ngay đầu `window_sums` để chặn đầu vào sai sớm và giữ bất biến cho mọi hàm gọi nó.

## 6. Chạy tay sau khi sửa (k = 3)

- Sáu tổng cửa sổ: `[165, 245, 280, 270, 180, 175]`.
- Trung bình cao nhất: `93.3` (`280 / 3`), ở ba giờ liên tiếp `[70, 120, 90]` (chỉ số 2, 3, 4).

## 7. Số phép tính và độ phức tạp

- Tính lại từ đầu (`sum(counts[i:i + k])` mỗi cửa sổ): khoảng $(n - k + 1) \times (k - 1) \approx 150.001 \times 49.999 \approx 7{,}5 \times 10^9$ phép cộng; thời gian $O(n \cdot k)$, bộ nhớ phụ $O(1)$.
- Cửa sổ trượt: $k - 1$ phép cộng ban đầu + $n - k$ lần cập nhật (`+1`, `-1`) $\approx 2 \times 10^5$ phép cộng/trừ; thời gian $O(n)$, bộ nhớ phụ $O(n - k + 1)$ cho list kết quả (hoặc $O(1)$ nếu duyệt luồng).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `k = 1` trên dãy 8 giờ | `TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0` | `TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0` |
| `k = n` (`k = 8`) | `TB 8 giờ: 68.8` | `TB 8 giờ: 68.8` |
| `k = n + 1` (`k = 9`) | `TB 9 giờ: (không đủ dữ liệu)` | `TB 9 giờ: (không đủ dữ liệu)` |
| Dãy rỗng `[]`, `k = 1` | `window_sums` -> `[]`, `TB 1 giờ: (không đủ dữ liệu)` | `window_sums` -> `[]`, `TB 1 giờ: (không đủ dữ liệu)` |
| `k = 0` | `Lỗi: k phải lớn hơn 0` | `Lỗi: k phải lớn hơn 0` |
