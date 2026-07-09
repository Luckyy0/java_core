```yaml
Difficulty: Medium
Prerequisites:
  - 146-Reflection
  - 147-Class-API
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: High (Cực kỳ hay hỏi về việc Dùng Reflection phá vỡ Mẫu thiết kế Singleton)
Production Importance: High (Trái tim của việc Nặn Object trong các Thư viện Serialization như Jackson, Gson)
Java Version:
  - Java 1.1
```

# 150 - Cỗ Máy Sinh Sản Vô Kỷ Luật (Constructor API) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Bạn có nhớ Lỗi thiết kế Singleton kinh điển: "Hãy đặt Constructor là `private`, thế là không ai trên đời có thể đẻ ra cái Object thứ 2 của class này nữa"?
Ngày hôm nay, Lớp **`java.lang.reflect.Constructor`** sẽ vỗ mặt cái lý thuyết bảo mật lỏng lẻo đó! Nó là Công cụ Sinh đẻ Tuyệt đối (Instantiation), cho phép bạn chọn đích danh 1 Constructor cụ thể, bơm tham số vào, và Đẻ ra Object bất chấp nó là Public hay Private, bất chấp nó Cần Tham Số Khó Khăn Cỡ Nào.
Kết thúc bài học, bạn sẽ rành mạch được tại sao `Class.newInstance()` bị ruồng bỏ, nắm được Quyền Năng Phá Hủy Singleton, và cách Thư viện JSON Nặn ra các Thực Thể Lớp (Object) từ một đống Chữ Text.

## 2. Truy Bắt Máy Sinh Sản (Getting Constructors)

Lưu Ý Đầu Tiên Khác Biệt Máu Thịt: **Constructor KHÔNG BAO GIỜ bị Kế Thừa**. (Class Con không xài chung Hàm đẻ của Class Cha được).
Nên 2 Lệnh Gọi Nó Sẽ Cực Kỳ Nhất Quán (Chỉ khác quyền Truy Cập):

1. `getConstructors()`: Chỉ lấy mảng các Constructor Mở Cửa Rộng Rãi (**`public`**).
2. `getDeclaredConstructors()`: Bốc trọn ổ TẤT CẢ các Constructor (**`private`**, `protected`, `public`, Mặc định). Của riêng mình Lớp đó.

**Triệu Hồi Hàm Sinh Theo Tham Số (Nạp Chồng Y Hệt Lớp Method):**
Do Lớp Có Thể Có Nhiều Cửa Đẻ, Ta Phải Điểm Mặt Chuẩn Xác Mảng Bằng Dấu Tham Số Khai Code:

```java
Class<?> clazz = SecretBox.class;

// Tìm Cửa Sinh KHÔNG Chứa Ký Tự Tham Số Đệm Nào (Default No-args):
Constructor<?> c1 = clazz.getDeclaredConstructor(); 

// Tìm Cửa Sinh CÓ 2 Tham Số Bọc Gói Khớp Mảng Truyền Đôi Int/String:
Constructor<?> c2 = clazz.getDeclaredConstructor(int.class, String.class);
```

## 3. Khám Nghiệm Bộ Nặn Phôi (Inspecting Constructors)

Bạn Cũng Tương Tự Như Mảng Gọi Method Ở Bài Trước. Khảo Vấn Cấu Trúc Đáy Constructor Bằng Object:

```java
Constructor<?> c = clazz.getDeclaredConstructor(String.class);

// Tên Khúc Hàm Sinh Luôn Luôn Đánh Dấu Là Tên Trọn Đầy Gói Của Lớp Bọc 
System.out.println("Tên Hàm: " + c.getName()); // com.app.SecretBox

System.out.println("Cần Bao Nhiêu Vật Liệu Để Đẻ Ra Máy? " + c.getParameterCount());

// Rà Kiểm Tra Ngoại Lệ Check Cấm Lỗi Quăng Mạch Ngầm Văng Máu
Class<?>[] exceptions = c.getExceptionTypes();
```

## 4. Hành Vi Ép Mạch Đẻ Sinh Sôi Đảo Chiều (newInstance)

Cú Đẻ Hiện Đại Bỏ Đứt Khúc Cũ Tội Lỗi Của API Sinh Object Máy Ảo Class Kéo Bảng Trước Tiên!

```java
// Giả Sử Class Singleton (Độc Tôn Mạng Lưới Duy Nhất 1 Thực Thể)
public class TTheSingleton {
    private TTheSingleton() { // KHÓA ĐẺ BẰNG PRIVATE!
        System.out.println("Tui Đang Sinh Ra!");
    }
}
```

