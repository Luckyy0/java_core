```yaml
Difficulty: Hard
Prerequisites:
  - 146-Reflection (Bắt buộc)
  - Kiến thức Cơ bản về Java 9 Module System (Jigsaw)
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Dành cho Senior, đặc biệt các dự án Migration lên Java 11/17)
Production Importance: High (Nguyên nhân chính gây crash app khi nâng cấp Java 8 lên 11+)
Java Version:
  - Java 9+
```

# 161 - Modules và Reflection trong Java 9+

## 1. Mục Tiêu Học Tập (Learning Objective)

Trước năm 2017 (từ Java 8 trở xuống), Reflection hoạt động rất tự do. Lệnh `setAccessible(true)` có thể bỏ qua mọi phạm vi truy cập `private` của bất kỳ class nào trong hệ thống, bao gồm cả các class lõi của JDK (như thuộc tính `value` của `String`).

Tuy nhiên, từ Java 9 trở đi (thông qua dự án Jigsaw - Module System), ngôn ngữ Java đã được thiết kế lại để áp dụng tính bao đóng chặt chẽ hơn (Strong Encapsulation). Hệ thống Module được giới thiệu. Nếu một module không mở quyền truy cập, Reflection sẽ không thể can thiệp vào các thành phần nội bộ của nó.

Kết thúc bài học, bạn sẽ hiểu rõ nguyên nhân gây ra ngoại lệ `InaccessibleObjectException`, phân biệt được sự khác nhau giữa từ khóa `exports` và `opens`, cùng với cách sử dụng tùy chọn dòng lệnh `--add-opens` khi nâng cấp phiên bản Java.

## 2. Tính Bao Đóng Kép (The Encapsulation Boundary)

- **Trong các phiên bản Java trước đây (sử dụng Classpath):** Tất cả các class được tải lên cùng một không gian bộ nhớ mà không có rào cản truy cập rõ ràng giữa các thư viện.
- **Trong Java 9+ (sử dụng Module Path):** Các class được nhóm lại và bao đóng trong các module.

Ví dụ, nếu module `A` có class `Secret` và không cấu hình chia sẻ ra bên ngoài, thì module `B` không thể dùng Reflection để truy cập vào các thành phần của `Secret`:

```java
Field f = Secret.class.getDeclaredField("password");
f.setAccessible(true); // Lỗi tại thời điểm runtime (Java 9+)
// Lỗi: java.lang.reflect.InaccessibleObjectException: 
// Unable to make field private String Secret.password accessible: 
// module A does not "opens" package... to module B
```

Máy ảo JVM sẽ ngăn chặn truy cập ngay cả khi bạn đã gọi `setAccessible(true)`. Đây là cơ chế Strong Encapsulation (bao đóng mạnh mẽ) được áp dụng từ Java 9.

## 3. Xuất Các Thành Phần Public (`exports`)

Để module `B` có thể truy cập vào các class của module `A`, module `A` phải khai báo tường minh trong file `module-info.java` nằm ở thư mục gốc:

```java
// Trong file module-info.java của module A
module modulA {
    exports com.app.secrets; 
}
```

**Từ khóa `exports` có ý nghĩa gì?**
Nó cho phép các module khác có quyền truy cập vào các thành phần `public` và `protected` trong package được xuất khẩu, giúp mã nguồn có thể biên dịch thành công (ví dụ: `new Secret()`). Nó cũng cho phép sử dụng Reflection đối với các thành phần `public`.

**Tuy nhiên, `exports` không cho phép Reflection truy cập vào các thành phần `private`!**
Nếu bạn cố gắng gọi `setAccessible(true)` trên một thành phần `private` của package này, chương trình vẫn sẽ ném ra ngoại lệ như mục số 2. Từ khóa `exports` chỉ áp dụng cho quyền truy cập thông thường (public/protected), không cho phép phá vỡ giới hạn đóng gói của thành phần private.

## 4. Mở Quyền Truy Cập Sâu Bằng Reflection (`opens`)

Đây là cơ chế cần thiết để các framework như Hibernate hay Spring có thể hoạt động.
Các framework này cần sử dụng Reflection để đưa dữ liệu vào các thuộc tính `private` của các class Entity. Để hỗ trợ điều này, bạn cần khai báo:

```java
// Trong file module-info.java của dự án có chứa class Entity
module myapp.entity {
    // Không mở công khai package, tránh các module khác truy cập thông thường
    // Chỉ cấp quyền sử dụng Reflection sâu (Deep Reflection) cho các framework
    opens com.myapp.model; 
    
    // (Hoặc chỉ cấp quyền cụ thể cho một framework)
    // opens com.myapp.model to spring.core;
}
```

**Từ khóa `opens` có vai trò gì?**
Từ khóa này KHÔNG cho phép các module khác truy cập package bằng mã nguồn thông thường lúc biên dịch (compile-time, không thể khởi tạo `new User()`). Nó bảo toàn tính bao đóng trong quá trình biên dịch.

Tuy nhiên, nó lại cho phép các module khác hoặc framework sử dụng Reflection gọi `setAccessible(true)` để truy cập và sửa đổi các thành phần `private` bên trong (Deep Reflection).

*(Lưu ý: Nếu bạn định nghĩa toàn bộ module với cú pháp `open module myapp { ... }`, điều đó đồng nghĩa với việc bạn cấp quyền truy cập Deep Reflection cho toàn bộ các package bên trong module đó mà không cần phải khai báo `opens` cho từng package lẻ.)*

## 5. Cấu Hình Khởi Chạy JVM Với Tùy Chọn `--add-opens`

Một tình huống thực tế thường gặp khi nâng cấp dự án cũ:
Bạn nâng cấp dự án lên Java 11+, nhưng dự án của bạn đang sử dụng một thư viện hoặc framework cũ (phát triển trước khi có Jigsaw). Framework đó sử dụng Reflection để truy cập vào các thành phần nội bộ của JDK, ví dụ package `java.lang`.

Tuy nhiên, JDK đã đóng quyền can thiệp Reflection vào các package nội bộ của nó. Vì bạn không thể sửa đổi file `module-info.java` của JDK, bạn sẽ phải đối mặt với ngoại lệ khi chạy. Để giải quyết, Java cung cấp tham số dòng lệnh `--add-opens`.

**Sử dụng tùy chọn dòng lệnh `--add-opens` khi khởi chạy JVM:**
Bạn cần truyền tham số này vào dòng lệnh chạy chương trình:

```bash
java --add-opens java.base/java.lang=ALL-UNNAMED -jar UngDungCuaBan.jar
```

**`--add-opens`** là tùy chọn cho phép chỉ định quyền can thiệp Reflection từ bên ngoài vào một module bất kỳ. Cụ thể trong lệnh trên, tham số này ép module `java.base` phải mở quyền Reflection trên package `java.lang` cho tất cả các module không có tên (`ALL-UNNAMED`, thường là các dự án không sử dụng module system mà chạy trên Classpath). Đây là giải pháp phổ biến nhất trong các dự án nâng cấp (migrate) từ Java 8 lên Java 11+.

## 6. Độ Phức Tạp Thuật Toán (Time & Space Complexity)

- Việc JVM phải kiểm tra quyền truy cập của module khi bạn gọi `setAccessible(true)` trên Reflection có bổ sung thêm một chút độ trễ ở lần gọi đầu tiên do JVM phải tra cứu các luật module để đưa ra quyết định cấp phép.
- Tuy nhiên, một khi quyền truy cập đã được thiết lập (hoặc sau khi vượt qua bước xác thực), các thao tác Reflection trên đối tượng vẫn duy trì hiệu suất nhờ vào cơ chế tối ưu hóa bộ nhớ và bộ đệm (cache) trong các phiên bản Java hiện đại (như Java 17). Thời gian truy xuất thông thường tiệm cận O(1). Nếu xảy ra ngoại lệ `InaccessibleObjectException`, đối tượng ngoại lệ sẽ được thu gom rác bởi Garbage Collector một cách nhanh chóng.

## 7. Câu Hỏi Phỏng Vấn (Interview Questions)

