# CHECKLIST THỰC HIỆN ĐỒ ÁN TỐT NGHIỆP

**Tên đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter  
**Nguồn tham chiếu:** [TomTatDeCuongDATN.docx](./TomTatDeCuongDATN.docx)

---

## 1. CÔNG NGHỆ

### Ngôn ngữ lập trình
- [ ] Thiết lập môi trường phát triển với ngôn ngữ **Dart** cho phần front-end.
- [ ] Thiết lập môi trường phát triển với ngôn ngữ **PHP** cho phần xử lý dữ liệu back-end.

### Framework
- [ ] Khởi tạo dự án web bằng framework **Flutter** (hỗ trợ build và chạy trên nền tảng web).
- [ ] Cấu hình và tích hợp các thư viện phát triển giao diện của Flutter phục vụ xây dựng ứng dụng web.

### Cơ sở dữ liệu
- [ ] Khởi tạo cơ sở dữ liệu trên **phpMyAdmin**.
- [ ] Thiết kế cấu trúc lưu trữ thông tin người dùng (tài khoản đăng ký, đăng nhập, thông tin cá nhân).
- [ ] Thiết kế cấu trúc lưu trữ thông tin danh mục và sản phẩm công nghệ (tên, hình ảnh, mô tả, thông số kỹ thuật, giá cả, số lượng hàng tồn kho cho các nhóm: điện thoại thông minh, máy tính, thiết bị gia dụng thông minh, phụ kiện đi kèm).
- [ ] Thiết kế cấu trúc lưu trữ dữ liệu giỏ hàng và đơn hàng.
- [ ] Thiết kế cấu trúc lưu trữ dữ liệu đánh giá sản phẩm.
- [ ] Thiết kế cấu trúc lưu trữ dữ liệu phục vụ tương tác/hỗ trợ khách hàng (chat trực tuyến, email/điện thoại nếu cần lưu trữ).

### Công cụ sử dụng
- [ ] Sử dụng **phpMyAdmin** để tạo, quản trị và kiểm tra dữ liệu trong cơ sở dữ liệu.
- [ ] Sử dụng bộ công cụ phát triển và build của **Flutter Web** để đóng gói ứng dụng front-end.
- [ ] Sử dụng các trình duyệt web và thiết bị khác nhau để kiểm thử khả năng hiển thị, tương thích và hoạt động của website.

---

## 2. HẠ TẦNG VÀ API

### Server
- [ ] Cài đặt và cấu hình môi trường máy chủ web hỗ trợ thực thi **PHP** cho back-end.
- [ ] Cấu hình máy chủ phục vụ tệp tĩnh cho ứng dụng **Flutter Web** sau khi build.
- [ ] Kiểm tra cấu hình xử lý yêu cầu (request/response) giữa front-end Flutter Web và back-end PHP.

### Hosting
- [ ] Lựa chọn và cấu hình gói/môi trường hosting để triển khai website hoàn chỉnh.
- [ ] Triển khai (deploy) mã nguồn front-end Flutter Web, back-end PHP và cơ sở dữ liệu lên hosting.
- [ ] Kiểm tra khả năng truy cập công khai, đảm bảo website hoạt động ổn định và an toàn cho trải nghiệm mua sắm trực tuyến.

### API (Xử lý dữ liệu Back-end bằng PHP)
- [ ] Xây dựng xử lý/API đăng ký tài khoản người dùng.
- [ ] Xây dựng xử lý/API đăng nhập và quản lý tài khoản, thông tin người dùng.
- [ ] Xây dựng xử lý/API lấy danh sách sản phẩm và danh mục sản phẩm công nghệ.
- [ ] Xây dựng xử lý/API tìm kiếm sản phẩm.
- [ ] Xây dựng xử lý/API lấy thông tin chi tiết sản phẩm (hình ảnh, mô tả, thông số kỹ thuật, giá cả, số lượng hàng tồn kho).
- [ ] Xây dựng xử lý/API gửi và hiển thị đánh giá sản phẩm.
- [ ] Xây dựng xử lý/API thêm sản phẩm vào giỏ hàng và quản lý giỏ hàng.
- [ ] Xây dựng xử lý/API thanh toán và tạo đơn hàng.
- [ ] Xây dựng xử lý/API quản lý sản phẩm (thêm/sửa/xóa/cập nhật thông tin sản phẩm, danh mục, giá cả, số lượng hàng tồn kho).
- [ ] Xây dựng xử lý/API quản lý đơn hàng.
- [ ] Xây dựng xử lý/API hỗ trợ kênh tương tác khách hàng (chat trực tuyến, gửi/nhận thông tin hỗ trợ qua email hoặc điện thoại).

