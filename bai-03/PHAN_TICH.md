# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách đơn | Chọn "1" (str) | Từng đơn: <i>. <mã> \| <trạng thái> \| <tiền>, cuối cùng: Tổng: <n> đơn | Danh sách rỗng: Chưa có đơn nào. |
| 2. Nhận đơn | Chọn "2", code (str), amount_text (str) | Đã nhận đơn <MÃ>. (thêm [<MÃ>, "MOI", <tiền>] vào cuối) | Mã sai dạng: Lỗi: Mã đơn phải có dạng PC và 4 chữ số; tiền sai: Lỗi: Số tiền phải là số nguyên dương |
| 3. Hủy đơn | Chọn "3", code (str) | Đã hủy <k> đơn. (đổi mọi đơn <MÃ> đang "MOI" sang "HUY") | Không có đơn <MÃ> đang "MOI": Lỗi: Không có đơn <MÃ> đang chờ |
| 4.1. Bỏ đơn hủy | Chọn "4", thao tác "1" (str) | Đã bỏ <k> đơn hủy. Còn <n> đơn. | Rỗng hoặc không có đơn "HUY": <k> = 0; 200.000 đơn (100.000 hủy): xong trong < 2s |
| 4.2. Gộp đơn trùng | Chọn "4", thao tác "2" (str) | Đã gộp <k> đơn trùng. Còn <n> đơn. | Trùng không liền nhau (A, B, A): <k> = 0; rỗng hoặc 1 đơn: <k> = 0 |
| 4.3. Đảo thứ tự | Chọn "4", thao tác "3" (str) | Đã đảo thứ tự danh sách. | Rỗng hoặc 1 đơn: giữ nguyên, không lỗi; thao tác khác 1-3: Lỗi: Thao tác không hợp lệ |
| 5. Thoát / Menu sai | Chọn chức năng (str) | Chọn "5": Tạm biệt! và thoát vòng lặp | Chọn ngoài 1-5: Lỗi: Chức năng không hợp lệ, lặp lại menu |

## 2. Luồng chương trình
- Khởi tạo orders = make_orders() gồm 9 đơn mẫu.
- Lặp while True: in menu chính qua show_menu(), đọc choice = input(...).strip().
- Dùng try ... except ValueError as err: bao quanh khối rẽ nhánh:
  - "1": gọi show_orders(orders).
  - "2": đọc code, amount_text, gọi add_order(orders, code, amount_text), in xác nhận.
  - "3": đọc code, gọi cancel_order(orders, code), in số đơn đã hủy.
  - "4": gọi clean_menu(orders) đọc thao tác phụ ("1" -> drop_cancelled, "2" -> merge_duplicates, "3" -> reverse_in_place, khác -> raise ValueError("Thao tác không hợp lệ")).
  - "5": in "Tạm biệt!" và break.
  - Khác "1".."5": raise ValueError("Chức năng không hợp lệ").
- Bắt ValueError: in Lỗi: {err} và quay lại đầu vòng lặp, không dừng chương trình.

## 3. Chạy tay compact
Ban đầu: orders gồm 9 đơn ["PC1001", "PC1002"(H), "PC1003", "PC1003", "PC1004"(H), "PC1005", "PC1005", "PC1005", "PC1006"], write_idx = 0, writes = 0 (ký hiệu (H) là trạng thái "HUY", còn lại là "MOI").

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 | 1 | ["PC1001", "PC1002"(H), "PC1003", "PC1003", "PC1004"(H), "PC1005", "PC1005", "PC1005", "PC1006"] | 0 |
| 1 | 1 | ["PC1001", "PC1002"(H), "PC1003", "PC1003", "PC1004"(H), "PC1005", "PC1005", "PC1005", "PC1006"] | 0 |
| 2 | 2 | ["PC1001", "PC1003", "PC1002"(H), "PC1003", "PC1004"(H), "PC1005", "PC1005", "PC1005", "PC1006"] | 2 |
| 3 | 3 | ["PC1001", "PC1003", "PC1003", "PC1002"(H), "PC1004"(H), "PC1005", "PC1005", "PC1005", "PC1006"] | 4 |
| 4 | 3 | ["PC1001", "PC1003", "PC1003", "PC1002"(H), "PC1004"(H), "PC1005", "PC1005", "PC1005", "PC1006"] | 4 |
| 5 | 4 | ["PC1001", "PC1003", "PC1003", "PC1005", "PC1004"(H), "PC1002"(H), "PC1005", "PC1005", "PC1006"] | 6 |
| 6 | 5 | ["PC1001", "PC1003", "PC1003", "PC1005", "PC1005", "PC1002"(H), "PC1004"(H), "PC1005", "PC1006"] | 8 |
| 7 | 6 | ["PC1001", "PC1003", "PC1003", "PC1005", "PC1005", "PC1005", "PC1004"(H), "PC1002"(H), "PC1006"] | 10 |
| 8 | 7 | ["PC1001", "PC1003", "PC1003", "PC1005", "PC1005", "PC1005", "PC1006", "PC1002"(H), "PC1004"(H)] | 12 |

Sau vòng lặp: hàm trả về (7, 12) (7 đơn "MOI" giữ nguyên thứ tự ở đầu, 2 đơn "HUY" dồn về cuối, tổng 12 lần gán).

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | ~ n^2 / 4 (với n = 200.000, 100.000 đơn hủy: ~ 5 * 10^9 lượt dịch trái) | O(n^2) |
| Dồn tại chỗ | 0 phần tử bị dịch; tối đa n lượt gán/hoán đổi (với n = 200.000: <= 200.000 lượt) | O(n) |

Vì sao del orders[k:] ở cuối chỉ chạy một lần là chấp nhận được:
- del orders[k:] cắt bỏ phần đuôi từ chỉ số k đến hết list nên không có phần tử phía sau nào bị dịch chuyển; Python chỉ giảm kích thước list về k và giải phóng tham chiếu thừa ở cuối một lần duy nhất trong O(n - k), giữ nguyên độ phức tạp tổng thể là O(n).