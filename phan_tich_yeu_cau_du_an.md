# Phân Tích Yêu Cầu Dự Án: Hệ Thống Đặt Phòng Học Trực Tuyến

## Yêu cầu dự án ban đầu (Rổ 12 ý tưởng)

1. **Nhóm chức năng cơ bản:**
   - Đăng nhập bằng email `@tlu.edu.vn`.
   - Xem lịch phòng theo tuần.
   - Đặt và hủy phòng, tránh trùng lịch.
   - Admin có thể duyệt đơn đặt phòng.

2. **Nhóm chức năng tiện ích:**
   - Lọc phòng theo thiết bị như máy chiếu.
   - Xuất dữ liệu Excel/CSV.
   - Gửi Email/Telegram nhắc lịch.
   - Đánh giá chất lượng thiết bị.

3. **Nhóm chức năng tham vọng:**
   - Ứng dụng trên điện thoại iOS/Android.
   - Quét mã QR của phòng.
   - Khóa cửa thông minh IoT.
   - Chat realtime và AI gợi ý phòng.

---

## 1. Xác định mục tiêu của dự án

* **Mục tiêu tổng quát:** Xây dựng một nền tảng trực tuyến tập trung nhằm số hóa và tự động hóa quy trình tra cứu, đặt phòng, phê duyệt và theo dõi tình trạng phòng học cho đơn vị sử dụng email `@tlu.edu.vn`.
* **Mục tiêu cụ thể:**
  * **Minh bạch hóa thông tin:** Cung cấp lịch sử dụng phòng theo tuần trực quan, giúp người dùng dễ dàng tìm phòng trống đáp ứng đúng nhu cầu thiết bị (như máy chiếu).
  * **Loại bỏ xung đột & giảm thủ tục thủ công:** Tự động kiểm tra tránh đặt trùng lịch, thay thế quy trình đăng ký/duyệt phòng truyền thống bằng luồng xử lý trực tuyến có kiểm soát từ Admin.
  * **Nâng cao hiệu quả quản lý & vận hành:** Hỗ trợ nhắc lịch tự động (Email/Telegram), thu thập đánh giá chất lượng thiết bị để bảo trì kịp thời và xuất báo cáo (Excel/CSV) phục vụ công tác thống kê.
  * **Định hướng mở rộng (dài hạn):** Tạo tiền đề tích hợp ứng dụng di động, check-in QR, khóa cửa IoT, chat realtime và AI gợi ý phòng ở các giai đoạn phát triển tiếp theo.

---

## 2. Xác định đối tượng sử dụng (Stakeholders / Actors)

1. **Người đặt phòng (Giảng viên, Cán bộ, Sinh viên sở hữu email `@tlu.edu.vn`):**
   * Đăng nhập hệ thống bằng tài khoản nội bộ.
   * Xem lịch phòng theo tuần, lọc phòng theo thiết bị, gửi yêu cầu đặt phòng hoặc hủy đặt phòng.
   * Nhận thông báo nhắc lịch qua Email/Telegram và đánh giá sao chất lượng thiết bị sau khi sử dụng.
2. **Quản trị viên (Admin / Nhân viên quản lý giảng đường – cơ sở vật chất):**
   * Quản lý danh mục phòng học và trang thiết bị đi kèm.
   * Xem xét, phê duyệt hoặc từ chối các đơn đặt phòng.
   * Theo dõi đánh giá chất lượng thiết bị và xuất dữ liệu báo cáo ra định dạng Excel/CSV.
3. **Các hệ thống / bộ phận liên quan (ở giai đoạn tích hợp & mở rộng):**
   * Dịch vụ gửi thông báo ngoài (Email server, Telegram Bot).
   * Bộ phận kỹ thuật hạ tầng (nếu triển khai khóa cửa thông minh IoT và mã QR tại phòng).

---

## 3. Trích xuất các thông tin và chức năng từ yêu cầu ban đầu

