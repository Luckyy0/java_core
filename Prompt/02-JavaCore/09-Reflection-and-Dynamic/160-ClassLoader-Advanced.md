```yaml
Difficulty: Expert
Prerequisites:
  - 09-ClassLoader (Từ Foundation)
  - 147-Class-API
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High (Cực kỳ hay bị hỏi bởi các công ty Outsource làm việc với OSGi, Tomcat)
Production Importance: High (Giúp giải quyết vấn nạn Jar Hell và ClassNotFoundException)
Java Version:
  - Java 1.2
```

# 160 - Advanced ClassLoader và Isolation

## 1. Learning Objective (Mục tiêu học tập)
Làm thế nào máy chủ web Tomcat có thể chạy 10 ứng dụng web cùng một lúc trên một máy ảo Java (JVM) duy nhất, mà ứng dụng A dùng Spring bản 3.0, ứng dụng B dùng Spring bản 5.0 mà không hề bị xung đột code hay xung đột tên lớp?
Đó là nhờ sức mạnh của **ClassLoader Isolation (Cô lập môi trường bằng bộ nạp lớp)**.
Kết thúc bài học, bạn sẽ hiểu kiến trúc phân tầng của ClassLoader, kỹ thuật phá vỡ mô hình ủy quyền (Delegation Model) bằng Thread Context ClassLoader, và cách bạn có thể tự viết một trình nạp class động (tải file nhị phân của lớp từ mạng Internet hoặc Database vào bộ nhớ).

## 2. Nhắc lại 3 tầng ClassLoader

Khi lệnh javac biên dịch xong file .class, JVM không tự động nạp nó vào bộ nhớ. Nó dùng ClassLoader để quét và nạp. Có 3 ClassLoader cơ bản (Nhớ lại bài 9 của phần nền tảng):

1. **Bootstrap ClassLoader:** Viết bằng C/C++, chuyên nạp các thư viện lõi (gói `java.lang.*`, `java.util.*` từ thư viện có sẵn của JDK).
2. **Platform / Extension ClassLoader:** Nạp các gói thư viện mở rộng trong thư mục quy định của JDK.
3. **App / System ClassLoader:** Trực tiếp quét và nạp các class của bạn (dựa trên biến môi trường `CLASSPATH`). Mọi class của bạn đều được nạp bởi ClassLoader này theo mặc định.

**Mô hình ủy quyền (Parent-Delegation Model):**
ClassLoader con luôn hỏi ClassLoader cha trước. Khi System ClassLoader cần nạp class `com.app.User`, nó không tự tìm đọc. Nó gửi yêu cầu lên Extension ClassLoader. Extension ClassLoader lại đẩy lên Bootstrap ClassLoader.
Nếu Bootstrap ClassLoader từ chối: "Không có class này trong thư viện lõi", nó trả yêu cầu về Extension ClassLoader, Extension ClassLoader cũng báo: "Không tìm thấy". Cuối cùng System ClassLoader mới đọc file class ở thư mục của bạn để nạp.
*(Cơ chế này giúp kẻ xấu không thể tạo ra một lớp giả mạo `java.lang.String` độc hại để thay thế lớp cốt lõi của máy ảo, vì yêu cầu nạp sẽ luôn bị Bootstrap ClassLoader ưu tiên nạp lớp chuẩn trước!)*

## 3. ClassLoader Isolation (Cô lập môi trường nạp lớp)

Một lớp (Class) trong JVM ĐƯỢC ĐỊNH DANH ĐỘC NHẤT KHÔNG PHẢI CHỈ BẰNG CÁI TÊN CỦA NÓ (ví dụ `com.app.User`).
Mà nó được định danh bằng tổ hợp: **[Tên Class] + [ClassLoader đã nạp nó]**.

Nghĩa là, nếu tạo ra 2 ClassLoader khác nhau (ClassLoader A và ClassLoader B). 2 ClassLoader này CÙNG NẠP một file `User.class`.
JVM sẽ xem đây là 2 lớp hoàn toàn khác nhau! Bạn không thể ép kiểu (cast) qua lại lẫn nhau, nếu làm vậy sẽ gây ra ngoại lệ `ClassCastException`.
*(Tomcat sử dụng cơ chế này: Mỗi ứng dụng web chạy trên nó được cấp một ClassLoader riêng biệt (WebappClassLoader). Dù chúng có chung tên lớp hoặc gọi cùng một thư viện, các ứng dụng vẫn không nhìn thấy lớp của nhau và không bị xung đột).*

