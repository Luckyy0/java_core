```yaml
Difficulty: Easy
Prerequisites:
  - 277-Clean-Code
Estimated Reading Time: 15 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Đánh giá mức độ chuyên nghiệp và kinh nghiệm làm việc team)
Production Importance: High (Chuẩn mực bắt buộc trong các tập đoàn lớn)
Java Version:
  - All versions
```

# 285 - Luật Chơi Doanh Nghiệp (Enterprise Coding Guidelines) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Viết code ở trường Đại học rất khác với viết code ở Doanh nghiệp (Enterprise). Ở trường, code chạy được là 10 điểm. Ở doanh nghiệp, code chạy được nhưng không có Log, không có Test, không có Comments API, tên biến lộn xộn, bạn sẽ bị tạch ngay từ vòng Code Review (Đánh giá mã).

Bài học này tổng hợp các chuẩn mực phổ biến nhất mà các tập đoàn công nghệ áp dụng cho hệ thống Backend Java. Kết thúc bài học, bạn sẽ biết cách cấu trúc Package, cách in Log chuyên nghiệp, và quy trình Git Flow.

---

## 2. Tiêu Chuẩn Đặt Tên (Naming Conventions)

Java có các quy ước gắt gao (đã thành chuẩn mực công nghiệp) về chữ Hoa/Thường. Bạn vi phạm, lập tức bị đánh giá là "tay mơ".

1. **Class & Interface:** `UpperCamelCase`. Bắt buộc là danh từ. Ví dụ: `UserController`, `PaymentService`.
2. **Method & Biến (Variables):** `lowerCamelCase`. Phương thức phải là động từ. Ví dụ: `calculateTax()`, `totalAmount`.
3. **Hằng số (Constants):** Bắt buộc đánh dấu `static final`. Tất cả viết in HOA, cách nhau bằng dấu gạch dưới `UPPER_SNAKE_CASE`. Ví dụ: `MAX_LOGIN_RETRY`, `DEFAULT_TIMEOUT`.
4. **Package:** Toàn bộ chữ thường, không dùng dấu gạch dưới hay gạch ngang. Ví dụ: `com.company.project.payment`.

---

## 3. Nghệ Thuật Phân Chia Package (Package Packaging)

Có 2 trường phái cấu trúc source code chính:

### 1. Phân chia theo Tầng Công nghệ (Package by Layer) - Kiểu cũ
Gom tất cả các class có cùng chức năng công nghệ vào 1 folder.
```
com.company.app
├── controllers/ (Chứa UserController, OrderController)
├── services/    (Chứa UserService, OrderService)
├── repositories/(Chứa UserRepository, OrderRepository)
└── models/      (Chứa User, Order)
```
- *Nhược điểm:* Khi bạn muốn sửa tính năng "Order", bạn phải bung cả 4 cái thư mục ra, lục tìm 4 file nằm rải rác để sửa. Vi phạm sự gắn kết (High Cohesion).

### 2. Phân chia theo Tính năng Nghiệp vụ (Package by Feature) - Khuyên dùng
Gom tất cả các class phục vụ chung 1 tính năng (Feature/Domain) vào 1 folder. Kiến trúc Microservices cực kì thích kiểu này.
```
com.company.app
├── user/
│   ├── UserController.java
│   ├── UserService.java
│   └── UserRepository.java
├── order/
│   ├── OrderController.java
│   ├── OrderService.java
│   └── OrderRepository.java
```
- *Ưu điểm:* Tất cả nằm gọn trong 1 folder. Các class Service/Repository có thể để là `package-private` (không cần chữ public), giúp tăng tối đa tính Đóng gói (Encapsulation), không cho các feature khác gọi thẳng vào Database.

---

## 4. Nghệ Thuật Lưu Vết (Logging Best Practices)

Trong Doanh nghiệp, **TUYỆT ĐỐI CẤM DÙNG `System.out.println()`**. Lệnh này chạy cực chậm, chặn luồng (blocking I/O) và không thể phân loại, không thể tắt bật. Bạn BẮT BUỘC phải dùng thư viện Log (như `SLF4J` kết hợp với `Logback` hoặc `Log4j2`).

Mọi thư viện Log đều có 5 cấp độ (Levels). Bạn phải dùng đúng từng cấp độ:

1. **ERROR (Lỗi):** Lỗi nghiêm trọng khiến chức năng không chạy được. Khi in ra Error, hệ thống thường tự gửi tin nhắn Telegram/Email gọi Dev dậy lúc nửa đêm. Chỉ dùng khi có Exception (Bắt buộc phải in StackTrace).
   `log.error("Lỗi kết nối CSDL", e);`