### a. Các thực thể thông tin / dữ liệu chính cần lưu trữ
* **Người dùng:** Email (`@tlu.edu.vn`), họ tên, vai trò (Người dùng / Admin), thông tin nhận thông báo (Email, Telegram).
* **Phòng học & Thiết bị:** Mã/tên phòng, danh sách thiết bị đi kèm (máy chiếu, âm thanh...), trạng thái hoạt động, mã QR phòng (mở rộng).
* **Đơn đặt phòng & Lịch phòng:** Người đặt, phòng học, thời gian sử dụng (tuần, ngày, khung giờ/ca học), trạng thái đơn (chờ duyệt, đã duyệt, từ chối, đã hủy).
* **Đánh giá thiết bị:** Số sao đánh giá, nội dung phản hồi về chất lượng thiết bị gắn với phòng/lượt sử dụng.
* **Thông báo & Báo cáo:** Nội dung nhắc lịch gửi đi và dữ liệu tổng hợp để xuất Excel/CSV.

### b. Trích xuất 12 yêu cầu chức năng theo 3 nhóm ban đầu

| Nhóm | Các chức năng được nêu |
| :--- | :--- |
| **Cơ bản** | 1. Đăng nhập bằng email `@tlu.edu.vn`<br>2. Xem lịch phòng theo tuần<br>3. Đặt và hủy phòng (kiểm soát chống trùng lịch)<br>4. Trang Admin duyệt đơn đặt phòng |
| **Tiện ích** | 5. Lọc phòng theo thiết bị (ví dụ: máy chiếu)<br>6. Xuất dữ liệu Excel/CSV<br>7. Gửi Email/Telegram nhắc lịch<br>8. Đánh giá sao chất lượng thiết bị |
| **Tham vọng** | 9. Ứng dụng Mobile iOS/Android<br>10. Quét mã QR cửa phòng<br>11. Khóa cửa từ thông minh IoT<br>12. Chat realtime & AI gợi ý phòng |

---

## 4. Xác định các chức năng chính của dự án (Phân định phạm vi & ưu tiên)

Để đảm bảo tính khả thi và tránh dàn trải nguồn lực, các chức năng chính của dự án được xác định theo 3 mức độ ưu tiên:

1. **Nhóm chức năng cốt lõi (Bắt buộc có – Giai đoạn 1 / MVP):**
   * **Xác thực & phân quyền nội bộ:** Giới hạn đăng nhập với tên miền `@tlu.edu.vn`, phân tách giao diện/quyền hạn giữa Người dùng và Admin.
   * **Quản lý & tra cứu lịch phòng theo tuần:** Hiển thị tình trạng trống/đã đặt của từng phòng theo tuần, kết hợp bộ lọc theo thiết bị (như máy chiếu) để người dùng chọn đúng phòng.
   * **Đặt, hủy phòng & chống trùng lịch:** Kiểm tra xung đột thời gian theo phòng ngay tại thời điểm gửi đơn và duyệt đơn để đảm bảo không có hai lịch trùng nhau; cho phép người dùng hủy đơn khi thay đổi kế hoạch.
   * **Trang quản trị duyệt đơn (Admin):** Tiếp nhận danh sách yêu cầu đặt phòng, cho phép Admin duyệt/từ chối và cập nhật tức thời lên lịch phòng chung.

2. **Nhóm chức năng tiện ích hỗ trợ vận hành (Giai đoạn 2 / Nên có):**
   * **Nhắc lịch tự động:** Gửi thông báo qua Email hoặc Telegram trước giờ sử dụng phòng và khi trạng thái đơn thay đổi.
   * **Đánh giá chất lượng thiết bị:** Cho phép người dùng chấm sao (và ghi chú tình trạng hư hỏng nếu có) đối với máy chiếu/thiết bị trong phòng.
   * **Thống kê & xuất báo cáo:** Cho phép Admin lọc dữ liệu lịch sử đặt phòng và xuất ra file Excel/CSV.

3. **Nhóm chức năng mở rộng nâng cao (Giai đoạn 3 / Cân nhắc ngoài phạm vi MVP):**
   * **Mobile & QR Check-in:** Phát triển app iOS/Android và gắn mã QR tại cửa phòng để xem nhanh lịch phòng hoặc xác nhận nhận phòng.
   * **Tự động hóa phần cứng & thông minh hóa:** Kết nối khóa cửa từ IoT (tự động mở khóa khi đến giờ đã duyệt), tích hợp chat realtime hỗ trợ và AI gợi ý phòng phù hợp theo lịch sử/nhu cầu thiết bị *(nhóm này phụ thuộc nhiều vào chi phí phần cứng, hạ tầng mạng phòng học và thời gian thực hiện dự án)*.
