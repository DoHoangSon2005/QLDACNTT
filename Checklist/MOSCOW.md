# PHÂN LOẠI HẠNG MỤC THEO PHƯƠNG PHÁP MoSCoW (PHIÊN BẢN V1.0)

**Tên đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter  
**Tài liệu tham chiếu:** [CHECKLIST.md](./CHECKLIST.md) | [TomTatDeCuongDATN.docx](./TomTatDeCuongDATN.docx)

---

## Tổng quan phân bổ hạng mục

| Nhóm MoSCoW | Ý nghĩa trong V1.0 | Số lượng hạng mục |
| :--- | :--- | :---: |
| **1. MUST HAVE** | Bắt buộc phải có trong V1.0 | 41 |
| **2. SHOULD HAVE** | Nên có trong V1.0 | 10 |
| **3. COULD HAVE** | Có thể bổ sung nếu còn thời gian | 4 |
| **4. WON'T HAVE** | Chưa thực hiện trong V1.0 | 0 *(ngoài phạm vi đề cương)* |
| **Tổng cộng** | **Đối chiếu đầy đủ 100% với `CHECKLIST.md`** | **55** |

---

## 1. MUST HAVE — Bắt buộc phải có trong V1.0

**Lý do phân loại chung:** Đây là các hạng mục nền tảng (ngôn ngữ, framework, cơ sở dữ liệu, server, kết nối CSDL) và các chức năng cốt lõi đáp ứng trực tiếp mục tiêu trung tâm của đề tài: xây dựng website thương mại điện tử B2C giúp khách hàng tìm kiếm, xem thông tin, đăng ký/đăng nhập, đặt mua sản phẩm công nghệ và giúp bên bán quản lý sản phẩm, tồn kho, đơn hàng. Nếu thiếu bất kỳ hạng mục nào trong nhóm này, hệ thống V1.0 sẽ không thể vận hành trọn vẹn luồng mua – bán cơ bản.

### Công nghệ (9 hạng mục)
- [ ] Thiết lập môi trường phát triển với ngôn ngữ **Dart** cho phần front-end.  
  *Lý do:* Ngôn ngữ bắt buộc để lập trình giao diện Flutter theo đề cương.
- [ ] Thiết lập môi trường phát triển với ngôn ngữ **PHP** cho phần xử lý dữ liệu back-end.  
  *Lý do:* Ngôn ngữ bắt buộc để xử lý nghiệp vụ và kết nối CSDL ở phía máy chủ.
- [ ] Khởi tạo dự án web bằng framework **Flutter** (hỗ trợ build và chạy trên nền tảng web).  
  *Lý do:* Nền tảng chính được chọn để phát triển toàn bộ phần front-end của đề tài.
- [ ] Khởi tạo cơ sở dữ liệu trên **phpMyAdmin**.  
  *Lý do:* Công cụ lưu trữ và quản lý dữ liệu trung tâm của hệ thống.
- [ ] Thiết kế cấu trúc lưu trữ thông tin người dùng (tài khoản đăng ký, đăng nhập, thông tin cá nhân).  
  *Lý do:* Cần thiết để định danh khách hàng và quản lý tài khoản người dùng.
- [ ] Thiết kế cấu trúc lưu trữ thông tin danh mục và sản phẩm công nghệ (tên, hình ảnh, mô tả, thông số kỹ thuật, giá cả, số lượng hàng tồn kho cho các nhóm: điện thoại thông minh, máy tính, thiết bị gia dụng thông minh, phụ kiện đi kèm).  
  *Lý do:* Dữ liệu lõi để trưng bày, tìm kiếm và quản lý hàng hóa công nghệ.
- [ ] Thiết kế cấu trúc lưu trữ dữ liệu giỏ hàng và đơn hàng.  
  *Lý do:* Bắt buộc để ghi nhận và xử lý quy trình chọn mua, thanh toán và quản lý đơn hàng.
- [ ] Sử dụng **phpMyAdmin** để tạo, quản trị và kiểm tra dữ liệu trong cơ sở dữ liệu.  
  *Lý do:* Công cụ trực tiếp phục vụ xây dựng và kiểm chứng CSDL trong quá trình phát triển.
- [ ] Sử dụng bộ công cụ phát triển và build của **Flutter Web** để đóng gói ứng dụng front-end.  
  *Lý do:* Bắt buộc để biên dịch mã nguồn Dart/Flutter thành ứng dụng web chạy được trên trình duyệt.

### Hạ tầng và API (15 hạng mục)
- [ ] Cài đặt và cấu hình môi trường máy chủ web hỗ trợ thực thi **PHP** cho back-end.  
  *Lý do:* Điều kiện cần để các tệp/API PHP chạy và xử lý dữ liệu.
