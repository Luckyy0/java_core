```yaml
Difficulty: Medium
Prerequisites:
  - 382-Module-System
Estimated Reading Time: 10 min
Estimated Practice Time: 15 min (Tạo thử module-info.java)
Interview Frequency: Medium
Production Importance: High (File cấu hình trung tâm của JPMS)
Java Version:
  - Java 9+
```

# 383 - Bản Khai Sinh Của Module (module-info.java) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Để biến một mớ Package hỗn loạn thành một Module có tổ chức, bạn phải tạo ra một file đặc biệt tên là **`module-info.java`**. File này đặt ở thư mục GỐC (Root) của Source Code, cùng cấp với các thư mục Package.

Nếu ví Module là một Quốc gia, thì `module-info.java` chính là bản Hiến Pháp, trong đó ghi rõ:
- Quốc gia này tên gì?
- Quốc gia này phụ thuộc vào ai (Imports)?
- Quốc gia này xuất khẩu hàng hóa gì (Exports)?

Kết thúc bài học, bạn sẽ biết cách viết file `module-info.java` với cú pháp chính xác, và hiểu cấu trúc thư mục dự án khi sử dụng Module.

---

## 2. Cú Pháp Cơ Bản

File `module-info.java` sử dụng một bộ từ khóa đặc biệt RIÊNG CHO NÓ (Không dùng ở đâu khác trong Java):

```java
// File: module-info.java (Đặt tại thư mục gốc src/)
module com.lucky.core {
    // 1. Khai báo phụ thuộc: Module này CẦN gì để chạy?
    requires java.sql;        // Cần Module JDBC
    requires java.logging;    // Cần Module Logging

    // 2. Khai báo xuất khẩu: Module này CHO PHÉP bên ngoài xài Package nào?
    exports com.lucky.core.api;       // Mở cửa Package API cho toàn thế giới
    exports com.lucky.core.model;     // Mở cửa Package Model

    // 3. Các Package KHÔNG được liệt kê ở exports => TỰ ĐỘNG BỊ KHÓA KÍN!
    // Ví dụ: com.lucky.core.internal => Không ai ngoài Module này truy cập được
}
```

**Quy tắc đặt tên Module:**
- Tên Module tuân thủ quy ước đặt tên Package đảo ngược domain (Reverse DNS): `com.lucky.core`, `org.hibernate.orm`.
- Tên Module phải là DUY NHẤT trên toàn hệ thống. Nếu 2 Module trùng tên, JVM từ chối khởi động.

---

## 3. Cấu Trúc Thư Mục Dự Án

Khi chuyển sang dùng Module, cấu trúc thư mục của bạn sẽ có thêm một tầng bao bọc:

```
my-project/
│
├── src/
│   ├── module-info.java          ← BẢN KHAI SINH nằm ở đây
│   │
│   ├── com/lucky/core/
│   │   ├── api/
│   │   │   └── UserService.java      ← public class, ĐƯỢC exports
│   │   ├── model/
│   │   │   └── User.java             ← public class, ĐƯỢC exports
│   │   └── internal/
│   │       └── SecretHelper.java      ← public class, KHÔNG exports → Bị ẩn!
│   │
│   └── ...
│
└── pom.xml (hoặc build.gradle)
```

**Điểm mấu chốt:** Dù `SecretHelper.java` khai báo là `public class`, nhưng vì Package `com.lucky.core.internal` KHÔNG xuất hiện trong dòng `exports` của `module-info.java`, nên mọi Module bên ngoài đều KHÔNG THỂ truy cập nó. Nếu cố tình `import`, trình biên dịch (`javac`) sẽ TỪ CHỐI BIÊN DỊCH ngay tại chỗ. Đây là sự khác biệt cốt lõi so với thời đại Pre-Java-9.

---

## 4. Module `java.base` - Người Mẹ Bất Tử

Mọi Module trong Java đều MẶC ĐỊNH phụ thuộc vào Module `java.base` (Chứa `java.lang.Object`, `java.lang.String`, `java.util.*`...).
Bạn **KHÔNG CẦN** và **KHÔNG NÊN** viết dòng `requires java.base;`. JVM tự động hiểu. Nó giống như mọi con người sinh ra đều tự động cần Oxy để thở, bạn không cần khai báo.

---

## 5. Từ Khóa Đặc Biệt: `requires`, `exports`, `opens`, `uses`, `provides`

File `module-info.java` hỗ trợ 5 từ khóa chính. Bài học này chỉ giới thiệu tổng quan, các bài tiếp theo (384 đến 388) sẽ đi sâu vào từng cái:

| Từ Khóa | Mục Đích | Ví Dụ |
|---------|---------|-------|
| `requires` | Khai báo phụ thuộc (Tao cần Module X) | `requires java.sql;` |
| `exports` | Xuất khẩu Package (Cho bên ngoài xài) | `exports com.lucky.api;` |
| `opens` | Mở cửa cho Reflection (Cho thư viện Framework xài) | `opens com.lucky.model to com.fasterxml.jackson.databind;` |
| `uses` | Khai báo tiêu dùng Service (Tao sẽ dùng Interface X) | `uses com.lucky.spi.PaymentGateway;` |
| `provides` | Cung cấp Service (Tao hiện thực Interface X bằng Class Y) | `provides com.lucky.spi.PaymentGateway with com.lucky.impl.VNPayGateway;` |

---

## 6. Interview Questions

**1. [Kiến Trúc] Nếu tôi không tạo file `module-info.java` trong dự án Java 9+ của mình, chuyện gì sẽ xảy ra? Ứng dụng có chạy được không?**
- **Giải thích**: 
Ứng dụng vẫn chạy bình thường! Java 9 cực kỳ khéo léo trong việc tương thích ngược (Backward Compatibility).
Nếu một file JAR không chứa `module-info.class`, JVM sẽ tự động coi nó là một **Unnamed Module (Module Vô Danh)**. 
Module Vô Danh có đặc quyền tuyệt đối:
- Nó tự động `requires` TẤT CẢ các Module trên hệ thống (Không cần khai báo).
- Mọi Package bên trong nó tự động `exports` và `opens` cho toàn thế giới (Giống hệt cơ chế Classpath cũ).
Đây là lý do vì sao ứng dụng Spring Boot viết từ thời Java 8 vẫn chạy ngon lành trên Java 17 mà không cần sửa một dòng code nào. Chỉ khi bạn chủ động tạo `module-info.java`, bạn mới bước vào thế giới Module có luật lệ nghiêm ngặt.

---

## 7. References & Cross References
- **See Also**: [382-Module-System.md](382-Module-System.md), [384-Requires.md](384-Requires.md).
- **Concept**: module-info.java, Module Declaration, Unnamed Module, java.base.