```java
// LỆNH GỌI HACKER VÔ KIẾM CỔ DIỆT CHẾT CÚ SINGLETON:
Class<?> clazz = TTheSingleton.class;
Constructor<?> constructor = clazz.getDeclaredConstructor();

// 1. GỠ KHÓA PRIVATE CHỐNG THẤM ĐẺ (PHÁ LUẬT OOP)
constructor.setAccessible(true);

// 2. ÉP ĐẺ LẤY 1 ĐỨA CON NHÂN BẢN THỨ 2 LÊN MẶT ĐẤT! 
// Truyền Biến Param Nếu Hàm Có (Khúc Này Hàm Rỗng Kéo Không Nên Bỏ Trống Nhồi Đuôi)
Object hackedInstance = constructor.newInstance(); 
// BÙM!! DÒNG CHỮ "Tui Đang Sinh Ra!" HIỆN LÊN LẦN NỮA. SINGLETON ĐÃ VỠ NÁT!
```

## 5. Tội Lỗi Được Đóng Vỏ Chuẩn Lọc Nát Đứt Bẫy Cũ Của `newInstance` Cũ.

Nhắc Lại Điểm Khóa Đã Bàn Ở Bài 147 Về `Class.newInstance()`. Tại Sao Chuyển Qua Dùng Cái Cò Cục Cột Này Lại Thành Chân Ái Cứu Rỗi?
Bởi Vì `Constructor.newInstance()` **BỌC TẤT CẢ** Những Ngoại Lệ Xảy Ra Trong Lúc Hàm Sinh Đẻ Chạy Vào Lớp Ngoại Lệ **`InvocationTargetException`**!
Máy Đẻ Chặn Gãy Dây Và Phân Mạch Báo Lỗi Test Nhìn Rõ Ngay Thằng Gọi Sai Lỗi Trọng Tâm `getCause()` Kéo Được Mảng Rác Đáy Ra Chỉnh Vô Lỗi Logic. 
Nó Tránh Được Tình Huống Crash Dàn Văng Ra Khỏi Hàm Làm Crash Cả Chuỗi Spring Container Khởi Động Động Ám Ngầm Hư Cấu. (Checked VS Unchecked Hóa Lại Mảng Runtime Lưới Sạch Code Văng Khung). 

## 6. Time & Space Complexity
- Cấp Bậc Giải Thuật Sinh Tồn Kẻ Hồi Cấu Hàm `newInstance()` Nó Có Khả Năng Rút Trọng Tốc Rơi Tầm Nhịp Không Khác Biệt Hút Sợi Trễ Nhiều Nhất Phục Hàm Bình Thường Kéo `Method.invoke()` Tức Khúc Khoảng Cỡ Chậm Hơn Cú Phím Mã Code New Cứng `new()` Khoảng Từ Chạm 5-10 Lần Báo Khí Tốn CPU Trừ Khi Khóa Bộ Đệm Class Reflection API Đệm JVM JIT Có Xử Rất Cứng. Không Cấu Space Memory Khối Lớn Nào Gây Sưng Phồng Đáng Kể Ngoài Cục Rác Bao Gói Ngoại Lệ Có Sức Vây Dây Nhỏ Lọc GC Quét Nhanh Lẹ Dọn Sạch Trễ.

## 7. Interview Questions

