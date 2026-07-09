# 06 - Các lớp lồng nhau (Nested Classes)

## 1. Purpose

Chương này đi sâu vào khái niệm Nested Class. Tại sao chúng ta lại cần nhét một Class vào bên trong một Class khác? 
Mục tiêu là giúp bạn nắm vững 4 loại Nested Class trong Java, ứng dụng của chúng trong các Design Pattern (như Builder Pattern), và quan trọng nhất là nhận diện được nguy cơ gây rò rỉ bộ nhớ (Memory Leak) thảm khốc từ loại Non-static Inner Class.

## 2. Prerequisite

- Hiểu rõ sự khác biệt giữa biến/hàm `static` (thuộc về Lớp) và `non-static` (thuộc về Đối tượng).
- Đã đọc chương `06-Memory-Leak` ở Module 04 để hiểu về Strong Reference.

## 3. Overview

Đôi khi, một Class A sinh ra CHỈ ĐỂ PHỤC VỤ cho Class B, và không có bất kỳ ai khác trên thế giới này cần xài Class A.
Nếu bạn tạo một file `ClassA.java` riêng biệt, nó sẽ làm rác không gian dự án (Namespace pollution). Để giải quyết, Java cho phép bạn định nghĩa Class A "nằm bên trong lòng" Class B. Tính năng này được gọi là **Nested Class (Lớp lồng nhau)**.
Lợi ích: Tăng cường đóng gói (Encapsulation), gom nhóm logic liên quan lại một chỗ, và code dễ đọc hơn.

## 4. Core Concept

Java phân chia Nested Class làm 4 loại:

1. **Static Nested Class (Lớp tĩnh lồng nhau)**
   - Khai báo với từ khóa `static`.
   - Nó hoạt động như một Class hoàn toàn độc lập, chỉ tình cờ nằm chung nhà với Lớp ngoài.
   - Để khởi tạo, không cần đối tượng Lớp ngoài: `Outer.Nested n = new Outer.Nested();`.

2. **Inner Class (Lớp con phi tĩnh - Non-static)**
   - Không có chữ `static`.
   - Nó DÍNH CHẶT vào một Đối tượng (Instance) cụ thể của Lớp ngoài. Nó có quyền chui vào đọc các biến `private` của Lớp ngoài.
   - Để khởi tạo, BẮT BUỘC phải có đối tượng Lớp ngoài: `Outer.Inner i = new Outer().new Inner();`.

3. **Local Class (Lớp cục bộ)**
   - Khai báo bên trong lòng một Hàm (Method). Rất ít khi được sử dụng.

4. **Anonymous Class (Lớp ẩn danh)**
   - Tạo ra một Class "không tên" implement một Interface hoặc kế thừa Class ngay tại chỗ. 
   - Thường dùng để tạo nhanh Event Listener hoặc Callback (Ngày nay thường bị thay thế bởi Lambda Expressions).

## 5. Internal Mechanism

### Bí mật sau bức màn Biên dịch (Compile)
JVM ở tầng thấp **không hề có khái niệm Lớp lồng nhau**. Mọi lớp lồng nhau đều bị Trình biên dịch "làm phẳng" (Flatten).
Giả sử bạn có `Outer` chứa `Inner`. Khi biên dịch, Javac sẽ đẻ ra 2 file:
- `Outer.class`
- `Outer$Inner.class`

### Bí mật của Non-static Inner Class
Tại sao `Inner` lại có thể đọc được biến `private` của `Outer`?
Dưới gầm xe, Trình biên dịch đã bí mật chèn một con trỏ (implicit reference) tên là `Outer.this` vào Constructor của `Inner Class`. Khi `Inner` gọi biến của lớp ngoài, nó thực chất đang gọi `Outer.this.variableName`. Con trỏ bí mật này chính là nguyên nhân gây ra tai họa Memory Leak!

## 6. Example

Ứng dụng kinh điển của **Static Nested Class** - Builder Pattern:

```java
public class User {
    private String name;
    private int age;

    private User(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
    }

    // Static Nested Class dùng để khởi tạo Lớp ngoài
    public static class Builder {
        private String name;
        private int age;

        public Builder name(String name) { this.name = name; return this; }
        public Builder age(int age) { this.age = age; return this; }
        public User build() { return new User(this); }
    }
}

// Gọi:
User u = new User.Builder().name("John").age(30).build();
```

## 7. Common Mistakes