- [ ] Cấu hình máy chủ phục vụ tệp tĩnh cho ứng dụng **Flutter Web** sau khi build.  
  *Lý do:* Cần thiết để trình duyệt có thể tải và hiển thị giao diện web Flutter.
- [ ] Kiểm tra cấu hình xử lý yêu cầu (request/response) giữa front-end Flutter Web và back-end PHP.  
  *Lý do:* Đảm bảo giao diện và máy chủ giao tiếp thông suốt.
- [ ] Thiết lập chuỗi/tập tin cấu hình kết nối từ back-end **PHP** đến cơ sở dữ liệu quản lý qua **phpMyAdmin**.  
  *Lý do:* Cầu nối bắt buộc để back-end truy xuất dữ liệu thật.
- [ ] Kiểm thử truy vấn đọc, thêm, sửa, xóa dữ liệu thông tin sản phẩm, thông tin người dùng và thông tin đơn hàng giữa PHP và CSDL.  
  *Lý do:* Đảm bảo các thao tác dữ liệu cốt lõi hoạt động chính xác.
- [ ] Kiểm tra tính toàn vẹn dữ liệu khi cập nhật số lượng hàng tồn kho và xử lý đơn hàng.  
  *Lý do:* Tránh sai lệch số lượng tồn kho và dữ liệu đơn hàng khi khách hàng đặt mua.
- [ ] Xây dựng xử lý/API đăng ký tài khoản người dùng.  
  *Lý do:* Đáp ứng bài toán đăng ký người dùng mới trong đề cương.
- [ ] Xây dựng xử lý/API đăng nhập và quản lý tài khoản, thông tin người dùng.  
  *Lý do:* Phục vụ xác thực và hiển thị/quản lý thông tin người dùng.
- [ ] Xây dựng xử lý/API lấy danh sách sản phẩm và danh mục sản phẩm công nghệ.  
  *Lý do:* Cung cấp dữ liệu hiển thị sản phẩm trên trang web.
- [ ] Xây dựng xử lý/API tìm kiếm sản phẩm.  
  *Lý do:* Đáp ứng tính năng tìm kiếm sản phẩm cốt lõi của người dùng.
- [ ] Xây dựng xử lý/API lấy thông tin chi tiết sản phẩm (hình ảnh, mô tả, thông số kỹ thuật, giá cả, số lượng hàng tồn kho).  
  *Lý do:* Cung cấp đầy đủ thông tin để khách hàng xem và quyết định mua hàng.
- [ ] Xây dựng xử lý/API thêm sản phẩm vào giỏ hàng và quản lý giỏ hàng.  
  *Lý do:* Bắt buộc cho trải nghiệm chọn mua sản phẩm trước khi thanh toán.
- [ ] Xây dựng xử lý/API thanh toán và tạo đơn hàng.  
  *Lý do:* Hoàn tất luồng giao dịch mua hàng của hệ thống B2C.
- [ ] Xây dựng xử lý/API quản lý sản phẩm (thông tin sản phẩm, danh mục, giá cả, số lượng hàng tồn kho).  
  *Lý do:* Đáp ứng mục tiêu xây dựng hệ thống quản lý sản phẩm hoàn chỉnh.
- [ ] Xây dựng xử lý/API quản lý đơn hàng.  
  *Lý do:* Đáp ứng bài toán quản lý đơn hàng và hoạt động bán hàng trên trang web.

### Giao diện UI (17 hạng mục)
- [ ] Màn hình trang chủ trưng bày sản phẩm công nghệ (điện thoại thông minh, máy tính, thiết bị gia dụng thông minh, phụ kiện) và danh mục sản phẩm.  
  *Lý do:* Điểm vào chính của website để thu hút và điều hướng khách hàng.
- [ ] Màn hình danh sách sản phẩm và kết quả tìm kiếm sản phẩm.  
  *Lý do:* Giúp người dùng duyệt và tìm đúng sản phẩm công nghệ cần mua.
- [ ] Màn hình chi tiết sản phẩm (hình ảnh, mô tả, thông số kỹ thuật, giá cả, số lượng tồn kho, phần đánh giá sản phẩm).  
  *Lý do:* Hiển thị thông tin sản phẩm phục vụ chọn mua *(phần thông tin sản phẩm là bắt buộc ở V1.0; riêng phần đánh giá sản phẩm được phân loại chi tiết tại nhóm SHOULD HAVE)*.
- [ ] Màn hình đăng ký và đăng nhập.  
  *Lý do:* Cửa ngõ xác thực cho người dùng tham gia hệ thống.
- [ ] Màn hình quản lý tài khoản và thông tin người dùng.  
  *Lý do:* Nằm trong danh sách tính năng tài khoản ở mục kết quả dự kiến.
