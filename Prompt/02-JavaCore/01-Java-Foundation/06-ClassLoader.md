# 06 - Bộ nạp lớp cơ bản (ClassLoader Basics)

## 1. Purpose

Ở bài `04-Compilation-Execution`, bạn đã biết trình biên dịch tạo ra các file `.class` (chứa Bytecode). Nhưng làm thế nào để Máy ảo JVM đưa các file này từ Ổ cứng vào RAM (Bộ nhớ) để chạy? 
Chương này sẽ giới thiệu khái niệm cơ bản về **ClassLoader (Bộ nạp lớp)** - một thành phần cực kỳ thông minh của kiến trúc Java giúp ứng dụng khởi động nhanh, tiết kiệm RAM và bảo mật tuyệt đối. 
*(Lưu ý: Các khái niệm chuyên sâu về Custom Classloader sẽ được học ở Phần 11 - JVM Internals).*

## 2. Prerequisite

- Đã đọc `04-Compilation-Execution.md` và `05-Bytecode.md`.
- Hiểu phân biệt giữa Mã nguồn (.java) và Mã byte (.class).

## 3. Overview

Thử tưởng tượng một dự án doanh nghiệp lớn (như ứng dụng Ngân hàng) có tới 50,000 Class. 
Nếu mỗi lần bạn bấm nút chạy ứng dụng, JVM phải đi đọc và nạp toàn bộ 50,000 file `.class` này từ Ổ cứng lên RAM, thì ứng dụng của bạn sẽ mất hàng tiếng đồng hồ để khởi động, và ăn hết bộ nhớ của máy tính.
May mắn thay, Java thiết kế theo cơ chế **Nạp lười biếng (Lazy Loading)**. 
Nghĩa là: Lần đầu tiên ứng dụng khởi động, JVM chỉ nạp những Class thật sự cần thiết (ví dụ Class chứa hàm `main`). Chỉ khi nào chương trình chạy đến một dòng code cần xài đến Class X, lúc đó hệ thống mới cử **ClassLoader** chạy đi tìm file `X.class` ở ổ cứng và bê nó vào RAM.

## 4. Core Concept

Có 3 "thợ bốc vác" (ClassLoader) mặc định trong hệ thống Java, hoạt động theo cấp bậc từ cao xuống thấp:

1. **Bootstrap ClassLoader (Ông trùm):**
   - Viết bằng ngôn ngữ C++ Native (bạn không thể nhìn thấy code Java của nó).
   - Nhiệm vụ: Tải các class Cốt lõi nhất của bản thân ngôn ngữ Java (Ví dụ: `java.lang.String`, `java.util.List`). Nằm ở thư mục siêu cấp (rt.jar trước đây, nay là jmods).
2. **Platform ClassLoader (Quản lý cấp trung) (Trước Java 9 gọi là Extension ClassLoader):**
   - Nhiệm vụ: Tải các thư viện mở rộng của Java.
3. **Application ClassLoader (Thợ làm thuê) (Còn gọi là System ClassLoader):**
   - Nhiệm vụ: Tải chính các file `.class` do **bạn viết ra** và các thư viện bên thứ 3 bạn thêm vào dự án (Ví dụ: Spring Boot, MySQL Driver). Nó sẽ lục lọi trong danh sách đường dẫn `CLASSPATH` để tìm.

## 5. Internal Mechanism

**Cơ chế Ủy quyền (Delegation Model): Nguyên tắc Vàng của Bảo mật**
Điều gì xảy ra nếu bạn cố tình viết một file tự chế tên là `java.lang.String.java`, bên trong chứa mã độc gửi mật khẩu về server của bạn? Liệu mã độc này có đánh tráo được class String chuẩn của Java không?
Câu trả lời là **KHÔNG THỂ**.
Java ClassLoader thiết kế theo cơ chế Ủy quyền (Delegation):
- Khi Application ClassLoader nhận lệnh phải tải class `java.lang.String`, nó **TUYỆT ĐỐI KHÔNG tự đi tìm**.
- Nó lập tức "đá bóng" lên cho cấp trên là Platform ClassLoader.
- Platform lại "đá bóng" lên cấp cao nhất là Bootstrap ClassLoader.
- Bootstrap tìm thấy `java.lang.String` chuẩn trong lõi của JDK. Nó lập tức tải vào bộ nhớ và chốt lại.
- Các cấp dưới không được phép nạp lại nữa. Class `java.lang.String` mã độc của bạn sẽ vĩnh viễn bị phớt lờ. (Đây là kiến trúc bảo mật cực kỳ xuất sắc của Java).

