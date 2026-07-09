# 05 - Cấu trúc chương trình Java (Java Program Structure)

## 1. Purpose

Chương này phân tích giải phẫu một tệp mã nguồn Java (`.java`). Mục tiêu là giúp bạn hiểu lý do đằng sau triết lý "Mọi thứ đều là đối tượng" của Java, cách Java quản lý các không gian tên (namespace) để tránh xung đột mã trong các dự án Enterprise khổng lồ, và cách một chương trình bắt đầu thực thi thông qua điểm neo (entry point) `main`.

Hiểu rõ cấu trúc này giúp bạn không bao giờ gặp phải các lỗi ngớ ngẩn như "Class not found" hay lỗi tổ chức file khi làm việc với các hệ thống 빌드 (build systems) như Maven hay Gradle.

## 2. Prerequisite

- Đã hiểu cơ bản về Bytecode ở chương `04-Bytecode-Introduction`.
- Đã từng nhìn thấy (hoặc viết thử) một dòng code Java cơ bản (như `Hello World`).

## 3. Overview

Trong một số ngôn ngữ như Python hay JavaScript, bạn có thể tạo một file trắng, gõ dòng `print("Hello")` và chạy ngay lập tức. Cú pháp đó gọi là hàm toàn cục (global function) hay mã kịch bản (scripting).

**Java từ chối cách làm này (ít nhất là trước Java 21).** 
Triết lý thiết kế của Java rất nghiêm ngặt: 
- Mọi dòng code thực thi đều phải nằm trong một **Phương thức (Method)**.
- Mọi phương thức đều phải nằm trong một **Lớp (Class)**.
- Mọi lớp đều nên nằm trong một **Gói (Package)**.

Kiến trúc này nhìn qua có vẻ cồng kềnh, nhưng nó là nền tảng để giữ cho các dự án Enterprise (với hàng triệu dòng code) luôn ngăn nắp và có thể bảo trì được.

## 4. Core Concept

Một file `.java` điển hình luôn tuân theo một trật tự bất di bất dịch (từ trên xuống dưới):

### 4.1. Khai báo Package (Gói)
```java
package com.enterprise.banking;
```
Package là thư mục logic chứa class của bạn. Giống như họ và tên trong đời thực. Có thể có rất nhiều class tên là `User` (ví dụ `User` của thư viện database, `User` của thư viện security). Nhờ có Package, máy ảo sẽ biết phân biệt chúng bằng tên đầy đủ: `com.database.User` khác với `com.security.User` (Tên này gọi là Fully Qualified Class Name - FQCN).

### 4.2. Khai báo Import (Nhập khẩu)
```java
import java.util.List;
import java.util.ArrayList;
```
Khi bạn muốn sử dụng một class từ một Package khác, bạn không thể gọi mỗi tên ngắn của nó được. Bạn phải `import` nó vào. Lệnh này báo cho trình biên dịch biết: *"Khi tôi gõ `List` ở dưới, ý tôi là `java.util.List`"*.

### 4.3. Khai báo Class (Lớp)
```java
public class TransactionService {
    // Nội dung class
}
```
Khối nhà chính chứa logic. Mỗi file `.java` chỉ được phép chứa **tối đa một class mang từ khóa `public`**, và tên file phải trùng khớp chính xác (phân biệt hoa thường) với tên class public đó (ví dụ file `TransactionService.java`).

### 4.4. Điểm khởi đầu - Hàm Main
```java
public static void main(String[] args) {
    // Code chạy từ đây
}
```
Khi bạn bảo JVM "Hãy chạy class này", JVM sẽ tìm kiếm một phương thức có chữ ký (signature) chính xác như trên. 
- `public`: Để JVM từ bên ngoài có thể nhìn thấy và gọi được.
- `static`: Để JVM có thể gọi hàm này ngay lập tức mà không cần tốn bộ nhớ khởi tạo (instantiate) class `TransactionService`.
- `void`: Hàm main không trả về giá trị gì cho JVM.
- `String[] args`: Nhận các tham số (arguments) truyền vào từ giao diện dòng lệnh (Command line).

## 5. Internal Mechanism

Trình biên dịch `javac` và máy ảo `java` quản lý cấu trúc này dựa trên **Hệ thống tệp vật lý (File System)** thông qua biến môi trường **CLASSPATH**.

Nếu bạn khai báo `package com.enterprise.banking;`, Java ép buộc tệp `TransactionService.java` của bạn **bắt buộc** phải nằm trong một cấu trúc thư mục vật lý khớp chính xác: `com/enterprise/banking/TransactionService.java`.

Nếu file của bạn nằm ở thư mục `C:\Code`, trình biên dịch sẽ nhảy vào `C:\Code\com\enterprise\banking` để tìm tệp. Sự ràng buộc cứng nhắc giữa "Gói logic" và "Thư mục vật lý" này là cốt lõi để JVM load các class cực nhanh mà không bị nhầm lẫn.

## 6. Example

Dưới đây là một cấu trúc chương trình Java hoàn chỉnh:

```java
// 1. Package declaration
package vn.edu.school;

// 2. Import statements
import java.util.Date;
import java.util.Scanner;

// 3. Class declaration
public class StudentManager {

    // 4. Fields (Thuộc tính)
    private String schoolName = "Tech Academy";

    // 5. Entry point method
    public static void main(String[] args) {
        System.out.println("Starting application...");
        Date today = new Date();
        System.out.println("Current Date: " + today);
    }
}
```