## 4. Tự tạo Custom ClassLoader nạp từ Database

Bạn có thể lưu mảng byte của file class vào database (dưới dạng byte[] thay vì file trên ổ đĩa). Bạn có thể viết một ClassLoader để nạp nó:

```java
public class DBLoader extends ClassLoader {
    // 1. Chỉ ghi đè hàm findClass (không ghi đè loadClass để giữ nguyên mô hình ủy quyền của cha)
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        // Hàm tự viết để đọc database bằng JDBC và lấy mảng byte
        byte[] b = layMangByteTuDataBase(name); 
        
        if (b == null) throw new ClassNotFoundException();
        
        // 2. defineClass: Chuyển mảng byte thành đối tượng Class trong JVM
        return defineClass(name, b, 0, b.length);
    }
}
```

Cách sử dụng:
```java
DBLoader loaderCuaTui = new DBLoader();
// System ClassLoader không tìm thấy lớp này, nó sẽ gọi về DBLoader để nạp!
Class<?> clazz = loaderCuaTui.loadClass("com.app.LopBiMatDuoiDB"); 
Object obj = clazz.getDeclaredConstructor().newInstance();
```
Ứng dụng thực tế: Dùng để mã hóa code, chống dịch ngược (Obfuscation).

## 5. Kỹ thuật Thread Context ClassLoader

**Vấn đề của JDBC:**
Interface `java.sql.Driver` do ai nạp? Do **Bootstrap ClassLoader** nạp (vì nằm trong thư viện lõi của Java).
Khi bạn dùng MySQL, bạn gọi lớp `com.mysql.Driver`. Lớp này nằm trong thư viện ứng dụng nên do **System ClassLoader** nạp.
Luật của JVM: ClassLoader cấp cha (Bootstrap) KHÔNG BAO GIỜ nhìn thấy class do ClassLoader cấp con (System) nạp (Nó chỉ ủy quyền lên trên chứ không gọi xuống dưới).
Thế nhưng Bootstrap ClassLoader lại cần phải khởi tạo đối tượng của MySQL Driver. Làm sao nó tìm ra lớp của ứng dụng?

**Giải pháp với Thread Context ClassLoader:**
Mỗi Thread khi chạy đều có một thuộc tính lưu giữ ClassLoader, gọi là Context ClassLoader. (Lúc khởi chạy ứng dụng, System ClassLoader mặc định được gán vào Thread Context ClassLoader của luồng chính).
Khi các thư viện lõi (JDBC/ServiceLoader) cần nạp lớp ứng dụng, nó sẽ LẤY SYSTEM CLASSLOADER TỪ THREAD HIỆN TẠI ĐỂ YÊU CẦU NẠP CODE CỦA ỨNG DỤNG! Đây là một cơ chế linh hoạt để vượt qua giới hạn của mô hình ủy quyền.

```java
// Lấy Context ClassLoader từ Thread hiện tại:
ClassLoader tcl = Thread.currentThread().getContextClassLoader();
// Dùng tcl.loadClass(...) để nạp lớp cần thiết
```

## 6. Time & Space Complexity
- Hiệu suất: Việc nạp lớp chỉ xảy ra lần đầu tiên khi lớp được sử dụng. Thời gian nạp phụ thuộc vào tốc độ đọc dữ liệu (I/O) và quá trình phân tích cú pháp (parse). Sau khi đã nạp, các truy cập lớp đều được cache và có độ phức tạp O(1). 
- Bộ nhớ: Mỗi class được nạp sẽ tiêu tốn không gian trong vùng nhớ Metaspace (O(N) theo số lượng lớp). Lỗi Memory Leak nguy hiểm nhất ở cấp độ ClassLoader thường gặp ở Tomcat khi reload ứng dụng nhiều lần, dẫn đến việc các ClassLoader cũ và các class của chúng không được dọn dẹp, gây cạn kiệt Metaspace.