### Kết nối cơ sở dữ liệu
- [ ] Thiết lập chuỗi/tập tin cấu hình kết nối từ back-end **PHP** đến cơ sở dữ liệu quản lý qua **phpMyAdmin**.
- [ ] Kiểm thử truy vấn đọc, thêm, sửa, xóa dữ liệu thông tin sản phẩm, thông tin người dùng và thông tin đơn hàng giữa PHP và CSDL.
- [ ] Kiểm tra tính toàn vẹn dữ liệu khi cập nhật số lượng hàng tồn kho và xử lý đơn hàng.

---

## 3. GIAO DIỆN UI

### Các màn hình
- [ ] Màn hình trang chủ trưng bày sản phẩm công nghệ (điện thoại thông minh, máy tính, thiết bị gia dụng thông minh, phụ kiện) và danh mục sản phẩm.
- [ ] Màn hình danh sách sản phẩm và kết quả tìm kiếm sản phẩm.
- [ ] Màn hình chi tiết sản phẩm (hình ảnh, mô tả, thông số kỹ thuật, giá cả, số lượng tồn kho, phần đánh giá sản phẩm).
- [ ] Màn hình đăng ký và đăng nhập.
- [ ] Màn hình quản lý tài khoản và thông tin người dùng.
- [ ] Màn hình giỏ hàng.
- [ ] Màn hình thanh toán và quản lý đơn hàng.
- [ ] Màn hình quản lý sản phẩm (quản lý thông tin sản phẩm, danh mục, giá cả, số lượng hàng tồn kho) và quản lý đơn hàng.
- [ ] Màn hình / khu vực tương tác và hỗ trợ khách hàng (chat trực tuyến, thông tin/biểu mẫu hỗ trợ qua email, điện thoại).

### Giao diện người dùng
- [ ] Thiết kế giao diện trực quan, chuyên nghiệp, đẹp mắt, hấp dẫn, thân thiện và dễ sử dụng.
- [ ] Bố cục rõ ràng giúp khách hàng dễ dàng tìm kiếm thông tin sản phẩm.
- [ ] Thiết kế giao diện tương thích (responsive) trên nhiều kích thước màn hình, thiết bị và trình duyệt web khác nhau.
- [ ] Áp dụng nhất quán các thư viện giao diện Flutter xuyên suốt toàn bộ website.

### Các chức năng trên giao diện
- [ ] Chức năng duyệt danh sách sản phẩm theo danh mục sản phẩm công nghệ.
- [ ] Chức năng tìm kiếm sản phẩm trên giao diện.
- [ ] Chức năng xem thông tin chi tiết sản phẩm (hình ảnh, mô tả, thông số kỹ thuật, giá cả, tồn kho).
- [ ] Chức năng đánh giá sản phẩm.
- [ ] Chức năng đăng ký, đăng nhập và quản lý tài khoản / thông tin người dùng.
- [ ] Chức năng thêm sản phẩm vào giỏ hàng và quản lý giỏ hàng (cập nhật, xóa sản phẩm trong giỏ).
- [ ] Chức năng chọn mua và thanh toán đơn hàng.
- [ ] Chức năng quản lý sản phẩm (thông tin sản phẩm, danh mục, giá cả, số lượng hàng tồn kho) và quản lý đơn hàng.
- [ ] Chức năng tương tác và hỗ trợ khách hàng trên giao diện: chat trực tuyến, hỗ trợ qua email hoặc điện thoại.
