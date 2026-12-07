```yaml
Difficulty: Expert
Prerequisites:
  - 130-Object-Serialization
  - Cơ bản về Reflection
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Medium (Dành cho Mid-Senior / Phỏng vấn vào các cty làm Framework)
Production Importance: High (Sửa lỗi Singleton bị phá vỡ, Tùy biến mã hóa mật khẩu)
Java Version:
  - Java 1.1
```

# 131 - Phân Tích Nội Tại Của Tuần Tự Hóa (Serialization Internals & Magic Methods) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Đa số lập trình viên chỉ biết Gắn cờ `implements Serializable` và tận hưởng Phép màu một cách mù quáng.
Nhưng nếu bạn là Kiến trúc sư thiết kế Mẫu **Singleton**, và rồi một thằng Hacker lấy File Lưu Game của bạn Deserialize (Hồi sinh) lên... Bam! Nó đẻ ra 1 Thằng Singleton THỨ HAI trên cùng 1 Máy Ảo! Mẫu thiết kế ngàn đô của bạn bị phá vỡ dễ dàng.
Hoặc nếu Biến `password` của bạn là `transient` bị bỏ qua lúc Ghi, nhưng lúc Load lên bạn lại muốn nó Tự Động Giải Mã từ đâu đó đắp vào thay vì Null thì làm thế nào?
Bài học này sẽ Xẻ Ruột bộ máy JVM, tiết lộ cho bạn 4 **Hàm Pháp Thuật (Magic Methods)** ẩn giấu Không Nằm Trong Bất Cứ Interface Nào, nhưng Máy ảo tự động vinh danh và gọi chúng bằng Công nghệ Reflection để chiếm quyền điều khiển tuyệt đối.

## 2. Anatomical Scan: Mã Độc Quyền `0xACED`

Khi Object bị Máy ảo giã nát ném ra Mảng Byte. Hai Byte đầu tiên vĩnh viễn luôn là:
- **`AC ED`** (Ký hiệu Hexadecimal - Gọi là MAGIC NUMBER).
- **`00 05`** (Stream Version của Java).
Nếu bạn dùng InputStream móc 4 Byte đầu tiên của File `.ser` lên và so sánh, nếu không phải `AC ED 00 05`, bạn có thể Chặn Đứng luôn không cho Deserialization vì đó là File Giả Mạo chứa mã độc.

Sau Mã độc quyền, Cỗ máy sẽ nhét vào **Class Descriptor** (Bản mô tả phả hệ) chứa: Tên Đầy đủ của Lớp (`com.demo.Player`), con số `serialVersionUID`, số lượng Biến Thành viên, và Kiểu Dữ liệu của các biến đó. Khối lượng Siêu Dữ Liệu (Metadata) này khiến File Object nặng chịch. 

## 3. Custom Serialization (Hack Chức Năng Bằng Hàm Private)

Quay lại bài toán: Bạn có 1 biến `password` (Không được cho `transient`). Bạn không muốn nó bị Ghi trần trụi ra đĩa, Bạn muốn:
- TRƯỚC KHI GHI (Serialize): Mã hóa Password (Thêm muối - Salting).
- TRƯỚC KHI ĐỌC (Deserialize): Giải mã Password trả về nguyên trạng.

**Cách Làm:** Khai báo 2 Hàm Dưới đây vào trong Lớp Của Bạn. DÙ NÓ LÀ HÀM `private`, Java vẫn dùng Reflection Xé Rào gọi nó!
```java
public class User implements Serializable {
    private String name;
    private String password;

    // 1. HÀM PHÁP THUẬT GHI CỨU HỘ (Máy ảo TỰ ĐỘNG GỌI hàm này nếu nó tồn tại)
    private void writeObject(ObjectOutputStream oos) throws IOException {
        // Mã hóa băm mật khẩu
        this.password = "ENCRYPTED_" + this.password; 
        
        // Gọi lệnh mặc định để Đóng Gói
        oos.defaultWriteObject(); 
    }

    // 2. HÀM PHÁP THUẬT ĐỌC CỨU HỘ
    private void readObject(ObjectInputStream ois) throws IOException, ClassNotFoundException {
        // Kéo Dữ liệu về dạng Gốc
        ois.defaultReadObject(); 
        
        // Giải mã
        if(this.password.startsWith("ENCRYPTED_")) {
             this.password = this.password.replace("ENCRYPTED_", "");
        }
    }
}
```

## 4. Bảo Vệ Ngai Vàng Của SINGLETON (`readResolve`)

