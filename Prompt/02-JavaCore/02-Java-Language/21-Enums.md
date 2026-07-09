# 03 - Kiểu liệt kê (Enum)

## 1. Purpose

Chương này giải mã bản chất thực sự của `enum` trong Java. Rất nhiều lập trình viên đến từ C/C++ lầm tưởng Enum đơn giản chỉ là các con số nguyên (Integer constants). 
Mục tiêu là giúp bạn nhận ra rằng Enum trong Java là những **Đối tượng (Object) toàn năng**, và nó chính là cách cài đặt Singleton Pattern an toàn, mạnh mẽ nhất mà tác giả cuốn Effective Java khuyên dùng.

## 2. Prerequisite

- Đã nắm vững kiến thức OOP cơ bản (Lớp, Đối tượng, Phương thức, Từ khóa `static final`).
- Đã đọc chương `02-Wrapper-Class`.

## 3. Overview

Trước Java 5, khi muốn định nghĩa một tập hợp các giá trị cố định (ví dụ: Các trạng thái của đơn hàng), lập trình viên phải dùng các biến hằng số:
```java
public static final int PENDING = 0;
public static final int PAID = 1;
```
Vấn đề chết người của cách làm này là **Mất an toàn kiểu dữ liệu (Type-safety)**. Bất kỳ ai cũng có thể gán `int status = 999;` và trình biên dịch không hề báo lỗi, dẫn đến Bug logic nghiêm trọng lúc Runtime.

Java 5 giới thiệu từ khóa `enum` để giải quyết bài toán này. Khác với C++, Enum của Java là một **Class thực thụ**. Khi bạn truyền một tham số kiểu Enum, trình biên dịch đảm bảo 100% rằng giá trị truyền vào chỉ có thể nằm trong tập hợp đã được định nghĩa.

## 4. Core Concept

### Enum là Object, không phải là số!
Vì Enum là một Class (kế thừa ngầm từ `java.lang.Enum`), nên mỗi giá trị bên trong Enum thực chất là một **Đối tượng (Instance)**.
Và vì nó là Class, bạn có thể trang bị cho Enum vũ khí tận răng:
- Thêm Thuộc tính (Fields).
- Thêm Phương thức (Methods).
- Thêm Hàm khởi tạo (Constructor).

Ví dụ: Bạn không chỉ định nghĩa `PAYPAL`, mà bạn có thể gắn thêm thuộc tính `feeRate = 0.05` ngay bên trong nó.

## 5. Internal Mechanism

Chuyện gì thực sự xảy ra dưới gầm xe khi bạn gõ đoạn code đơn giản này?
```java
public enum Status { PENDING, PAID }
```
Trình biên dịch Java (Javac) sẽ tự động biên dịch đoạn code trên thành một Class có dạng như sau:
```java
public final class Status extends Enum<Status> {
    public static final Status PENDING = new Status("PENDING", 0);
    public static final Status PAID = new Status("PAID", 1);
    
    // Constructor tự động bị ép thành private
    private Status(String name, int ordinal) { ... }
}
```
Nhìn vào mã nguồn được dịch, ta hiểu được 3 bí mật lớn của Enum:
1. Tại sao Enum không thể kế thừa Class khác? Vì nó đã `extends Enum` mất rồi (Java không hỗ trợ đa kế thừa).
2. Tại sao gọi `Status.PAID` lại luôn ra cùng 1 địa chỉ bộ nhớ? Vì nó được khai báo là `public static final`.
3. Tại sao không thể dùng từ khóa `new Status()`? Vì Constructor của nó luôn luôn bị ép thành `private`. JVM cấm bạn tự tay tạo thêm đối tượng Enum ngoài những cái đã liệt kê sẵn. Đây chính là **Singleton Pattern** ở mức độ lõi của ngôn ngữ!

## 6. Example

Sức mạnh thực sự: Thêm thuộc tính và tính đa hình vào Enum.

```java
public enum Role {
    ADMIN("A", 100),
    USER("U", 10),
    GUEST("G", 0); // Kêu gọi Constructor

    // Thuộc tính của từng Enum instance
    private final String dbCode; 
    private final int point;

    // Constructor (Luôn là private)
    Role(String dbCode, int point) {
        this.dbCode = dbCode;
        this.point = point;
    }

    public String getDbCode() { return dbCode; }
    public int getPoint() { return point; }
}
```
Nhờ cách viết này, thay vì phải dùng hàng tá lệnh `if-else` để xem `if (role == ADMIN) point = 100`, bạn chỉ cần gọi `role.getPoint()` một cách cực kỳ thanh lịch (OOP OOP).

## 7. Common Mistakes