- [ ] Màn hình giỏ hàng.  
  *Lý do:* Bắt buộc để người dùng kiểm tra và điều chỉnh sản phẩm trước khi thanh toán.
- [ ] Màn hình thanh toán và quản lý đơn hàng.  
  *Lý do:* Hoàn thành quy trình mua hàng và theo dõi đơn hàng.
- [ ] Màn hình quản lý sản phẩm (quản lý thông tin sản phẩm, danh mục, giá cả, số lượng hàng tồn kho) và quản lý đơn hàng.  
  *Lý do:* Phục vụ trực tiếp mục tiêu quản lý hoạt động bán hàng hiệu quả.
- [ ] Thiết kế giao diện trực quan, chuyên nghiệp, đẹp mắt, hấp dẫn, thân thiện và dễ sử dụng.  
  *Lý do:* Là mục tiêu chính đầu tiên được nêu rõ trong đề cương.
- [ ] Bố cục rõ ràng giúp khách hàng dễ dàng tìm kiếm thông tin sản phẩm.  
  *Lý do:* Đảm bảo khả năng tiếp cận thông tin nhanh chóng khi mua sắm.
- [ ] Chức năng duyệt danh sách sản phẩm theo danh mục sản phẩm công nghệ.  
  *Lý do:* Thao tác cơ bản nhất của khách hàng trên trang thương mại điện tử.
- [ ] Chức năng tìm kiếm sản phẩm trên giao diện.  
  *Lý do:* Tính năng cốt lõi giúp khách hàng nhanh chóng tìm thấy sản phẩm mong muốn.
- [ ] Chức năng xem thông tin chi tiết sản phẩm (hình ảnh, mô tả, thông số kỹ thuật, giá cả, tồn kho).  
  *Lý do:* Cung cấp dữ liệu cần thiết trước khi khách hàng nhấn mua.
- [ ] Chức năng đăng ký, đăng nhập và quản lý tài khoản / thông tin người dùng.  
  *Lý do:* Hỗ trợ đầy đủ vòng đời sử dụng tài khoản trên giao diện.
- [ ] Chức năng thêm sản phẩm vào giỏ hàng và quản lý giỏ hàng (cập nhật, xóa sản phẩm trong giỏ).  
  *Lý do:* Bắt buộc trong luồng mua sắm trực tuyến.
- [ ] Chức năng chọn mua và thanh toán đơn hàng.  
  *Lý do:* Chốt quy trình bán hàng trên website B2C.
- [ ] Chức năng quản lý sản phẩm (thông tin sản phẩm, danh mục, giá cả, số lượng hàng tồn kho) và quản lý đơn hàng.  
  *Lý do:* Đáp ứng trọn vẹn nghiệp vụ quản lý bán hàng trên giao diện.

---

## 2. SHOULD HAVE — Nên có trong V1.0

**Lý do phân loại chung:** Các hạng mục này không chặn luồng mua – bán tối thiểu ở giai đoạn phát triển lõi, nhưng rất cần thiết để hoàn thiện chất lượng trải nghiệm người dùng, tính năng phản hồi sản phẩm, khả năng tương thích đa thiết bị và đưa website lên môi trường truy cập thực tế đúng với mục tiêu *Kết quả dự kiến* của đề cương.

### Công nghệ (3 hạng mục)
- [ ] Cấu hình và tích hợp các thư viện phát triển giao diện của Flutter phục vụ xây dựng ứng dụng web.  
  *Lý do:* Nâng cao chất lượng thẩm mỹ, sự mượt mà và tốc độ hoàn thiện UI theo hướng giải quyết đã nêu.
- [ ] Thiết kế cấu trúc lưu trữ dữ liệu đánh giá sản phẩm.  
  *Lý do:* Chuẩn bị dữ liệu cho tính năng đánh giá sản phẩm sau khi dữ liệu sản phẩm/đơn hàng lõi đã ổn định.
- [ ] Sử dụng các trình duyệt web và thiết bị khác nhau để kiểm thử khả năng hiển thị, tương thích và hoạt động của website.  
  *Lý do:* Đảm bảo kết quả dự kiến về tính tương thích đa trình duyệt và đa thiết bị trước khi bàn giao V1.0.

### Hạ tầng và API (4 hạng mục)
- [ ] Lựa chọn và cấu hình gói/môi trường hosting để triển khai website hoàn chỉnh.  
  *Lý do:* Cần thiết để đưa hệ thống từ môi trường phát triển cục bộ lên môi trường trực tuyến.
- [ ] Triển khai (deploy) mã nguồn front-end Flutter Web, back-end PHP và cơ sở dữ liệu lên hosting.  
  *Lý do:* Đáp ứng kết quả dự kiến: website đã được triển khai hoàn chỉnh.
