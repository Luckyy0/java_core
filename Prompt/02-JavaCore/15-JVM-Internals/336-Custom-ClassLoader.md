```yaml
Difficulty: Hard
Prerequisites:
  - 335-Bootstrap-Extension-Application-ClassLoaders
Estimated Reading Time: 15 min
Estimated Practice Time: 20 min
Interview Frequency: Low
Production Importance: Medium (Quan trọng khi viết Plugin System hoặc bảo vệ bản quyền code)
Java Version:
  - All versions
```

# 336 - Hải Quan Tư Nhân (Custom ClassLoader) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)

Mặc định, 3 ông Hải quan (Bootstrap, Extension, Application) của JVM chỉ biết làm đúng 1 việc: Đọc file `.class` từ **Ổ Đĩa cứng (Local File System)**.

Nhưng nếu dự án của bạn yêu cầu:
- Tải file `.class` từ một **URL trên mạng (Cloud/S3)**?
- Code `.class` của bạn quá giá trị, bạn **Mã hóa (Encrypt)** nó trước khi giao cho khách hàng (Để chống dịch ngược Decompile), và bạn cần JVM tự giải mã lúc chạy?
- Bạn làm một hệ thống **Plugin**, muốn cho phép người dùng tự tải lên các file `.class` vào hệ thống mà không cần tắt Server?

Đây là lúc bạn phải tự tay đúc ra một **Custom ClassLoader (Hải quan tư nhân)**.
Kết thúc bài học, bạn sẽ biết cách phá vỡ giới hạn của ổ đĩa, ép JVM phải nghe theo cách nạp class của riêng bạn.

---

## 2. Nguyên Lý Bẻ Lái ClassLoader

Để tạo một Hải quan riêng, bạn chỉ cần tạo một Class kế thừa từ `java.lang.ClassLoader`.
Tuy nhiên, quy tắc số 1 để không làm hỏng **Mô hình Ủy Quyền (Delegation Model)** là: 
**Tuyệt đối không Override hàm `loadClass()`**. (Vì hàm này chứa logic đùn đẩy trách nhiệm lên cấp trên).

Thay vào đó, bạn **chỉ được Override hàm `findClass()`**.
Hàm `findClass()` là cái phễu cuối cùng. Khi mọi cấp trên đều bó tay không tìm thấy file, nó sẽ rớt xuống hàm `findClass()` của bạn. Tại đây, bạn tha hồ tải byte qua Mạng, giải mã byte, rồi đẩy mảng Byte tinh khiết đó vào hàm `defineClass()` (Hàm này của JVM, có nhiệm vụ nhào nặn byte thành Object `Class`).

---

## 3. Thực Hành: ClassLoader Giải Mã Code Bản Quyền

Giả sử bạn dùng thuật toán XOR (Hoặc AES) để mã hóa file `Customer.class` thành `Customer.secret`. Khách hàng không thể dùng JD-GUI để xem trộm code của bạn.
Bây giờ ta viết Custom ClassLoader để JVM đọc được file `.secret` đó.

```java
import java.io.ByteArrayOutputStream;
import java.io.FileInputStream;
import java.io.InputStream;

// Kế thừa ClassLoader chuẩn
public class MyDecryptionClassLoader extends ClassLoader {

    private String dirPath;

    public MyDecryptionClassLoader(String dirPath) {
        this.dirPath = dirPath;
    }

    // Ghi đè hàm tìm kiếm Class
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        try {
            // 1. Lọc lấy mảng byte từ file đã bị mã hóa
            byte[] classBytes = loadAndDecryptClassData(name);
            
            // 2. Nộp mảng byte cho JVM xử lý (defineClass là hàm native của lõi C++)
            return defineClass(name, classBytes, 0, classBytes.length);
        } catch (Exception e) {
            throw new ClassNotFoundException(name);
        }
    }

    // Logic giải mã độc quyền của bạn
    private byte[] loadAndDecryptClassData(String name) throws Exception {
        String fileName = dirPath + "/" + name.replace('.', '/') + ".secret";
        InputStream is = new FileInputStream(fileName);
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        
        int b;
        while ((b = is.read()) != -1) {
            // Giả sử mã hóa bằng cách XOR với 255. Bây giờ XOR lại để giải mã.
            baos.write(b ^ 255); 
        }
        return baos.toByteArray();
    }
}
```

