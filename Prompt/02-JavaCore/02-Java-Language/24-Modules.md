# 24 - Hệ thống Khối (Modules - JPMS)

## 1. Purpose

Từ phiên bản Java 8 trở về trước, Java bị mang tiếng là một ngôn ngữ "Mập mạp" (Cồng kềnh). Để chạy một ứng dụng siêu nhỏ "Hello World", bạn cũng phải cõng theo một cái file lõi khổng lồ tên là `rt.jar` nặng hàng chục MB chứa toàn bộ thư viện thế giới. 
Hơn nữa, hệ thống Classpath cũ nảy sinh ra vô vàn lỗi đụng độ thư viện bí ẩn (Jar Hell).
Để cứu rỗi tình hình, **Java 9** đã tung ra một cuộc cách mạng mang tên **Java Platform Module System (JPMS - Dự án Jigsaw)**. Chương này giới thiệu khái niệm cơ bản về Module để bạn hiểu kiến trúc Java hiện đại. *(Phần phân tích chuyên sâu nằm ở Module 16).*

## 2. Prerequisite

- Đã đọc `23-Packages.md` (Nắm vững khái niệm về Gói).

## 3. Overview

Hãy hình dung theo cấu trúc Búp bê Nga:
- Lớp (Class) là nơi chứa các Hàm (Methods).
- Gói (Package) là nơi gom nhóm các Lớp (Classes).
- **Module (Khối)** là nơi gom nhóm các Gói (Packages) và bảo vệ chúng.

Module System giải quyết 2 bài toán vĩ đại:
1. **Đóng gói tin cậy (Reliable Configuration):** Rõ ràng rành mạch thư viện nào phụ thuộc thư viện nào ngay lúc Biên dịch, thay vì đợi đến lúc chạy bị sập mới biết là thiếu file (lỗi `ClassNotFoundException`).
2. **Che giấu mạnh mẽ (Strong Encapsulation):** Trước Java 9, nếu một Class để chữ `public`, ai trên thế giới cũng gọi được nó. Với Java 9, dù class có là `public`, nhưng nếu nó nằm trong một Package không được chủ nhân cho phép "Mở cửa" (Export), người ngoài sẽ bị trình biên dịch chửi ngay lập tức.

## 4. Core Concept

**File `module-info.java`:** Trái tim của mọi Module. File này Đặt ở thư mục gốc của dự án.

Có 2 từ khóa cực kỳ quan trọng trong file này:
- `requires`: Liệt kê những Module của người khác mà dự án của mình CẦN XÀI.
- `exports`: Liệt kê những Package của mình mà mình CHO PHÉP người ngoài xài.

## 5. Internal Mechanism

Bản thân ngôn ngữ Java (cái `rt.jar` khổng lồ ngày xưa) đã bị Oracle tự tay chẻ thành hơn 90 Modules nhỏ. 
Ví dụ:
- `java.base`: Chứa những thứ cốt lõi nhất (String, Math, Collections). Mọi module trên đời đều ngầm định requires cái này.
- `java.sql`: Chứa các class kết nối Database.
- `java.desktop`: Chứa các class vẽ giao diện (Swing/AWT).

Nếu bạn viết một ứng dụng Web Backend, bạn chỉ cần nạp `java.base` và `java.sql`. Bạn không cần phải nạp phần vẽ giao diện `java.desktop`. Nhờ đó, ứng dụng của bạn thu nhỏ kích thước (footprint) một cách kỳ diệu! Cực kỳ hoàn hảo cho môi trường Docker và Microservices.

## 6. Example

Giả sử bạn làm một dự án có tên module là `com.mybank.payment`. Cấu hình `module-info.java` sẽ trông như sau:

```java
module com.mybank.payment {
    
    // Tôi CẦN xài kết nối cơ sở dữ liệu từ module java.sql của JDK
    requires java.sql;
    
    // Tôi CẦN xài thư viện tạo file PDF (của bên thứ 3)
    requires org.apache.pdfbox;

    // Tôi CHO PHÉP các module khác được dùng các Class nằm trong package 'api' của tôi
    exports com.mybank.payment.api;
    
    // Package 'internal' của tôi chứa thuật toán bí mật, tôi không export.
    // Dù class bên trong có là 'public', bên ngoài cũng KHÔNG THỂ chọc vào!
}
```

