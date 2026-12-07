```yaml
Difficulty: Medium
Prerequisites:
  - 26-Packages
  - 09-ClassLoader
Estimated Reading Time: 15 min
Estimated Practice Time: 0 min
Interview Frequency: Medium (Hỏi tại sao Java 9 đẻ ra Module System)
Production Importance: High (Hiểu bản chất của Classpath Hell để debug)
Java Version:
  - Java 9+ (JSR-376)
```

# 382 - Cuộc Cách Mạng Chia Tách (Java Platform Module System) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Trong suốt hơn 20 năm (Từ 1995 đến 2017), mã nguồn của Java hoạt động trên một cơ chế tìm kiếm thư viện gọi là **Classpath**. Bạn chỉ cần vứt hết tất cả các file `.jar` vào một cái thùng chung (Classpath), và JVM sẽ tự đi mò tìm class mà bạn cần.

Cơ chế Classpath đơn giản nhưng tạo ra một cơn ác mộng mang tên **"Classpath Hell" (Địa ngục Classpath)**:
- Hai thư viện khác nhau chứa 2 class CÙNG TÊN. JVM sẽ chọn class nào? Nó chọn class nào mà nó tìm thấy TRƯỚC TIÊN. Hoàn toàn bất định!
- Một thư viện lỡ dùng class nội bộ (Internal API) của JDK (Ví dụ `sun.misc.Unsafe`). Oracle muốn sửa đổi class đó nhưng sợ làm vỡ hàng triệu ứng dụng.
- JDK bản thân nó là một cục nguyên khối (Monolith) siêu to siêu nặng. Dù bạn chỉ viết 1 app nhỏ in ra "Hello World", bạn vẫn phải kéo cả cục JDK 200MB vào Docker. Lãng phí khủng khiếp.

Để chấm dứt kỷ nguyên hỗn loạn này, Oracle đã dành RA SUỐT 10 NĂM để phát triển **Project Jigsaw**, và cho ra mắt **Java Platform Module System (JPMS)** trong Java 9 (2017).

Kết thúc bài học, bạn sẽ hiểu 3 vấn đề cốt lõi mà JPMS sinh ra để giải quyết, và khái niệm "Module" khác "Package" như thế nào.

---

## 2. Module Là Gì? (So Sánh Với Package)

Trước Java 9, đơn vị tổ chức mã nguồn lớn nhất là **Package** (Gói). Ví dụ: `com.lucky.service`, `com.lucky.repository`.
Package chỉ có tác dụng Nhóm các class theo tên, nhưng nó **KHÔNG CÓ QUYỀN LỰC CẤM ĐOÁN** ai đó truy cập class bên trong.
Dù bạn đặt tên package là `com.lucky.internal`, bất kỳ thư viện ngoài nào cũng có thể `import com.lucky.internal.SecretHelper` một cách vô tội vạ. Từ khóa `public` nghĩa là "Toàn thế giới đều thấy".

**Module** là một khái niệm TRÊN Package. Nó là một "Bức Tường Thành" bao bọc lấy nhiều Package bên trong.
- Module khai báo RÕ RÀNG: "Tao chứa Package A, Package B. Tao CHỈ cho phép người ngoài xài Package A. Package B là nội bộ, CẤM TRUY CẬP!".
- Module cũng khai báo RÕ RÀNG: "Tao phụ thuộc vào Module X và Module Y. Nếu thiếu chúng, tao từ chối khởi động!".
- Nhờ đó, JVM kiểm tra được sự đầy đủ ngay từ LÚC KHỞI ĐỘNG (Startup Time), thay vì chạy tới giữa chừng mới văng lỗi `ClassNotFoundException` như thời Classpath.

---

## 3. Ba Vấn Đề Lớn Mà JPMS Giải Quyết

**1. Strong Encapsulation (Đóng Gói Cứng Rắn):**
Trước Java 9, class `public` = lộ hết cho toàn cầu. 
Sau Java 9, class `public` chỉ lộ ra NẾU Module chủ động khai báo **`exports`** cái Package chứa nó. Nếu không `exports`, class public vẫn bị ẩn kín. Đây là một bước đột phá về Encapsulation.

