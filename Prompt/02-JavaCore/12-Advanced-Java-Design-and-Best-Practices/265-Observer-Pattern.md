```yaml
Difficulty: Medium
Prerequisites:
  - 255-SOLID
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: High (Nền tảng của Event-driven architecture)
Production Importance: Extreme (Rất phổ biến trong UI, Microservices và Event Sourcing)
Java Version:
  - Java 8+
```

# 265 - Mạng Lưới Tình Báo (Observer Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Tưởng tượng bạn là một Youtuber (Subject). Bạn có 1.000 người đăng ký kênh (Observers). Khi bạn ra video mới, bạn không thể gọi điện thoại cho từng người để báo tin. Giải pháp tốt nhất là: Bạn chỉ việc hô lên "Có video mới!", và hệ thống sẽ tự động gửi thông báo đến máy của 1.000 người kia.

**Observer Pattern (Mẫu Quan sát)** là một mẫu thiết kế thuộc nhóm **Behavioral (Hành vi)**, định nghĩa mối quan hệ một-nhiều (one-to-many) giữa các đối tượng. Khi trạng thái của đối tượng 1 thay đổi, tất cả các đối tượng phụ thuộc nó sẽ tự động được thông báo.

Kết thúc bài học, bạn sẽ biết cách triển khai Observer Pattern thủ công, hiểu sự khác biệt với Publish-Subscribe (Pub-Sub), và cách ứng dụng bằng Event trong Spring Framework.

---

## 2. Kẻ Địch: Tight Coupling (Phụ thuộc chặt)

Bài toán: Cửa hàng có Sản phẩm iPhone. Khi có hàng về, cần báo cho Khách hàng A (đang đợi mua) và bộ phận Kế toán (đang đợi xuất hóa đơn).
```java
public class Product {
    private CustomerA customerA = new CustomerA();
    private AccountingDept accounting = new AccountingDept();
    
    public void setInStock(boolean inStock) {
        if (inStock) {
            customerA.notify("Có hàng rồi!");
            accounting.log("iPhone sẵn sàng xuất kho");
            // BUG OCP: Thêm Customer B thì phải nhảy vào đây viết thêm lệnh if!
        }
    }
}
```
**Nhược điểm:** Lớp `Product` biết quá rõ về `CustomerA` và `AccountingDept`. Nó bị "trói cứng" vào các class này. Vi phạm OCP và DIP nghiêm trọng.

---

## 3. Triển Khai Observer Pattern

Thay vì Product tự đi gọi tên từng người, ta tạo ra một Hợp đồng (Interface) chung.

**Bước 1: Interface Quan Sát Viên (Observer)**
```java
// Bất kì ai muốn hóng chuyện thì implement cái này
public interface Observer {
    void update(String message);
}
```

**Bước 2: Cài đặt các Quan Sát Viên Cụ thể**
```java
public class Customer implements Observer {
    private String name;
    public Customer(String name) { this.name = name; }
    
    @Override
    public void update(String message) {
        System.out.println("Khách hàng " + name + " nhận tin: " + message);
    }
}

public class AccountingDept implements Observer {
    @Override
    public void update(String message) {
        System.out.println("Kế toán chốt sổ: " + message);
    }
}
```

**Bước 3: Lớp Chủ Thể (Subject)**
Nó chỉ giữ một danh sách các "người vô danh" (Interface Observer).
```java
public class Product {
    // Chỉ biết đây là đống người đăng ký, không cần biết họ là ai!
    private List<Observer> subscribers = new ArrayList<>();
    
    // Hàm cho phép người ta đăng ký kênh
    public void subscribe(Observer o) { subscribers.add(o); }
    public void unsubscribe(Observer o) { subscribers.remove(o); }
    
    // Hàm thông báo cho toàn bộ danh sách
    public void setInStock(boolean inStock) {
        if (inStock) {
            for (Observer o : subscribers) {
                o.update("iPhone đã có hàng!");
            }
        }
    }
}
```

**Khởi chạy (Runtime):**
```java
Product iphone = new Product();
iphone.subscribe(new Customer("Alice"));
iphone.subscribe(new Customer("Bob"));
iphone.subscribe(new AccountingDept());

// Lập tức, cả 3 object trên sẽ được kích hoạt!
iphone.setInStock(true); 
```

---

## 4. Observer vs Publish-Subscribe (Pub/Sub)

Trong thực tế đi làm (ví dụ Kafka, RabbitMQ), bạn nghe khái niệm **Pub/Sub** nhiều hơn Observer. Chúng giống hay khác nhau?

