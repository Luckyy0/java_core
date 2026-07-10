```yaml
Difficulty: Medium
Prerequisites:
  - 255-SOLID
Estimated Reading Time: 15 min
Estimated Practice Time: 15 min
Interview Frequency: Extreme (Câu hỏi bắt buộc nếu bạn làm Spring Boot)
Production Importance: Extreme (Trái tim của Spring Framework)
Java Version:
  - All versions
```

# 260 - Tiêm Chủng Phụ Thuộc (Dependency Injection & IoC) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Nếu bạn dùng Spring Framework, bạn đang dùng **Dependency Injection (DI)** và **Inversion of Control (IoC)** mỗi ngày. Nhưng nếu ai đó bắt bạn giải thích DI mà không được dùng chữ "Spring" hay `@Autowired`, liệu bạn có giải thích được không?

DI không phải là một Framework. Nó là một **Mẫu Thiết Kế (Design Pattern)** nhằm thực thi nguyên tắc DIP (Dependency Inversion Principle) trong SOLID.

Kết thúc bài học, bạn sẽ hiểu rõ tại sao từ khóa `new` lại nguy hiểm, cách Inversion of Control chuyển giao quyền lực, và tại sao **Constructor Injection** lại là phương pháp tối thượng so với Setter/Field Injection.

---

## 2. Từ Khóa `new` Là Kẻ Thù Của Unit Test

Xét một ứng dụng gửi Email:
```java
class EmailService {
    public void send(String msg) { /* Gửi qua SMTP */ }
}

class NotificationAction {
    // VI PHẠM: Khởi tạo trực tiếp bằng từ khóa 'new'
    private EmailService emailService = new EmailService();
    
    public void execute() {
        emailService.send("Hello");
    }
}
```
**Vấn đề:**
1. **Tight Coupling (Phụ thuộc chặt):** `NotificationAction` bị trói chặt vào `EmailService`. Nếu ngày mai bạn muốn gửi qua `SmsService`, bạn phải SỬA CODE của `NotificationAction` (Vi phạm OCP).
2. **Không thể Unit Test:** Khi bạn viết Unit Test cho `NotificationAction`, nó sẽ THỰC SỰ gửi email đi! Bạn không thể đưa một EmailService "giả mạo" (Mock) vào được vì nó đã bị `new` cứng ngắc bên trong.

---

## 3. Dependency Injection (Tiêm Phụ Thuộc)

Cách giải quyết là: **Đừng tự tạo (new) những thứ bạn cần, hãy để kẻ khác đưa (tiêm) nó cho bạn.**

**Bước 1: Rút ra Interface (Dependency Inversion)**
```java
interface MessageService { void send(String msg); }
class EmailService implements MessageService { ... }
class SmsService implements MessageService { ... }
```

**Bước 2: Tiêm phụ thuộc (Injection)**
```java
class NotificationAction {
    private final MessageService messageService;
    
    // TIÊM QUA CONSTRUCTOR (Constructor Injection)
    public NotificationAction(MessageService messageService) {
        this.messageService = messageService; // Nhận đồ từ bên ngoài
    }
    
    public void execute() {
        messageService.send("Hello"); // Chạy mà không quan tâm là Email hay SMS
    }
}
```

Và ở hàm `main` (hoặc IoC Container), chúng ta đóng vai trò làm "Người tiêm":
```java
// Nếu chạy thật:
MessageService realService = new EmailService();
NotificationAction app = new NotificationAction(realService); // Tiêm hàng thật

// Nếu chạy Unit Test:
MessageService mockService = new MockSmsService();
NotificationAction testApp = new NotificationAction(mockService); // Tiêm hàng giả mạo
```

---

## 4. Inversion of Control (Đảo Ngược Điều Khiển)

Nhìn vào hàm `main` ở trên, bạn phải tự tay `new EmailService()` và truyền nó vào `NotificationAction`. Với một hệ thống có 10.000 class, hàm `main` của bạn sẽ dài hàng nghìn dòng chỉ để làm việc "lắp ráp" (wiring) này.

**Inversion of Control (IoC) Container** xuất hiện (Ví dụ: Spring IoC).
Đảo ngược điều khiển nghĩa là: Quyền quyết định lắp ráp class nào với class nào KHÔNG CÒN nằm trong tay bạn (dev) nữa. Quyền đó được **chuyển giao (Đảo ngược)** cho Framework.

