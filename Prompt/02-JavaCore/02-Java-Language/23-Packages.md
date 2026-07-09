# 23 - Gói (Packages)

## 1. Purpose

Khi bạn viết một dự án doanh nghiệp lớn (như ứng dụng Ngân hàng), số lượng file mã nguồn (`.java`) có thể lên tới 5,000 file. Nếu bạn ném cả 5,000 file này vào cùng một chỗ, dự án sẽ biến thành một đống rác hỗn loạn.
Hơn nữa, nếu bạn đặt tên một file là `Date.java` (để tính ngày tháng), nhưng một người đồng nghiệp khác cũng tạo một file tên là `Date.java` (để hẹn hò), hệ thống sẽ báo lỗi trùng tên.
Chương này giới thiệu về **Packages (Gói)** - cách Java giải quyết bài toán trùng tên (Name collision) và tổ chức kiến trúc thư mục một cách khoa học. Bản chất của Package đơn giản chính là "Thư mục" (Directory) trên hệ điều hành.

## 2. Prerequisite

- Đã đọc `10-Development-Environment.md` (Hiểu cấu trúc thư mục của một dự án Java/Maven).

## 3. Overview

**Package làm được 2 việc chính:**
1. **Phân loại (Categorization):** Gom nhóm các Lớp (Class) có chung chức năng vào một thư mục (Ví dụ: Các file xử lý database bỏ vào package `repository`, các file giao diện bỏ vào package `controller`).
2. **Không gian tên (Namespace):** Tạo ra một ranh giới bảo vệ. Hai lớp có thể mang tên giống hệt nhau, miễn là chúng nằm ở hai Package khác nhau (giống như hai người cùng tên Nguyễn Văn A, nhưng sống ở hai tỉnh khác nhau).

## 4. Core Concept

**1. Khai báo Package:**
Luật bất thành văn và cũng là luật cú pháp: Lệnh khai báo `package` PHẢI là dòng code không-được-comment đầu tiên trong file `.java`.

```java
package com.mycompany.bankapp.controller; // Bắt buộc ở dòng 1

public class LoginController { ... }
```

**2. Lệnh `import`:**
Nếu bạn đang đứng ở package `A` mà muốn dùng một Class ở package `B`, bạn phải "nhập khẩu" nó bằng từ khóa `import` (đặt ngay bên dưới dòng `package`).

```java
import com.mycompany.bankapp.repository.UserRepository;
```

## 5. Internal Mechanism

**1. Thư mục và Package phải đồng nhất 100%**
Nếu bạn khai báo `package com.apple.store;`, Trình biên dịch (Compiler) sẽ ép buộc file `.java` đó **phải nằm đúng** theo đường dẫn vật lý: `thư_mục_gốc/com/apple/store/`. Nếu file nằm sai chỗ, Java sẽ báo lỗi ngay lập tức. IDE (như IntelliJ) sẽ tự động tạo cấu trúc thư mục này cho bạn.

**2. Package siêu cấp `java.lang`**
Có những Class trong Java bạn xài mỗi ngày như `String`, `System`, `Math` nhưng bạn không bao giờ phải gõ `import java.lang.String;`. Tại sao?
Vì `java.lang` là package nền tảng, chứa bộ gene lõi của Java. JVM được lập trình để **tự động import ngầm** toàn bộ package này vào TẤT CẢ các file `.java` trên thế giới.

## 6. Example

Cách sử dụng `import static` (Giúp gọi hàm ngắn gọn hơn):

```java
package com.mycompany.app;

// Import class thông thường
import java.util.Scanner;

// Import tĩnh (static import) để gọi trực tiếp hằng số PI và hàm sqrt 
// mà không cần phải viết Math.PI hay Math.sqrt()
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;

public class MathDemo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        // Thay vì Math.sqrt(), ta viết luôn:
        double result = sqrt(25.0) * PI; 
        System.out.println(result);
    }
}
```

## 7. Common Mistakes

