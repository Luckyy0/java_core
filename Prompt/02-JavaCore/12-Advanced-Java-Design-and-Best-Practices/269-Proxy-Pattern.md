```yaml
Difficulty: Hard
Prerequisites:
  - 255-SOLID
  - 266-Decorator-Pattern
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: High (Rất hay hỏi khi bàn về cơ chế của Spring AOP / Hibernate)
Production Importance: Extreme (Nền tảng của Caching, Security và Lazy Loading)
Java Version:
  - All versions
```

# 269 - Kẻ Đóng Giả (Proxy Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Giám đốc công ty rất bận. Bạn không thể xông thẳng vào phòng giám đốc để ký giấy tờ. Bạn phải nộp qua cô Thư ký. Cô thư ký sẽ kiểm tra xem giấy tờ có hợp lệ không (Access Control). Nếu giám đốc đang ngủ, cô ấy bảo bạn đợi (Lazy Initialization). Cô Thư ký đóng vai trò là một **Proxy (Người đại diện)**.

Trong lập trình, **Proxy Pattern** (Nhóm Cấu trúc - Structural) cung cấp một đối tượng đóng giả (Surrogate) làm đối tượng thật. Nó chèn mình vào giữa Client và Đối tượng thật để kiểm soát mọi luồng giao tiếp.

Kết thúc bài học, bạn sẽ phân biệt được 3 loại Proxy phổ biến nhất (Virtual, Protection, Caching) và hiểu nguyên lý đằng sau Spring AOP và Hibernate Lazy Loading.

---

## 2. Các Loại Proxy Phổ Biến

### 1. Virtual Proxy (Tải chậm - Lazy Loading)
Giả sử bạn có một ứng dụng xem văn bản chứa nhiều hình ảnh độ phân giải cao. Nếu tải hết ảnh lên RAM ngay từ đầu, app sẽ bị treo.
**Giải pháp:** Bọc cái Image thật bằng một cái Proxy. Proxy chỉ giữ cái Tên file. Khi nào người dùng cuộn chuột tới bức ảnh đó, Proxy mới đi khởi tạo cái Image thật và nạp vào RAM. (Đây chính là cách Hibernate dùng để tải các đối tượng `@OneToMany(fetch=LAZY)`).

### 2. Protection Proxy (Bảo vệ / Phân quyền)
Kiểm tra xem người gọi có đủ quyền (Quyền Admin) để thực thi hàm hay không, trước khi gọi xuống Database thật. (Đây là cách Spring Security `@PreAuthorize` hoạt động).

### 3. Caching Proxy (Bộ nhớ đệm)
Nếu kết quả gọi xuống hàm thật không thay đổi, Proxy sẽ lưu kết quả đó vào bộ nhớ. Lần gọi sau, Proxy trả luôn kết quả từ bộ nhớ mà không cần gọi hàm thật nữa. (Đây là cách Spring `@Cacheable` hoạt động).

---

## 3. Triển Khai Proxy Pattern Cơ Bản

Cấu trúc của Proxy và Đối tượng thật PHẢI CÙNG implements một Interface chung, để Client không phát hiện ra là mình đang nói chuyện với hàng giả.

**Bước 1: Interface chung**
```java
public interface Database {
    void deleteUser(String userId);
}
```

**Bước 2: Đối tượng thật (Real Subject)**
```java
public class RealDatabase implements Database {
    @Override
    public void deleteUser(String userId) {
        System.out.println("Đã xóa user " + userId + " khỏi DB thật.");
    }
}
```

**Bước 3: Người Đại Diện (Proxy)**
```java
public class DatabaseProxy implements Database {
    private RealDatabase realDb;
    private String currentUserRole;
    
    public DatabaseProxy(String role) {
        this.currentUserRole = role;
    }

    @Override
    public void deleteUser(String userId) {
        // KIỂM SOÁT QUYỀN TRUY CẬP (Protection Proxy)
        if (!"ADMIN".equals(currentUserRole)) {
            throw new SecurityException("Bạn không có quyền xóa user!");
        }
        
        // LAZY INITIALIZATION (Virtual Proxy)
        if (realDb == null) {
            realDb = new RealDatabase(); // Chỉ khởi tạo DB khi thực sự cần
        }
        
        System.out.println("Proxy check quyền OK. Chuyển tiếp cho DB thật...");
        realDb.deleteUser(userId);
    }
}
```