Bạn chỉ việc cấu hình (bằng XML hoặc `@Component`), Spring sẽ tự động tìm kiếm, tự động `new`, và tự động gọi Constructor để tiêm chúng vào cho bạn lúc khởi động.

---

## 5. Cuộc Chiến 3 Phương Pháp Injection

Trong Java, có 3 cách để thực hiện DI:

### 1. Constructor Injection (Được KHUYÊN DÙNG nhất)
```java
public class MyController {
    private final MyService service; // Đánh dấu là final
    
    public MyController(MyService service) { // Tiêm qua đây
        this.service = service;
    }
}
```
**Ưu điểm:**
- Đảm bảo class Không Thể Khởi Tạo nếu thiếu dependency. Tránh lỗi `NullPointerException`.
- Cho phép biến đánh dấu là `final` -> Immutability (Bất biến).
- Rất dễ viết Unit Test (Chỉ cần gọi hàm new truyền mock vào).

### 2. Setter Injection (Dùng khi Tùy chọn)
```java
public class MyController {
    private MyService service;
    public void setService(MyService service) { this.service = service; }
}
```
**Ưu điểm:** Có thể thay đổi dependency lúc runtime, hoặc tiêm dependency vòng tròn (Circular Dependency). 
**Nhược điểm:** Không an toàn, ai đó quên gọi Setter thì biến bị Null.

### 3. Field Injection (Bị CHÊ TRÁCH nhiều nhất)
```java
public class MyController {
    @Autowired // Của Spring
    private MyService service;
}
```
**Ưu điểm:** Code rất ngắn.
**Nhược điểm:** Bạn KHÔNG THỂ viết Unit Test (nếu không dùng Reflection) vì chả có cách nào nhét Mock vào một biến `private` không có constructor/setter! Nó trói chặt bạn vào Spring.

---

## 6. Interview Questions

**1. [Kiến Trúc] Spring Framework hiện tại cực kì khuyến khích sử dụng Constructor Injection thay vì Field Injection (`@Autowired` trên field). Theo bạn, lý do cốt lõi đứng sau góc độ Kiến Trúc phần mềm là gì?**
- **Giải thích**: Field Injection sử dụng Java Reflection để gán giá trị ẩn vào các biến `private`. Điều này tạo ra sự kết dính chặt chẽ vô hình với Spring IoC. Nếu lấy class đó ra chạy ở một môi trường không có Spring (như Unit Test thuần túy bằng JUnit mà không bật SpringBootTest), class đó hoàn toàn vô dụng vì không có cách nào tiêm Dependency vào biến private. Constructor Injection ép buộc người khởi tạo phải truyền đủ các tham số mới có thể tạo ra đối tượng. Điều này không chỉ giúp phát hiện lỗi thiếu Dependency ngay lúc Compile-time, mà còn giúp class độc lập hoàn toàn với Framework, hoàn toàn có thể tái sử dụng và Test dễ dàng bằng Java thuần túy.

**2. [Thực Chiến] Một lỗi kinh điển trong Spring là "Circular Dependency" (Phụ thuộc vòng tròn - A cần B, B lại cần A). Nếu bạn dùng Constructor Injection cho cả A và B, điều gì sẽ xảy ra lúc ứng dụng khởi động?**
- **Giải thích**: Ứng dụng sẽ ném lỗi `BeanCurrentlyInCreationException` và sập ngay lập tức (Fail-fast) lúc khởi động. Spring đang tạo A, thấy cần B nên dừng A để tạo B. Tạo B thì lại thấy cần A, tạo thành vòng lặp vô tận chết chóc. Đây là một CẢNH BÁO KIẾN TRÚC rất tốt của Constructor Injection, nó ép lập trình viên phải nhận ra rằng thiết kế của họ đang bị sai (A và B đang liên kết quá chặt, vi phạm nguyên tắc SoC). Nếu dùng Setter Injection, lỗi này sẽ bị giấu đi, Spring sẽ khởi tạo A bằng null trước rồi mới tiêm B vào sau, tạo ra ảo giác rằng hệ thống thiết kế chuẩn, nhưng ẩn chứa rủi ro lớn. Do đó, hãy để lỗi Circular Dependency làm app sập, và giải quyết nó bằng cách thiết kế lại code (tách logic chung ra class C).

---

## 7. References & Cross References
- **See Also**: [255-SOLID.md](255-SOLID.md) (DIP), [254-Java-Design-Principles.md](254-Java-Design-Principles.md)
- **Frameworks**: Spring IoC, Google Guice, Dagger 2.
