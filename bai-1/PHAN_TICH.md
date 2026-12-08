# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | - | ds đơn hàng theo đúng format | "Ds đơn chưa có dữ liệu" |
| 2 | mã đơn (str), tên khách hàng (str), địa chỉ (str), tiền (int) | "Thêm đơn thành công" | "Mã đơn trùng", "Không được để trống", "Tiền ko âm" |
| 3 | mã đơn (str) | Hiện ra thông tin chi tiết của đơn | "Mã đơn ko tồn tại hoặc trống" |
| 4 | tên quận (str) | Hiển thị "Quận <tên> có <k> đơn." | "Tên quận ko tồn tại hoặc trống" |
| Menu | các lựa chọn (integer) | Thực hiện các chức năng | "Ko có lựa chọn này" |

## 2. Luồng chương trình
# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | - | ds đơn hàng theo đúng format | "Ds đơn chưa có dữ liệu" |
| 2 | mã đơn (str), tên khách hàng (str), địa chỉ (str), tiền (int) | "Thêm đơn thành công" | "Mã đơn trùng", "Không được để trống", "Tiền ko âm" |
| 3 | mã đơn (str) | Hiện ra thông tin chi tiết của đơn | "Mã đơn ko tồn tại hoặc trống" |
| 4 | tên quận (str) | Hiển thị "Quận <tên> có <k> đơn." | "Tên quận ko tồn tại hoặc trống" |
| Menu | các lựa chọn (integer) | Thực hiện các chức năng | "Ko có lựa chọn này" |

## 2. Luồng chương trình
Người dùng nhập 1 số:
  Nếu số ko có trong ds chức năng
    Thông báo "Ko có lựa chọn này"
  Nhập số hợp lệ
  Nhập 1: Xem danh sách đơn và tổng tiền thu hộ
  Nhập 2: Thêm đơn mới
  Nhập 3: Tra cứu đơn theo mã
  Nhập 4: Đếm đơn theo quận
  Nhập 5: Thoát chương trình

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 | 1 |
| Mã ở cuối | 5 | n |
| Mã không có | 5 | n |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1 | O(n) | Phải duyệt và lấy hết toàn bộ ds |
| 2 | O(n) | Phải duyết ds kiểm tra mã trùng, nếu thêm cuối thì chỉ thêm 1 bước là n+1, thêm đầu thì phải dịch các phần tử xuống, mất n bước thì là 2n suy ra vẫn là O(n) |
| 3 | O(n) | Nhập mã mất 1 bước, duyệt hết ds để tìm kiếm đúng mã đã nhập, xấu nhất là nó ở cuối ds hoặc ko tìm thấy, nên vẫn phải duyệt qua n bước, suy ra n+1 suy ra O(n) |
| 4 | O(n) | Nhập tên quận mất 1 bước, duyệt hết ds để tìm đúng tên quận đã nhập, xấu nhất là ở cuối ds hoặc ko tìm thấy, duyệt cả mảng mất n bước suy ra O(n) |
| 5 | O(1) | Chỉ return để thoát chương trình mất 1 bước |

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 | 1 |
| Mã ở cuối | 5 | n |
| Mã không có | 5 | n |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1 | O(n) | Phải duyệt và lấy hết toàn bộ ds |
| 2 | O(n) | Phải duyết ds kiểm tra mã trùng, nếu thêm cuối thì chỉ thêm 1 bước là n+1, thêm đầu thì phải dịch các phần tử xuống, mất n bước thì là 2n suy ra vẫn là O(n) |
| 3 | O(n) | Nhập mã mất 1 bước, duyệt hết ds để tìm kiếm đúng mã đã nhập, xấu nhất là nó ở cuối ds hoặc ko tìm thấy, nên vẫn phải duyệt qua n bước, suy ra n+1 suy ra O(n) |
| 4 | O(n) | Nhập tên quận mất 1 bước, duyệt hết ds để tìm đúng tên quận đã nhập, xấu nhất là ở cuối ds hoặc ko tìm thấy, duyệt cả mảng mất n bước suy ra O(n) |
| 5 | O(1) | Chỉ return để thoát chương trình mất 1 bước |
