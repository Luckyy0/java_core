```yaml
Difficulty: Hard
Prerequisites:
  - 385-Exports
  - Hiểu cơ bản về Interface và đa hình
Estimated Reading Time: 10 min
Estimated Practice Time: 0 min
Interview Frequency: Low
Production Importance: Medium (Dành cho thiết kế Plugin Architecture)
Java Version:
  - Java 9+
```

# 387 - Kẻ Tiêu Dùng Dịch Vụ (uses) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong kiến trúc phần mềm lớn, người ta hay nói đến **Plugin Architecture (Kiến trúc Cắm Thêm)**. Ứng dụng của bạn khai báo: "Tao cần một thằng biết Thanh Toán (PaymentGateway Interface). Tao KHÔNG quan tâm nó là VNPay, ZaloPay, hay Momo. Miễn sao nó hiện thực đúng cái Interface là được."

Trong JPMS, từ khóa **`uses`** cho phép Module của bạn khai báo rằng: *"Tao là NGƯỜI TIÊU DÙNG của một Dịch vụ (Service Interface) nào đó. Tao sẽ hỏi JVM tìm giúp tao các hiện thực (Implementations) của nó lúc runtime."*

Kết thúc bài học, bạn sẽ hiểu khái niệm SPI (Service Provider Interface) trong JPMS, và mối quan hệ giữa `uses` và `provides` (Bài 388).

---

## 2. Khái Niệm SPI (Service Provider Interface)

SPI là một mẫu thiết kế (Design Pattern) có sẵn trong Java từ trước Java 9 (Qua `java.util.ServiceLoader`). JPMS nâng cấp nó thành một cơ chế chính thức ở cấp độ Module.

**Quy trình SPI 3 bước:**
1. **Bước 1 (Khai báo Dịch vụ):** Một Module (Ví dụ `com.lucky.api`) định nghĩa một Interface chung: `PaymentGateway`.
2. **Bước 2 (Tiêu dùng Dịch vụ):** Module ứng dụng (Ví dụ `com.lucky.app`) khai báo `uses PaymentGateway;` — Nghĩa là "Tao cần ai đó hiện thực cái Interface này".
3. **Bước 3 (Cung cấp Dịch vụ):** Một Module Plugin (Ví dụ `com.lucky.vnpay`) khai báo `provides PaymentGateway with VNPayGateway;` — Nghĩa là "Tao có hàng, tao cung cấp".

Khi ứng dụng khởi động, JVM sẽ tự động tìm tất cả Module nào `provides` cái Interface đó, và giao danh sách cho `ServiceLoader` để Module tiêu dùng lấy ra xài.

---

## 3. Cú Pháp Trong `module-info.java`

**Module API (Chứa Interface):**
```java
module com.lucky.api {
    exports com.lucky.api; // Xuất khẩu Interface PaymentGateway
}
```

**Module Ứng dụng (Người Tiêu dùng):**
```java
module com.lucky.app {
    requires com.lucky.api;
    uses com.lucky.api.PaymentGateway; // KHAI BÁO: Tao cần dịch vụ này
}
```

**Module Plugin VNPay (Nhà Cung cấp) → Sẽ học kỹ ở Bài 388:**
```java
module com.lucky.vnpay {
    requires com.lucky.api;
    provides com.lucky.api.PaymentGateway 
        with com.lucky.vnpay.VNPayGateway; // CUNG CẤP: Đây là hàng của tao
}
```

---

## 4. Tại Sao Phải Khai Báo `uses`?

Bạn có thể thắc mắc: "Tại sao phải khai báo `uses`? JVM tự tìm giúp không được à?".

Câu trả lời là **Reliable Configuration**. JPMS muốn mọi thứ đều được khai báo MINH BẠCH. Khi JVM đọc file `module-info.java`, nó biết chính xác Module nào đang tìm dịch vụ nào. Điều này giúp:
- Công cụ `jlink` biết phải đóng gói thêm những Module nào.
- Các tool phân tích (Static Analysis) biết được kiến trúc phụ thuộc dịch vụ.
- Tránh trường hợp "Có hàng mà không ai mua" (Module Plugin được load nhưng không ai gọi).

---

## 5. Interview Questions

**1. [Kiến Trúc] Mẫu thiết kế SPI trong JPMS khác gì so với Dependency Injection (DI) của Spring Framework? Khi nào nên dùng SPI, khi nào nên dùng Spring DI?**
- **Giải thích**: 
Cả hai đều giải quyết bài toán "Ai cung cấp Implementation cho Interface?".
- **SPI (JPMS):** Cơ chế ở tầng JVM/Module. Nhẹ nhàng, không cần Framework. Thích hợp cho các Plugin "Cắm-Rút" thuần Java (Ví dụ: JDBC Driver, Logger Provider, File System Provider). Tính năng tích hợp sẵn, không cần thêm thư viện.
- **Spring DI:** Cơ chế ở tầng Application Framework. Mạnh hơn nhiều (Hỗ trợ Scope, Lifecycle, AOP, Conditional Bean). Thích hợp cho ứng dụng Business phức tạp.
**Rule of thumb:** Nếu bạn viết thư viện thuần Java (Không phụ thuộc Spring), dùng SPI. Nếu bạn viết ứng dụng Spring Boot, dùng Spring DI. Đừng trộn lẫn trừ khi có lý do đặc biệt.

---

## 6. References & Cross References
- **See Also**: [388-Provides.md](388-Provides.md), [389-ServiceLoader.md](389-ServiceLoader.md).
- **Concept**: uses, SPI, Service Consumer, Plugin Architecture.
