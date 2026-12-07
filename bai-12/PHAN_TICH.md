# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled(orders)` | `orders: list[tuple[str, str]]` | `int`: số đơn đã hủy bị xóa; `orders` được sửa tại chỗ, giữ nguyên thứ tự đơn còn lại | Bẫy 1 (đơn hủy liền nhau): xóa sạch không sót; Bẫy 2 (không có đơn hủy / toàn bộ hủy / rỗng): trả `0` (giữ nguyên) hoặc trả `len(orders)` (`orders` thành `[]`); Bẫy 4: giữ nguyên đối tượng list (`is`) |
| `keep_last(orders, k)` | `orders: list`, `k: int` | `int`: số đơn cũ bị bỏ; `orders` chỉ còn `k` đơn cuối đúng thứ tự | Bẫy 3: `k >= len(orders)` giữ nguyên và trả `0`; `k <= 0` làm `orders` thành `[]` và trả `len(orders)`; Bẫy 4: sửa tại chỗ (`is`) |
| `cleanup_message(orders, k)` | `orders: list[tuple[str, str]]`, `k: int` | `str`: `"Đã xóa <x> đơn hủy, bỏ <y> đơn cũ, còn <z> đơn."` | Bẫy 5 (200.000 đơn): chạy trong dưới 1 giây, không dùng `remove`/`pop`/`insert` |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

Giả sử bản cũ duyệt `for o in orders:` và gọi `orders.remove(o)` trên danh sách mẫu 7 đơn `[GF1(DONE), GF2(CANCELLED), GF3(cancelled), GF4(DONE), GF5(PENDING), GF6(Cancelled), GF7(DONE)]`:
- Ở vị trí `0`: `GF1` (DONE) -> giữ.
- Ở vị trí `1`: gặp `GF2` (CANCELLED) -> gọi `orders.remove(GF2)`. List bị dịch toàn bộ 5 phần tử sau nó sang trái: `GF3` nhảy từ vị trí `2` về vị trí `1`!
- Vòng `for` tự tăng chỉ số nội bộ lên `2`, nhảy thẳng sang `GF4` và **bỏ sót `GF3`** (đơn hủy đứng liền sau `GF2`).
- Ở vị trí `4` (lúc này là `GF6` Cancelled): gọi `orders.remove(GF6)`, dịch 1 phần tử (`GF7`) sang trái.
- **Số tham chiếu phải dịch:** `5 + 1 = 6` tham chiếu (nếu không sót `GF3` thì phải dịch `5 + 4 + 1 = 10` tham chiếu). Với `n` đơn lớn (ví dụ 200.000 đơn), mỗi lần `remove` dịch `O(n)` phần tử nên tổng thời gian là `O(n^2)`.

## 3. Cách dọn một lượt; chạy tay ví dụ

- **Ý tưởng:** Dùng hai chỉ số `read_idx` (duyệt từng đơn từ `0` đến `n - 1`) và `write_idx` (vị trí ghi đơn hợp lệ tiếp theo, khởi tạo `0`).
  - Nếu `orders[read_idx]` **không** bị hủy: gán `orders[write_idx] = orders[read_idx]` và tăng `write_idx += 1`.
  - Nếu bị hủy: bỏ qua (không tăng `write_idx`).
  - Kết thúc vòng lặp: mọi đơn hợp lệ nằm gọn trong `orders[0 : write_idx]`; cắt phần thừa ở đuôi tại chỗ bằng `del orders[write_idx:]`.

| Bước | `read_idx` (đơn đọc) | `write_idx` sau bước | 7 vị trí đầu của `orders` |
|---|---|---|---|
| 1 | `0` (`GF1` DONE) | `1` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 2 | `1` (`GF2` CANCELLED) | `1` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 3 | `2` (`GF3` cancelled) | `1` | `[GF1, GF2, GF3, GF4, GF5, GF6, GF7]` |
| 4 | `3` (`GF4` DONE) | `2` | `[GF1, GF4, GF3, GF4, GF5, GF6, GF7]` |
| 5 | `4` (`GF5` PENDING) | `3` | `[GF1, GF4, GF5, GF4, GF5, GF6, GF7]` |
| 6 | `5` (`GF6` Cancelled) | `3` | `[GF1, GF4, GF5, GF4, GF5, GF6, GF7]` |
| 7 | `6` (`GF7` DONE) | `4` | `[GF1, GF4, GF5, GF7, GF5, GF6, GF7]` |
| Cắt đuôi | `del orders[4:]` | `4` | `[GF1, GF4, GF5, GF7]` (đã xóa `7 - 4 = 3` đơn) |

