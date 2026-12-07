# 02 - Lớp bao bọc và Bộ nhớ đệm số nguyên (Wrapper Class & Integer Cache)

## 1. Purpose

Chương này giải thích cơ chế "Đóng hộp" (Autoboxing) của Java. 
Mục tiêu là giúp bạn hiểu sự khác biệt cốt lõi về hiệu năng giữa kiểu Nguyên thủy (Primitive) và Lớp bao bọc (Wrapper Class). Quan trọng hơn, bạn sẽ khám phá ra chiếc bẫy chết người mang tên **Integer Cache** - thứ đã gây ra vô số bug logic so sánh bằng `==` trong các ứng dụng Enterprise.

## 2. Prerequisite

- Hiểu sự khác biệt cơ bản giữa Primitive type (nằm trên Stack) và Object (nằm trên Heap) từ chương `01-Stack` (Module 04).
- Phân biệt được phép so sánh địa chỉ (`==`) và phép so sánh nội dung (`.equals()`).

## 3. Overview

Java có 8 kiểu dữ liệu nguyên thủy (Primitive Types): `int`, `char`, `boolean`, `double`,... Các kiểu này cực kỳ nhanh gọn vì giá trị của chúng nằm trực tiếp trên Stack.
Tuy nhiên, triết lý của Java là Hướng Đối Tượng (Mọi thứ nên là Object). Đặc biệt, hệ thống Collections (như `List`, `Map`) và Generics (`<T>`) **CHỈ CHẤP NHẬN OBJECT**, không chấp nhận primitive. 
Từ đó, các **Wrapper Class** ra đời (`Integer`, `Character`, `Boolean`, `Double`...) như một "lớp vỏ bọc Object" để bọc lấy cái lõi primitive bên trong, giúp primitive có thể chơi chung sân với hệ sinh thái OOP.

## 4. Core Concept

### Cơ chế Autoboxing và Unboxing (Tự động đóng mở hộp)
Trước Java 5, lập trình viên phải "đóng/mở hộp" thủ công rất vất vả:
`Integer obj = Integer.valueOf(10);` (Đóng hộp)
`int x = obj.intValue();` (Mở hộp)

Từ Java 5, Trình biên dịch (Compiler) tự động làm việc này cho bạn:
- **Autoboxing:** `Integer a = 10;` (Trình biên dịch tự động dịch thành `Integer.valueOf(10)`).
- **Unboxing:** `int b = a;` (Trình biên dịch tự động gọi `a.intValue()`).

### Integer Cache (Hồ chứa số nguyên)
Cũng giống như String Pool sinh ra để tái sử dụng chữ, JVM sinh ra **Integer Cache** để tái sử dụng các con số nhỏ. 
Theo Đặc tả Ngôn ngữ Java (JLS), JVM bắt buộc phải tạo sẵn một mảng cache chứa các đối tượng `Integer` có giá trị từ **-128 đến 127**. 
- Khi bạn gọi `Integer a = 10`, số 10 nằm trong khoảng Cache. JVM sẽ KHÔNG TẠO Object mới, mà lấy luôn Object số 10 có sẵn trong Cache trả về.
- Khi bạn gọi `Integer b = 200` (tức `Integer.valueOf(200)`), số 200 nằm NGOÀI khoảng Cache. Phương thức `Integer.valueOf(200)` sẽ nội bộ cấp phát một đối tượng `Integer` mới trên vùng nhớ Heap *(lưu ý: từ Java 9, constructor công khai `new Integer(int)` đã bị đánh dấu `@Deprecated(forRemoval = true)`, lập trình viên chỉ nên dùng `Integer.valueOf()` hoặc autoboxing).*

## 5. Internal Mechanism

Tại sao JLS lại chọn khoảng `-128 đến 127`? 
Dựa trên thống kê từ hàng triệu dòng code, các kỹ sư nhận thấy những con số nhỏ (như `0`, `1`, `i++` trong vòng lặp) chiếm phần lớn các phép tính trong lập trình. Việc tạo sẵn và cache chúng ở mức hệ thống giúp tiết kiệm hàng tấn RAM và giảm tải khủng khiếp cho Garbage Collector.

## 6. Example

Chiếc bẫy kinh điển: So sánh `==` với Wrapper Class.

```java
public class WrapperTrap {
    public static void main(String[] args) {
        // Trường hợp 1: Trong khoảng Cache (-128 -> 127)
        Integer a = 100;
        Integer b = 100;
        System.out.println(a == b); // Kết quả: TRUE (Vì a và b cùng trỏ vào 1 Object trong Cache)

        // Trường hợp 2: Vượt ngoài khoảng Cache
        Integer c = 200;
        Integer d = 200;
        System.out.println(c == d); // Kết quả: FALSE! (Mỗi biến trỏ tới một Object riêng biệt trên Heap)
        
        // CÁCH SỬA ĐÚNG:
        System.out.println(c.equals(d)); // Kết quả: TRUE (So sánh nội dung lõi)
    }
}
```

## 7. Common Mistakes

- **Lỗi `NullPointerException` (NPE) ngầm khi Unboxing:**
  Đây là lỗi cực kỳ phổ biến trong các ứng dụng Spring Boot khi map Data từ Database lên.
  ```java
  Integer userAge = null; // Giá trị trong Database là NULL
  int age = userAge;      // BÙM! NullPointerException văng ra.
  ```
  Lý do: Lệnh `int age = userAge` bị Compiler dịch ngầm thành `int age = userAge.intValue()`. Gọi hàm `intValue()` trên một Object null sẽ gây lỗi NPE lập tức!
