# 07 - Giao diện (Interface)

## 1. Purpose

Chương này đi sâu vào **Interface** - công cụ sắc bén nhất để thiết kế kiến trúc phần mềm lỏng lẻo (Loosely Coupled) trong Enterprise Java. 
Mục tiêu là phân biệt rạch ròi giữa Abstract Class (Tái sử dụng trạng thái/hành vi) và Interface (Thiết lập Bản hợp đồng/Khả năng). Chúng ta cũng sẽ cập nhật các tính năng mới của Interface từ Java 8 (Default methods) và Java 9 (Private methods).

## 2. Prerequisite

- Đã nắm vững `06-Abstraction`.
- Hiểu khái niệm Đa hình (Polymorphism) và Overriding.

## 3. Overview

Nếu Kế thừa Class (Inheritance) dùng để diễn tả mối quan hệ **IS-A (Là một)**, thì Interface dùng để diễn tả mối quan hệ **CAN-DO (Có khả năng làm gì)** hoặc **HAS-A BEHAVIOR**.

Ví dụ: 
- Chim (Bird) **IS-A** Động vật (Animal) -> `class Bird extends Animal`.
- Chim (Bird) và Máy bay (Airplane) không có họ hàng gì với nhau, nhưng cả hai đều **CAN-DO** bay (Flyable). -> `class Bird implements Flyable`, `class Airplane implements Flyable`.

Interface hoạt động như một **Bản hợp đồng (Contract)**. Bất kỳ Class nào đặt bút ký tên (dùng từ khóa `implements`) vào hợp đồng đó, đều **bắt buộc** phải cung cấp phần thực thi cho tất cả các điều khoản (abstract methods) ghi trong hợp đồng.

## 4. Core Concept

### 4.1. Cấu trúc cơ bản của Interface
Khai báo bằng từ khóa `interface`. Trước Java 8, một Interface là một tập hợp thuần túy của:
- **Hằng số (Constants):** Bất kỳ biến nào bạn khai báo trong Interface đều bị trình biên dịch tự động gắn ép từ khóa `public static final`. (Nghĩa là nó là hằng số dùng chung, không thay đổi được).
- **Phương thức trừu tượng (Abstract Methods):** Bất kỳ hàm nào bạn khai báo đều tự động bị gắn ép từ khóa `public abstract`.

### 4.2. Khả năng Đa kế thừa (Multiple Inheritance of Type)
Mặc dù Java cấm Lớp C `extends` Lớp A và Lớp B (để tránh Bài toán Kim cương về Dữ liệu), Java **hoàn toàn cho phép** Lớp C `implements` Interface A và Interface B.
Tại sao? Vì Interface không chứa dữ liệu (Không có biến Instance/State). Nó chỉ chứa khai báo hàm. Nên dù Interface A và B có hàm trùng tên đi nữa, nó cũng không gây ra xung đột vùng nhớ.

## 5. Internal Mechanism

### `invokeinterface` và bảng `itable`
Khi JVM gọi một hàm của Interface lúc Runtime, cơ chế hoạt động của nó khác với Abstract Class (`invokevirtual` và `vtable`).
Vì một Class có thể implement rất nhiều Interface khác nhau (thứ tự ngẫu nhiên), JVM phải duy trì một cấu trúc phức tạp hơn gọi là **Interface Method Table (itable)**. Khi gọi lệnh `invokeinterface` trong Bytecode, JVM mất thêm chút công sức tra cứu xem Interface đó nằm ở đâu trong mớ lộn xộn các Interfaces mà class này implement.
Do đó, về mặt lý thuyết thấp tầng, gọi Interface sẽ chậm hơn một chút xíu so với gọi Abstract Class.

## 6. Example

Hệ thống lưu trữ Đám mây (Cloud Storage System):

```java
// 1. Bản Hợp Đồng
public interface Uploadable {
    // Trình biên dịch tự hiểu đây là: public static final int MAX_SIZE_MB = 100;
    int MAX_SIZE_MB = 100; 

    // Trình biên dịch tự hiểu đây là: public abstract void uploadFile(String fileName);
    void uploadFile(String fileName);
}

// 2. Class Ký hợp đồng
public class AWSS3Storage implements Uploadable {
    @Override
    public void uploadFile(String fileName) {
        System.out.println("Đang upload " + fileName + " lên Amazon S3...");
    }
}

public class GoogleDriveStorage implements Uploadable {
    @Override
    public void uploadFile(String fileName) {
        System.out.println("Đang upload " + fileName + " lên Google Drive...");
    }
}

// 3. Sử dụng thông qua Đa hình
public class Main {
    public static void main(String[] args) {
        // Biến kiểu Interface trỏ tới Đối tượng cụ thể (Loosely Coupled)
        Uploadable storage = new AWSS3Storage(); 
        storage.uploadFile("document.pdf");
    }
}
```
*Lợi ích Enterprise:* Giả sử công ty chuyển từ AWS sang Google Drive, bạn chỉ cần sửa đúng 1 dòng mã khởi tạo `new GoogleDriveStorage()`. Phần code còn lại sử dụng biến `storage` hoàn toàn không bị ảnh hưởng.

## 7. Common Mistakes

- **Cố gắng tạo biến Instance trong Interface:**
  Nếu bạn gõ `int count = 0;` trong Interface, bạn tưởng đó là biến đếm riêng cho mỗi đối tượng. Không! Nó đã bị dịch thành `public static final int count = 0;`. Mọi thay đổi kiểu `count++` từ class con sẽ báo lỗi biên dịch.