## 7. Common Mistakes

- **Nhầm lẫn giữa Tên Module và Tên Package:**
  Tên Module thường được đặt giống với tên Package gốc của dự án (ví dụ `com.mybank.payment`), nhưng chúng là 2 khái niệm khác nhau. Bên trong Module `com.mybank.payment` có thể chứa hàng chục package con như `.api`, `.internal`, `.model`.
- **Dùng Java 17 nhưng không thấy file `module-info.java`:**
  Nếu bạn tạo dự án Java 17 mà không viết file `module-info.java`, JVM sẽ tự động đưa dự án của bạn vào chế độ Tương thích ngược (Backward Compatibility) gọi là **Unnamed Module**. Chế độ này cư xử y hệt như Java 8 (không có bảo mật đóng gói). Bạn vẫn lập trình bình thường, nhưng bạn đang bỏ lỡ sức mạnh của Module System.

## 8. Edge Cases

- **Reflection đâm thủng tính đóng gói:** Ở Java 8, lập trình viên hay dùng kỹ thuật Reflection (Kỹ thuật nội soi) để đổi thuộc tính `private` thành `public` tại Runtime và ăn cắp dữ liệu. Ở Java 9+, hệ thống Module chặn đứng hành vi này. Nếu muốn cho phép Reflection chọc vào, bạn phải dùng từ khóa `opens` trong file `module-info`.

## 9. Performance Consideration

(Một chút nâng cao): Bằng cách sử dụng công cụ **JLink** (đi kèm từ Java 9), bạn có thể gom code của mình và CHỈ NHỮNG MODULE MÀ BẠN CẦN (ví dụ chỉ `java.base`) để ép thành một bản JRE mini (Custom JRE). Bản JRE này có thể chỉ nặng khoảng 20-30MB (thay vì 200MB của JRE tiêu chuẩn). Đóng gói cái này vào Docker image sẽ giúp tiết kiệm hàng đống tiền băng thông và RAM trên Cloud.

## 10. Best Practices

- Đối với các ứng dụng nội bộ nhỏ (Monolith), bạn có thể lờ đi JPMS và dùng chế độ Unnamed Module (không cần `module-info.java`).
- Nhưng nếu bạn là một "Pháp sư" chuyên viết Thư viện (Library/Framework) cho hàng nghìn công ty khác dùng (như tạo ra thư viện Gson, Log4j), bạn **BẮT BUỘC** phải chia Module để bảo vệ các đoạn mã nguồn nhạy cảm (Internal Implementation) của thư viện mình khỏi việc bị lập trình viên khác lợi dụng sai mục đích.

## 11. Interview Questions

1. **Tại sao Oracle lại quyết định module hóa (modularize) toàn bộ JDK từ Java 9?**
   *Gợi ý:* Để giải quyết sự cồng kềnh của bộ JDK cũ (rt.jar). Phân tách thành nhiều module nhỏ giúp giảm kích thước bộ nhớ lúc chạy (footprint), cực kỳ hữu ích cho môi trường Microservices và thiết bị IoT.
2. **Giải thích sự khác biệt giữa `requires` và `exports` trong `module-info.java`?**
   *Gợi ý:* `requires` để nhập khẩu một module khác vào xài. `exports` để mở cửa một package của mình ra cho thế giới xài. Cái nào không export thì mặc định bị khóa chặt (Strong Encapsulation).

## 12. Exercises

(Thực hành Đọc code)
1. Bạn hãy vào Google tìm kiếm từ khóa `java.base module-info.java source code`.
2. Truy cập vào kho mã nguồn OpenJDK trên Github.
3. Mở file `module-info.java` của module `java.base`. Bạn sẽ thấy nó `exports` một danh sách khổng lồ các package kinh điển như `java.util`, `java.io`, `java.time`. Và bạn sẽ thấy các package bảo mật như `jdk.internal` không bao giờ được export.

## 13. References

- [Oracle Java Documentation - Modules](https://docs.oracle.com/javase/tutorial/ext/basics/spi.html)
- [Baeldung - Introduction to Project Jigsaw](https://www.baeldung.com/project-jigsaw-java-modularity)
