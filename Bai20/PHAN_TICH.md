# Phân tích và thiết kế: tối ưu báo cáo cuối ca

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `summary_fast` | `trips`: list các tuple `(code, status, fare)`; `top`: int | Tuple `(total, cancelled, latest)` | Danh sách rỗng hoặc không có cuốc hoàn thành: trả về tổng `0`, số hủy tương ứng và `latest = []` |
| `shift_report` | `trips`: list các tuple; `top`: int | Chuỗi báo cáo cuối ca | Không có cuốc hoàn thành: hiển thị `(không có)` |

## 2. Các đoạn của summary_slow

| Đoạn | Việc làm | Thao tác list | Số tham chiếu chép / dịch | Big-O |
|---|---|---|---|---|
| `done = done + [trip]` | Tạo danh sách mới khi thêm từng cuốc | Nối list | Chép lại các phần tử cũ mỗi lần | O(n²) |
| `list(done)` | Tạo bản sao danh sách | Sao chép | n phần tử | O(n) |
| `done.remove(trip)` | Xóa cuốc bị hủy | Tìm kiếm và dịch phần tử | Có thể dịch O(n) phần tử mỗi lần | O(n) mỗi lần |
| `queue = list(done)` | Sao chép danh sách cuốc | Sao chép | Tối đa n phần tử | O(n) |
| `queue.pop(0)` | Lấy cuốc đầu tiên | Dịch các phần tử còn lại | Có thể dịch O(n) phần tử mỗi lần | O(n) mỗi lần |
| `latest.insert(0, trip[0])` | Thêm mã cuốc vào đầu danh sách | Dịch phần tử | Có thể dịch O(n) phần tử mỗi lần | O(n) mỗi lần |
| `latest[:top]` | Lấy top cuốc gần nhất | Tạo list mới | Tối đa n phần tử | O(n) |

## 3. remove với cuốc giống hệt nhau

`list.remove(trip)` xóa phần tử đầu tiên có giá trị bằng `trip`, không nhất thiết là đúng đối tượng đang duyệt.

Tuy nhiên, các tuple giống hệt nhau có cùng mã cuốc, trạng thái và tiền cuốc nên việc xóa một tuple bằng giá trị không làm thay đổi kết quả báo cáo trong bài này.

## 4. Thiết kế summary_fast

- Duyệt danh sách bằng `reversed(trips)` để xét cuốc mới nhất trước.
- Nếu trạng thái là `CANCELLED`, tăng số cuốc hủy.
- Ngược lại, cộng tiền cuốc vào tổng doanh thu.
- Chỉ thêm mã cuốc vào `latest` khi số phần tử chưa đạt `top`.
- Không tạo bản sao danh sách và không thay đổi dữ liệu đầu vào.

## 5. Độ phức tạp

| Bản | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `summary_slow` | O(n²) | O(n) |
| `summary_fast` | O(n) | O(top) |

## Nghiên cứu mở rộng

**tracemalloc:** Là một module của python để giúp đo bộ nhớ mà Python cấp phát. Cho biết chương trình sử dụng bộ nhớ trong quá trình thực thi

| n | Thời gian chậm | Thời gian nhanh | Bộ nhớ đỉnh chậm | Bộ nhớ đỉnh nhanh |
|---|---|---|---|---|
| 2.000 |  0.012742 |  0.0.000353 |   31.58  |  0.37 |
| 4.000 |  0.061566 | 0.000927 | 62.83 | 0.37 |
| 8.000 | 0.291937 | 0.000505 | 125.33 | 0.37 |

**Phiên bản Python và máy đo:**

- Python: chắc là 3.24
- CPU: Unknown
- RAM: 16gb
- Hệ điều hành: Window 10 pro

**Giải thích gửi nhóm sản phẩm:**

Bản cũ thực hiện nhiều thao tác tạo bản sao, xóa và dịch phần tử trong danh sách, khiến thời gian xử lý tăng nhanh khi số cuốc lớn. Bản mới chỉ cần một lượt duyệt ngược, vừa tính tổng doanh thu, đếm cuốc hủy, vừa lấy các cuốc hoàn thành gần nhất

Thuật toán mới có độ phức tạp thời gian O(n), không thay đổi dữ liệu đầu vào và giảm đáng kể thời gian xử lý khi số lượng cuốc tăng nên sẽ tối ưu hơn khá là nhiều

**Nguồn đã đọc:**

1. https://www.youtube.com/watch?v=HY6ZDSpjWCw
2. https://docs.python.org/3/library/tracemalloc.html
3. https://www.w3schools.com/python/ref_module_tracemalloc.asp