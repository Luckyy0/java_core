```yaml
Difficulty: Medium
Prerequisites:
  - 147-Class-API
  - Khái niệm Đa hình (Polymorphism)
Estimated Reading Time: 25 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Hay hỏi ở tầng thiết kế Library/Framework: SPI pattern)
Production Importance: High (Trái tim của JDBC, SLF4J, và cơ chế Plugin của Java)
Java Version:
  - Java 6
```

# 159 - ServiceLoader & SPI

## 1. Learning Objective (Mục tiêu học tập)
Làm sao mã nguồn của Java (lớp `java.sql.DriverManager`) có thể biết được bạn đang sử dụng hệ quản trị cơ sở dữ liệu nào (MySQL, PostgreSQL, hay Oracle) để nạp đúng driver kết nối, trong khi bộ code của Java đã được biên dịch từ lâu và không hề chứa mã nguồn cụ thể nào nhắc đến "MySQL"?
Đó là nhờ mẫu thiết kế **SPI (Service Provider Interface)** và công cụ nạp service mang tên **`java.util.ServiceLoader`**.
Kết thúc bài học, bạn sẽ hiểu cách viết một kiến trúc plugin (Plugin Architecture), nắm vững cách cấu hình trong thư mục `META-INF/services/`, và nhược điểm của công cụ này.

## 2. SPI (Service Provider Interface) là gì?

Trong môi trường API (Application Programming Interface): Bạn gọi hàm của thư viện để sử dụng.
Trong môi trường SPI (Service Provider Interface): Thư viện định nghĩa một interface. Bạn cần triển khai (implement) interface đó. Thư viện sẽ tự động nạp và gọi mã nguồn của bạn.
*Ví dụ kinh điển:*
Java định nghĩa interface `java.sql.Driver` nhưng không cung cấp phần thực thi. Các lập trình viên MySQL sẽ implement interface này bằng class `com.mysql.cj.jdbc.Driver implements java.sql.Driver`.
Vấn đề là: Làm sao JDBC core biết được class của MySQL để nạp và thực thi?
Câu trả lời là sử dụng: **`ServiceLoader`**.

## 3. Ba bước xây dựng hệ thống Plugin với ServiceLoader

Giả sử bạn viết một ứng dụng phát nhạc. Bạn muốn các lập trình viên khác có thể viết plugin hỗ trợ định dạng MP3, WAV cho ứng dụng của bạn bằng cách thêm file `.jar` của họ vào classpath mà không cần sửa đổi mã nguồn gốc.

### Bước 1: Định nghĩa Interface (Phía ứng dụng gốc)
Bạn định nghĩa một interface chung:
```java
package com.app.nhac;

public interface AudioCodec {
    boolean canPlay(String fileType);
    void play(byte[] data);
}
```

### Bước 2: Triển khai Interface (Phía nhà cung cấp plugin)
Nhóm phát triển plugin sẽ implement interface này:
```java
package com.plugin.mp3;
import com.app.nhac.AudioCodec;

public class Mp3Codec implements AudioCodec {
    public boolean canPlay(String fileType) { return "MP3".equals(fileType); }
    public void play(byte[] data) { System.out.println("Đang phát file MP3!"); }
}
```

### Bước 3: Cấu hình META-INF (Quan trọng nhất)
Làm sao ứng dụng gốc tìm ra class implementation của plugin?
Phía plugin bắt buộc phải tạo một file text tại thư mục:
**`META-INF/services/com.app.nhac.AudioCodec`** (tên file chính là full package name của interface).

Nội dung của file chứa full package name của class implementation:
```text
com.plugin.mp3.Mp3Codec
```

## 4. Giai đoạn nạp Plugin (The Loading Phase)

Tại ứng dụng gốc, khi khởi chạy, ta sẽ dùng ServiceLoader để nạp các plugin:

```java
// Quét mọi file .jar trong classpath
ServiceLoader<AudioCodec> loader = ServiceLoader.load(AudioCodec.class);

// ServiceLoader sẽ tự động tìm kiếm trong thư mục META-INF/services/ của tất cả file .jar
// Khi tìm được tên lớp, nó tự động sử dụng Reflection (.newInstance()) để khởi tạo object!
for (AudioCodec codec : loader) {
    if (codec.canPlay("MP3")) {
        codec.play(dữLiệu); 
        // Ứng dụng chạy MP3 mà không cần import trực tiếp class Mp3Codec.
        break;
    }
}
```

## 5. Nhược điểm: Khởi tạo toàn bộ (No Lazy Metadata)