**Lỗi Mất Trí Nhớ:** Mẫu thiết kế Singleton có hàm Sinh (Constructor) bị khóa Private để cấm thằng khác đẻ thêm Object. Nó chỉ cho phép dùng `getInstance()`.
Tuy nhiên, Hồi Sinh từ File (Deserialization) SẼ KHÔNG GỌI CONSTRUCTOR. Nó dùng Phép Thuật hắc ám ép tạo vùng nhớ RAM, sau đó nhồi data vào. Thế là 1 Lớp Singleton CÓ HAI OBJECT TỒN TẠI ĐỒNG THỜI. Bug sập hệ thống (Nhất là lớp Database Connection).

**Thuốc Giải Độc:** Thêm hàm Ma thuật `readResolve()`.
Hàm này được Máy ảo gọi ở GIAI ĐOẠN CUỐI CÙNG sau khi đã tạo xong Object Ảo. Nó cho phép bạn Đạp Bỏ cái Object Ảo vừa sinh ra, và Ép hệ thống nhặt lấy Object Singleton Thật Mặc Định Trả Ra.

```java
public class DatabaseConfig implements Serializable {
    private static final DatabaseConfig INSTANCE = new DatabaseConfig();
    private DatabaseConfig() {} // Khóa Constructor
    public static DatabaseConfig getInstance() { return INSTANCE; }

    // 3. HÀM PHÁP THUẬT THAY MẬN ĐỔI ĐÀO (Đá bay Object Phake)
    protected Object readResolve() {
        return INSTANCE; // Trả về con Cưng Duy Nhất, vứt cái Vừa Deserialized vào sọt rác!
    }
}
```

*Ngược lại, Hàm `writeReplace()` được dùng để Gửi 1 con Cờ Bù Nhìn (Proxy) ra ngoài file, thay vì gửi Object gốc béo phì lúc Serialize.*

## 5. Security Nightmare (Remote Code Execution)

Việc Java sử dụng Reflection nhồi data bừa bãi sinh ra lỗ hổng bảo mật cực kỳ tàn khốc của Lập trình mạng.
Nếu Kẻ Tấn Công (Hacker) nặn ra một File Nhị phân chứa một cái Object (Ví dụ: Class `Apache Commons Collections`). Bên trong biến của nó chứa 1 Dòng Lệnh Gọi Terminal Linux `rm -rf /` (Xóa Sạch Server).
Khi Server Java của bạn gọi hàm `ois.readObject()` hứng lấy cái File Nhị Phân đó. Cỗ máy lập tức dựng Object dậy, thực thi các khối khởi tạo... Và bùm, Server của bạn bị Hacker điều khiển từ xa.

**Best Practice (Luật Sinh Tử):**
TỪ JAVA 9, Oracle đã cung cấp một Lá Chắn Bảo Vệ có tên là `ObjectInputFilter`. 
Hãy luôn cài đặt Filter (Bộ Lọc) chỉ cho phép những Lớp (Classes) mà Bạn Tin Tưởng (Whitelist) mới được phép Hồi sinh!

## 6. Time & Space Complexity
- Cấp quyền `private void writeObject`: Việc dùng hàm này thay vì mặc định sẽ Tăng Tải (Overhead) lên CPU vì JVM phải kiểm tra và chuyển hướng luồng xử lý bằng Reflection, nhưng đánh đổi lại được Khả năng Kiểm soạt 100%.

## 7. Interview Questions

**1. [Kiến Trúc] Lớp Singleton của tôi đã khóa chặt Constructor bằng `private`. Tại sao dùng Serialization vẫn phá vỡ được nó?**
- **Mục đích:** Kiểm tra trình độ Core Java - Serialization vs Constructor.
- **Giải thích / Trả lời:** Khi `ObjectInputStream.readObject()` chạy, nó hoàn toàn BỎ QUA constructor của Lớp đang được Hồi sinh (Nó dùng Unsafe API của JVM để allocate RAM thẳng). Việc Constructor bị private không có ý nghĩa phòng thủ ở đây. Vì vậy, máy ảo tạo ra được một Phiên bản nhân bản (Clone) thứ hai. Để chặn đứt đường này, kiến trúc sư phải bổ sung hàm `readResolve()` để tóm cổ quy trình trước khi Object được nhả ra ngoài, ép nó quay về trả ra Biến Tĩnh (INSTANCE) ban đầu.

