# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | orders: list | In từng đơn | Danh sách rỗng: danh sách đơn đang trống |
| 2 | code, name, district, cod_text: str | Thêm đơn và thông báo số đơn hiện có | Mã trống, mã trùng, tên trống, quận trống hoặc tiền không hợp lệ: in lỗi |
| 3 | orders: list, code: str | In đơn tìm thấy và số lần so sánh mã | Không tìm thấy: in mã đơn và số lần so sánh |
| 4 | orders: list, district: str | In quận và số đơn quận đó | Quận trống => Lỗi: Quận không được để trống |
| Menu | Lựa chọn: str | Gọi chức năng tương ứng từ 1 đến 5 | Nhập sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5 |


## 2. Luồng chương trình
Các bước thực hiện:
1. Tạo danh sách đơn hàng bằng make_orders()
2. Hiển thị menu 5 chức năng
3. Nhận lựa chọn của người dùng
4. Kiểm tra lựa chọn:
   - Chọn 1: Hiển thị danh sách đơn và tính tổng tiền thu hộ
   - Chọn 2: Nhập thông tin và thêm đơn mới. Dữ liệu sai, in lỗi
   - Chọn 3: Nhập mã đơn, tìm kiếm và đếm số lần so sánh
   - Chọn 4: Nhập tên quận và đếm số đơn thuộc quận đó
   - Chọn 5: In lời chào và kết thúc chương trình
   - Nhập sai: Thông báo lỗi và yêu cầu nhập lại
5. Quay lại menu sau khi thực hiện xong mỗi chức năng (trừ chức năng 5)

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 lần | 1 lần |
| Mã ở cuối | 5 lần | n lần |
| Mã không có | 5 lần | n lần |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách và tính tổng | O(n) | Duyệt qua n đơn để in và tính tổng |
| 2. Thêm đơn mới | O(n) | Kiểm tra mã trùng phải duyệt danh sách |
| 3. Tra cứu đơn | O(n) | Trường hợp xấu nhất phải so sánh n mã |
| 4. Đếm đơn theo quận | O(n) | Duyệt toàn bộ danh sách để đếm |