Nếu lưu file này, nó phải được lưu với tên `StudentManager.java` trong thư mục `vn/edu/school/`.

## 7. Common Mistakes

- **Sai tên file và tên public class:** Đặt tên class là `MyClass` nhưng lưu file là `myclass.java` (sai viết hoa/thường). Trình biên dịch sẽ báo lỗi `class MyClass is public, should be declared in a file named MyClass.java`.
- **Cấu trúc thư mục không khớp Package:** Khai báo `package com.abc;` nhưng lại ném thẳng file đó ra màn hình Desktop để compile. JVM sẽ báo lỗi `NoClassDefFoundError` lúc chạy vì nó không tìm thấy thư mục `com/abc`.

## 8. Edge Cases

- **Nhiều Class trong một file:** Bạn có thể khai báo 2 class trong 1 file `Vehicle.java`.
  ```java
  public class Vehicle {} // Lớp public duy nhất
  class Engine {} // Lớp không public (Package-private)
  ```
  Khi compile, `javac` sẽ tách ra thành 2 file riêng biệt: `Vehicle.class` và `Engine.class`. Mặc dù Java cho phép điều này, nhưng trong thực tế Enterprise, quy tắc là: **1 file `.java` chỉ chứa duy nhất 1 class**.
- **Khối khởi tạo tĩnh (Static Initialization Blocks):** Bạn có thể viết các đoạn code không nằm trong bất kỳ phương thức nào, mà nằm trong khối `static { ... }`. Khối này sẽ tự động chạy khi class được nạp (load) vào bộ nhớ, *trước cả khi hàm main() chạy*.

## 9. Performance Consideration

- **Wildcard Import (`import java.util.*;`):** Nhiều người lầm tưởng việc dùng dấu sao `*` để import hàng trăm class sẽ làm ứng dụng chạy chậm hoặc ngốn RAM. Hoàn toàn sai! Việc import chỉ là một chỉ dẫn cho **Trình biên dịch (javac)** tìm class. Khi biên dịch thành Bytecode, `javac` chỉ nhúng chính xác các class bạn đã dùng. Không có khái niệm "import thừa" trong file `.class` hay lúc chạy ở JVM.
- Mặc dù không ảnh hưởng performance lúc chạy, việc dùng `*` dễ gây ra xung đột tên (Ví dụ: `java.util.Date` và `java.sql.Date`).

## 10. Best Practices

- **Naming Convention (Quy tắc đặt tên):**
  - Tên Package: Chữ thường hoàn toàn, viết ngược tên miền công ty (Reverse Domain Name). Ví dụ: Công ty `google.com` sẽ đặt package là `com.google.projectname`.
  - Tên Class / Interface: Sử dụng `PascalCase` (Chữ hoa từng từ). Ví dụ: `PaymentProcessor`.
  - Tên Method / Biến: Sử dụng `camelCase` (Chữ thường bắt đầu, viết hoa các từ sau). Ví dụ: `calculateTotal()`.
  - Hằng số (Constants): Sử dụng `UPPER_SNAKE_CASE` (Viết hoa toàn bộ, cách nhau bằng gạch dưới). Ví dụ: `MAX_CONNECTION`.
- Luôn sử dụng thư mục theo chuẩn của Maven/Gradle: Đặt toàn bộ mã nguồn vào `src/main/java`.

## 11. Interview Questions

1. **Tại sao phương thức `main` trong Java bắt buộc phải khai báo là `static`?**
   *Gợi ý:* Nếu không có `static`, JVM sẽ phải khởi tạo một đối tượng (Object) của class đó bằng từ khóa `new`. Mà muốn gọi `new` thì cần biết các tham số truyền vào Constructor (nếu có). `static` cho phép JVM gọi hàm main() trực tiếp từ tên Class mà không cần tạo Object.
2. **Tôi có thể có 2 lớp mang từ khóa `public` trong cùng một file `.java` không? Tại sao?**
   *Gợi ý:* Không. Trình biên dịch sử dụng tên của public class để định danh tên file `.java`. Một file không thể có 2 tên khác nhau.
3. **Có sự khác biệt về tốc độ chạy khi dùng `import java.util.*` so với `import java.util.List` không?**
   *Gợi ý:* Không hề khác biệt ở Runtime (lúc chạy). Trình biên dịch sẽ bỏ qua tất cả những class bạn không dùng đến.

## 12. Exercises

**Bài tập thiết kế cấu trúc:**
1. Hãy thiết kế (trên giấy hoặc file text) cấu trúc package cho một ứng dụng ngân hàng. Ứng dụng này có các nghiệp vụ: `User` (quản lý người dùng), `Transaction` (giao dịch), và `Notification` (gửi SMS/Email). Hãy viết ra các tên Package theo chuẩn Reverse Domain Name (Giả sử công ty bạn là `vnpay.vn`).
2. Viết một file `App.java` (đặt trong package `vn.vnpay.core`), chứa hàm `main`. Trong hàm `main`, in ra các đối số `args` mà người dùng truyền vào (gợi ý: duyệt mảng `args` bằng vòng lặp). Biên dịch và chạy trên terminal.

## 13. References

- [JLS - Chapter 7: Packages and Modules](https://docs.oracle.com/javase/specs/jls/se21/html/jls-7.html)
- [JLS - Chapter 8: Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html)
- [Maven Standard Directory Layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