## 6. Example

Kiểm tra ai là người nạp Class của bạn?

```java
import java.util.ArrayList;

public class ClassLoaderDemo {
    public static void main(String[] args) {
        // 1. Kiểm tra class do chính bạn tạo
        ClassLoader myLoader = ClassLoaderDemo.class.getClassLoader();
        System.out.println("ClassLoaderDemo được tải bởi: " + myLoader); 
        // Kết quả: AppClassLoader (Application ClassLoader)

        // 2. Kiểm tra class lõi của hệ thống
        ClassLoader stringLoader = String.class.getClassLoader();
        System.out.println("String được tải bởi: " + stringLoader); 
        // Kết quả: null (Bootstrap ClassLoader được viết bằng C++ nên Java in ra null)
    }
}
```

## 7. Common Mistakes

- **Lỗi kinh điển: `ClassNotFoundException` và `NoClassDefFoundError`**
  Khi bạn code thì không báo lỗi, nhưng khi nhấn Run hoặc đem ứng dụng lên Server cài đặt thì ứng dụng bị sập và báo lỗi này.
  *Nguyên nhân:* Application ClassLoader đi tìm file `.class` trong đường dẫn `CLASSPATH` nhưng không thấy (Do bạn quên copy file Jar thư viện, hoặc đường dẫn cấu hình trên Server bị sai lệch so với máy code của bạn).

## 8. Edge Cases

- **Xung đột thư viện (Jar Hell):**
  Bạn xài thư viện A (nó cần thư viện Logger bản 1.0). Bạn xài thư viện B (nó cần thư viện Logger bản 2.0). Cùng một hệ thống không thể tải 2 class trùng tên nhưng khác phiên bản bằng cùng 1 Application Classloader. Kết quả: Lỗi tùm lum lúc Runtime! (Hiện tượng này dẫn tới sự ra đời của Hệ thống Module ở Java 9 để giải quyết triệt để).

## 9. Performance Consideration

(Phần này sẽ được nói rõ ở Module 11). Nhìn chung, ClassLoader chỉ nạp Class 1 LẦN DUY NHẤT. Sau khi nạp xong, thông tin Class được lưu vào một vùng nhớ đặc biệt (Metaspace). Những lần gọi tới Class đó sau này sẽ lấy trực tiếp trên RAM siêu tốc.

## 10. Best Practices

- Luôn kiểm tra kỹ đường dẫn `CLASSPATH` hoặc sử dụng các công cụ Build chuyên nghiệp như **Maven/Gradle** để quản lý thư viện. Chúng sẽ tự động tải và sắp xếp file `.jar` chuẩn xác, giúp Application ClassLoader không bao giờ bị lạc đường.
- Khi đóng gói ứng dụng (Deploy), hãy dùng kỹ thuật đóng gói thành 1 file Jar bự (Fat Jar / Uber Jar) chứa cả code của bạn lẫn mọi thư viện phụ thuộc vào một chỗ. Tránh cảnh "đem con bỏ chợ" lúc chạy.

## 11. Interview Questions

1. **ClassLoader trong Java hoạt động theo cơ chế nào để bảo đảm an toàn hệ thống?**
   *Gợi ý:* Đó là cơ chế Ủy quyền (Delegation Model). Trước khi nạp một class, nó luôn ủy quyền cho cấp trên nạp trước (Bootstrap -> Platform -> Application). Điều này ngăn chặn việc hacker tự viết class giả mạo trùng tên với các class lõi của JDK (như `java.lang.Object`).
2. **Tại sao kết quả của `String.class.getClassLoader()` lại trả về `null`?**
   *Gợi ý:* Vì String là class lõi, được nạp bởi Bootstrap ClassLoader. ClassLoader này được lập trình bằng C++ (Native code) nằm sâu trong JVM, không có đối tượng biểu diễn tương ứng trong không gian Java Object, nên Java trả về null.

## 12. Exercises

1. Viết một class `Student.java` đơn giản.
2. Viết hàm `main` trong đó, gọi `System.out.println(Student.class.getClassLoader().getName());`. (Nếu dùng Java 9+, bạn sẽ thấy tên rõ ràng là `app`).
3. Khai báo thêm một `java.sql.DriverManager` (thuộc Platform) và in ra ClassLoader của nó để quan sát kết quả là `platform`.

## 13. References

- [Baeldung - ClassLoaders in Java](https://www.baeldung.com/java-classloaders)
- [Oracle Docs - The Java Class Loading Mechanism](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html)