- **Lỗi truy cập biến Non-static từ Static Class:**
  Nhiều Newbie khai báo Lớp con là `static`, nhưng bên trong nó lại cố gắng gọi một biến `name` không tĩnh của Lớp cha. Trình biên dịch sẽ tát một gáo nước lạnh (Compile Error). Lý do: Lớp Static không quan tâm Lớp ngoài có tồn tại Đối tượng hay chưa, do đó nó không thể truy cập các biến thuộc về Đối tượng!

## 8. Edge Cases

- **Hiểm họa Memory Leak từ Non-static Inner Class:**
  Vì Non-static Inner Class luôn giữ một con trỏ bí mật (`Outer.this`) trỏ ngược ra Lớp ngoài.
  Nếu bạn vô tình lưu đối tượng Inner này vào một cái List `static` hoặc gửi nó sang một hệ thống Cache sống lâu năm, Đối tượng Inner sẽ kéo theo TOÀN BỘ Đối tượng Outer sống mãi mãi! Garbage Collector nhìn thấy con trỏ `Outer.this` nên không dám xóa Outer Class. Hệ thống sập do OutOfMemory!

## 9. Performance Consideration

- **Nguyên tắc Vàng: Luôn ưu tiên Static Nested Class!**
  Khi viết một lớp lồng nhau, hãy tự hỏi: *"Lớp con này có cần truy cập các biến non-static của lớp ngoài không?"*.
  Nếu KHÔNG cần, HÃY LUÔN THÊM TỪ KHÓA `static` cho nó. 
  Việc này mang lại 2 lợi ích khổng lồ: 
  (1) Tiết kiệm RAM vì không phải lưu con trỏ bí mật `Outer.this` (tốn 8 bytes mỗi object).
  (2) Cắt đứt hoàn toàn nguy cơ rò rỉ bộ nhớ (Memory Leak) như đã phân tích ở trên.

## 10. Best Practices

- **Gom nhóm DTO trong Spring Boot:** 
  Khi viết API, thay vì tạo 1 file `CreateUserRequest.java` và 1 file `CreateUserResponse.java` rời rạc, hãy gom chúng vào một file duy nhất bằng Static Nested Class để dễ quản lý.
  ```java
  public class UserApiDto {
      public static class Request { String username; }
      public static class Response { String userId; }
  }
  ```

## 11. Interview Questions

1. **Sự khác biệt cốt lõi giữa Static Nested Class và Non-static Inner Class là gì?**
   *Gợi ý:* Static Nested Class độc lập với Instance của Lớp ngoài, không thể truy cập biến non-static của lớp ngoài, khởi tạo không cần đối tượng lớp ngoài. Non-static Inner Class bị trói chặt với Instance lớp ngoài thông qua con trỏ ngầm `Outer.this`, có thể gọi thẳng mọi biến của lớp ngoài.
2. **Trình biên dịch tạo ra tên file `.class` thế nào cho Nested Class?**
   *Gợi ý:* Nó sử dụng ký tự `$` để nối tên lớp ngoài và lớp trong. Ví dụ: `Outer$Inner.class`. Đối với Anonymous class, nó dùng số: `Outer$1.class`.
3. **Tại sao Non-static Inner Class lại là một "Anti-pattern" dễ gây rò rỉ bộ nhớ?**
   *Gợi ý:* Bởi vì nó luôn ngầm giữ một Strong Reference trỏ ngược về Lớp ngoài. Nếu vòng đời của Inner Class kéo dài (bị đưa vào bộ đệm cache hoặc lắng nghe sự kiện lâu năm), nó sẽ ngăn chặn GC thu hồi vùng nhớ của Lớp ngoài, gây ra Memory Leak. Giải pháp là thêm `static` nếu có thể.

## 12. Exercises

**Thực nghiệm tĩnh và phi tĩnh:**
1. Hãy viết một class `Car`, bên trong chứa một class con `Engine` (KHÔNG CÓ từ khóa static).
2. Viết hàm `main`. Thử dòng code: `Car.Engine e = new Car.Engine();` (Nó sẽ báo lỗi đỏ lòm vì bạn chưa có xe hơi thì không thể lắp động cơ).
3. Thử sửa lại thành `Car.Engine e = new Car().new Engine();`. Nó chạy thành công!
4. Giờ hãy thêm từ khóa `static` vào trước `class Engine`. Quan sát dòng lệnh ở bước 3 báo lỗi, và dòng lệnh ở bước 2 hoạt động trở lại. Bạn vừa chứng minh được tính độc lập của Static Nested Class!

## 13. References

- [Oracle Java Documentation - Nested Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/nested.html)
- [Baeldung - Outer$Inner: The Hidden Cost of Java Inner Classes](https://www.baeldung.com/java-nested-classes)