- [ ] Kiểm tra khả năng truy cập công khai, đảm bảo website hoạt động ổn định và an toàn cho trải nghiệm mua sắm trực tuyến.  
  *Lý do:* Xác nhận hệ thống vận hành tin cậy sau khi triển khai thực tế.
- [ ] Xây dựng xử lý/API gửi và hiển thị đánh giá sản phẩm.  
  *Lý do:* Bổ sung tính năng tương tác tin cậy cho người mua sau khi luồng đặt hàng lõi hoạt động.

### Giao diện UI (3 hạng mục)
- [ ] Thiết kế giao diện tương thích (responsive) trên nhiều kích thước màn hình, thiết bị và trình duyệt web khác nhau.  
  *Lý do:* Nâng cao trải nghiệm người dùng trên nhiều thiết bị đúng như mô tả trong phần kết quả dự kiến.
- [ ] Áp dụng nhất quán các thư viện giao diện Flutter xuyên suốt toàn bộ website.  
  *Lý do:* Giúp website đạt tính chuyên nghiệp và đồng bộ về mặt thẩm mỹ.
- [ ] Chức năng đánh giá sản phẩm.  
  *Lý do:* Tăng độ tin cậy khi mua sắm trực tuyến, nhưng có thể triển khai ngay sau luồng mua hàng cốt lõi.

---

## 3. COULD HAVE — Có thể bổ sung nếu còn thời gian

**Lý do phân loại chung:** Nhóm hạng mục về kênh tương tác và hỗ trợ khách hàng (chat trực tuyến, hỗ trợ qua email hoặc điện thoại) thuộc phần *Các mục tiêu chính* trong đề cương nhằm tăng chất lượng dịch vụ hậu mãi/tư vấn. Tuy nhiên, nếu quỹ thời gian thực hiện V1.0 bị giới hạn, nhóm này có thể xếp ưu tiên triển khai sau khi toàn bộ luồng mua sắm, quản lý và đánh giá sản phẩm đã hoàn tất ổn định.

### Công nghệ (1 hạng mục)
- [ ] Thiết kế cấu trúc lưu trữ dữ liệu phục vụ tương tác/hỗ trợ khách hàng (chat trực tuyến, email/điện thoại nếu cần lưu trữ).  
  *Lý do:* Chỉ cần mở rộng thêm bảng/trường dữ liệu khi triển khai tính năng tương tác hỗ trợ khách hàng.

### Hạ tầng và API (1 hạng mục)
- [ ] Xây dựng xử lý/API hỗ trợ kênh tương tác khách hàng (chat trực tuyến, gửi/nhận thông tin hỗ trợ qua email hoặc điện thoại).  
  *Lý do:* Không làm gián đoạn luồng mua hàng chính nếu được bổ sung ở giai đoạn cuối của V1.0.

### Giao diện UI (2 hạng mục)
- [ ] Màn hình / khu vực tương tác và hỗ trợ khách hàng (chat trực tuyến, thông tin/biểu mẫu hỗ trợ qua email, điện thoại).  
  *Lý do:* Giao diện hỗ trợ bổ sung nhằm hoàn thiện trải nghiệm chăm sóc khách hàng khi còn thời gian.
- [ ] Chức năng tương tác và hỗ trợ khách hàng trên giao diện: chat trực tuyến, hỗ trợ qua email hoặc điện thoại.  
  *Lý do:* Gia tăng giá trị hỗ trợ người dùng nhưng không phải điều kiện tiên quyết để thực hiện giao dịch mua bán cơ bản.

---

## 4. WON'T HAVE — Chưa thực hiện trong V1.0

- **Hạng mục thuộc `CHECKLIST.md`:** `0/55` hạng mục.  
  *Lý do:* Toàn bộ 55 hạng mục trong [CHECKLIST.md](./CHECKLIST.md) đều được trích xuất trực tiếp từ phạm vi cam kết của đề cương gốc [TomTatDeCuongDATN.docx](./TomTatDeCuongDATN.docx), nên không loại bỏ hạng mục nào khỏi phạm vi tổng thể của đồ án.
- **Ranh giới chưa thực hiện trong V1.0:** Không tự ý mở rộng sang các chức năng, nền tảng hoặc công nghệ nằm ngoài đề cương gốc (ví dụ: không mở rộng phát triển ứng dụng di động native ngoài ứng dụng web trên nền tảng Flutter Web, không bổ sung thêm các tính năng ngoài danh sách đã xác định trong đề cương) để tránh dàn trải nguồn lực và đảm bảo hoàn thành đúng mục tiêu V1.0.
