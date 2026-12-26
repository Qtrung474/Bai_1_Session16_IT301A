# Phân tích và thiết kế: đơn thuốc An Khang

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Số điện thoại (str, 10 chữ số bắt đầu bằng 0), danh sách thuốc dạng `MÃ xSL` cách nhau dấu phẩy (str) | `Đã tạo đơn <DTxxxx>.` | `V` / `Lỗi: Dòng thuốc sai dạng: <phần sai>` / `Lỗi: Thuốc lặp trong đơn: <MÃ>` (không làm nhảy mã đơn) |
| 2 (2 cách tra) | Số điện thoại (str), chọn 1 hoặc 2 (str) | 1: `Các đơn: <mã 1>, <mã 2>, ...`; 2: `Mua nhiều nhất: <MÃ> (<tổng SL>)` | `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0` / `Lỗi: Khách <số> chưa có đơn` / chọn sai in `Lựa chọn không hợp lệ.` |
| 3 | Mã đơn (str, không phân biệt hoa thường) | `Đã hủy đơn của khách <số>.` | `Lỗi: Không có đơn <MÃ>` (hủy lại đơn đã hủy cũng báo lỗi này) |
| Menu chính | Lựa chọn 1-4 (str) | Chạy đúng chức năng; chọn 4 in `Đang lưu <n> đơn. Tạm biệt!` rồi dừng | Nhập sai (chữ, số ngoài 1-4, Enter trống) in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` rồi hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo sổ mẫu gồm 3 đơn (`DT0001`–`DT0003`) bằng `make_book()`, lưu trong 2 dict `book["orders"]` và `book["by_phone"]` cùng bộ đếm `book["next"]`.
2. Chạy vòng lặp `while True`:
   - In menu chính 1–4 và đọc lựa chọn người dùng.
   - Chọn 1: nhập số điện thoại và chuỗi thuốc, gọi `add_order()` để kiểm tra định dạng, phát hiện thuốc lặp bằng `set`, sau đó mới cấp mã `DTxxxx` và ghi vào cả `orders` lẫn `by_phone`. Lỗi thì in `Lỗi: <thông báo>`.
   - Chọn 2: nhập số điện thoại và hiện menu phụ (1 danh sách đơn, 2 thuốc mua nhiều nhất) rồi gọi `orders_of()` hoặc `top_medicine()`.
   - Chọn 3: nhập mã đơn, gọi `cancel_order()` xóa đơn khỏi `orders` và gỡ mã khỏi `by_phone[phone]` (nếu khách hết đơn thì xóa luôn khóa `phone`).
   - Chọn 4: in tổng số đơn đang lưu và lời chào rồi `break` thoát.
   - Nhập ngoài 1–4: báo lựa chọn không hợp lệ và quay lại menu.

## 3. Hai dict sau từng thao tác

| Thao tác | orders | by_phone |
|---|---|---|
| Khởi tạo `make_book()` | `DT0001: (0912345678, PARA x2, VITC x1)`, `DT0002: (0987654321, AMOX x1)`, `DT0003: (0912345678, VITC x3)` | `0912345678: [DT0001, DT0003]`, `0987654321: [DT0002]` |
| Tra khách `0912345678` (danh sách & mua nhiều nhất) | Không đổi | Không đổi |
| Tạo đơn lỗi (`PARA x1, VITC x2, para x3` và `AMOX 2`) | Không đổi (`next` vẫn là 4) | Không đổi |
| Tạo đơn hợp lệ `0987 654 321`, `AMOX x2` | Thêm `DT0004: (0987654321, AMOX x2)` | `0912345678: [DT0001, DT0003]`, `0987654321: [DT0002, DT0004]` |
| Hủy đơn `dt0001` | Bỏ `DT0001` (còn `DT0002`, `DT0003`, `DT0004`) | `0912345678: [DT0003]`, `0987654321: [DT0002, DT0004]` |

## 4. Thời điểm tạo mã đơn; Big-O tra theo khách

Vì sao phải tạo mã đơn sau khi đã kiểm tra xong dữ liệu:
- Nếu tăng `book["next"]` để tạo mã trước rồi mới kiểm tra số điện thoại hoặc dòng thuốc thì khi đơn bị lỗi (`ValueError`), mã đơn đó vẫn bị mất và đơn hợp lệ tiếp theo sẽ bị nhảy số (không liên tục). Kiểm tra xong hết mới cấp mã đảm bảo đơn lỗi không bao giờ làm nhảy mã.

So sánh Big-O tra đơn theo khách (`orders_of`):
- Cách gom theo dict `by_phone`: tra thẳng theo khóa `phone` trong dict mất O(1) trung bình, trả bản sao danh sách đơn của riêng khách đó mất O(k) với k là số đơn của khách đó (rất nhỏ so với tổng n đơn của cả chuỗi).
- Cách cũ duyệt `list` toàn bộ n đơn: mỗi lần tra phải duyệt qua cả n đơn tốn O(n). Với 30.000 đơn và 3.000 lần tra sẽ tốn khoảng 90 triệu lượt duyệt (rất chậm), còn dùng dict `by_phone` chỉ mất chưa tới 1 giây.
