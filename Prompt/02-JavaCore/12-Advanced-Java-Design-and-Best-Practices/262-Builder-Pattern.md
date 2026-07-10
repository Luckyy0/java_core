```yaml
Difficulty: Easy
Prerequisites:
  - 257-Immutability
Estimated Reading Time: 10 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Thường được hỏi cùng với Lombok)
Production Importance: High (Chống lỗi Telescope Constructor)
Java Version:
  - All versions
```

# 262 - Công Nhân Lắp Ráp (Builder Pattern) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Tạo một đối tượng bằng từ khóa `new` rất đơn giản, cho đến khi đối tượng đó cần tới **10 tham số**, trong đó 2 tham số là bắt buộc và 8 tham số là tùy chọn.

Lúc đó, bạn sẽ gặp phải 2 cơn ác mộng kinh điển của lập trình viên Java: **Telescoping Constructor** và **JavaBeans Setters**. 

Mẫu thiết kế **Builder** (Nhóm Khởi tạo - Creational) là giải pháp hoàn hảo để giải quyết bài toán này. Kết thúc bài học, bạn sẽ biết cách tự viết một Builder Pattern bằng tay (Static Nested Class) và cách dùng "phép thuật" `@Builder` của Lombok.

---

## 2. Kẻ Thù Số 1: Telescoping Constructor

Telescoping Constructor (Constructor lồng nhau) là khi bạn tạo ra vô số hàm khởi tạo để phục vụ cho các tham số tùy chọn.

```java
public class User {
    private String username; // Bắt buộc
    private String password; // Bắt buộc
    private int age;         // Tùy chọn
    private String phone;    // Tùy chọn

    // Constructor 1
    public User(String username, String password) { ... }
    
    // Constructor 2
    public User(String username, String password, int age) { ... }
    
    // Constructor 3
    public User(String username, String password, int age, String phone) { ... }
}

// Client dùng:
User u = new User("admin", "123", 25, "090"); // Không ai nhớ được số 25 là age hay số lượng!
```
*Nhược điểm:* Khó đọc, dễ truyền nhầm vị trí tham số.

---

## 3. Kẻ Thù Số 2: JavaBeans (Setters)

Nhiều người bỏ Constructor, dùng Constructor rỗng rồi gọi Setter.
```java
User u = new User();
u.setUsername("admin");
// ---> RỦI RO NGANG ĐÂY
u.setPassword("123");
u.setAge(25);
```
*Nhược điểm:* 
1. **Trạng thái không nhất quán (Inconsistent State):** Giữa dòng code thứ 2 và thứ 3, Object `u` đang trong trạng thái lỗi (có username mà chưa có password). Nếu đưa nó cho luồng khác xử lý, ứng dụng sẽ sập.
2. **Không thể Bất biến (Immutability):** Vì có Setter nên ai cũng sửa được dữ liệu, vi phạm hoàn toàn bài học 257.

---

## 4. Vị Cứu Tinh: Builder Pattern

Builder là một lớp tĩnh (Static Nested Class) nằm bên trong lớp chính. Nó thu thập các tham số từng bước một (Fluent Interface) và cuối cùng chốt hạ bằng hàm `build()`.

```java
public class User {
    // 1. Biến được bảo vệ tuyệt đối (final)
    private final String username; 
    private final String password;
    private final int age;         
    private final String phone;    

    // 2. Constructor private, chỉ cho phép Builder gọi
    private User(UserBuilder builder) {
        this.username = builder.username;
        this.password = builder.password;
        this.age = builder.age;
        this.phone = builder.phone;
    }

    // 3. Static Nested Class Builder
    public static class UserBuilder {
        // Biến bắt buộc
        private final String username;
        private final String password;
        
        // Biến tùy chọn (có giá trị mặc định)
        private int age = 0;
        private String phone = "";

        // Constructor của Builder ép nhập biến bắt buộc
        public UserBuilder(String username, String password) {
            this.username = username;
            this.password = password;
        }

        // Setter của Builder TRẢ VỀ CHÍNH NÓ (this) để tạo Fluent API
        public UserBuilder age(int age) {
            this.age = age;
            return this;
        }

        public UserBuilder phone(String phone) {
            this.phone = phone;
            return this;
        }

        // Bước chốt hạ (Có thể Validation tại đây)
        public User build() {
            if (age < 0) throw new IllegalArgumentException();
            return new User(this);
        }
    }
}
```

**Cách Client sử dụng vô cùng thanh lịch:**
```java
User u = new User.UserBuilder("admin", "123456")
                .age(25)
                .phone("0901234567")
                .build();
```

Ưu điểm tuyệt đối: Dễ đọc, Đảm bảo tính Bất biến (Immutable), Dữ liệu hợp lệ 100% khi sinh ra.

---

## 5. Ăn Gian Với Lombok

Viết Builder tay cực kì dài dòng. Trong thực tế, 99% Java Dev sử dụng thư viện **Lombok** để sinh tự động mã này qua annotation `@Builder`.

```java
import lombok.Builder;
import lombok.Getter;

@Builder
@Getter
public class User {
    private final String username; // Bắt buộc (nếu cấu hình)
    private final String password;
    private final int age;
    private final String phone;
}
```
Lombok sẽ tự chèn (inject) class tĩnh `UserBuilder` vào mã byte-code lúc biên dịch, Client vẫn gọi `User.builder().username("admin").build()` như thường.

---

## 6. Interview Questions

**1. [Kiến Trúc] Builder Pattern giải quyết được điểm yếu chí mạng nào của JavaBeans Pattern (Sử dụng Getter/Setter)?**
- **Giải thích**: JavaBeans pattern tạo ra đối tượng thông qua constructor rỗng, sau đó gọi các setter. Nhược điểm chí mạng là trong khoảng thời gian từ lúc gọi constructor đến lúc gọi xong các setter cần thiết, đối tượng bị đặt trong trạng thái không nhất quán (Inconsistent state). Nếu một luồng khác lấy được đối tượng này trong lúc đang set dở dang, ứng dụng sẽ dính bug. Hơn nữa, JavaBeans không thể tạo ra lớp Bất biến (Immutable). Builder Pattern gom tất cả thông tin lại trong một class phụ (Builder), và chỉ tạo ra object chính thức (thông qua constructor private) trong hàm `build()`. Object sinh ra lập tức có đủ dữ liệu và hoàn toàn bất biến (Thread-safe).

**2. [Mã Nguồn] Tại sao lớp Builder lại nên là một `static nested class` nằm TRONG class chính mà không phải là một class độc lập nằm bên ngoài?**
- **Giải thích**: Bằng cách đặt lớp Builder thành `public static class` bên trong lớp chính (ví dụ `User.UserBuilder`), ta đạt được 2 lợi ích: (1) Cú pháp gọi rất tự nhiên: `new User.UserBuilder()`. (2) Quan trọng nhất: Lớp Builder có thể truy cập được **Constructor private** của lớp `User`. Bằng cách đánh dấu Constructor của `User` là private, ta ép buộc tất cả các Client bên ngoài BẮT BUỘC phải tạo `User` thông qua Builder, không có cách nào tạo `User` trực tiếp được. Nếu tách Builder ra file ngoài, ta buộc phải mở quyền truy cập (public hoặc default) cho Constructor của `User`, phá vỡ sự kiểm soát này.

---

## 7. References & Cross References
- **See Also**: [257-Immutability.md](257-Immutability.md), [261-Factory-Pattern.md](261-Factory-Pattern.md)
- **Books**: "Effective Java" (Item 2: Consider a builder when faced with many constructor parameters).
