```yaml
Difficulty: Easy
Prerequisites:
  - 384-Requires
Estimated Reading Time: 5 min
Estimated Practice Time: 0 min
Interview Frequency: Medium
Production Importance: High
Java Version:
  - Java 9+
```

# 385 - Hàng Rào Xuất Khẩu (exports) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu `requires` là danh sách "Tao cần gì" (Nhập khẩu). Thì `exports` là danh sách "Tao cho phép bên ngoài xài gì" (Xuất khẩu).

Đây chính là trái tim của tính năng **Strong Encapsulation (Đóng Gói Cứng Rắn)** mà JPMS mang lại. Lần đầu tiên trong lịch sử Java, bạn có thể khai báo một class `public` nhưng vẫn **CẤM HOÀN TOÀN** mọi Module bên ngoài truy cập. Điều mà `package-private` (access modifier mặc định) trước đây không thể làm triệt để.

Kết thúc bài học, bạn sẽ phân biệt được `exports` toàn diện (Mở cửa cho tất cả) và `exports ... to ...` (Mở cửa có chọn lọc).

---

## 2. `exports` Toàn Diện

```java
module com.lucky.core {
    exports com.lucky.core.api;    // Mở cửa cho MỌI Module trên đời
    exports com.lucky.core.model;  // Mở cửa cho MỌI Module trên đời
}
```

Bất kỳ Module nào `requires com.lucky.core;` đều có thể `import` và sử dụng tất cả các class `public` nằm trong 2 Package trên.

Nhưng nếu Module `com.lucky.core` còn chứa một Package thứ ba là `com.lucky.core.internal` (Với class `SecretHelper.java` bên trong), Package này KHÔNG CÓ trong dòng `exports`, nên:
- Biên dịch: `import com.lucky.core.internal.SecretHelper;` → **Lỗi Compilation!** Trình biên dịch từ chối ngay.
- Runtime: Dù cố chấp dùng Reflection để truy cập, JVM vẫn ném `IllegalAccessError`.

---

## 3. `exports ... to ...` (Xuất Khẩu Có Chọn Lọc / Qualified Exports)

Đôi khi bạn không muốn mở cửa Package cho tất cả, mà chỉ mở cửa cho MỘT VÀI "đối tác đáng tin cậy" cụ thể.

```java
module com.lucky.core {
    exports com.lucky.core.api;                           // Mở cho MỌI NGƯỜI
    exports com.lucky.core.internal to com.lucky.service; // CHỈ mở cho Module service
}
```

**Ứng dụng thực tế:**
- Bạn viết một thư viện mã nguồn mở. Bạn có các class nội bộ (Helpers, Utilities) mà bạn dùng chung giữa các Module con của chính bạn. Bạn không muốn người dùng bên ngoài nhìn thấy chúng (Vì bạn có thể đổi tên/xóa bất cứ lúc nào mà không cần thông báo). Nhưng các Module anh em trong dự án của bạn vẫn cần dùng chung.
- Lúc này, `exports ... to ...` giúp bạn mở một "Đường hầm bí mật" chỉ giữa các Module nội bộ, trong khi khóa chặt cửa đối với thế giới bên ngoài.

---

## 4. Bảng So Sánh Tổng Hợp: Khả Năng Truy Cập

| Tình huống | Pre-Java-9 (Classpath) | Java 9+ (JPMS) |
|---|---|---|
| Class `public` trong Package ĐƯỢC exports | Truy cập bình thường | Truy cập bình thường |
| Class `public` trong Package KHÔNG exports | Truy cập bình thường (!) | **BỊ CHẶN cứng** |
| Class `package-private` (Không có modifier) | Chỉ class cùng Package thấy | Chỉ class cùng Package thấy |
| Truy cập qua Reflection vào class private | Thành công (Dùng `setAccessible(true)`) | **BỊ CHẶN** (Trừ khi dùng `opens`) |

---

## 5. Interview Questions

**1. [Thiết Kế] Tôi có một thư viện chứa 5 Package. 3 Package là API công khai (Dành cho người dùng). 2 Package là nội bộ (Utils và Helpers). Tôi nên cấu hình `module-info.java` như thế nào cho đúng chuẩn "High Cohesion, Low Coupling"?**
- **Giải thích**: 
Nguyên tắc là: **Chỉ exports ĐÚNG CÁI NGƯỜI DÙNG CẦN. Giữ kín mọi thứ còn lại.**
```java
module com.lucky.library {
    exports com.lucky.library.api;      // API chính
    exports com.lucky.library.model;    // Data classes (DTO)
    exports com.lucky.library.exception; // Custom exceptions
    // com.lucky.library.util → KHÔNG exports (Nội bộ)
    // com.lucky.library.helper → KHÔNG exports (Nội bộ)
}
```
Người dùng thư viện chỉ thấy 3 Package public. Nếu sau này bạn đổi hoàn toàn cấu trúc của Package `util` (Đổi tên class, xóa hàm), không một ai ngoài Module bạn bị ảnh hưởng. Đây là hiện thực hóa triệt để nguyên tắc **Information Hiding (Che Giấu Thông Tin)** của OOP.

---

## 6. References & Cross References
- **See Also**: [384-Requires.md](384-Requires.md), [386-Opens.md](386-Opens.md).
- **Concept**: exports, Qualified Exports, Strong Encapsulation, Information Hiding.