Nhược điểm lớn nhất của ServiceLoader là gì?
Đó là tính năng khởi tạo toàn bộ (Eager Instantiation) mặc dù tài liệu gọi nó là Lazy dựa trên việc gọi qua `Iterator`. 
Tức là nếu trong classpath có 100 class triển khai được khai báo, khi bạn dùng vòng lặp với `iterator.next()`, ServiceLoader sẽ lập tức dùng Reflection để gọi constructor và tạo ra một instance thực sự của mọi plugin, trước khi bạn kịp kiểm tra bằng `canPlay()`. ServiceLoader không thể chỉ đọc metadata (tên class) mà không khởi tạo object.
Điều này có thể gây lãng phí bộ nhớ và giảm hiệu năng nghiêm trọng nếu constructor của các plugin thực hiện các tác vụ nặng như kết nối database hoặc khởi tạo luồng xử lý. (Giải pháp là chuyển sang sử dụng Java Platform Module System từ Java 9).

## 6. Time & Space Complexity
- Quá trình ServiceLoader quét classpath tốn chi phí Disk I/O để tìm và đọc các file text trong `META-INF/services`. Nếu constructor của plugin phức tạp, nó sẽ làm lãng phí Space/Memory (Bộ nhớ) cho các instance không được sử dụng. Độ phức tạp thời gian khi duyệt qua các plugin là O(N), trong đó N là số lượng plugin được đăng ký trong hệ thống.

## 7. Interview Questions

**1. [Kiến trúc] SLF4J và Log4j2 hoạt động kết hợp với nhau như thế nào? SLF4J gọi API `logger.info()`, vậy thành phần nào chịu trách nhiệm thực thi việc in ra màn hình? Làm sao SLF4J tìm và gắn kết được với thư viện thực thi đó?**
- **Mục đích:** Kiểm tra kiến thức về Facade Pattern và cơ chế SPI trong thư viện log SLF4J.
- **Giải thích / Trả lời:** SLF4J (Simple Logging Facade For Java) chỉ là một bộ giao diện (interface), không chứa code thực thi việc log dữ liệu ra file hay màn hình. SLF4J sử dụng cơ chế SPI (như ServiceLoader, hoặc cơ chế Static Binder ở phiên bản cũ) để tìm kiếm các thư viện log thực thi trong classpath. Các thư viện thực thi như Logback hay Log4j2 (thông qua log4j-slf4j-impl) sẽ implement các interface của SLF4J và đăng ký thông qua `META-INF/services`. Khi gọi `logger.info()`, lời gọi sẽ được chuyển tiếp từ SLF4J xuống đúng thư viện đang làm nhiệm vụ in log.

**2. [Mã nguồn] Điều gì xảy ra nếu class implementation được cấu hình trong `META-INF/services` nhưng lại định nghĩa một constructor có tham số, ví dụ `public Mp3Codec(int tocDo)` thay vì constructor mặc định? ServiceLoader có báo lỗi không?**
- **Mục đích:** Kiểm tra hiểu biết về quy định sử dụng ServiceLoader và cơ chế khởi tạo bằng Reflection.
- **Giải thích / Trả lời:** Hệ thống sẽ lập tức ném ra lỗi `ServiceConfigurationError`. Nguyên tắc bắt buộc khi sử dụng ServiceLoader là các class implementation (plugin) phải có một constructor public không tham số (public no-args constructor). ServiceLoader sử dụng Reflection (cụ thể là `clazz.getDeclaredConstructor().newInstance()`) để khởi tạo object. Nếu bạn khai báo constructor có tham số hoặc constructor private, ServiceLoader sẽ không thể khởi tạo object và báo lỗi trong quá trình chạy.

## 8. Exercises

- **Xây dựng hệ thống Plugin mô phỏng Mini-JDBC:**
  1. Tạo một module core chứa interface `GiaoDichDichVu` định nghĩa phương thức `xuLy(int tien)`. 
  2. Trong module core, viết logic sử dụng `ServiceLoader.load(GiaoDichDichVu.class)` để duyệt qua các cài đặt. Nếu không có cài đặt nào, hãy in ra thông báo chưa có dịch vụ.
  3. Tạo một module mới tên là "NganHangA". Viết class implement interface trên và in ra màn hình "NganHangA đang xử lý". Đừng quên tạo file cấu hình trong `META-INF/services/`. Cuối cùng, nhúng thư viện của NganHangA vào classpath của module core và chạy thử để thấy ServiceLoader tự động tìm và gọi đoạn mã của NganHangA mà code gốc không phụ thuộc tĩnh.

## 9. References & Cross References
- **See Also:** [161-Modules-and-Reflection.md](161-Modules-and-Reflection.md) Tìm hiểu về Java 9 Module System giúp giải quyết vấn đề khởi tạo sớm (Eager Instantiation) của ServiceLoader.
- **Prerequisites:** [147-Class-API.md](147-Class-API.md) Nạp class động qua tên lớp.
- **Official Documentation:** [ServiceLoader (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ServiceLoader.html).