**2. Reliable Configuration (Cấu Hình Đáng Tin Cậy):**
Module khai báo danh sách phụ thuộc (Dependencies) bằng từ khóa **`requires`**. JVM kiểm tra tại thời điểm khởi động: "Mày nói mày cần Module `java.sql`, nhưng tao tìm không thấy nó đâu. Dừng ngay, không chạy!". Lỗi được bắt sớm, thay vì sập giữa chừng.

**3. Scalable Platform (Nền Tảng Co Giãn):**
Bản thân bộ JDK khổng lồ (~200MB) cũng được chia nhỏ thành hàng chục Module con (Ví dụ: `java.base`, `java.sql`, `java.logging`, `java.net.http`).
Nhờ đó, bạn có thể dùng công cụ **`jlink`** để đóng gói một bản JRE siêu nhỏ (Có thể chỉ 30MB) chỉ chứa đúng những Module mà ứng dụng bạn cần. Cực kỳ tiết kiệm Docker Image cho kỷ nguyên Microservices.

---

## 4. Interview Questions

**1. [Kiến Trúc] Trước Java 9, nếu hai file JAR trên Classpath cùng chứa class `com.example.Utils`, JVM sẽ xử lý thế nào? JPMS giải quyết vấn đề này ra sao?**
- **Giải thích**: 
Trước Java 9, JVM sẽ quét Classpath theo thứ tự Trái sang Phải. Class `Utils` nào nằm trong file JAR được khai báo TRƯỚC trên dòng lệnh `-cp a.jar:b.jar` sẽ thắng. Class trùng tên ở JAR sau bị "che mất" (Shadowing). Không có cảnh báo, không có lỗi. Lập trình viên có thể mất cả tuần debug mà không hiểu vì sao code chạy lại khác với code nhìn thấy trong IDE.
Với JPMS, mỗi Module có một danh tính duy nhất (Tên Module). Nếu 2 Module cùng `exports` một Package trùng tên, JVM sẽ TỪ CHỐI KHỞI ĐỘNG ngay lập tức với thông báo lỗi rõ ràng: `"Package ... is accessible from more than one module"`. Lỗi bị bắt tại cửa, không lọt vào hệ thống.

**2. [Thực Chiến] Rất nhiều dự án Spring Boot hiện tại vẫn CHƯA HỀ sử dụng Module System (JPMS). Họ chạy trên cơ chế "Unnamed Module" (Module vô danh). Vậy thì JPMS có thật sự quan trọng hay chỉ là một tính năng bị bỏ xó?**
- **Giải thích**: 
Đúng là đa số dự án Spring Boot/Enterprise vẫn chưa chuyển đổi hoàn toàn sang JPMS. Tuy nhiên, JPMS vẫn CỰC KỲ QUAN TRỌNG vì 2 lý do:
1. **JDK Modularization:** Dù bạn không viết `module-info.java`, bản thân JDK (Từ Java 9) đã tự chia nhỏ thành Module. Nếu bạn lỡ dùng API nội bộ (Ví dụ `sun.misc.BASE64Encoder`), Java 17 sẽ chặn cứng bạn lại và văng lỗi. Bạn BẮT BUỘC phải hiểu JPMS để biết tại sao bị lỗi và cách mở khóa bằng cờ `--add-opens`.
2. **Xu hướng tương lai:** Các thư viện lớn (Jackson, Hibernate) đều đã bổ sung `module-info.java`. Khi bạn xây dựng Docker Image tối ưu bằng `jlink`, kiến thức JPMS là bắt buộc.

---

## 5. References & Cross References
- **See Also**: [383-module-info.md](383-module-info.md), [160-ClassLoader-Advanced.md](../09-Reflection-and-Dynamic/160-ClassLoader-Advanced.md).
- **Concept**: JPMS, Project Jigsaw, Classpath Hell, Strong Encapsulation, jlink.