- **Sai lầm: Lệnh `import` làm nặng chương trình lúc chạy (Runtime)**
  Nhiều người sợ rằng viết 100 dòng `import` sẽ làm ứng dụng bị chậm, tốn RAM hoặc làm file sinh ra bị phình to.
  Sự thật: **Không hề!** Lệnh `import` chỉ là "Bản đồ chỉ đường" cho Trình biên dịch (`javac`) lúc nó đi tìm file `.class` để compile. Sau khi biên dịch xong, các lệnh `import` biến mất hoàn toàn. Mọi Class bên trong Bytecode sẽ được ghi dưới dạng tên đầy đủ (Fully Qualified Name). Không có chuyện tốn RAM lúc ứng dụng đang chạy.

## 8. Edge Cases

**Đụng độ tên (Name Collision) không thể tránh khỏi:**
Giả sử bạn cần dùng cả 2 cái này trong cùng 1 file:
- `java.util.Date` (Lưu ngày tháng cơ bản).
- `java.sql.Date` (Lưu ngày tháng để lưu vào Database).

Bạn không thể viết `import java.util.Date; import java.sql.Date;`. Java sẽ hoang mang không biết chữ `Date` trong code của bạn thuộc về phe nào.
**Giải pháp:** Bạn chỉ được import 1 cái. Cái còn lại, mỗi lần muốn xài, bạn phải viết cả Họ và Tên của nó (Fully Qualified Name).

```java
import java.util.Date;

public class DateDemo {
    public static void main(String[] args) {
        Date utilDate = new Date(); // Sử dụng util
        java.sql.Date sqlDate = new java.sql.Date(utilDate.getTime()); // Phải gọi cả họ tên
    }
}
```

## 9. Performance Consideration

(Như đã phân tích ở Mục 7, Package và Import hoàn toàn không tác động đến Performance lúc Runtime).

## 10. Best Practices

- **Quy tắc đặt tên (Convention):** Tên package phải viết thường (lowercase) 100%. Không dùng dấu gạch ngang `-`, chữ hoa hay ký tự đặc biệt.
- **Quy tắc Đảo ngược tên miền (Reverse Domain Name):** Để đảm bảo Package của bạn mang tính Độc quyền Toàn cầu (không đụng hàng với bất kỳ ai trên Internet), hãy dùng tên miền công ty của bạn viết ngược lại. Ví dụ: `com.google.maps`, `vn.edu.hust.student`.
- **Tránh import dấu sao (`*`):** Ví dụ `import java.util.*;`. Điều này làm giảm tính dễ hiểu của code (Readability). Khi ai đó đọc code trên Github (không có IDE hỗ trợ), họ sẽ không biết class `List` của bạn xuất phát từ thư mục nào. Hãy dùng IDE tự động gõ import đích danh từng Class một.

## 11. Interview Questions

1. **Package trong Java dùng để làm gì?**
   *Gợi ý:* Để tổ chức và phân nhóm mã nguồn, đồng thời giải quyết vấn đề đụng độ tên class (Name collision).
2. **Lệnh `import java.util.*` có làm chương trình chạy chậm hơn so với `import java.util.List` không?**
   *Gợi ý:* KHÔNG. Nó có thể làm trình biên dịch (Compiler) tốn thêm vài mili-giây lúc đang compile để tìm kiếm các class, nhưng tốc độ chạy chương trình và bộ nhớ (Runtime performance) không bị ảnh hưởng một chút nào.

## 12. Exercises

(Phần này thiên về thao tác IDE)
Mở IntelliJ IDEA:
1. Tạo một package tên là `com.learning.test`.
2. Tạo 2 class tên là `Animal` và để nó vào 2 package con: `com.learning.test.dog` và `com.learning.test.cat`.
3. Tạo class `Main` ở package gốc, thử khởi tạo cả 2 con `Animal` này cùng một lúc để hiểu về khái niệm "Fully Qualified Name".

## 13. References

- [Oracle Tutorials - Creating and Using Packages](https://docs.oracle.com/javase/tutorial/java/package/packages.html)
- [Baeldung - Packages in Java](https://www.baeldung.com/java-packages)
