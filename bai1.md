1. Điều kiện vòng lặp
   Với danh sách hôm nay có 4 đơn, len(orders) = 4. Điều kiện
   i < len(orders) - 1 trở thành i < 3, nên i chỉ nhận các giá trị
   0, 1, 2. Đơn ở vị trí 3 (DH1004) không bao giờ được xét.
2. Bảng chạy tay khi tìm DH0903
   Danh sách tuần trước:

- Vị trí 0: DH0901 – Đã giao
- Vị trí 1: DH0902 – Đã hủy
- Vị trí 2: DH0903 – Đang giao
  Lượt i checked Đơn đang xét
  1 0 1 DH0901
  2 1 1 DH0902
  3 1 1 DH0902
  4 1 1 DH0902
  ... 1 1 DH0902

Từ lượt thứ 2, i không thay đổi. Khi gặp đơn đã hủy, continue bỏ qua
lệnh i += 1. Vì vậy điều kiện i < len(orders) - 1 vẫn đúng và vòng lặp
không bao giờ kết thúc. 3. Lệnh gây lỗi và cách sửa
Lệnh gây lỗi là continue, vì nó bỏ qua phần tăng i. Có thể viết lại
thân vòng lặp như sau để i luôn tăng ở mọi lượt:
checked += 1

if orders[i]["status"] != "Đã hủy":
if orders[i]["code"] == code:
return i, checked

i += 1 4. Đếm đơn đã hủy
Trong mã cũ, đơn đã hủy không được cộng vào checked, vì continue chạy
trước checked += 1. Quy tắc yêu cầu mọi đơn được đọc đều tính là 1, nên
phải tăng checked trước khi kiểm tra trạng thái. 5. Kết quả khi tra DH0902
Kết quả đúng là (None, 3). DH0902 có trạng thái "Đã hủy", nên được coi
như không tồn tại và không được trả về vị trí 1. 6. Số đơn đã xét
Với danh sách có n đơn:

- Tốt nhất: 1 đơn, khi mã cần tìm nằm ở vị trí đầu tiên.
- Xấu nhất: n đơn, khi mã nằm ở cuối danh sách hoặc không tồn tại.
- Danh sách rỗng: 0 đơn.

7. Bộ dữ liệu kiểm thử
   Trường hợp Danh sách Mã tìm Kết quả mong đợi
   Mã có DH1001, DH1002 DH1002 (1, 2)
   Mã không có DH1001, DH1002 DH9999 (None, 2)
   Danh sách rỗng [] DH1001 (None, 0)

Cần kiểm tra bổ sung mã ở vị trí cuối và mã của đơn đã hủy để xác nhận
đầy đủ các quy tắc nghiệp vụ.
