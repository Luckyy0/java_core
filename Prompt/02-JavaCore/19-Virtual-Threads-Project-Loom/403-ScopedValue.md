```yaml
Difficulty: Hard
Prerequisites:
  - 106-ThreadLocal
  - 400-Virtual-Threads
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Low (Tính năng cực mới)
Production Importance: High (Chuẩn mực mới thay thế ThreadLocal)
Java Version:
  - Java 21+ (Preview feature, cần --enable-preview)
```

# 403 - Người Thừa Kế Hoàn Hảo (Scoped Values) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong suốt 20 năm, **`ThreadLocal`** là vị vua thống trị việc truyền dữ liệu ẩn (Implicit context) giữa các hàm với nhau. Spring Boot dùng nó để lưu SecurityContext (Thông tin User đang đăng nhập), Hibernate dùng nó để lưu Transaction.

Nhưng `ThreadLocal` có 3 nhược điểm chí mạng:
1. **Khả năng thay đổi (Mutability):** Bất kỳ hàm nào cũng có thể gọi `threadLocal.set(newValue)` để ghi đè dữ liệu. Rất dễ sinh lỗi bảo mật nếu một hàm con tự ý đổi quyền User.
2. **Rò rỉ bộ nhớ (Memory Leak):** Nếu quên gọi `threadLocal.remove()`, dữ liệu sẽ kẹt lại trong Thread Pool mãi mãi, gây lỗi chéo giữa các Request.
3. **Chi phí kế thừa (Inheritance Overhead):** Khi dùng `InheritableThreadLocal` để truyền dữ liệu từ Luồng Mẹ sang Luồng Con, JVM phải COPY toàn bộ dữ liệu. Nếu Luồng Mẹ tạo ra 10.000 Virtual Threads con, việc Copy này ngốn hàng GB RAM vô ích.

Để dọn đường cho hàng triệu Virtual Threads, Project Loom mang đến **Scoped Values (JEP 446)** — một thiết kế hiện đại, bất biến (Immutable) và siêu tiết kiệm RAM để thay thế `ThreadLocal`.

Kết thúc bài học, bạn sẽ hiểu cơ chế hoạt động của `ScopedValue` và vì sao nó sẽ tiễn `ThreadLocal` vào viện bảo tàng.

---

## 2. Cách Dùng Scoped Value

Mô hình của Scoped Value xoay quanh phương thức tĩnh `ScopedValue.where(biến, giá trị)`.

```java
public class SecurityFramework {
    // 1. Khai báo một ScopedValue tĩnh (Giống ThreadLocal)
    public static final ScopedValue<String> LOGGED_IN_USER = ScopedValue.newInstance();

    public void handleRequest() {
        // 2. Gắn giá trị "Lucky" vào biến LOGGED_IN_USER 
        //    CHỈ TRONG PHẠM VI của hàm runApplication()
        ScopedValue.where(LOGGED_IN_USER, "Lucky").run(() -> {
            runApplication();
        });
        
        // 3. Ra khỏi hàm run(), giá trị tự động biến mất! Không cần gọi remove().
    }

    private void runApplication() {
        // Gọi sâu xuống các tầng Service, Repository
        businessLogic();
    }

    private void businessLogic() {
        // 4. Lấy giá trị ra dùng
        if (LOGGED_IN_USER.isBound()) {
            System.out.println("User hiện tại là: " + LOGGED_IN_USER.get()); // Lucky
        }
    }
}
```

---

## 3. Ba Sức Mạnh Vượt Trội Của Scoped Value

**1. Bất Biến (Immutable - One-way Data Flow)**
Một khi `ScopedValue.where()` đã chạy, KHÔNG CÓ CÁCH NÀO để hàm con (như `businessLogic`) thay đổi giá trị đó. Class `ScopedValue` KHÔNG có phương thức `set()`. 
Dữ liệu chỉ chảy một chiều từ trên xuống dưới (Top-down). Muốn đổi giá trị cho một hàm con sâu hơn, Luồng Mẹ phải chủ động tạo một khối `where()` lồng nhau (Re-bind). Điều này mang lại sự an toàn bảo mật tuyệt đối.

