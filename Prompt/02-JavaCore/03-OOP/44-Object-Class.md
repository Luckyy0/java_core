# 44 - Lớp Object (Tổ tiên tối cao)

## 1. Purpose

Trong gia phả họ hàng của thế giới Java, dù bạn viết Class nào, nó cũng phải có nguồn cội.
Chương này giới thiệu về lớp **`java.lang.Object`** - Thủy tổ (The Root Class) của toàn bộ các Lớp trong Java. Hiểu về lớp `Object` giúp bạn biết tại sao mọi đối tượng đều tự nhiên có sẵn các hàm như `toString()`, `equals()` mà bạn không hề tự tay viết ra.

## 2. Prerequisite

- Đã đọc `32-Classes.md` và `35-Inheritance.md` (Hiểu rõ Kế thừa).

## 3. Overview

Khi bạn tạo một class trống trơn:
`public class Car { }`
Trình biên dịch Java (Compiler) không để nó trống như vậy. Nó sẽ lén lút sửa code của bạn thành:
`public class Car extends Object { }`

Sự thật: **MỌI CLASS TRONG JAVA (kể cả Mảng) ĐỀU KẾ THỪA TỪ LỚP `Object`**.
Nếu Class `A` kế thừa `B`, và `B` kế thừa `Object`, thì `A` vẫn là con cháu của `Object`. Do đó, lớp `Object` đóng vai trò là Lớp Đỉnh Chuẩn (Top-level) trên cùng của cây phả hệ.

## 4. Core Concept

Vì mọi thứ đều kế thừa từ `Object`, nên mọi Đối tượng đều **được thừa hưởng 11 Phương thức** cốt lõi từ tổ tiên truyền lại. Những hàm quan trọng nhất bao gồm:

1. `toString()`: Trả về một chuỗi đại diện cho Object.
2. `equals(Object obj)`: So sánh xem 2 Object có bằng nhau không.
3. `hashCode()`: Trả về mã băm (số nguyên) của Object.
4. `getClass()`: Trả về thông tin Lớp (Reflection) của Object lúc đang chạy.
5. `clone()`: Tạo ra một bản sao y hệt của Object.
6. `finalize()`: (Đã bị cấm xài) Hàm gọi trước khi Garbage Collector tiêu diệt Object.
7. `wait()`, `notify()`, `notifyAll()`: Dùng để các Luồng (Threads) giao tiếp với nhau (Sẽ học ở phần Concurrency).

## 5. Internal Mechanism

**Tại sao lại phải ép mọi thứ kế thừa từ `Object`?**
Câu trả lời là để phục vụ cho tính **Đa hình tối thượng (Ultimate Polymorphism)**.
Giả sử bạn viết một hàm muốn nhận VÀO BẤT CỨ DỮ LIỆU GÌ TRÊN ĐỜI (từ String, Scanner, cho đến Con chó, Con mèo). Nếu không có một Lớp tổ tiên chung, bạn sẽ phải viết hàng ngàn hàm Overload khác nhau.
Nhờ có lớp `Object`, bạn chỉ cần viết:
`public void doSomething(Object obj)`
Lúc này, bạn có thể truyền cái gì vào hàm đó cũng được! (Ví dụ: `ArrayList` của Java phiên bản cũ lưu trữ mọi thứ dưới dạng `Object`).

## 6. Example

**Vấn đề kinh điển với hàm `toString()`:**

```java
class Student {
    String name = "Alice";
}

public class ObjectDemo {
    public static void main(String[] args) {
        Student s = new Student();
        
        // Bạn chưa hề viết hàm toString() trong class Student.
        // Nhưng gọi hàm này vẫn hợp lệ vì nó được kế thừa từ lớp Object.
        System.out.println(s.toString()); 
        
        // Hoặc truyền trực tiếp vào println, Java sẽ tự động gọi ngầm s.toString()
        System.out.println(s); 
    }
}
```
*Kết quả in ra:* `Student@1b6d3586`
*Tại sao?* Vì hàm `toString()` gốc của tổ tiên `Object` được viết như sau: Nối tên Class + Chữ `@` + Địa chỉ mã băm (dạng Hexa). Thông tin này hoàn toàn VÔ NGHĨA đối với con người.

## 7. Common Mistakes

