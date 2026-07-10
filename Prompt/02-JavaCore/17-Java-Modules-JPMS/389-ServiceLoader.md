```yaml
Difficulty: Medium
Prerequisites:
  - 387-Uses
  - 388-Provides
Estimated Reading Time: 10 min
Estimated Practice Time: 15 min (Tự viết thử 1 ví dụ ServiceLoader)
Interview Frequency: Medium
Production Importance: High (Cơ chế lõi của JDBC, Logger, và nhiều thư viện)
Java Version:
  - Java 1.6+ (Khái niệm), Java 9+ (Tích hợp JPMS)
```

# 389 - Bưu Tá Giao Hàng (ServiceLoader) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Ở Bài 387-388, bạn đã hiểu "Người tiêu dùng" khai báo `uses` và "Nhà cung cấp" khai báo `provides`. Nhưng ai là "Bưu tá" đứng giữa nối 2 bên lại?

Câu trả lời là class **`java.util.ServiceLoader`**. Đây là một class đã tồn tại từ Java 6, nhưng từ Java 9, nó được nâng cấp để hoạt động cùng JPMS một cách hoàn hảo.

Kết thúc bài học, bạn sẽ biết cách sử dụng `ServiceLoader` để khám phá và khởi tạo tất cả các Implementation của một Service Interface tại thời điểm Runtime.

---

## 2. Cách Sử Dụng ServiceLoader

Giả sử bạn đã có:
- Interface: `com.lucky.api.PaymentGateway`
- 2 Plugin Modules: `VNPayGateway` và `ZaloPayGateway`

**Code trong Module ứng dụng:**

```java
import com.lucky.api.PaymentGateway;
import java.util.ServiceLoader;

public class PaymentApp {
    public static void main(String[] args) {
        // 1. Yêu cầu JVM tìm TẤT CẢ Implementation của PaymentGateway
        ServiceLoader<PaymentGateway> loader = 
            ServiceLoader.load(PaymentGateway.class);
        
        // 2. Lặp qua danh sách Nhà cung cấp tìm được
        for (PaymentGateway gateway : loader) {
            System.out.println("Tìm thấy: " + gateway.getClass().getName());
            gateway.pay(500_000); // Gọi hàm thanh toán
        }
        
        // 3. Hoặc lấy cái đầu tiên tìm được (Nếu chỉ cần 1)
        PaymentGateway defaultGateway = loader.findFirst()
            .orElseThrow(() -> new RuntimeException("Không tìm thấy Payment Provider!"));
    }
}
```

**Kết quả (Nếu cả 2 Module Plugin đều nằm trên Module Path):**
```
Tìm thấy: com.lucky.vnpay.VNPayGateway
Tìm thấy: com.lucky.zalopay.ZaloPayGateway
```

---

## 3. Cơ Chế Hoạt Động Ngầm

Khi `ServiceLoader.load(PaymentGateway.class)` được gọi, JVM thực hiện quy trình sau:

1. Đọc `module-info.java` của Module hiện tại (Module ứng dụng). Kiểm tra xem có dòng `uses com.lucky.api.PaymentGateway;` hay không. Nếu không có, ném lỗi `ServiceConfigurationError`.
2. Quét TẤT CẢ các Module trên Module Path. Tìm xem Module nào khai báo `provides com.lucky.api.PaymentGateway with ...`.
3. Với mỗi class Implementation tìm được (Ví dụ `VNPayGateway`), JVM dùng Reflection gọi Constructor mặc định (`new VNPayGateway()`) để khởi tạo Object.
4. Trả về danh sách các Object đã khởi tạo cho ứng dụng dùng.

**Lưu ý quan trọng:** Class Implementation **BẮT BUỘC** phải có **Constructor mặc định không tham số (No-arg Constructor)** để `ServiceLoader` có thể khởi tạo nó. Nếu thiếu, JVM sẽ văng lỗi.

---

## 4. ServiceLoader Trong Thế Giới Thực (Ngoài JPMS)

Ngay cả khi bạn KHÔNG sử dụng JPMS (Unnamed Module), `ServiceLoader` vẫn hoạt động dựa trên cơ chế `META-INF/services/` cũ.

Ví dụ kinh điển nhất bạn tiếp xúc hàng ngày:
- **JDBC:** `DriverManager.getConnection()` bên trong gọi `ServiceLoader.load(java.sql.Driver.class)` để tìm Driver.
- **SLF4J Logging:** SLF4J gọi `ServiceLoader.load(SLF4JServiceProvider.class)` để tìm xem dự án đang dùng Logback hay Log4j2.
- **Java Cryptography:** `Security.getProviders()` cũng dùng SPI để load các Crypto Provider.

---

## 5. Interview Questions

**1. [Kiến Trúc] ServiceLoader có phải là một Dependency Injection Framework không? Nó khác gì so với @Autowired của Spring?**
- **Giải thích**: 
ServiceLoader **KHÔNG PHẢI** là DI Framework. Nó là cơ chế **Service Discovery (Khám phá dịch vụ)** ở cấp JVM.
Các khác biệt chính:
1. **Scope:** ServiceLoader tạo ra Instance MỚI mỗi lần gọi (`load()`). Nó không quản lý vòng đời (Lifecycle) của Object. Spring DI quản lý Singleton, Prototype, Request scope...
2. **Wiring:** ServiceLoader chỉ gọi Constructor mặc định (Không truyền tham số). Spring DI có thể Inject bất kỳ thứ gì vào Constructor, Field, Setter.
3. **Conditional:** ServiceLoader load TẤT CẢ Provider tìm thấy. Spring DI có `@Conditional`, `@Profile` để chọn lọc Bean.
4. **Tầng hoạt động:** ServiceLoader ở tầng JVM (Không cần thêm thư viện). Spring ở tầng Application (Cần thêm Spring Context JAR).
**Kết luận:** ServiceLoader thích hợp cho cơ chế Plugin đơn giản. Spring DI thích hợp cho ứng dụng Business phức tạp cần quản lý hàng trăm Bean.

---

## 6. References & Cross References
- **See Also**: [387-Uses.md](387-Uses.md), [388-Provides.md](388-Provides.md).
- **Concept**: ServiceLoader, SPI, Service Discovery, No-arg Constructor.