- **Khai báo `private` hoặc `protected` cho các phương thức trừu tượng:**
  Các phương thức trong hợp đồng phải luôn luôn mở cửa (`public`) để đối tác còn biết đường mà ký và thực thi. Việc gán `private abstract` là vô nghĩa và gây lỗi.

## 8. Edge Cases

### Sự thay đổi ngoạn mục từ Java 8: `default` methods
Trong quá khứ, nếu một Interface được tạo ra và có 1 triệu class implement nó, nếu bạn thêm 1 hàm mới vào Interface đó, 1 triệu class kia sẽ vỡ trận (báo lỗi compile vì thiếu hàm).
Để cứu vãn (Backward compatibility), Java 8 giới thiệu **Default Method**.

```java
public interface Uploadable {
    void uploadFile(String fileName);

    // Bắt đầu từ Java 8, Interface có quyền chứa thân hàm bằng từ khóa default
    default void cancelUpload() {
        System.out.println("Tính năng hủy chưa được hỗ trợ mặc định.");
    }
}
```
Nhờ từ khóa `default`, các class cũ không bắt buộc phải Override hàm này (nó sẽ lấy logic mặc định của Interface). 

**Bài toán Kim Cương (Diamond Problem) hồi sinh!**
Nhờ `default` method, giờ đây Interface đã mang theo *Hành vi*. Nếu một class implement 2 Interface cùng có chung một `default` method tên là `print()`, Trình biên dịch sẽ lập tức báo lỗi! 
*Cách giải quyết:* Lớp con BẮT BUỘC phải Override hàm `print()` đó, và nếu muốn, nó có thể chọn gọi hàm của 1 trong 2 Interface bằng cú pháp đặc biệt: `InterfaceA.super.print();`

### Private Methods (Từ Java 9)
Java 9 cho phép viết các hàm `private` trong Interface (có thân hàm). Mục đích duy nhất là để các `default` method trong cùng Interface gọi lẫn nhau, nhằm tái sử dụng mã nguồn và giữ code sạch sẽ.

## 9. Performance Consideration

- **Hiệu năng của `invokeinterface`:**
  Như đã nói ở mục 5, `invokeinterface` chậm hơn `invokevirtual`. Tuy nhiên, với các JVM hiện đại (HotSpot), JIT Compiler áp dụng kỹ thuật **Megamorphic Inline Caching** khiến sự chênh lệch tốc độ này chỉ còn đo được bằng nano-giây. Trong thực tế, bạn không bao giờ nên hi sinh tính linh hoạt của Interface lấy vài nano-giây hiệu năng.

## 10. Best Practices

- **Interface Segregation Principle (ISP):**
  Chữ `I` trong SOLID. Nguyên tắc này dạy rằng: Đừng tạo ra một "Interface Thập Cẩm" (Fat Interface). 
  *Thay vì:* `interface MultiFunctionPrinter { print(); scan(); fax(); }`
  *Hãy chia nhỏ:* `interface Printable`, `interface Scannable`. 
  Vì nếu một cái máy in cũ chỉ biết in, mà ép nó ký hợp đồng `MultiFunctionPrinter` thì nó phải bỏ trống hàm `scan()` và `fax()`, vi phạm thiết kế.
- **Dependency Injection (Tiêm phụ thuộc):**
  Luôn dùng Interface làm kiểu dữ liệu cho các biến phụ thuộc (như ở ví dụ mục 6). Đây là cốt lõi của các framework vĩ đại như Spring Boot (Inversion of Control).

## 11. Interview Questions

1. **Sự khác biệt cốt lõi lớn nhất giữa Abstract Class và Interface là gì?**
   *Gợi ý:* Abstract class có thể duy trì **Trạng thái (State/Instance Fields)**, Interface thì tuyệt đối không. Một Class chỉ có thể kế thừa 1 Abstract class, nhưng có thể implement nhiều Interface.
2. **Tại sao Java 8 lại phải đưa `default method` vào Interface?**
   *Gợi ý:* Để giải quyết bài toán tương thích ngược (Backward Compatibility). Nhờ nó, Java mới có thể thêm các hàm như `stream()` vào Interface `Collection` mà không làm vỡ (break code) hàng tỷ dòng code cũ đang implement `Collection`.
3. **Các biến trong Interface mang đặc tính gì?**
   *Gợi ý:* Mặc định luôn là `public static final` (Hằng số tĩnh).

## 12. Exercises

**Bài tập Đa Interface & Giải quyết xung đột:**
1. Tạo 2 Interface `Camera` và `GPS`.
   - `Camera` có default method `public default void powerOn() { System.out.println("Camera on"); }`
   - `GPS` cũng có default method `public default void powerOn() { System.out.println("GPS on"); }`
2. Tạo class `SmartPhone implements Camera, GPS`.
3. Nhìn xem IDE báo lỗi gì. Hãy tiến hành Override hàm `powerOn()` trong `SmartPhone`. 
4. Bên trong hàm Override, hãy viết code để nó in ra dòng chữ báo thiết bị bật, sau đó lần lượt gọi đến `powerOn` của cả Camera và GPS bằng cú pháp `InterfaceName.super.methodName()`.

## 13. References

- [JLS - Chapter 9: Interfaces](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html)
- [Oracle - Default Methods](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html)
- [SOLID Principles - Interface Segregation Principle](https://www.baeldung.com/java-interface-segregation)