**1. [Architecture] Sự khác biệt giữa từ khóa `exports` và `opens` là gì? Giả sử bạn xây dựng các class Entity model (như User, Product) trên dự án Java 17, và trong file cấu hình module bạn chỉ khai báo `exports com.myapp.model;`. Khi ứng dụng chạy, Hibernate cố gắng dùng Reflection để gán giá trị cho các thuộc tính `private` của Entity. Ứng dụng có thể thực thi thành công không?**
- **Mục đích:** Kiểm tra sự hiểu biết sâu sắc về Module System và cách Reflection tương tác với các cơ chế bao đóng của Java 9+.
- **Giải thích / Trả lời:** Ứng dụng sẽ gặp lỗi và ném ra ngoại lệ! Từ khóa `exports` chỉ cho phép truy cập biên dịch hoặc truy cập Reflection vào các thành phần `public`. Hibernate sử dụng cơ chế Reflection gọi `setAccessible(true)` để tiêm dữ liệu trực tiếp vào các biến `private` (như `private Long id`). Vì khai báo `exports` không cho phép phá vỡ đóng gói private, JVM sẽ ngăn chặn truy cập và ném ngoại lệ `InaccessibleObjectException`.
Phải khai báo `opens com.myapp.model` hoặc chỉ thị tường minh `opens com.myapp.model to org.hibernate.orm` để cấp quyền cho thư viện Hibernate.

**2. [Code] Nếu hệ thống sử dụng Reflection truy cập vào thuộc tính nội bộ `value` của lớp `String` trên Java 16+ và gặp lỗi `InaccessibleObjectException`. Nếu môi trường triển khai không cho phép bạn tùy chỉnh tham số dòng lệnh để truyền cờ JVM `--add-opens` (ví dụ trên một số App Server bị khóa quyền cấu hình), thì bạn có cách nào xử lý nhanh lỗi này từ phía mã nguồn ứng dụng không?**
- **Mục đích:** Đánh giá sự am hiểu về mức độ nghiêm ngặt của Strong Encapsulation bắt đầu từ Java 16.
- **Giải thích / Trả lời:** Sẽ không thể xử lý nếu không thay đổi tham số khởi chạy JVM! Từ phiên bản Java 9 đến Java 15, JVM áp dụng cảnh báo lỏng lẻo (illegal access warning) cho phép các truy cập trái phép tiếp tục thực thi. Tuy nhiên, bắt đầu từ Java 16, Java mặc định thiết lập mức độ bảo mật chặt chẽ, từ chối hoàn toàn các quyền truy cập nội bộ mà không cấp phép ngoại lệ.
Nếu không được cấu hình cờ khởi chạy `--add-opens`, phương án duy nhất là bạn phải loại bỏ việc sử dụng Reflection can thiệp vào các thành phần nội bộ của JDK, và có thể xem xét dùng các giải pháp thay thế phù hợp với chuẩn API public (như `MethodHandles` ở những phạm vi hợp lệ).

## 8. Bài Tập Thực Hành (Exercises)

- **Mô phỏng lỗi `InaccessibleObjectException` và khắc phục bằng cờ JVM:**
  1. Yêu cầu hệ thống cài đặt JDK 11 hoặc mới hơn (khuyến nghị JDK 17). Tạo file `TestCrash.java`.
  2. Tại phương thức `main`, sử dụng Reflection để lấy trường dữ liệu nội bộ của `String`: `Field f = String.class.getDeclaredField("value");`. Sau đó, gọi `f.setAccessible(true);`.
  3. Dịch và thực thi chương trình. Bạn sẽ thấy ứng dụng phát sinh ngoại lệ `InaccessibleObjectException`.
  4. Thay đổi cấu hình của dự án (trên IDE vào mục Run Configuration, hoặc trực tiếp qua CLI), thêm tham số vào VM Options: `--add-opens java.base/java.lang=ALL-UNNAMED`. Chạy lại chương trình để quan sát chương trình thực thi thành công vượt qua cơ chế chặn lỗi.

## 9. Tài Liệu Tham Khảo (References & Cross References)

- **Xem thêm:** [162-Reflection-Best-Practices.md](162-Reflection-Best-Practices.md).
- **Kiến thức tiền đề:** Hiểu biết về giới hạn của API Reflection: [148-Field-API.md](148-Field-API.md).
- **Tài liệu chính thức:** [Project Jigsaw: Module System (OpenJDK)](https://openjdk.org/projects/jigsaw/).