- **Sai lầm chết người: Lưu `.ordinal()` vào Database.**
  Hàm `.ordinal()` trả về số thứ tự (index từ 0) của phần tử trong Enum. Nhiều bạn lưu thẳng con số này vào CSDL để tiết kiệm vài byte.
  *Hậu quả:* Tháng sau, Sếp yêu cầu thêm trạng thái `CANCELLED` vào giữa `PENDING` và `PAID`. Ban đầu `PAID` là 1, nay nó bị xô lệch thành 2. Toàn bộ Dữ liệu cũ trong Database sẽ bị sai ý nghĩa hoàn toàn!
  *Cách đúng:* LUÔN LUÔN dùng `.name()` (lưu chuỗi "PAID") hoặc tạo thêm một trường `dbCode` như ví dụ trên để lưu cố định vào DB.

## 8. Edge Cases

- **Switch-case với Enum:** 
  Java hỗ trợ lệnh `switch` trực tiếp trên Enum rất tự nhiên. Bắt đầu từ Java 14, bạn có thể dùng **Switch Expression** để code gọn hơn nữa, và trình biên dịch sẽ nhắc nhở (warning) nếu bạn quên xử lý một phần tử nào đó trong Enum, giúp code không bao giờ bị lọt logic.

## 9. Performance Consideration

Khi bạn dùng một `Enum` làm Khóa (Key) trong `Map` hoặc `Set`, TUYỆT ĐỐI KHÔNG dùng `HashMap` hay `HashSet` thông thường!
Các Kỹ sư Java đã tạo ra 2 cấu trúc dữ liệu thiết kế riêng cho Enum: **`EnumMap`** và **`EnumSet`**.
Bên dưới gầm xe, `EnumMap` không hề băm (hash) như HashMap. Nó sử dụng trực tiếp một **Mảng một chiều (Array)** thông thường, lấy số `.ordinal()` làm index. Tốc độ truy xuất của nó là O(1) tuyệt đối, không bao giờ bị đụng độ (Collision) và tiết kiệm RAM kinh khủng. Luôn luôn dùng `EnumMap` nếu Key là Enum!

## 10. Best Practices

- **Dùng Enum để tạo Singleton:** 
  Theo Joshua Bloch (Tác giả cuốn Effective Java), tạo Singleton bằng Enum là cách an toàn và hoàn hảo nhất trong Java. Nó miễn nhiễm với mọi cuộc tấn công bằng Reflection (khởi tạo lậu) và Serialized (lỗi tạo nhiều instance khi đọc từ file).
  ```java
  public enum ConfigManager {
      INSTANCE; // Đây là biến Singleton duy nhất
      public void loadConfig() { ... }
  }
  ```

## 11. Interview Questions

1. **Tại sao sử dụng Enum lại tốt hơn dùng hằng số `public static final int`?**
   *Gợi ý:* Vì Type-safety (Kiểu an toàn). Trình biên dịch sẽ báo lỗi nếu truyền sai giá trị. Ngoài ra Enum hỗ trợ OOP (có thể chứa biến, hàm, đa hình) trong khi `int` chỉ là con số vô tri.
2. **Enum có thể implement (thực thi) Interface được không?**
   *Gợi ý:* CÓ. Một Enum không thể kế thừa Class (vì đã kế thừa java.lang.Enum), nhưng nó hoàn toàn có thể implement nhiều Interfaces để áp dụng thiết kế Đa hình (Polymorphism).
3. **Tại sao không nên lưu kết quả hàm `ordinal()` của Enum vào Database?**
   *Gợi ý:* Vì số `ordinal` phụ thuộc vào thứ tự khai báo (vị trí từ trên xuống). Nếu sau này có người chèn (insert) một phần tử Enum mới vào giữa, các số ordinal phía dưới sẽ bị thay đổi, làm sai lệch toàn bộ dữ liệu lịch sử trong DB.

## 12. Exercises

**Đa hình bằng Enum (Enum Polymorphism):**
1. Hãy tạo một Enum `Operation` gồm 4 phần tử: `PLUS`, `MINUS`, `MULTIPLY`, `DIVIDE`.
2. Khai báo một phương thức trừu tượng (abstract method) ngay bên trong Enum: `public abstract double apply(double x, double y);`.
3. Java sẽ yêu cầu mỗi phần tử (`PLUS`, `MINUS`...) phải tự mở ngoặc nhọn `{}` và implement hàm `apply` đó với phép toán tương ứng (ví dụ `return x + y;`).
4. Tại hàm Main, hãy gọi `Operation.PLUS.apply(5, 3)` và ngỡ ngàng trước vẻ đẹp kinh ngạc của kiến trúc OOP bên trong Enum!

## 13. References

- [Effective Java - Item 34: Use enums instead of int constants](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/)
- [Baeldung - A Guide to Java Enums](https://www.baeldung.com/a-guide-to-java-enums)
