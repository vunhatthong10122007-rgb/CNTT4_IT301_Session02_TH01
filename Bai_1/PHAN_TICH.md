# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không | Danh sách hiển thị mã đơn + họ tên khách hàng + quận + số tiền thu | Không |
| 2 | Nhập mã: str - Tên khách hàng: str - Địa chỉ: str - Số tiền thu: int | Hiển thị đã thêm thành công| hiển thị thông báo mã đã tồn tại, thông báo số tiền không hợp lệ |
| 3 | nhập mã đơn cần tìm: str | hiển thị chi tiết đơn hàng theo mã cần tìm | thông báo mã không tồn tại|
| 4 | nhập quận cần kiểm tra số đơn: str | hiển thị số đơn có ở quận cần tìm | hiển thị thông báo quận không tồn tại|
| Menu | | | |

## 2. Luồng chương trình
- hiển thị menu sau mỗi lần chọn chứ năng đến khi chọn chứ năng thoát thì không hiển thị menu
- chọn chức năng 1: 
    + duyệt qua mảng lấy thông tin, hiển thị ra màn hình tất cả đơn hàng 
- chọn chức năng 2: 
    + nhập từng thông tin cần thiết sau mỗi lần nhập kiểm tra các bẫy 
    + nếu dính bẫy thì hiển thị thông báo và cho nhập lại 
    + nếu nhập hoàn thành tất cả thì thêm vào cuối hoặc đầu danh sách 
- chọn chức năng 3: 
    + nhập mã cần tra cứu 
    + nếu dính bẫy hoặc không tồn tại mã thì hiển thị thông báo và thoát ra menu 
    + tìm thấy thì hiểu thị chi tiết đơn hàng theo mã đơn truy cứu 
- chọn chức năng 4: 
    + nhập quận cần tra cứu
    + tra cứu xem có quận đó không nếu không có thì hiểu thị quận khoogn tồn tại và thoát ra menu
    + nếu có thì sẽ hiện số đơn theo quận 
- chọn chức năng 5: 
    + thoát ra khỏi menu

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 | 1 |
| Mã ở cuối | 5 | n |
| Mã không có | 5 | n |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1 | O(n) | phải duyệt qua cả mảng mói có thể lấy và hiển thị |
| 2 | O(1) nếu thêm cuối O(n) nếu thêm đầu | thêm đầu cần phải dịch các phân tử còn lại sang còn thêm cuối thì chỉ cần cho vào ko cần lmj nữa |
| 3 | O(n) | kiểm tra xem có hay không  |
| 4 | O(n) | kiểm tra xem có trùng không |
| 5 | O(1) | thoát 1 lần |
