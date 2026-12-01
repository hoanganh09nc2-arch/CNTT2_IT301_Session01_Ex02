# Phân tích lỗi: đếm số bước trong báo cáo doanh thu

## 1. Các dòng lệnh của total_revenue và số lần chạy

| Dòng lệnh | Số lần chạy với n đơn |
|---|---|
| `total = 0` | 1 |
| `total += order["amount"]` (trong vòng lặp) | n |
| `return total, steps` | 1 |

Tổng số bước: f(n) = 1 + n + 1 = **n + 2**.

Dòng mà biến steps hiện đang đếm: mã hiện tại chỉ có một lệnh `steps += 1` đặt sau vòng lặp, nên `steps` chỉ đếm được **một lần duy nhất**, tương ứng với dòng `return`. Dòng khởi tạo `total = 0` và n lần `total += ...` trong vòng lặp không được đếm.

## 2. Vị trí đúng của steps += 1

Lệnh `steps += 1` đặt ngoài vòng lặp chỉ chạy **đúng 1 lần**, dù n là 10 hay 1.000, vì thế kết quả luôn là 1.

Cách đặt đúng: mỗi dòng lệnh phải có `steps += 1` đi cùng, nằm cùng mức thụt lề với dòng nó đếm.
- `steps = 1` ngay từ đầu để tính dòng `total = 0`.
- `steps += 1` **bên trong** vòng lặp, ngay sau `total += order["amount"]`, để đếm n lần.
- `steps += 1` trước `return` để đếm dòng `return`.

## 3. Số bước của count_big_orders: f(n, k) = n + k + 2

- Dòng `count = 0`: 1 bước.
- Dòng `if` chạy ở mọi lượt: **n** lần.
- Dòng `count += 1` chỉ chạy khi điều kiện đúng: **k** lần (k là số đơn lớn).
- Dòng `return`: 1 bước.

f(n, k) = 1 + n + k + 1 = **n + k + 2**, với 0 ≤ k ≤ n.

Lỗi của mã cũ: thiếu `steps += 1` cho dòng `if` nên số bước chỉ tăng theo k.

## 4. Số bước nhỏ nhất và lớn nhất với 1.000 đơn

| Trường hợp | Khi nào | Số bước |
|---|---|---|
| Nhỏ nhất | k = 0: không có đơn lớn nào (toàn đơn nhỏ) | 1.000 + 0 + 2 = **1.002** |
| Lớn nhất | k = n: mọi đơn đều là đơn lớn | 1.000 + 1.000 + 2 = **2.002** |

Theo quy ước ghi số bước theo trường hợp xấu nhất, số bước của hàm là 2n + 2.

## 5. Dòng điều kiện sai

Đơn đúng 500.000đ **là** đơn lớn, vì đề định nghĩa đơn lớn là đơn "từ 500.000đ trở lên".

Dòng sai là `if order["amount"] > threshold:` (dùng dấu lớn hơn nên bỏ sót đơn bằng ngưỡng). Phải sửa thành `if order["amount"] >= threshold:`.

## 6. Rút gọn Big-O

- "O(n + 2)" rút gọn thành **O(n)**: bỏ hằng số 2, giữ số hạng tăng nhanh nhất là n.
- "O(2n + 2)" rút gọn thành **O(n)**: bỏ hằng số 2, bỏ hệ số 2 của n.

Hai hàm có số bước khác nhau (n + 2 và tối đa 2n + 2) nhưng cùng O(n) vì Big-O chỉ mô tả **tốc độ tăng** khi n lớn: cả hai đều tăng tỉ lệ thuận (tuyến tính) với n, chỉ khác nhau hệ số hằng, mà hệ số hằng bị bỏ khi rút gọn.

## 7. Số bước khi tăng từ 1.000 lên 10.000 đơn

Số bước của `total_revenue`: 1.000 đơn là 1.002 bước, 10.000 đơn là 10.002 bước. Tỉ lệ 10.002 / 1.002 ≈ **10 lần**: số đơn tăng 10 lần thì số bước tăng khoảng 10 lần, đúng với O(n).