- **Về đề xuất `orders = [o for o in orders if not is_cancelled(o[1])]`:**
  - **Không đáp ứng yêu cầu sửa tại chỗ.** Phép gán `orders = [...]` chỉ tạo một **list mới** và gắn lại biến cục bộ `orders` bên trong hàm; biến list ban đầu ở bên ngoài không hề thay đổi (`same is orders` vẫn là `True` nhưng `same` vẫn giữ nguyên các đơn hủy cũ). Nếu muốn gán lại tại chỗ phải viết `orders[:] = [...]`, nhưng cách đó vẫn tốn bộ nhớ phụ `O(n)` cho list trung gian.
- **Chi phí lệnh cắt đuôi `del orders[write_idx:]`:**
  - Vì xóa toàn bộ phần cuối (không cần dịch phần tử nào phía sau), thao tác này chỉ giảm độ dài mảng và giải phóng tham chiếu của `r = n - write_idx` phần tử bị xóa, tốn tối đa `O(r) <= O(n)` (và `O(1)` cho việc không phải dịch).
  - Do vòng duyệt trước đó đã là `O(n)`, cộng thêm `O(r)` vẫn giữ nguyên Big-O tổng thể là `O(n)`.

## 4. `keep_last` có ghi đè không

- Trong `keep_last(orders, k)`, khi `0 < k < len(orders)` thì số đơn bị bỏ là `dropped_count = len(orders) - k >= 1`.
- Ta dời `k` đơn cuối lên đầu theo chiều từ trái sang phải: `orders[i] = orders[dropped_count + i]` với `i = 0, 1, ..., k - 1`.
- **Không bao giờ bị ghi đè đơn chưa kịp dời**, vì ở mọi bước `i < dropped_count + i` (vị trí ghi luôn nằm **bên trái** vị trí đọc). Mọi ô tại chỉ số `i` hoặc thuộc nhóm đơn cũ cần bỏ, hoặc đã được đọc và chép đi ở một bước trước đó.

## 5. Bộ dữ liệu thử

| STT | Bẫy phủ | Dữ liệu | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|---|---|
| 1 | Bẫy 1 (đơn hủy liền nhau) | `remove_cancelled(ORDERS)` | Trả `3`, còn `[GF1, GF4, GF5, GF7]` | Trả `3`, còn `[GF1, GF4, GF5, GF7]` |
| 2 | Bẫy 2 (không có đơn hủy) | `remove_cancelled([("A", "DONE")])` | Trả `0`, còn `[("A", "DONE")]` | Trả `0`, còn `[("A", "DONE")]` |
| 3 | Bẫy 2 (toàn bộ hủy) | `remove_cancelled([("A", "CANCELLED"), ("B", "cancelled")])` | Trả `2`, còn `[]` | Trả `2`, còn `[]` |
| 4 | Bẫy 3 (`k` ở biên) | `keep_last([1, 2, 3], 5)` và `keep_last([1, 2], -4)` | Trả `0` (`[1, 2, 3]`) và trả `2` (`[]`) | Trả `0` (`[1, 2, 3]`) và trả `2` (`[]`) |
| 5 | Bẫy 4 (sửa tại chỗ `is`) | `same = o; remove_cancelled(o); keep_last(o, 2)` | `same is o` là `True`, còn `[GF5, GF7]` | `same is o` là `True`, còn `[GF5, GF7]` |
| 6 | Bẫy 5 (200.000 đơn) | `cleanup_message(big, 1000)` | `"Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn."`, `< 1s` | Khớp hoàn toàn (`0.10s` cả 7 test) |

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ (duyệt + `remove`) | `O(n^2)` | `O(1)` |
| `remove_cancelled(orders)` | `O(n)` | `O(1)` |
| `keep_last(orders, k)` | `O(n)` (tối đa `O(k)` để dời + `O(n - k)` để giải phóng đuôi) | `O(1)` |