2. **WARN (Cảnh báo):** Code vẫn chạy được, nhưng có gì đó sai sai, cần xem xét sau. (Ví dụ: Ổ cứng sắp đầy, User nhập mật khẩu sai 5 lần).
3. **INFO (Thông tin):** Những sự kiện chính của hệ thống. Dùng để xem luồng chảy của User. (Ví dụ: `log.info("User {} vừa đặt đơn hàng {}", userId, orderId);`). Đừng lạm dụng in quá nhiều INFO làm phình to ổ cứng.
4. **DEBUG (Gỡ lỗi):** Chứa các thông tin siêu chi tiết (như Payload của 1 Request, kết quả câu SQL) dùng để Dev debug khi hệ thống chạy sai. Trên môi trường Production, người ta thường TẮT cờ DEBUG đi để tiết kiệm ổ cứng.
5. **TRACE (Dấu vết):** Chi tiết đến từng biến vòng lặp. Ít dùng.

---

## 5. Quy Trình Làm Việc (Git Flow & Code Review)

Dev doanh nghiệp không bao giờ code thẳng lên nhánh `master` (hoặc `main`). Code thẳng lên `master` là tội ác.

**Git Flow cơ bản:**
1. Nhánh `master`: Là nhánh thiêng liêng, chứa code ĐANG CHẠY trên máy chủ thật (Production). Tuyệt đối cấm tự ý đẩy (push) code vào đây.
2. Sếp giao việc (Jira Ticket #123). Bạn từ nhánh `master` tự chẻ ra 1 nhánh mới tên là `feature/123-them-tinh-nang`. Bạn viết code, commit thoải mái trên nhánh này.
3. Khi xong việc, bạn đẩy nhánh đó lên Github/Gitlab và tạo một yêu cầu Gộp code (**Pull Request - PR** hoặc Merge Request).
4. **Code Review:** Lúc này, bạn tag tên ông Tech Lead hoặc các đồng nghiệp Senior vào. Họ sẽ soi từng dòng code của bạn trên Web, tìm Code Smells, tìm lỗi Bảo mật. Nếu thấy lỗi, họ comment bắt bạn sửa. Nếu code đẹp, họ ấn "Approve" (Phê duyệt).
5. Chỉ khi có người Approve, code của bạn mới được phép Gộp (Merge) ngược trở lại nhánh `master` và chuẩn bị đem đi Deploy.

---

## 6. Interview Questions

**1. [Lý Thuyết] Tại sao các công ty lớn lại đưa Code Review (Đánh giá mã) vào làm quy trình bắt buộc? Lợi ích của nó là gì?**
- **Giải thích**: 
  - **Bảo vệ hệ thống:** Phát hiện Bug, lỗ hổng bảo mật, lỗi logic trước khi nó kịp chạm vào môi trường Production.
  - **Đồng bộ hóa kiến thức (Knowledge Sharing):** Giúp toàn bộ các thành viên trong team đều biết hệ thống đang có những tính năng mới nào, code được viết ra sao. Tránh tình trạng "Silo" (Chỉ 1 người duy nhất biết đoạn code đó hoạt động thế nào, người đó nghỉ việc là sập dự án).
  - **Mentoring (Đào tạo):** Là cơ hội tốt nhất để các Senior chỉ dạy, truyền đạt tư duy Clean Code và Best Practices cho các Junior thông qua những dòng comment thực tế trên chính đoạn code họ vừa viết.

**2. [Thực chiến] Bạn sử dụng thư viện SLF4J để ghi log. Thay vì viết `log.debug("Data is: " + data);`, tại sao chuẩn mực doanh nghiệp lại bắt buộc bạn phải viết là `log.debug("Data is: {}", data);`?**
- **Giải thích**: Vấn đề nằm ở Hiệu năng (Performance).
Nếu bạn dùng nối chuỗi (`"Data is: " + data`), phép tính nối chuỗi này LUÔN LUÔN BỊ THỰC THI (tốn CPU và cấp phát chuỗi mới trong RAM) trước khi hàm `debug()` được gọi, BẤT KỂ môi trường hiện tại đang bật hay tắt chế độ DEBUG.
Nếu hệ thống ở Production đang cấu hình là INFO, hàm `debug()` cuối cùng cũng không in ra gì cả, nhưng cái giá của phép nối chuỗi thì đã bị trả (Lãng phí vô ích).
Nếu dùng Parameterized Logging (dùng cặp ngoặc nhọn `{}`), hàm `debug()` sẽ được gọi ngay lập tức. Bên trong hàm `debug()`, nó sẽ kiểm tra cờ (Log level). Nếu cờ DEBUG đang TẮT, hàm sẽ kết thúc ngay (Chi phí = 0). Chỉ khi cờ DEBUG BẬT, nó mới tiến hành chèn biến `data` vào chữ `{}` để in ra. Đây là sự tối ưu tuyệt vời của thư viện Log.

---

## 7. References & Cross References
- **See Also**: [277-Clean-Code.md](277-Clean-Code.md), [275-Code-Smells.md](275-Code-Smells.md)
- **Frameworks**: SLF4J, GitFlow Workflow.