- **Không Override hàm `toString()` cho các Class Dữ liệu:**
  Khi bạn làm dự án, nếu bạn in ra List Danh sách Khách hàng mà console toàn hiện ra một đám `Customer@74a10858`, bạn sẽ không thể Debug được dữ liệu đang sai ở đâu. Bạn PHẢI tự viết đè (Override) hàm `toString()` trong lớp Customer để nó in ra thông tin thực tế: `Customer{name='Alice', age=25}`.
  *(Rất may, mọi IDE như IntelliJ đều có phím tắt tạo tự động hàm này chỉ trong 1 giây).*

## 8. Edge Cases

- **Lớp Nguyên Thủy (Primitive Types):**
  Các biến nguyên thủy như `int`, `double`, `boolean`, `char` KHÔNG PHẢI LÀ OBJECT. Do đó, chúng KHÔNG kế thừa từ lớp `Object` và không có hàm `toString()`. Đó là lý do Java phải chế ra các Wrapper Classes (`Integer`, `Double`) để bọc chúng lại thành Object khi cần thiết. (Sẽ học ở Bài 19/Phần OOP - nếu chưa học).
- **Mảng (Arrays):**
  Mảng (kể cả mảng `int[]`) BẢN CHẤT LÀ OBJECT. Mảng cũng kế thừa các hàm của lớp `Object`.

## 9. Performance Consideration

Khi bạn gộp mọi thứ vào mảng `Object[]` (Ví dụ `Object[] arr = {1, "Hello", new Car()};`), để lôi một cái xe ra xài, bạn BẮT BUỘC phải dùng phép **Ép kiểu (Downcasting)**: `Car myCar = (Car) arr[2];`.
Việc ép kiểu ngược xuống từ `Object` tốn chi phí kiểm tra lúc Runtime (Tránh `ClassCastException`). Hơn nữa, nó đánh mất hoàn toàn tính An toàn Kiểu (Type-safety). Trừ khi viết các bộ thư viện Core (như Spring Framework, Hibernate), trong mã ứng dụng thông thường, bạn NÊN TRÁNH dùng `Object` làm kiểu tham số chung chung, mà hãy dùng **Generics (Kiểu Tổng quát - `<T>`)** (Học ở Phần 8).

## 10. Best Practices

- Luôn luôn, LUÔN LUÔN tạo (Generate) hàm `toString()` cho bất kỳ Class nào đóng vai trò lưu trữ dữ liệu (Model / DTO / Entity). Đừng để lúc Debug phải ngồi khóc vì console chỉ toàn mã Hexa vô nghĩa.

## 11. Interview Questions

1. **Lớp nào đứng trên cùng trong cây phả hệ Kế thừa của Java?**
   *Gợi ý:* Lớp `java.lang.Object`.
2. **Nếu tôi truyền trực tiếp một Object vào `System.out.println(myObj)`, Java sẽ làm gì dưới nền?**
   *Gợi ý:* Nó sẽ tự động gọi ngầm phương thức `myObj.toString()` để lấy chuỗi và in ra.
3. **Tại sao hàm `wait()` và `notify()` để đồng bộ đa luồng (Threads) lại được định nghĩa ở lớp `Object` chứ không phải ở lớp `Thread`?**
   *Gợi ý:* (Câu hỏi cực khó) Bởi vì trong Java, BẤT KỲ Object nào cũng có thể đóng vai trò là một "Cái ổ khóa" (Monitor/Lock) để phân luồng. Việc đặt ở lớp `Object` cho phép mọi thực thể trên đời đều có năng lực khóa-mở luồng.

## 12. Exercises

1. Viết một Class `Product` có 2 thuộc tính: `id` và `name`.
2. Khởi tạo một Object `Product` và in nó ra màn hình. (Bạn sẽ thấy mã Hexa).
3. Mở IntelliJ, dùng phím tắt `Alt + Insert` (Hoặc chuột phải chọn Generate), chọn `toString()`, bôi đen cả 2 thuộc tính và Enter.
4. Chạy lại chương trình và quan sát dòng chữ đẹp đẽ vừa được in ra.

## 13. References

- [Oracle Java Tutorials - The Object Class](https://docs.oracle.com/javase/tutorial/java/IandI/objectclass.html)
- [Baeldung - Java Object Class](https://www.baeldung.com/java-lang-object)