**2. Vòng Đời Rõ Ràng (Tạm biệt Rò rỉ bộ nhớ)**
Vì giá trị chỉ tồn tại TRONG PHẠM VI khối lệnh `.run()`, khi khối lệnh kết thúc, JVM lập tức hủy liên kết. Lập trình viên không còn phải đau đầu nhớ gọi `.remove()` trong khối `finally` như thời `ThreadLocal` nữa. (Đây là một dạng thiết kế Structured).

**3. Tiết Kiệm RAM Tuyệt Đối (Không Cần Copy)**
Sức mạnh lớn nhất nằm ở khả năng kết hợp với **Structured Concurrency (Bài 402)**.
Khi bạn khởi tạo các luồng con bằng `StructuredTaskScope` bên trong một khối `ScopedValue.where()`, TẤT CẢ các luồng con sẽ TỰ ĐỘNG đọc chung cái Scoped Value của Luồng Mẹ.
JVM **KHÔNG COPY** đối tượng đó sang từng luồng con (như `InheritableThreadLocal`). Dù bạn có tạo 10.000 Virtual Threads con, chúng chỉ đọc duy nhất 1 tham chiếu từ Luồng Mẹ. Vừa tiết kiệm CPU, vừa tiết kiệm RAM.

---

## 4. Re-binding (Ghi Đè Tạm Thời)

Dù không có hàm `.set()`, bạn vẫn có thể ghi đè giá trị cho một phạm vi nhỏ hơn bằng cách lồng các lệnh `where()`:

```java
ScopedValue.where(X, "A").run(() -> {
    System.out.println(X.get()); // In ra "A"

    // Gọi một hàm nội bộ cần chạy với quyền "B"
    ScopedValue.where(X, "B").run(() -> {
        System.out.println(X.get()); // In ra "B"
    });

    // Ra khỏi khối con, X tự động trở lại thành "A"
    System.out.println(X.get()); // In ra "A"
});
```

Cơ chế này giống y hệt Shadowing (Che khuất biến) của biến cục bộ.

---

## 5. Interview Questions

**1. [Kiến Trúc] Tôi đang bảo trì một dự án Spring Boot khổng lồ dùng `ThreadLocal` khắp nơi để lưu TenantID. Khi nâng cấp lên Java 21, tôi có BẮT BUỘC phải đập bỏ `ThreadLocal` để chuyển sang `ScopedValue` nếu muốn dùng Virtual Threads không?**
- **Giải thích**: 
**KHÔNG BẮT BUỘC**, nhưng **ĐƯỢC KHUYẾN KHÍCH MẠNH MẼ**.
Virtual Threads VẪN HỖ TRỢ ĐẦY ĐỦ `ThreadLocal` để đảm bảo tương thích ngược 100%. Spring Boot cũ của bạn vẫn chạy bình thường với Virtual Threads.
TUY NHIÊN, nếu bạn cấu hình dự án tạo ra hàng triệu Virtual Threads, và mỗi luồng đều nhồi nhét những Object khổng lồ vào `ThreadLocal` (hoặc tệ hơn là `InheritableThreadLocal`), bạn sẽ gặp rủi ro **Tràn bộ nhớ Heap (OutOfMemoryError)** do số lượng Object bị Copy/Lưu trữ quá nhiều.
Nếu chỉ làm API thông thường (mỗi lúc 5000-10000 luồng), `ThreadLocal` vẫn trụ được. Về lâu dài, Spring Framework cũng đang trong quá trình chuyển đổi nội bộ từ `ThreadLocal` sang `ScopedValue`.

---

## 6. References & Cross References
- **See Also**: [106-ThreadLocal.md](106-ThreadLocal.md), [402-Structured-Concurrency.md](402-Structured-Concurrency.md).
- **Concept**: Scoped Value, Implicit Context, One-way Data Flow, Re-binding, ThreadLocal replacement.