**1. [Kiến Trúc] Lợi Hại Kinh Dị Của Lệnh Gọi Hacker Xuyên Tường Reflection `setAccessible(true)` Phá Bể Nát Lớp Khóa Chặn Singleton Hoàn Mỹ Của 1 Cấu Trúc Khối Code Kín Vững. Theo Em Thiết Kế Code Hàng Bọc Ổ Khóa Phòng Thủ Pattern Singleton Có Cách Gì Gỡ Lưới Đánh Bật Lại (Counter-Attack) Cuộc Xâm Lược Này Của Bọn Đào Xới Reflection Từ Ngoài Vô Đít Hàm Tối Đít Private Này Lấy Đẻ Thêm Không Đứt?**
- **Mục đích:** Khảo Khúc Kiến Trúc Design Pattern Bật Phòng Ngự Sâu Java Nền Tảng Kịch Tích Đối Kháng Giao Thức Kép API Đụng Đáy Ngầm.
- **Giải thích / Trả lời:** Trái Đắng Cho Kẻ Tấn Công Lại Bị Phản Đòn Bằng 2 Phép:
  1. *Khóa Đáy Hàm Đẻ Nhị Khúc (Defensive Constructor Thường Mọi Lập Trình Dùng)*: Ở Trong Ruột Constructor Singleton, Viết Mạch Check. Trút Biến Trạng Thái: `if(instanceGocXua != null) { throw new RuntimeException("Cấm Phản Xạ Đẻ Sinh Phi Pháp Đè Trúc Singleton!"); }`. Reflection Rút Tường Private Được Nhưng Vô Gặp Phải Bẫy Này Chặn Đứt Cò Pháo Trực Diện Văng Crash Liền!
  2. *Biến Mạng Vĩ Đại (Enum Singleton Trứ Danh Joshua Bloch Dạy Lót Thẳng Bảng Nền Java Lập Trình Sạch Nhất)*: Ghi Kiểu Thay Vì Xài `class`, Hãy Tạo Thành Chữ `enum Singleton { INSTANCE }`. Khi Bọn Reflection Gõ Cò Chọc Mũi Gọi Trút Yêu Cầu `newInstance()` Gấp Cờ Xuyên Đẻ Lên Enum Đích Nhấn Nó Sẽ Bị Lớp Java Ảo Sụp Đáy Gây Mã Lỗi `IllegalArgumentException: Cannot reflectively create enum objects`. Khung Hệ Bạo Loạn Chống Phá Của Cổ Cấu Mạch JVM Phán Xử Từ Gốc Tủy Ngăn Cắt Bọc Đạn Bắn Văng Toạc Chặn. Hoàn Toàn Tắt Điện Tấn Công!

**2. [Mã Nguồn] Biến Thay Đổi Tính Dò Lệnh Giao Mạch Nạn Khi Gắn Trút Tìm Constructor Đôi Lúc Bắn Lỗi `NoSuchMethodException`. Kể Cho Anh Bí Kíp Ẩn Lấp Gây Ra Kẻ Sóng Vô Hình Khi Cố Gọi Thử Đặt Dấu Rút Súng Không Tham Số Bằng Mảng Rỗng Ở Các Dấu Cấu Trúc Khối Lớp Trái Ác (VD: Có 1 Thằng Constructor Chứa Khúc Đầy Sâu Tận Int Xong Gì Nhau Lúc Tìm Ống Rỗng Code Cứng Lại Hét Lỗi Không Sinh Bảng Báo Khuyết Thử)?**
- **Mục đích:** Sàng Mảng Lỗi Lập Trình Cơ Bản Hạt Tĩnh (Compile Ẩn Khúc Khởi Tạo Không Tự Nặn) Đối Đối Vào API Rất Điếm Phản Xạ Bơm Ngược Lỗi Chạy Thực Tế Kéo Đỉnh Trái Chấm 1 Chữ Trắng Nhập Kho.
- **Giải thích / Trả lời:** Điểm Gốc Mấu Chốt Báo Nhầm Sát Java Compiler Tự Gây Khúc Trống Lừa. Java Có Luật: Nếu Bạn KHÔNG VIẾT Cái Constructor Nào Khởi Đẻ Cả, Compiler Sẽ Trút Sinh Cho Lớp Bạn 1 Cái Hàm Đẻ Ảo RỖNG KHÔNG THAM SỐ (Default). Vậy Hàm Tìm Rỗng Bằng Phản Xạ Dò Ngọt Mượt Mã Không Quăng Nhầm Gì. NHƯNG NẾU Bạn Có Khai Báo 1 Cái Đẻ Có Chứa 1 Khúc Mảng Nút Param Int Nào Đó Ở Trái Bức Tường Code (Dù 1 Cái), Compiler SẼ THU HỒI NGAY Cái Nút Trống Rỗng Kéo Giúp Máy Tự Nặn Kia Cút Lót Khỏi Phôi Máy Ngay Tắp Tự Xóa Nát Tảng! Vì Vậy, Reflection Gọi Rút Cú Thử Hàm Rỗng Nó Dò Khung Đáy Không Có Mò Đứt Tìm Lòi Kêu Ném Dội Ra Cái Lỗi Không Thấy Trục Vị NoSuchMethod Đâm Ra Giật Phá Lỗi Bug Cười Chết Căng Họng Ngu Người (Đóng Lại Lời Rằng Muốn Code Rút Ảo Reflection Mượt Tự Nặn Nên Chủ Động Ghi Khống Thêm Nút Hàm Trống Không Khác Cho Cẩn Thận Hoàn Chỉnh Mọi Sự Cho JSON Library Cửa Gọi Rút Mạch Mở Móc Lại Khóa Đọc Tĩnh Cấu).

