```yaml
Difficulty: Hard
Prerequisites:
  - 385-Exports
  - Hiểu cơ bản về Reflection
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: High (Hỏi về lỗi InaccessibleObjectException khi dùng Spring/Hibernate)
Production Importance: Extreme (Nguyên nhân hàng đầu gây Crash khi Upgrade từ Java 8 lên Java 11+)
Java Version:
  - Java 9+
```

# 386 - Cánh Cửa Dành Cho Framework (opens) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Từ khóa `exports` (Bài 385) mở cửa cho người dùng NHÌN THẤY và GỌI TRỰC TIẾP các class public từ code.
Nhưng nhiều thư viện Java Framework (Như Spring, Hibernate, Jackson) lại KHÔNG gọi class của bạn từ code thông thường. Chúng gọi qua cơ chế **Reflection** (Bài 146): Lén lút đọc/sửa các biến `private` bên trong Object của bạn mà không cần hàm Getter/Setter.

JPMS mặc định **CHẶN CỨNG Reflection** vào các Package chưa được khai báo. Khi bạn nâng cấp từ Java 8 lên Java 11, điều đầu tiên xảy ra thường là lỗi:
`java.lang.reflect.InaccessibleObjectException: Unable to make field private final ... accessible`

Từ khóa **`opens`** sinh ra để giải quyết chính xác vấn đề này.
Kết thúc bài học, bạn sẽ phân biệt rõ ràng `exports` (Cho code thường) vs `opens` (Cho Reflection), và cách dùng cờ `--add-opens` khi cấp cứu.

---

## 2. `exports` vs `opens` — Chìa Khóa Khác Nhau

| Tính năng | `exports` | `opens` |
|---|---|---|
| Cho phép `import` class public | ✅ Có | ❌ Không (Trừ khi kết hợp exports) |
| Cho phép truy cập Compile-time | ✅ Có | ❌ Không |
| Cho phép Reflection vào `private` fields | ❌ Không | ✅ Có |
| Mục đích | Dùng từ code bình thường | Dùng cho Framework (Spring, Jackson, JPA) |

**Tóm lại:**
- `exports`: Mở Cửa Trước (Front Door) — Cho khách tự bước vào qua lối chính.
- `opens`: Mở Cửa Sau (Back Door) — Cho Framework lẻn vào phòng riêng đọc trộm dữ liệu.

---

## 3. Cú Pháp

```java
module com.lucky.app {
    // Cho phép code bên ngoài import class từ Package api
    exports com.lucky.app.api;

    // Cho phép Hibernate/JPA reflection vào Package entity (Đọc @Entity, @Column)
    opens com.lucky.app.entity;

    // Chỉ cho phép Jackson reflection (Không cho ai khác)
    opens com.lucky.app.dto to com.fasterxml.jackson.databind;
}
```

**Giải thích dòng cuối:**
Khi Jackson cần serialize/deserialize class `UserDTO` (Dùng annotation `@JsonProperty` để ánh xạ field `private String name`), nó phải gọi Reflection để truy cập biến `name` private. Nếu bạn không `opens` Package chứa `UserDTO` cho Jackson, nó sẽ tung lỗi `InaccessibleObjectException` ngay khi API gọi `ObjectMapper.readValue()`.

---

## 4. Biến Thể `open module` (Mở Toàn Bộ Module)

Nếu Module của bạn là một ứng dụng Spring Boot với hàng chục Entity và DTO nằm rải rác khắp nơi, việc `opens` từng Package một sẽ cực kỳ mệt mỏi.
Lúc này, bạn có thể dùng chiêu "Đầu hàng Toàn Diện":

```java
open module com.lucky.app {
    requires spring.boot;
    requires spring.data.jpa;
    exports com.lucky.app.api;
    // Toàn bộ Package trong Module này đều tự động opens cho Reflection
}
```

Từ khóa **`open`** đặt TRƯỚC chữ `module` sẽ mở cửa sau cho TẤT CẢ Package trong Module đó. Rất tiện cho ứng dụng cuối (Application Module), nhưng **KHÔNG NÊN** dùng cho thư viện (Library Module) vì mất luôn lợi thế đóng gói.

---

## 5. Cờ Cứu Sinh: `--add-opens` (Khi Không Sửa Được Source Code)

Khi bạn nâng cấp dự án Java 8 lên Java 11, đôi khi lỗi `InaccessibleObjectException` không phải do code CỦA BẠN, mà do một thư viện bên thứ 3 (Library cũ chưa hỗ trợ JPMS) lén lút dùng Reflection truy cập class nội bộ của JDK.

Lúc này, bạn không thể sửa source code của thư viện đó. Hãy dùng cờ JVM:
`java --add-opens java.base/java.lang=ALL-UNNAMED -jar myapp.jar`

**Giải nghĩa:** "Yêu cầu Module `java.base` mở Package `java.lang` cho Module Vô Danh (ALL-UNNAMED, tức là tất cả các JAR cũ trên Classpath)".
Đây là giải pháp "cấp cứu tạm thời". Về lâu dài, bạn nên nâng cấp thư viện lên phiên bản mới có hỗ trợ JPMS.

---

## 6. Interview Questions

**1. [Sự Cố] Khi nâng cấp ứng dụng Spring Boot từ Java 8 lên Java 17, tôi gặp lỗi `WARNING: An illegal reflective access operation has occurred`. Lỗi này là gì, và tại sao nó xuất hiện?**
- **Giải thích**: 
Đây là lời cảnh báo do JPMS phát ra khi một thư viện cũ (Chạy ở Unnamed Module) cố gắng dùng Reflection truy cập vào Package nội bộ của JDK.
- Trên Java 9-15: JVM chỉ IN CẢNH BÁO (Warning) nhưng VẪN CHO PHÉP (Để tương thích ngược).
- Từ Java 16 trở đi: JVM CHẶN CỨNG (Strong Encapsulation mặc định bật). Lỗi sẽ trở thành Exception thật sự, làm sập ứng dụng.
Nguyên nhân gốc rễ là thư viện cũ (Ví dụ thư viện CGLIB, ASM, Byte Buddy phiên bản cũ) cần `setAccessible(true)` để tạo Proxy Class. Giải pháp:
1. Nâng cấp thư viện lên phiên bản mới nhất.
2. Nếu không nâng cấp được, thêm cờ `--add-opens` vào script khởi động.

---

## 7. References & Cross References
- **See Also**: [385-Exports.md](385-Exports.md), [146-Reflection.md](../09-Reflection-and-Dynamic/146-Reflection.md).
- **Concept**: opens, Deep Reflection, InaccessibleObjectException, --add-opens, open module.
