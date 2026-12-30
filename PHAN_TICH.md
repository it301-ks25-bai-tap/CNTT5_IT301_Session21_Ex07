# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

- Với bộ 2 `([480], 960)`:
  - Vòng ngoài: `i = 0` (`prices[0] = 480`).
  - Vòng trong hiện tại viết `for j in range(i, len(prices)):` nên `j = 0`.
  - Điều kiện `prices[0] + prices[0] == 960` (`480 + 480 == 960`) đúng, nên `brute` trả về `(0, 0)` (ghép phần tử với chính nó) — sai đặc tả vì phải thỏa `i < j`.
- **Dòng sai:** `for j in range(i, len(prices)):` → phải sửa thành `for j in range(i + 1, len(prices)):`.
- **Vì sao bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai:** Bản đối chiếu là chuẩn để đánh giá mọi hàm mới; nếu chuẩn sai thì nó đánh trượt hàm đúng (như `find_hash`) và có thể chấp nhận hàm sai, làm cả nhóm đưa ra quyết định sai lầm.

## 2. Bộ 5: hai cặp đúng

- Với bộ 5 `([400, 100, 500, 200], 600)`:
  - `brute` trả `(0, 3)` vì `400 + 200 = 600`.
  - `find_hash` trả `(1, 2)` vì khi duyệt đến `j = 2` (`500`), `seen` đã có `100` ở vị trí `1` (`100 + 500 = 600`).
- **Cả hai đều đúng** (đều có `0 <= i < j < 4` và tổng bằng `600`).
- **Dòng sai trong `is_valid`:** `return result == brute(prices, budget)` — so bằng `==` chỉ chấp nhận duy nhất 1 cặp của `brute`, nên loại nhầm đáp án đúng khác của `find_hash`.

## 3. Ba điều kiện của một cặp hợp lệ

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| `0 <= i < j < len(prices)` (chỉ số nằm trong mảng) | `(-1, 2)` hoặc `(0, 10)` trên mảng 4 phần tử |
| `i < j` (hai vị trí khác nhau và đúng thứ tự) | `(0, 0)` (ghép với chính nó) hoặc `(2, 1)` (ngược thứ tự) |
| `prices[i] + prices[j] == budget` (đúng tổng voucher) | `(0, 1)` trên `([400, 100, 500, 200], 600)` vì `400 + 100 = 500 != 600` |

## 4. Trường hợp không có cặp

- Khi không có cặp nào, đáp án đúng duy nhất là `None`. `is_valid` vẫn phải gọi `brute(prices, budget) is None` để biết chắc đầu vào này thực sự vô nghiệm hay có nghiệm.
- Nếu hàm cần kiểm tra trả `(0, 1)` cho list rỗng `([], 500)`, nhánh `if brute(prices, budget) is None: return result is None` sẽ bắt được và trả `False` (vì `(0, 1) is None` là `False`).

## 5. adjacent_only sau khi sửa

- `adjacent_only` qua được bộ 4 (`[150, 320, 480, 250, 600, 410], 730` có cặp kề `(2, 3)` là `480 + 250 = 730`) và bộ 5 (`[400, 100, 500, 200], 600` có cặp kề `(1, 2)` là `100 + 500 = 600`).
- Bộ 6 (`[100, 500, 300, 400], 500`) có cặp đúng không kề nhau `(0, 3)` (`100 + 400 = 500`), nên bắt được lỗi của `adjacent_only`. Nếu bỏ bộ 6 khỏi danh sách thì `adjacent_only` sẽ bị báo là đạt mọi bộ dù thuật toán sai.

## 6. Hai bộ dữ liệu bổ sung

- Bắt hàm trả vị trí ngược `(j, i)`: `([100, 400], 500)` → đáp án hợp lệ duy nhất là `(0, 1)`; trả `(1, 0)` bị loại vì vi phạm `i < j`.
- Bắt hàm ghép một giá với chính nó: `([250, 100], 500)` → vô nghiệm (`None`); trả `(0, 0)` bị loại.

## 7. Chi phí của bộ đối chiếu

- Với `m` bộ, mỗi bộ `n` giá: `brute` chạy `O(n²)`, nên `cross_check` chạy `O(m · n²)`.
- Vì vậy bộ đối chiếu chỉ dùng cho dữ liệu nhỏ (để chạy nhanh, dễ kiểm tra tay và thu nhỏ khi phát hiện lỗi).

## 8. Kết quả cross_check sau khi sửa

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | Không có (`đạt mọi bộ`) |
| `adjacent_only` | Bộ 6 |
| Luôn trả `None` | Bộ 3, 4, 5, 6 |