## 7. Interview Questions

**1. [Kiến trúc] Tomcat làm cách nào để phá vỡ mô hình ủy quyền mặc định của JVM nhằm cách ly nhiều ứng dụng WebApp? Nếu theo mô hình ủy quyền, System ClassLoader sẽ nạp thư viện Spring của Web 1, vậy khi Web 2 chạy thì làm sao tránh việc bị System ClassLoader chặn lại và trả về thư viện cũ của Web 1?**
- **Mục đích:** Kiểm tra sự hiểu biết về kiến trúc ClassLoader, SLF4J, Tomcat và xử lý xung đột phiên bản thư viện.
- **Giải thích / Trả lời:** Tomcat cố tình phá vỡ mô hình ủy quyền (Break Delegation Model).
Tomcat triển khai một `WebappClassLoader` riêng cho mỗi ứng dụng web bằng cách ghi đè phương thức `loadClass`. Thay vì ủy quyền cho ClassLoader cha tìm trước, NÓ TỰ TÌM TRONG THƯ MỤC `WEB-INF/lib` VÀ `WEB-INF/classes` CỦA CHÍNH ỨNG DỤNG ĐÓ TRƯỚC. Nếu tìm thấy, nó sẽ nạp ngay mà không hỏi System ClassLoader (trừ các lớp lõi trong gói java.* vẫn phải ưu tiên nạp bởi Bootstrap/Extension). Điều này giúp các ứng dụng dùng chung tên thư viện nhưng khác phiên bản sẽ không bị xung đột, vì mỗi ứng dụng nạp lớp từ thư mục của riêng nó.

**2. [Mã nguồn] Khi tôi viết `CustomClassLoader` để tạo lớp mới từ mảng byte thông qua `defineClass`. Lớp mới này kế thừa `Object` hoặc các lớp khác. Vậy tôi có phải tự viết code để tìm và nạp các lớp cha (như `Object`) vào không, hay JVM tự động xử lý?**
- **Mục đích:** Đánh giá hiểu biết sâu về cách JVM nạp và liên kết (link) các phụ thuộc của một lớp trong quá trình chạy.
- **Giải thích / Trả lời:** Khi `CustomClassLoader` phân tích (parse) mảng byte của file `.class` mới, JVM sẽ đọc định nghĩa của lớp đó. Nếu lớp đó kế thừa `Object` (hoặc bất kỳ lớp nào khác), JVM sẽ TỰ ĐỘNG gọi phương thức `loadClass` trên chính `CustomClassLoader` của bạn để yêu cầu nạp lớp cha/phụ thuộc. Khi đó, `CustomClassLoader` (nếu không ghi đè `loadClass` để thay đổi luồng) sẽ tự động ủy quyền lên System ClassLoader và Bootstrap ClassLoader để nạp lớp `java.lang.Object`. Bạn không cần phải tự viết mã xử lý sự phụ thuộc này.

## 8. Exercises

- **Xây dựng Encrypted Class Loader (ClassLoader mã hóa):**
  1. Viết một chương trình Java để đọc một file `.class` đã được biên dịch bình thường. Mã hóa nội dung file đó (ví dụ bằng phép toán XOR đơn giản) và lưu lại thành file `.encrypted`.
  2. Tạo một lớp `DecryptionClassLoader` kế thừa `ClassLoader`.
  3. Ghi đè phương thức `findClass`. Trong hàm này, đọc nội dung file `.encrypted` lên, giải mã nội dung bằng XOR để lấy lại mảng byte chuẩn của file class, sau đó gọi `defineClass` để tạo lớp.
  4. Viết hàm `main` sử dụng `DecryptionClassLoader` để nạp lớp từ file đã giải mã, khởi tạo đối tượng và gọi phương thức để kiểm tra.

## 9. References & Cross References
- **See Also:** [158-Bytecode-Manipulation-Introduction.md](158-Bytecode-Manipulation-Introduction.md).
- **Prerequisites:** [09-ClassLoader.md](../01-Java-Foundation/06-ClassLoader.md).
- **Official Documentation:** [ClassLoader (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ClassLoader.html).