**2. [Mã Nguồn] Các hàm `writeObject`, `readObject` là PRIVATE. Tại sao Máy Ảo (JVM) lại có thể tự động gọi được chúng mà không cần Interface định nghĩa? Có vi phạm OOP không?**
- **Mục đích:** Sàng lọc kỹ năng cao cấp (Reflection).
- **Giải thích / Trả lời:** Đúng là vi phạm tính Đóng gói (Encapsulation) thông thường của OOP, nhưng Java là chúa tể. JVM dùng Kỹ thuật Khám Phá Mã Nguồn (Reflection) quét qua class. Nếu nó nhìn thấy một Method có chữ ký (Signature) CHÍNH XÁC Y CHANG CÁC HÀM NÀY, nó dùng đặc quyền `setAccessible(true)` để xuyên thủng rào chắn `private` và thực thi khối lệnh. Lý do họ chọn `private` mà không định nghĩa chúng bằng Interface vì họ KHÔNG MUỐN CÁC LỚP BÊN NGOÀI KHÁC nhòm ngó hay gọi nhầm các Hàm Hồi Sinh tuyệt mật này.

**3. [Thực Chiến] Tôi lưu Thông tin Tài khoản (Có Mật khẩu). Tôi muốn khi Ghi xuống File, biến password không bị lộ. Tuy nhiên tôi KHÔNG THỂ XÀI TỪ KHÓA `transient` vì lúc tải File lên lại, tôi cần có cái Cục Băm Mật Khẩu (Hash) để hoạt động. Kỹ thuật nào giải quyết chuyện này?**
- **Mục đích:** Phối hợp kiến thức bảo mật và I/O.
- **Giải thích / Trả lời:** Sử dụng Custom Serialization. Chúng ta sẽ định nghĩa đè 2 hàm `writeObject()` và `readObject()`. Trong thân hàm `writeObject()`, trước khi lưu, ta chạy thuật toán AES hoặc BCrypt để băm nát mật khẩu gốc ra. Xong xuôi mới gọi `oos.defaultWriteObject()` để đóng gói toàn bộ. Lúc `readObject()`, ta kéo về, xong tự gọi Hàm Giải mã (AES Decrypt) để biến Mật Khẩu Băm về dạng rõ cho App chạy. Đây là cách Bảo vệ dữ liệu trong File Cứng an toàn tuyệt đối.

**4. [Khái Niệm] Hàm `defaultWriteObject()` và `defaultReadObject()` dùng để làm gì? Bỏ gọi nó có sao không?**
- **Mục đích:** Hiểu luồng thực thi trong Custom Serialization.
- **Giải thích / Trả lời:** Hai hàm này đại diện cho Dòng Chảy Nguyên Thủy. Nó ra lệnh cho Máy ảo: *"Hãy tự động đóng gói (hoặc giải nén) toàn bộ các biến Tự do (Non-transient) của tao như quy trình Bình Thường"*. Nếu bạn Override hàm `writeObject()` mà QUÊN không gọi nó, chả có biến nào của bạn được lưu ra đĩa cả! (File rỗng). Nó giúp bạn xử lý những Cú Lừa nhỏ (Như sửa biến password), nhưng vẫn giao phó trọng trách đóng gói hàng chục biến bự còn lại cho JVM tự làm.

## 8. Exercises

- **The Hacker Challenge:** Hãy tạo Class `HackerDatabase` và triển khai mẫu thiết kế Singleton (Có biến `public int balance = 100`). Viết Hàm Main Serialize nó xuống File `db.ser`. Xong thay đổi giá trị balance của Thằng Gốc thành 999. Kế tiếp Deserialize File `db.ser` lên thành biến `HackerDatabase db2`. In ra HashCode của Thằng Gốc và Thằng Hồi Sinh. Chiêm ngưỡng 2 mã HashCode khác nhau (Nghĩa là Singleton ĐÃ BỊ CHẾT). 
- **The Defender Challenge:** Ngay trên bài tập trên, bổ sung hàm `protected Object readResolve() { return HACKER_DB_INSTANCE; }`. Chạy lại. Lần này HashCode của 2 thằng giống hệt nhau! Mẫu thiết kế đã được bảo vệ thành công.
- **Trải Nghiệm Đọc Hex:** Hãy Deserialize 1 Class rỗng, Lưu ra File `.ser`. Dùng Công cụ Đọc Hex (Hex Editor trên mạng) mở file đó ra. Cố gắng dán mắt tìm 4 Chữ cái Đầu Tiên của File xem có đúng là `AC ED` không!

## 9. References & Cross References
- **See Also:** [130-Object-Serialization.md](130-Object-Serialization.md), [146-Reflection.md](../09-Reflection-and-Dynamic/146-Reflection.md).
- **Prerequisites:** [263-Singleton-Pattern.md](../12-Advanced-Java-Design-and-Best-Practices/263-Singleton-Pattern.md), [130-Object-Serialization.md](130-Object-Serialization.md).
- **Official Documentation:** [Customizing Serialization (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/specs/serialization/serial-arch.html).
