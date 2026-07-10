```yaml
Difficulty: Hard
Prerequisites:
  - 387-Uses
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: Medium (Dành cho thiết kế Plugin Architecture)
Java Version:
  - Java 9+
```

# 388 - Nhà Cung Cấp Dịch Vụ (provides ... with ...) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Ở Bài 387, bạn đã hiểu khái niệm `uses` (Người tiêu dùng khai báo "Tao cần dịch vụ X"). Bây giờ là lúc phía bên kia — Nhà cung cấp — đứng lên nói: *"Tao có hàng! Tao hiện thực Interface X bằng Class Y."*

Từ khóa **`provides ... with ...`** cho phép một Module khai báo rằng nó CUNG CẤP (Implement) một Service Interface cụ thể.
Kết thúc bài học, bạn sẽ nắm được cú pháp, và hiểu tại sao class hiện thực (Implementation) KHÔNG CẦN phải `exports`.

---

## 2. Cú Pháp Đầy Đủ

**Module Plugin (Nhà Cung cấp VNPay):**
```java
module com.lucky.vnpay {
    requires com.lucky.api; // Phụ thuộc vào Module chứa Interface PaymentGateway

    provides com.lucky.api.PaymentGateway 
        with com.lucky.vnpay.internal.VNPayGatewayImpl;
    // "Tao cung cấp hiện thực cho Interface PaymentGateway,
    //  bằng class VNPayGatewayImpl nằm trong Package internal của tao."
}
```

**Đặc biệt lưu ý:** Class `VNPayGatewayImpl` nằm trong Package `com.lucky.vnpay.internal`. Package này **KHÔNG HỀ XUẤT HIỆN** trong bất kỳ dòng `exports` nào! 
Điều này có nghĩa là: 
- Không ai bên ngoài biết tên class `VNPayGatewayImpl`. 
- Không ai có thể `import` nó hay gọi `new VNPayGatewayImpl()`.
- Chỉ có JVM (Thông qua `ServiceLoader`) mới có quyền bí mật khởi tạo nó.

Đây là một thiết kế cực kỳ thanh lịch: **Người tiêu dùng chỉ nhìn thấy Interface, không bao giờ biết Implementation cụ thể là ai.** Đúng nguyên tắc "Chương trình theo Interface, không chương trình theo Implementation" (Program to an Interface, not an Implementation).

---

## 3. Một Service — Nhiều Nhà Cung Cấp

Sức mạnh thực sự của SPI nằm ở đây. Bạn có thể có NHIỀU Module Plugin cùng `provides` cho cùng 1 Interface:

**Module VNPay:**
```java
module com.lucky.vnpay {
    provides com.lucky.api.PaymentGateway with com.lucky.vnpay.VNPayImpl;
}
```

**Module ZaloPay:**
```java
module com.lucky.zalopay {
    provides com.lucky.api.PaymentGateway with com.lucky.zalopay.ZaloPayImpl;
}
```

Khi ứng dụng chính gọi `ServiceLoader.load(PaymentGateway.class)`, nó sẽ nhận được một danh sách (Iterator) chứa CẢ `VNPayImpl` lẫn `ZaloPayImpl`. Ứng dụng tự chọn cái nào phù hợp (Dựa vào cấu hình, annotation, hay tên class).

---

## 4. Ví Dụ Thực Tế: JDBC Driver

Mẫu SPI quen thuộc nhất mà bạn đã xài hàng ngày chính là **JDBC Driver**.
- Interface: `java.sql.Driver`.
- Module `java.sql` khai báo: `uses java.sql.Driver;`.
- Module `com.mysql.cj` (MySQL Connector/J) khai báo: `provides java.sql.Driver with com.mysql.cj.jdbc.Driver;`.
- Module `org.postgresql.jdbc` (PostgreSQL) khai báo: `provides java.sql.Driver with org.postgresql.Driver;`.

Khi bạn gọi `DriverManager.getConnection("jdbc:mysql://...")`, bên trong, Java dùng `ServiceLoader` tìm tất cả class nào `provides java.sql.Driver`, rồi hỏi từng cái: "Ê, URL này có phải của mày không?". MySQL Driver trả lời: "Của tao!" và được chọn.

---

## 5. Interview Questions

**1. [Kiến Trúc] Trước Java 9, cơ chế SPI cũ yêu cầu tạo file text ở thư mục `META-INF/services/`. JPMS thay đổi cơ chế này như thế nào? Cái nào tốt hơn?**
- **Giải thích**: 
Trước Java 9, để đăng ký một Service Provider, bạn phải:
1. Tạo file `META-INF/services/com.lucky.api.PaymentGateway` (Tên file = Tên Interface).
2. Bên trong file ghi tên class Implementation: `com.lucky.vnpay.VNPayGateway`.
Cơ chế này hoạt động nhưng có 3 nhược điểm lớn:
- File text dễ bị gõ sai tên class mà không có kiểm tra lỗi lúc biên dịch.
- Không có kiểm tra xem class Implementation có thực sự hiện thực Interface đó hay không.
- File nằm lẻ loi trong thư mục tài nguyên, dễ bị quên, khó maintain.

JPMS chuyển toàn bộ khai báo vào `module-info.java`:
- Trình biên dịch (`javac`) sẽ KIỂM TRA TẠI THỜI ĐIỂM BIÊN DỊCH rằng `VNPayGateway` có thực sự implements `PaymentGateway` hay không. Nếu không, lỗi bật ra ngay!
- Mọi thứ tập trung ở một file duy nhất, dễ đọc, dễ quản lý.

---

## 6. References & Cross References
- **See Also**: [387-Uses.md](387-Uses.md), [389-ServiceLoader.md](389-ServiceLoader.md).
- **Concept**: provides...with, Service Provider, SPI, JDBC Driver Discovery.