**Sử dụng (Client):**
```java
Database db1 = new DatabaseProxy("GUEST");
db1.deleteUser("U1"); // Bắn ra SecurityException!

Database db2 = new DatabaseProxy("ADMIN");
db2.deleteUser("U1"); // Chạy thành công.
```

---

## 4. Bức Màn Bí Mật Của Spring AOP (Dynamic Proxy)

Trong thực tế, chả ai đi viết class `DatabaseProxy` bằng tay cả. Nếu dự án có 1000 class cần check quyền Admin, chả lẽ viết 1000 cái Proxy?

Java cung cấp tính năng **Dynamic Proxy (Proxy động)** (gói `java.lang.reflect`). Nó tự động sinh ra mã bytecode của class Proxy ngay trong lúc đang chạy (Runtime)! 
Đó chính là phép màu của **Spring AOP (Aspect-Oriented Programming)**. Khi bạn gắn Cờ `@Transactional` lên một hàm, Spring tự động sinh ra một Dynamic Proxy bọc lấy class của bạn. Khi ai đó gọi hàm, Proxy sẽ chặn lại (Intercept), tự động mở kết nối Transaction (Begin), đẩy lời gọi xuống class của bạn chạy, rồi tự động Commit hoặc Rollback ở cuối hàm. Bạn hoàn toàn không cần viết code xử lý Transaction.

---

## 5. Interview Questions

**1. [Lý thuyết] Phân biệt sự khác nhau giữa Decorator Pattern và Proxy Pattern dù UML của chúng gần như giống hệt nhau?**
- **Giải thích**: Tuy cấu trúc giống nhau (Một class implements Interface và bọc một class khác), nhưng ý đồ hoàn toàn khác biệt:
  - **Decorator** sinh ra để **Thêm hành vi/Trách nhiệm mới** cho đối tượng một cách linh hoạt (Ví dụ: Thêm đường, thêm đá vào cafe). Client LÀ NGƯỜI QUYẾT ĐỊNH việc lồng ghép các lớp Decorator lại với nhau.
  - **Proxy** sinh ra để **Kiểm soát quyền truy cập** vào đối tượng (Check quyền, chặn gọi hàm, Caching, Lazy loading). Proxy thường không thêm tính năng nghiệp vụ mới. Client KHÔNG BIẾT VÀ KHÔNG THỂ CHỌN việc dùng Proxy, nó được hệ thống (hoặc Framework) tự động bọc sẵn đưa cho Client xài.

**2. [Thực chiến] Bạn dùng Spring Data JPA. Lớp `Order` có danh sách `List<Item> items` được cấu hình `@OneToMany(fetch = FetchType.LAZY)`. Bạn query lấy `Order` lên, sau đó đóng Session DB lại (ví dụ vượt qua ra khỏi tầng Service). Sau đó bạn gọi `order.getItems().size()`. Điều gì xảy ra và cơ chế nào đứng sau nó?**
- **Giải thích**: Nó sẽ ném ra lỗi kinh điển **`LazyInitializationException`**. 
Cơ chế đứng sau chính là **Virtual Proxy**. Khi Hibernate lấy Order lên từ DB, nó thấy `items` là Lazy, nó KHÔNG query các items đó. Thay vào đó, nó tạo ra một `Proxy Collection` giả mạo gán vào biến `items`.
Khi bạn gọi `getItems().size()`, cái Proxy đó mới bị đánh thức, nó cố gắng kết nối xuống DB để lấy dữ liệu thật (Lazy load). NHƯNG do Session DB đã bị đóng trước đó, Proxy không thể lấy dữ liệu được nữa nên nó ném ra Exception. Để sửa lỗi, cần đảm bảo hàm lấy dữ liệu được gọi TỰ ĐỘNG bên trong ranh giới `@Transactional` nơi Session vẫn còn sống, hoặc dùng FetchType.EAGER.

---

## 6. References & Cross References
- **See Also**: [266-Decorator-Pattern.md](266-Decorator-Pattern.md), [267-Adapter-Pattern.md](267-Adapter-Pattern.md)
- **Frameworks**: Spring AOP (CGLib / JDK Dynamic Proxy), Hibernate Lazy Loading.
