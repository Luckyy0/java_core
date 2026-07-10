```yaml
Difficulty: Medium
Prerequisites:
  - 383-module-info
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Medium
Production Importance: High
Java Version:
  - Java 9+
```

# 384 - Lời Tuyên Bố Phụ Thuộc (requires) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Khi bạn viết `import java.sql.Connection;` trong file Java, đó là bạn đang nói cho TRÌNH BIÊN DỊCH biết bạn cần class `Connection`. Nhưng ai nói cho JVM biết rằng toàn bộ Module `java.sql` phải được load lên?

Câu trả lời là từ khóa **`requires`** trong file `module-info.java`. Nó đóng vai trò "Danh sách hàng nhập khẩu" chính thức mà Module của bạn phải khai báo.

Kết thúc bài học, bạn sẽ phân biệt được 3 biến thể: `requires`, `requires transitive`, và `requires static`.

---

## 2. `requires` Cơ Bản (Phụ Thuộc Bắt Buộc)

```java
module com.lucky.app {
    requires java.sql;      // Bắt buộc có Module JDBC lúc khởi động
    requires java.logging;  // Bắt buộc có Module Logging lúc khởi động
}
```

**Ý nghĩa:** Nếu JVM tìm không thấy Module `java.sql` lúc khởi động, nó sẽ từ chối chạy ngay lập tức. Không chờ đến khi code gọi tới `Connection` mới văng lỗi. Lỗi bị bắt Sớm (Fail-Fast).

---

## 3. `requires transitive` (Phụ Thuộc Bắc Cầu)

Đây là biến thể quan trọng nhất, và cũng là chỗ nhiều người bối rối nhất.

**Tình huống:** Bạn có 3 Module:
- `com.lucky.core` chứa class `User`.
- `com.lucky.service` phụ thuộc vào `com.lucky.core` (Dùng class `User` trong API của nó).
- `com.lucky.app` phụ thuộc vào `com.lucky.service`.

Giả sử `com.lucky.service` có một hàm Public như sau:
```java
public User findUserById(int id) { ... } // Trả về kiểu User từ Module core
```

Nếu `com.lucky.service` chỉ khai báo `requires com.lucky.core;` (không có `transitive`), thì khi `com.lucky.app` gọi hàm `findUserById()`, nó sẽ nhận được một Object kiểu `User`, nhưng nó KHÔNG BIẾT class `User` là gì (Vì nó chưa khai báo phụ thuộc vào `com.lucky.core`). Kết quả: **Lỗi biên dịch!**

**Giải pháp:** Trong `module-info.java` của `com.lucky.service`, khai báo:
```java
module com.lucky.service {
    requires transitive com.lucky.core; 
    // "Bất kỳ ai phụ thuộc vào tao (service), 
    //  thì CŨNG TỰ ĐỘNG phụ thuộc vào core luôn, khỏi phải khai lại!"
}
```

Nhờ từ khóa `transitive`, Module `com.lucky.app` chỉ cần `requires com.lucky.service;` là đủ, nó sẽ tự động "thấy" được cả class `User` từ `com.lucky.core`. Giống như hiệu ứng Domino.

---

## 4. `requires static` (Phụ Thuộc Tùy Chọn / Compile-time Only)

Đây là biến thể dành cho các thư viện FRAMEWORK.

**Tình huống:** Bạn viết thư viện Logging. Nếu dự án có thêm thư viện `SLF4J`, bạn muốn tận dụng SLF4J. Nếu không có, bạn sẽ tự dùng `System.out` để in log (Fallback gracefully).

```java
module com.lucky.logging {
    requires static org.slf4j; 
    // "Tao THÍCH có SLF4J, nhưng nếu không có thì cũng kệ, tao tự xử."
}
```

**Ý nghĩa:**
- **Compile-time:** Trình biên dịch (`javac`) sẽ TÌM Module `org.slf4j` để biên dịch. Nếu không có, nó sẽ báo lỗi.
- **Runtime:** JVM KHÔNG BẮT BUỘC phải tìm thấy Module `org.slf4j`. Nếu không có, JVM vẫn khởi động bình thường. Nhưng nếu code lúc runtime gọi class của SLF4J mà nó không có mặt, sẽ văng `NoClassDefFoundError`. Lập trình viên phải tự code `if` kiểm tra trước khi gọi.

---

## 5. Interview Questions

**1. [Kiến Trúc] Giả sử Module A `requires` Module B, Module B `requires` Module C. Nếu Module A muốn dùng class từ Module C, A có cần khai báo `requires com.c` không?**
- **Giải thích**: 
CÓ! Trong JPMS, phụ thuộc mặc định **KHÔNG CÓ TÍNH BẮC CẦU**. 
A chỉ biết B, A không biết C (Dù B biết C). Nếu A muốn dùng class của C, A phải tự khai báo `requires com.c;` trong `module-info.java` của chính A.
Ngoại lệ DUY NHẤT: Nếu B khai báo `requires transitive com.c;`, lúc đó A sẽ tự động thấy C mà không cần khai lại.
Quy tắc vàng: Nếu class của Module phụ thuộc (B) xuất hiện trong API công khai (Hàm public trả về kiểu từ C), thì B BẮT BUỘC phải dùng `requires transitive`. Nếu chỉ dùng nội bộ (Private), thì `requires` thường là đủ.

---

## 6. References & Cross References
- **See Also**: [383-module-info.md](383-module-info.md), [385-Exports.md](385-Exports.md).
- **Concept**: requires, requires transitive, requires static, Module Dependencies.
