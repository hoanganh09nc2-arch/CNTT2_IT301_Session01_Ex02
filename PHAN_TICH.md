# Phân tích lỗi: đếm số bước trong báo cáo doanh thu

## 1. Các dòng lệnh của total_revenue và số lần chạy

| Dòng lệnh | Số lần chạy với n đơn |
|---|---|
| `total = 0` | 1 |
| `total += order["amount"]` | n |
| `return` | 1 |

Tổng số bước: f(n) = n + 2

Dòng mà biến steps hiện đang đếm: chỉ dòng `return` (1 lần).

## 2. Vị trí đúng của steps += 1

Ngoài vòng lặp chỉ đếm 1 lần. Phải đặt trong vòng lặp để đếm n lần.

## 3. Số bước của count_big_orders: f(n, k) = n + k + 2

`if` chạy n lần, `count += 1` chạy k lần, cộng 2 dòng khởi tạo và `return`.

## 4. Số bước nhỏ nhất và lớn nhất với 1.000 đơn

| Trường hợp | Khi nào | Số bước |
|---|---|---|
| Nhỏ nhất | k = 0 (không có đơn lớn) | 1.002 |
| Lớn nhất | k = n (toàn đơn lớn) | 2.002 |

## 5. Dòng điều kiện sai

`if order["amount"] > threshold:` phải là `>=`, vì đơn 500.000đ là đơn lớn.

## 6. Rút gọn Big-O

Cả hai đều là O(n): bỏ hằng số và hệ số, chỉ giữ tốc độ tăng theo n.

## 7. Số bước khi tăng từ 1.000 lên 10.000 đơn

Tăng khoảng 10 lần.