- **Dùng Wrapper làm biến chạy vòng lặp:**
  `for (Long i = 0L; i < 1_000_000L; i++)`
  Biến `i` là `Long` (Object). Mỗi lần `i++`, Java phải mở hộp (unboxing) tính toán, rồi lại đóng hộp (autoboxing) tạo ra một `Long` Object mới. Vòng lặp này sẽ vứt ra 1 triệu Object rác trên Heap, bóp nghẹt hiệu năng Server. (Hãy dùng `long i = 0L`).

## 8. Edge Cases

- **Mở rộng Integer Cache trên Production:**
  Nếu hệ thống của bạn thường xuyên tính toán tài chính với các con số lớn hơn 127, bạn có thể ép JVM mở rộng vùng Cache này lúc khởi động bằng cờ:
  `-XX:AutoBoxCacheMax=10000`
  Lúc này, mọi số nguyên từ `-128 đến 10000` đều được tạo sẵn lúc khởi động, giúp tối ưu RAM nhưng bù lại thời gian khởi động app sẽ chậm hơn một chút và tốn RAM nền.

## 9. Performance Consideration

Khi nào dùng **Primitive** và khi nào dùng **Wrapper**?
1. **Dùng Primitive (`int`, `double`):** 
   - Trong các phép toán toán học (Math, Logic).
   - Biến chạy vòng lặp (For-loop, while).
   - Các thuộc tính không bao giờ rỗng (Ví dụ: Số chứng minh nhân dân không thể null).
   -> Tốc độ ánh sáng, kích thước siêu nhỏ, không gây rác GC.
2. **Dùng Wrapper (`Integer`, `Double`):**
   - Bắt buộc phải dùng trong Generics (`List<Integer>`, `Map<String, Double>`).
   - Các trường (Fields) trong Entity/DTO ánh xạ tới Database có khả năng nhận giá trị `NULL`. (Primitive không thể null, mặc định nó là số 0, gây sai lệch logic nghiệp vụ: "Người dùng có 0 đồng" khác với "Chưa biết người dùng có bao nhiêu đồng").

## 10. Best Practices

- **TUYỆT ĐỐI KHÔNG DÙNG TOÁN TỬ `==` ĐỂ SO SÁNH WRAPPER CLASS.**
  Khi thấy 2 biến `Integer`, `Long` so sánh với nhau, hãy xem đó là 2 Object. Bắt buộc phải dùng `.equals()`.
- Công cụ SonarLint (hoặc IntelliJ IDEA) sẽ luôn hiện cảnh báo màu vàng khi bạn gõ `a == b` với Wrapper class. Đừng bao giờ phớt lờ cảnh báo này.

## 11. Interview Questions

1. **Trình bày cơ chế Autoboxing và Unboxing.**
   *Gợi ý:* Autoboxing là trình biên dịch tự động chuyển primitive (int) thành wrapper object (`Integer.valueOf()`). Unboxing là tự động trích xuất primitive từ object (`obj.intValue()`). Xảy ra trong lúc Compile.
2. **Tại sao phép tính `Integer a = 127; Integer b = 127; (a == b)` trả về true, nhưng đổi thành số `128` lại trả về false?**
   *Gợi ý:* Giải thích cơ chế Integer Cache (-128 đến 127). Từ 128 trở đi, mỗi lệnh sẽ tạo ra một instance Object mới trên Heap, nên so sánh địa chỉ (`==`) sẽ fail.
3. **Trong Entities của JPA (Hibernate), tại sao người ta khuyên dùng `Integer id` thay vì `int id`?**
   *Gợi ý:* Vì `int` mặc định là `0`. Khi tạo một Entity mới (chưa lưu vào DB), ID của nó sẽ là `0`. Điều này làm Hibernate khó phân biệt giữa một Record ID=0 đã có trong DB và một Object chưa lưu. Nếu dùng `Integer`, giá trị mặc định là `null`, Hibernate sẽ biết chắc chắn đó là một Object mới.

## 12. Exercises

**Đo lường chi phí Autoboxing:**
1. Viết một chương trình tính tổng từ 0 đến 50 triệu.
2. Hàm số 1:
   ```java
   long sum1 = 0L;
   for (long i = 0; i < 50_000_000; i++) sum1 += i;
   ```
3. Hàm số 2 (Vô tình gõ nhầm chữ hoa):
   ```java
   Long sum2 = 0L;
   for (long i = 0; i < 50_000_000; i++) sum2 += i;
   ```
4. Dùng `System.currentTimeMillis()` đo thời gian chạy của cả 2 hàm.
5. Bạn sẽ thấy Hàm 2 chạy chậm gấp 5 đến 10 lần Hàm 1, đồng thời quạt tản nhiệt của máy tính có thể rú lên vì JVM phải è cổ tạo và xóa 50 triệu Object `Long` liên tục!

## 13. References

- [Java Language Specification - 5.1.7. Boxing Conversion](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html#jls-5.1.7)
- [Baeldung - Java Wrapper Classes](https://www.baeldung.com/java-wrapper-classes)