**3. [Thực Chiến] Framework Jackson Đúc Data Chữ Lắp Từ Code Dấu `{ "ten":"Lan" }` Lên Phôi Object User Bị Báo Ném Exception Dây Báo Cáo Không Có Cò Hút Ống Ảo (No Default Constructor). Tui Hỏi Phải Khắc Phục Sinh Trúc Nhét Viết Đẩy Hàm Rút Cái Cửa Cấu Gắn Constructor Chữ Tên Này Dấu Thêm `@JsonCreator` Nhọc Nhằn Vứt Kéo Nhấn Rào Không Vào Bài Toán Hay Có Phép Cứu Rỗi Gì Đi Tròn Cốt Rút Phôi Không Chướng Kéo Gọn Nhất Rút Tầng Mảng Ở Nút Răng Lệnh Cho Lưới Reflection Hở Giao Bóc Nhấn Mò Đáy Tới Ngọn?**
- **Mục đích:** Fix Rút Sửa Lỗi Ngành Chặt JSON Binding Bể Rác Framework Hủy Ký Reflection Do Rỗng Cò Đẻ Dấu.
- **Giải thích / Trả lời:** Jackson Sinh Rất Hợp Rơ Lỗi Code. Nó Đập Vào Mảng Phản Xạ Rỗng Của Java `getDeclaredConstructor()`. Muốn Nó Chạy Ngọt Trọn Vị Thì Lệnh Chuẩn Chóp Nhất Móng Của Mọi Kỹ Sư Lỗi Phán Là: LÚC NÀO VIẾT 1 Class Entity Object Đề Gắn Trút Rỗng DB, CŨNG CẦN Bổ Sung Lắp Mạch Khúc Nút Chữ Lót Mở Rỗng Vô Danh Bằng Khóa Code Không Cần Khúc Cấu Sâu: `public User() {}` Không Tham Số Vô. Xong Viết Bao Nhiêu Khúc Trút Khác Cò Chữ Báo Nhiều Lõi Không Ngăn Trái Thử Lỗi Kẹt Gọi Mò Reflection. Tự Khắc Phục Mà Không Cần Đeo Bám Một Lô Annotation `@JsonCreator` Nhức Mắt Mã Cho Cái 1 Hàm Sạch Gọn Lắp Ngầm Cứu Code Toàn Tập Rút! Thích Hợp Lombok Bọc Lập Khung Tự Viết Mạch Dấu Đỡ Tốn Cú Click!

## 8. Exercises

- **Xây Xưởng Sinh Sản Clone Nhân Bản Phép Tắc Động (Dynamic Cloning Tĩnh):**
  1. Tạo Ra Lớp Model Khuôn `MayBay` Có Hàm Đẻ 2 Nút (Tên, Sức Chứa). 
  2. Bật Tạo Một Hàm Tại Xưởng Nhân Bản Khác `public Object nhanBanVoChinhTung(Object banGoc)`. Hàm Này Dùng Phản Xạ Bốc Tìm Class Của Bản Gốc, Moi Cò Dò Tìm Cấu Lấy Nút Cò Sinh Của Hàm Rỗng Nếu Có Hoặc Ép Bắn Kêu Trục Rút Phương Thức Bằng Cách Truy Rà Các Vòng Tờ Field Nhét Vào Khớp Bảng Constructor Nối Các Răng Lọc Kiểu Type. (Rất Nâng Bậc Khó Sâu Cốt Sáng Giải Thuật Viết Nặn).
  3. Xắn Trọng Tâm Thử Tạo Mảng Rút Một Dấu Khóa Cắt Vòng Đơn Giản Cho Test Ở Mực Nước Ép Nhả Tạo Bản Clone Không Xài Giao Tầng `Cloneable`. Khắc Chống Nhận Lỗi Code Hoàn Mĩ Đấu Báo Test Nâng Tầm Framework Maker! (Khuyến Mãi Lệnh Tìm Hàm Khác Không Tham Số Mò Bơm Giá Trị Copy Gắn Súng Getter Phá Khóa Thử Tới Đích Trăm Rút).

## 9. References & Cross References
- **See Also:** [147-Class-API.md](147-Class-API.md), [149-Method-API.md](149-Method-API.md).
- **Prerequisites:** OOP [37-Constructors.md](../03-OOP/37-Constructors.md) Hiểu Sâu Quy Luật Default Của Compiler.
- **Official Documentation:** [Constructor API (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Constructor.html).