**Cách sử dụng:**
```java
public class MainApp {
    public static void main(String[] args) throws Exception {
        // Tạo Hải quan riêng
        MyDecryptionClassLoader loader = new MyDecryptionClassLoader("/opt/secure-classes");
        
        // Nhờ Hải quan tải lớp (Sẽ tự động gọi findClass bên trong)
        Class<?> clazz = loader.loadClass("com.lucky.Customer");
        
        // Khởi tạo Object bằng Reflection
        Object obj = clazz.getDeclaredConstructor().newInstance();
        System.out.println("Tải Class thành công! Object: " + obj.getClass().getName());
    }
}
```

---

## 4. Ứng Dụng Trong Apache Tomcat

Tại sao bạn có thể ném 2 file `.war` (Chứa 2 ứng dụng Spring Boot khác biệt) vào chung 1 cái Server Apache Tomcat, mà chúng không bị xung đột thư viện với nhau (Dù cả 2 đều xài `spring-core.jar` nhưng khác phiên bản)?

Vì Tomcat sử dụng kịch bản **Custom ClassLoader đỉnh cao**:
Thay vì dùng 1 cái Application ClassLoader chung cho toàn bộ Tomcat. Tomcat TỰ TẠO RA mỗi ứng dụng `.war` một cái `WebappClassLoader` RIÊNG BIỆT.
- Ứng dụng A có Hải quan A (Quản lý các file trong `WEB-INF/lib` của A).
- Ứng dụng B có Hải quan B (Quản lý `WEB-INF/lib` của B).
Nhờ không gian bộ nhớ bị cô lập bởi các ClassLoader khác nhau, JVM coi Class `User` của Web A là một thực thể **Hoàn toàn khác biệt** với Class `User` của Web B, giải quyết triệt để lỗi xung đột Class (Jar Hell).

---

## 5. Interview Questions

**1. [Kiến trúc] Trong JVM, làm sao để xác định hai Class là "Giống hệt nhau" (Cùng 1 khuôn mẫu)? Nếu tôi có 2 file `Customer.class` nội dung giống y đúc, nhưng được tải bởi 2 Custom ClassLoader khác nhau (ClassLoader A và ClassLoader B). Vậy `Customer A` có thể ép kiểu (Cast) sang `Customer B` được không?**
- **Giải thích**: 
Hoàn toàn KHÔNG THỂ ép kiểu (Sẽ ném lỗi `ClassCastException`).
Trong thế giới JVM, danh tính (Identity) của một Class **KHÔNG PHẢI chỉ là Tên của nó** (Tên file / Tên package). 
Danh tính của một Class được định nghĩa bởi một bộ đôi: **[Tên Class Đầy Đủ + Tên của Đối tượng ClassLoader đã nạp nó]**.
Vì `Customer` được load bởi ClassLoader A có Danh tính khác với `Customer` load bởi ClassLoader B. JVM coi chúng là 2 loài sinh vật khác hẳn nhau, không có họ hàng gì, dù mã Bytecode bên trong giống hệt nhau 100%. (Đây chính là bí quyết giúp Tomcat cô lập các Web App).

---

## 6. References & Cross References
- **See Also**: [335-Bootstrap-Extension-Application-ClassLoaders.md](335-Bootstrap-Extension-Application-ClassLoaders.md), [363-Memory-Leaks-in-Java.md](363-Memory-Leaks-in-Java.md) (Rò rỉ bộ nhớ do Custom ClassLoader).
- **Concept**: WebappClassLoader, Class Identity Namespace, Bytecode Encryption.