**Khác biệt cốt lõi:**
- **Observer Pattern:** Subject và Observer "biết" nhau (Subject cầm con trỏ List chứa Observer, và gọi hàm `update` đồng bộ).
- **Pub-Sub Pattern:** Publisher (Người phát) và Subscriber (Người đăng ký) KHÔNG HỀ BIẾT NHAU. Bọn họ giao tiếp qua một Cục môi giới trung gian (Message Broker / Event Bus). Publisher chỉ ném event vào Broker, Broker tự tìm xem ai đăng ký thì ném cho người đó (Thường là bất đồng bộ).

---

## 5. Ứng Dụng Trong Spring Boot (Event Bus)

Nếu bạn dùng Spring, đừng tự viết List/for-loop như ở Bước 3. Hãy dùng cơ chế **ApplicationEventPublisher** (Áp dụng mô hình Event Bus).

```java
// 1. Tạo một cái Event
public class ProductEvent extends ApplicationEvent {
    public ProductEvent(Object source, String msg) { super(source); }
}

// 2. Publisher chỉ việc ném Event vào Không trung
@Service
public class ProductService {
    @Autowired ApplicationEventPublisher publisher;
    
    public void setInStock() {
        publisher.publishEvent(new ProductEvent(this, "iPhone 15 Có Hàng"));
    }
}

// 3. Bất kì ai trong project muốn hóng (Subscriber)
@Component
public class CustomerListener {
    // Gắn cái này lên hàm, Spring tự động kích hoạt
    @EventListener 
    public void handleProductEvent(ProductEvent event) {
        System.out.println("Chuẩn bị tiền mua thôi!");
    }
}
```
Tuyệt vời! Class `ProductService` và `CustomerListener` hoàn toàn "Mù" về nhau. Code tách biệt 100% (Loose Coupling).

---

## 6. Interview Questions

**1. [Kiến Trúc] Observer Pattern gọi thông báo tới các observer theo cơ chế Đồng bộ (Synchronous) hay Bất đồng bộ (Asynchronous)? Điều gì xảy ra nếu một trong các observer bị lỗi (ném ra Exception)?**
- **Giải thích**: Trong phiên bản gốc của Observer Pattern (ví dụ duyệt qua List và gọi `update`), quá trình này hoàn toàn là **Đồng bộ (Synchronous)**. Tức là luồng chạy của Subject sẽ bị treo chờ cho đến khi từng Observer chạy xong. 
Hậu quả nghiêm trọng: Nếu `Observer A` chạy chậm mất 10 giây, toàn bộ quá trình bị ngâm 10 giây. Nếu `Observer A` ném ra `RuntimeException`, vòng lặp bị phá vỡ ngay lập tức! Các Observer B, C đứng sau sẽ không bao giờ nhận được thông báo. 
Để khắc phục, người ta thường nâng cấp Observer Pattern bằng cách bắt lỗi (try-catch) bên trong vòng lặp, hoặc sử dụng **Event Bus Bất đồng bộ** (ví dụ đẩy tác vụ `update` vào một ThreadPool khác để chạy) giúp Subject không bị block.

**2. [Thực Chiến] Java từng có sẵn class `java.util.Observable` và interface `java.util.Observer`. Tại sao từ Java 9, chúng lại bị đánh dấu là `@Deprecated` (Không khuyên dùng)?**
- **Giải thích**: Có 3 lý do khiến thiết kế gốc của Java bị hắt hủi:
  (1) `Observable` là một **Class**, không phải Interface. Nếu class của bạn đã `extends` một class khác, nó không thể `extends Observable` được nữa (Do Java chỉ có đơn kế thừa).
  (2) Nó vi phạm tính Đóng Gói (Encapsulation). Phương thức `setChanged()` của nó bị đánh dấu là `protected`, nghĩa là bạn chỉ có thể gọi nó từ bên trong class kế thừa, khó tái sử dụng qua Composition.
  (3) Nó không hỗ trợ Generics và không Thread-safe tốt. 
Cộng đồng Java chuyển sang sử dụng `PropertyChangeListener`, các thư viện Reactive (RxJava, Project Reactor) hoặc Spring Events để thay thế.

---

## 7. References & Cross References
- **See Also**: [264-Strategy-Pattern.md](264-Strategy-Pattern.md), [169-Executor-Framework.md](../10-Concurrency-Multithreading/173-ExecutorService.md) (Dùng cho Async Observer)
- **Frameworks**: Spring ApplicationEventPublisher, Kafka (Cho mô hình Pub/Sub lớn).
