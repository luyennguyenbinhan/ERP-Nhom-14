# HỆ THỐNG QUẢN LÝ DOANH NGHIỆP ERP

## 1. Giới thiệu đề tài

Đề tài xây dựng mô hình hệ thống quản lý doanh nghiệp ERP theo định hướng nền tảng Odoo, tập trung vào việc tích hợp ba phân hệ quản lý:

- Quản lý kinh doanh (Sales Management).
- Quản lý kho hàng (Inventory Management).
- Quản lý nhân sự (Human Resource Management).

Hệ thống mô phỏng quy trình nghiệp vụ, luồng trao đổi dữ liệu và sự liên kết giữa các phân hệ trong doanh nghiệp thông qua giao diện web tương tác.

## 2. Thông tin nhóm

- **Đề tài:** Tích hợp ba phân hệ trong hệ thống ERP.
- **Số lượng thành viên:** 02.
- **Thành viên 1:** Luyện Nguyễn Bình An.
- **Mã sinh viên:** 1871010006.
- **Thành viên 2:** [Họ và tên].
- **Mã sinh viên:** [Mã sinh viên].

## 3. Mục tiêu đề tài

- Tìm hiểu kiến trúc và nguyên lý hoạt động của hệ thống ERP.
- Phân tích các quy trình nghiệp vụ trong doanh nghiệp.
- Xây dựng mô hình tích hợp giữa Kinh doanh, Kho hàng và Nhân sự.
- Thiết kế cấu trúc dữ liệu và mối quan hệ giữa các phân hệ.
- Mô phỏng giao diện quản lý theo định hướng Odoo.
- Tìm hiểu khả năng ứng dụng AI và tích hợp hệ thống bên thứ ba.

## 4. Các phân hệ chức năng

### 4.1. Quản lý kinh doanh

- Quản lý thông tin khách hàng.
- Quản lý báo giá và đơn hàng.
- Theo dõi quá trình xử lý đơn hàng.
- Kiểm tra khả năng đáp ứng hàng hóa.
- Theo dõi kết quả kinh doanh.

### 4.2. Quản lý kho hàng

- Quản lý danh mục sản phẩm.
- Quản lý số lượng hàng tồn kho.
- Quản lý nhập kho và xuất kho.
- Tiếp nhận yêu cầu xuất hàng từ phân hệ kinh doanh.
- Theo dõi trạng thái xử lý và giao hàng.

### 4.3. Quản lý nhân sự

- Quản lý hồ sơ nhân viên.
- Quản lý phòng ban và chức vụ.
- Phân công nhân viên phụ trách nghiệp vụ.
- Quản lý thông tin nhân viên kinh doanh và nhân viên kho.
- Hỗ trợ theo dõi hiệu suất làm việc.

## 5. Tích hợp giữa các phân hệ

| Phân hệ nguồn | Phân hệ đích | Nội dung trao đổi |
|---|---|---|
| Kinh doanh | Kho hàng | Đơn hàng và yêu cầu xuất hàng |
| Kho hàng | Kinh doanh | Tồn kho và trạng thái giao hàng |
| Nhân sự | Kinh doanh | Thông tin nhân viên phụ trách |
| Kinh doanh | Nhân sự | Kết quả thực hiện nghiệp vụ |
| Nhân sự | Kho hàng | Thông tin nhân viên và phân công |
| Kho hàng | Nhân sự | Kết quả xử lý công việc |

## 6. Các thành phần của hệ thống

### Hoạt động (Business Process)

- Sơ đồ kết nối giữa các phân hệ.
- Mô phỏng luồng trao đổi dữ liệu.
- Sơ đồ trình tự nghiệp vụ.
- Cây chức năng.
- Phân tích các tình huống nghiệp vụ.

### Dữ liệu (Data)

- Mô hình dữ liệu.
- Danh sách trường dữ liệu.
- Kiểu dữ liệu.
- Quan hệ giữa các đối tượng.
- Dữ liệu minh họa.

### Giao diện (User Interface)

- Giao diện web tương tác.
- Mô phỏng giao diện theo định hướng Odoo.
- List View.
- Form View.
- Kanban View.
- Các thao tác nghiệp vụ minh họa.

### Backend

- Mô hình kiến trúc Odoo.
- Python và Odoo ORM.
- Cơ sở dữ liệu PostgreSQL.
- Logic xử lý nghiệp vụ.
- Định hướng tích hợp API, AI và dịch vụ bên thứ ba.

## 7. Công nghệ sử dụng

| Công nghệ | Mục đích |
|---|---|
| HTML5 | Xây dựng cấu trúc giao diện |
| CSS3 | Thiết kế và định dạng giao diện |
| JavaScript | Xử lý tương tác và mô phỏng nghiệp vụ |
| SVG | Hiển thị sơ đồ và luồng dữ liệu |
| Odoo | Nền tảng ERP tham chiếu |
| Python | Công nghệ backend định hướng |
| PostgreSQL | Cơ sở dữ liệu định hướng |
| Git | Quản lý phiên bản mã nguồn |
| GitHub | Lưu trữ mã nguồn và làm việc nhóm |
| GitHub Pages | Xuất bản giao diện web |

## 8. Tính năng nổi bật

- Sơ đồ ERP trực quan và tương tác.
- Hiệu ứng chuyển động mô phỏng luồng dữ liệu.
- Chuyển đổi giữa các chế độ xem nghiệp vụ.
- Khám phá chi tiết từng phân hệ.
- Phân tích chức năng, dữ liệu, giao diện và backend.
- Hỗ trợ phóng to, thu nhỏ sơ đồ.
- Hỗ trợ chế độ toàn màn hình.
- Chạy trực tiếp trên trình duyệt.

## 9. Hướng
