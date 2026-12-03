# PHÂN TÍCH - BÀI 08: ƯỚC LƯỢNG CHI PHÍ HÀNG CHỜ

## 1. Phân tích lỗi

### 1.1. Lỗi công thức pop(i)

Với danh sách [A, B, C, D, E, F]:

- pop(0): A bị xóa, B, C, D, E, F dịch trái → 5 tham chiếu.
- pop(5): F bị xóa, không có phần tử phía sau → 0 tham chiếu.

Công thức đúng: n - i - 1.

Mã cũ dùng n - i nên kết quả lớn hơn thực tế 1 tham chiếu.

### 1.2. Lỗi chỉ số âm

Mã cũ đưa trực tiếp chỉ số âm vào công thức.

Với pop(-1), n = 6:

- Chỉ số -1 phải đổi thành -1 + 6 = 5.
- Chi phí đúng: 6 - 5 - 1 = 0.

### 1.3. Lỗi công thức insert(i, x)

- insert(0, x): 6 phần tử dịch phải → 6 tham chiếu.
- insert(6, x): không có phần tử dịch → 0 tham chiếu.

Công thức đúng: n - i.

Mã cũ dùng n - i - 1 nên thiếu 1 tham chiếu.

Với insert(99, x):

- Chỉ số 99 được kẹp về 6.
- Chi phí đúng: 6 - 6 = 0.
- Mã cũ tính thành 6 - 6 - 1 = -1.

### 1.4. Lỗi queue_cost

Mã cũ lấy chi phí pop(0) ban đầu nhân với k. Tuy nhiên, sau mỗi lần lấy, hàng giảm một phần tử nên chi phí dịch chuyển cũng giảm.

Ví dụ hàng 5 người, lấy 3 người:
4 + 3 + 2 = 9.

Công thức tổng quát:

m = min(n, k)

S = m \* (2n - m - 1) / 2

Khi k = n:

S = n \* (n - 1) / 2

Với n = 200.000:

S = 200.000 \* 199.999 / 2
= 19.999.900.000 tham chiếu.

## 2. So sánh cách xử lý hàng chờ

### Cách 1: Dùng pop(0)

Mỗi lần lấy phần tử đầu phải dịch chuyển các phần tử phía sau.

- Tổng tham chiếu dịch: 19.999.900.000.
- Độ phức tạp: O(n²).

### Cách 2: Đảo hàng rồi dùng pop()

Đảo danh sách một lần bằng reverse(), sau đó lấy phần tử cuối bằng pop().

- Số tham chiếu phải dịch: 0.
- Độ phức tạp: O(n).

Cách 2 hiệu quả hơn khi cần lấy nhiều phần tử đầu hàng liên tiếp.

## 3. Các bộ dữ liệu kiểm thử

| Trường hợp    | Dữ liệu                       | Kết quả mong đợi |
| ------------- | ----------------------------- | ---------------- |
| List rỗng     | shift_cost("pop", 0, 0)       | ValueError       |
| Chỉ số -n     | shift_cost("pop", 6, -6)      | 5                |
| Insert rất âm | shift_cost("insert", 6, -100) | 6                |
| k lớn hơn n   | queue_cost(3, 5)              | 3                |

Giải thích:

- List rỗng không thể pop phần tử nên báo ValueError.
- Chỉ số -6 tương ứng vị trí 0, phải dịch 5 tham chiếu.
- Insert(-100) được kẹp về vị trí 0, phải dịch 6 tham chiếu.
- Hàng 3 người chỉ phục vụ được 3 người: 2 + 1 + 0 = 3.

## 4. Kết luận

Đã sửa hai hàm shift_cost() và queue_cost().

- Chuẩn hóa chỉ số âm trước khi tính toán.
- Sử dụng đúng công thức dịch chuyển tham chiếu.
- Kẹp chỉ số insert trong khoảng hợp lệ.
- Tính tổng chi phí hàng chờ theo công thức cấp số cộng.

Việc đảo hàng một lần rồi sử dụng pop() giúp giảm độ phức tạp từ O(n²) xuống O(n).
