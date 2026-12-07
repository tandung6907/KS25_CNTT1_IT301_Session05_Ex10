# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trường hợp rỗng / đầy / sai |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity`: số nguyên dương | Đối tượng hàng chờ có đúng `capacity` ô | `capacity` không phải số nguyên dương: `ValueError("Sức chứa phải là số nguyên dương")` |
| `enqueue(code)` | `code`: mã đơn cần thêm | `True` nếu thêm được | Hàng đầy: `False`, không đổi hàng |
| `dequeue()` | Không có | Mã đơn đầu hàng và xóa đơn đó | Hàng rỗng: `None` |
| `peek()` | Không có | Mã đơn đầu hàng, không xóa | Hàng rỗng: `None` |
| `size()` | Không có | Số đơn hiện có (`int`) | Rỗng: `0` |
| `is_full()` | Không có | Hàng đầy hay chưa (`bool`) | Rỗng: `False` |
| `to_list()` | Không có | Danh sách đơn theo thứ tự đầu đến cuối | Rỗng: `[]` |

## 2. Thông tin lưu thêm; vùng lưu trữ qua bẫy 2

Lưu `_head` (vị trí đơn đầu hàng) và `_size` (số đơn). Ô cuối hàng được tính từ hai giá trị này; `_data` luôn giữ nguyên số ô.

| Bước | `_data` | `_head` | `_size` | Thứ tự hàng |
|---|---|---:|---:|---|
| Ban đầu, hàng 3 chỗ đầy A, B, C | `[A, B, C]` | 0 | 3 | A, B, C |
| Lấy A | `[None, B, C]` | 1 | 2 | B, C |
| Lấy B | `[None, None, C]` | 2 | 1 | C |
| Thêm D (quay về ô 0) | `[D, None, C]` | 2 | 2 | C, D |
| Thêm E (quay về ô 1) | `[D, E, C]` | 2 | 3 | C, D, E |

## 3. Công thức ô ghi và ô đầu hàng

- Ô ghi đơn mới: `(_head + _size) % capacity`.
- Sau khi lấy đơn, đầu hàng mới: `(_head + 1) % capacity`.
- Phép `% capacity` đưa chỉ số về `0` khi vượt qua ô cuối. Vì vậy thêm/lấy chỉ cập nhật một ô và chỉ số, không dịch các phần tử.

## 4. So với list và `pop(0)`

Trong kịch bản chạy thử, sau 40 lượt đầu hàng đạt 41 đơn; mỗi lượt còn lại lấy một đơn khỏi hàng 41 đơn. Với list và `pop(0)`, mỗi lần lấy phải dịch 40 tham chiếu: `199,960 × 40 = 7,998,400` tham chiếu. Hàng đợi vòng không dịch tham chiếu nào khi lấy đơn (O(1)).

Nếu cần tự mở rộng, tạo vùng mới rồi chép theo thứ tự logic: `new_data[i] = old_data[(_head + i) % old_capacity]` với `i` từ `0` đến `_size - 1`. Sau đó đặt `_head = 0`; như vậy đầu hàng không cần nằm ở ô 0 trong vùng cũ.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|
| Chỗ 2: thêm A, B, C | `[True, True, False]`; hàng `[A, B]` | Khớp; `test_day_va_rong` đạt |
| Chỗ 2: lấy khi có A, B rồi lấy thêm lần nữa | `A`, `B`, `None`; cuối hàng rỗng | Khớp; `test_day_va_rong` đạt |
| Chỗ 3: thêm A, B, C; lấy 2; thêm D, E | Hàng `[C, D, E]`, đầy | Khớp; `test_vong_quanh` đạt |
| Chỗ 1: lần lượt thêm/lấy `0` đến `4`, thử thêm khi đầy | Mỗi mã được lấy đúng lượt; thêm phụ trả `False` | Khớp; `test_mot_cho` đạt |
| Chỗ 3: thêm A rồi lấy hết | Mọi ô `_data` đều là `None` | Khớp; `test_khong_giu_tham_chieu_thua` đạt |
| 200.000 lượt thêm/lấy, chỗ 50 | Còn 40 đơn `199960`–`199999`; đầu hàng `199960`; hoàn tất dưới 1 giây | Khớp; `test_200000_thao_tac` đạt |

## 6. Độ phức tạp

Gọi `n` là số đơn trong hàng (`n <= capacity`).

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Khởi tạo | O(capacity) | O(capacity) cho vùng `_data` |
| `enqueue` | O(1) | O(1) |
| `dequeue` | O(1) | O(1) |
| `peek` | O(1) | O(1) |
| `size` | O(1) | O(1) |
| `is_full` | O(1) | O(1) |
| `to_list` | O(n) | O(n) cho danh sách kết quả |
