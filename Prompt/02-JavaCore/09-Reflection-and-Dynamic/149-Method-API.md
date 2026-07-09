```yaml
Difficulty: Medium
Prerequisites:
  - 146-Reflection
  - 148-Field-API
Estimated Reading Time: 30 min
Estimated Practice Time: 25 min
Interview Frequency: High (Cực kỳ hay hỏi về Lỗi InvocationTargetException)
Production Importance: High (Trái tim của Spring AOP, Controller Mapping và Testing)
Java Version:
  - Java 1.1
```

# 149 - Sợi Dây Giật Rối Bóp Cò (Method API) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu `Field` dùng để Bơm/Lấy Dữ Liệu, thì **`java.lang.reflect.Method`** chính là Vũ Khí bóp cò khởi chạy các Hành Vi (Hàm) của đối tượng trong bóng tối.
Spring Boot làm sao biết được Khi một luồng Request Web chui vào URL `/home`, nó phải chạy chính xác Hàm `showHomePage()` trong `HomeController` của bạn? Chính `Method.invoke()` đã làm chuyện đó!
Kết thúc bài học, bạn sẽ biết cách Truy Lùng chính xác 1 hàm dựa vào Danh sách Tham số (Overloading), bẻ khóa gọi hàm Private, và cực kỳ quan trọng: Khui lớp Vỏ bọc Ngoại lệ (Exception) chết người của Phản xạ mang tên `InvocationTargetException`.

## 2. Truy Lùng Điểm Chỉ Hàm (Getting Methods)

Giống hệt Lớp `Field`, Ta có 2 Chế Độ Lục Lọi Hàm:
1. `getMethods()`: Quét toàn bộ hàm **`public`** (Cả của Lớp Cha, bao gồm cả mớ hàm của `Object` như `wait()`, `notify()`).
2. `getDeclaredMethods()`: Bắt trọn toàn bộ hàm (Private, Protected) CHỈ CỦA LỚP HIỆN TẠI (Không vươn lên Lớp Cha).

**Bẫy Overloading (Nạp chồng Hàm):**
Một Lớp có thể có nhiều hàm Cùng Tên (Khác Tham Số). Nếu bạn Dùng Cú Kẹp `getDeclaredMethod("tenHam")` khơi khơi, Máy ảo Sẽ Đập Lỗi Gãy Vì Không Biết Chọn Hàm Nào!
BẠN BẮT BUỘC Phải Báo Cáo CHUẨN XÁC Số Lượng Và Kiểu Parameter Kèm Theo Dấu Mắt Hàm:

```java
Class<?> clazz = Calculator.class;

// 1. Tìm Hàm tính Tổng KHÔNG Có Tham Số:
Method m1 = clazz.getDeclaredMethod("tinhTong"); 

// 2. Tìm Hàm tính Tổng CÓ 2 Tham Số Kiểu int: (Chú Ý Gõ int.class)
Method m2 = clazz.getDeclaredMethod("tinhTong", int.class, int.class);

// 3. Tìm Hàm tính Tổng CÓ 1 Tham Số Kiểu Chuỗi:
Method m3 = clazz.getDeclaredMethod("tinhTong", String.class);
```

## 3. Nội Soi Hàm Tận Rễ (Inspecting Method Metadata)

Cầm Object `Method` trên tay, bạn có thể Đọc Trọn Bộ Bản Vẽ Lõi:

```java
Method m = clazz.getDeclaredMethod("xuLyString", String.class);

System.out.println("Tên Hàm: " + m.getName());
System.out.println("Kiểu Trả Về (Return Type): " + m.getReturnType().getSimpleName());

// Khảo Khúc Mạng Mảng Lập Mảng Tham Số Truyền Vào (Parameter Types)
Class<?>[] pTypes = m.getParameterTypes();
System.out.println("Số lượng Tham số: " + pTypes.length);

// Bóc Tách Xem Có Quăng Ngoại Lệ Check Không? (Throws Exception)
Class<?>[] eTypes = m.getExceptionTypes();
```

## 4. Hành Vi Bóp Cò Bắn Bỏ Kẻ Định Mệnh (Invoke)

Bây giờ là Phép Ma Thuật Sống Khởi Kéo Dây. Dùng Hàm **`invoke()`**.
*Lưu ý Ghi Tâm: Giống Như Súng Field, Method Cũng Là Tờ Giấy Sơ Đồ Cấu Trúc Khung Khống (Không Thuộc Về Cụ Thể Xác Nào). Nên Lệnh `invoke` Bạn Yêu Cầu Trực Diện Cần Nhét Cái Thân Xác Cụ Thể Vô Lỗ Cò Để Bắn Chạy Khúc Đạn Xác!*

```java
// Lớp Mục Tiêu Khách:
public class XaThu {
    private String banTia(String mucTieu) {
        return "Đã Diệt Xong Chết Lặng: " + mucTieu;
    }
}
```

```java
// CODE REFLECTION THAO TÚNG:
XaThu anhXaThu = new XaThu();
Method method = XaThu.class.getDeclaredMethod("banTia", String.class);

// 1. GỠ KHÓA PRIVATE CHỐNG THẤM NƯỚC (QUAN TRỌNG)
method.setAccessible(true); 

// 2. BÓP CÒ BẮN! 
// Tham số 1: Kẻ Chịu Thực Thi Bóp (anhXaThu).
// Tham số 2...N: Bọc Đạn Nhồi Cần Đưa Cho Hàm Hoạt Động (Danh sách biến).
Object result = method.invoke(anhXaThu, "Ác Nhân Joker");

// Lõi Trả Về Của Method Là Object Cứng Gốc Cội Chữ Nên Phải Ép Kiểu Phân
System.out.println((String) result); 
// Báo Dấu Hiện In: Đã Diệt Xong Chết Lặng: Ác Nhân Joker
```

*(Nếu Lớp Kia Là Dấu Trọng Lượng Method Static Tĩnh: Bạn Khỏi Nhồi Xác Thằng Nào Cả Trút Cấu Lệnh Thẳng Dấu `invoke(null, args)` Bắn Rớt Bất Chấp)*.

## 5. Cú Gãy Kép Tê Liệt (InvocationTargetException)

**Đây Là Cái Bẫy Khốn Nạn Kinh Điển Nhất Của API Phương Thức.**
Giả Sử Hàm Bị Bắn Lệnh Chạy Của Địch Gây Lỗi Cháy Cục Cột Chia Cho Không Ngược `(10/0)`. Nó Quăng `ArithmeticException`. 
TRONG MÔI TRƯỜNG THỰC TẾ, Nếu Bạn Gọi Khúc Code Java Bình Thường, Lỗi Quăng Mạch Sẽ Đập Lên Bề Màn Hình Y Hệt Lỗi Cũ.

Nhưng Khúc Đây, BẠN CHẠY CODE TRÊN CÔNG CỤ XUYÊN ẢO (Reflection). Hàm Văng Lỗi Không Chạm Trực Diện Lên Tầng, Nó Văng Đập Vô Cửa Sổ Của Cái Khung `invoke()`. 
Khung `invoke()` Không Dám Dịch Văng Nó Ra Trực Lõi Thẳng Cốt. Khung Invoke Chặn Hốt Bọc Cái Gói Rác Lỗi Đang Kéo Đó Trộn Bọc Trong Một Cái Bao Vỏ Mới Lớp Trùm Ra Gói Tên Kêu: **`InvocationTargetException`**.
Lập Trình Viên Đón Kém Nhìn Văng Cái Bao Này Không Hiểu Sợi Dây Trong Rác Của Nó Là Lỗi Sâu Khúc Gì!

```java
try {
    method.invoke(obj, args);
} catch (InvocationTargetException e) {
    // KỸ NĂNG BÓC VỎ BÁNH MÌ TÌM CỤC THỊT ĐỘC (CỰC KỲ QUAN TRỌNG)
    Throwable realException = e.getCause(); 
    // realException CHÍNH LÀ ArithmeticException (Lỗi Khúc Căn Đáy Xảy Bể)!
    System.out.println("Lỗi Thật Sự Là: " + realException.getMessage());
}
```

## 6. Time & Space Complexity
- Cấp Bậc Giải Thuật Của Vòng Xoay Hàm Trực Phóng `.invoke()` Tốn Chi Phí Tầm Gấp Cao Kẹt Chặt Khoảng Từ Rõ Chênh 5 -> 10 Lần CPU Thừa Xử Lý Hơn Code Cứng Thường (Gọi Hàm Phải Xé Mạch Chẻ Quyền Truy Hút Và Ép Unboxing Đóng Object Boxing Cho Biến Int/Double Phồng Kéo Ép Lên Bộ Đệm VarArgs). Space Bỏ Ảo Đáy Array Mới Liên Tục Gây Chướng Chạy Khung Ép Dọn GC Thừa Nhặt. 

## 7. Interview Questions

**1. [Kiến Trúc] Spring MVC DispatcherServlet Dùng Cái API Java Gì Làm Trái Tim Lõi Để Châm Kéo Kíp Đẩy Bắn Gọi Dành Vào Phép Các Controller Mà Developer Khai Báo (VD Khai `@GetMapping`) Khi Xử URL Có Chuỗi "/api/login" Gõ Từ Browser Bơm Xuyên Đất Vào Java?**
- **Mục đích:** Sàng Lọc Kỹ Sư Web Dễ Ngủ Cứng Bề Nổi Hay Cấu Trúc Khối Vận Hành Cốt HTTP Ngầm Spring.
- **Giải thích / Trả lời:** Trái Mạch Nhịp Máu Chính Đó Là Điểm Phương Thức Nổi `.invoke()` Của Reflection (Kẹp Gọi Thêm Rễ MethodHandle Gần Đây Bổ Giúp Tốc). Khi App Boot Trút Kéo Máy Lên, Spring Quét Nhổ Các Hàm Gắn Dấu `@GetMapping`, Tạo 1 Bảng Ánh Xạ Đường Map Lớn `Map<String, Method>`. Chuỗi "/api/login" Là Cái Chìa Khóa (Key). Khi Request Đập Kênh Mạng Bơm Vào, Nút Sóng Trượt Vô Chìa Nhóm Rút Ra Dây Cái Trục Cục Cổ Lõi Trọng Dấu `Method` Controller Tương Ứng Đứng Chờ Xong Nén Gọi Hốt Trút: `handlerMethod.invoke(controllerInstance, BọcKhúcDữLiệuTrútHútRequest)`. Đây LÀ Phép Phủ Trùm Tất Cả Sự Ảo Ma Bật Gọi Mà Spring Khống Chế! 

**2. [Mã Nguồn] Biến Thay Đổi Tính Tìm Dò Khống Gọi `getDeclaredMethod(name, Class<?>... parameterTypes)`. Bảng Thông Báo Khai Báo Dấu Ba Chấm `...` Đó Có Sức Ép Dữ Dội Chỗ Khúc Ép Loại Int. Tôi Cần Báo Ép Tìm Kiểu Chữ Dòng Số Primitive Integer. Tôi Phải Viết Dấu Bọc Class Tham Số Thế Nào Cho Bắt Khớp Không Nhầm Văng Dấu Kẹt Rỗng Phương Thức Not Found Hư Vô Khúc Truyền Nằm Lỗi Mất Dấu Mã Báo Lệch Kép Đôi Int Vs Integer Dây Trượt?**
- **Mục đích:** Vượt Mắc Lỗi Lặt Vặt Bug Kén Kỹ Thuật Typing.
- **Giải thích / Trả lời:** Khúc Chết Hụt Thường Ngày Gây Thất Thoát Dò Kiểu Lầm Chết Method! Java Phản Xạ Cực Kỳ Cứng Nhắc Phân Ranh Giao Giới Khác Biệt Một Khúc Nhau. 
Nếu Hàm Khai Là Tĩnh Kiểu Cơ Bản Đáy Nhỏ Rút: `public void set(int x)`. Lúc Đi Tìm Hàm BẠN BẮT BUỘC PHẢI GỌI `getDeclaredMethod("set", int.class)`. Đừng Bọc Dại Dột Khớp Nhầm `Integer.class`. Gõ Trật Cái Là Trả Ngược Liền Cú Exception Chết Mù Tịt Lỗi Báo Kêu Kiếm Hoài Đéo Thấy Khúc Method Nào Tên Này Mặc Dù Có Mắt Cả 1 Hàm To Bự Đang Đứng Trọng Đấy! Ký Kẹp Chắc Bảng Primitive Mảng Trống Không Dính Cùng Gói Object Nắm Dữ Đảo Wrap Nhau.

**3. [Thực Chiến] Tôi Khởi Nhập 1 Trục Tìm Tên Hàm Trả Chạy Ngay `.invoke(obj)` Đối Với Hàm Viết Cấu Có Trọng `void`. Vậy Thì Súng Bắn Reflection Trả Về Câu Trả Lời Gốc Object Giá Trị Nằm Có Ký Sinh Cục Khối Chấp Trống Là Gì Khi Lệnh Quăng Vào Cục Ép Biến Trượt Xong Hả Sếp?**
- **Mục đích:** Độ Nhạy Cảm Ngành Giao Tiếp Ảo Cấu Cấp Đời Bật Mảng Trả Rỗng Đít Vô Địch Tịch Báo.
- **Giải thích / Trả lời:** Cú Lừa Giữa Logic Rỗng Đáy Và Trống Tĩnh Phá Cấu Khúc Đảo Kéo Dòng Kép Ký Hóa. Trái Ngược Khối Chữ Lệnh, Bậc Kết Quả Của API Súng Bắn Khi Hàm `void` Chạy Không Hút Lấy Giá Trị Khúc Về Nào Là Lập Tức Bọt Cờ Trả Lật Dòng Nhả Bơm Xác Vứt Quăng Giá Trị Null Trơ Trọi Ra Chạm Mặt: Object Khóa Rút = `null` Không Kéo Hơn Thiếu. (Không Phải Văng Dòng Lỗi Sụp Kênh Void Exception Đâu Nhé). Lệnh Trút Lặng Đáy Tròn.

## 8. Exercises

- **Máy Gọi Lệnh Giấu Mặt Bí Mật (Bypass Method Sát Nhập):**
  1. Tạo Ra Mã Mẫu Hàm Ẩn: Lớp `Banking` Có Dấu Khai Hàm Khóa Cấm Sát Chặn Kín Chữ `private void hackTien(String tenNhieuTien, double soLuong)`. (Không Cần Hàm In Chữ Ra Phía Trong Console Test Nhẹ Nhàng Báo Khúc Hack).
  2. Bật Viết Tạo Khối `Method`, Ép Dựng Lệnh Gọi Đánh Tên Gắn Gọi Súng Lên Gọi Trúng Lên Đầu Nó Vòng Truyền Xâu Tham Số Mảng Dòng: `String.class` và Căn Cân Primitive Lệch Lõi Nhỏ `double.class` Lắp Sát Kiểu Cấu!
  3. Mở Cờ Unlock `setAccessible`, Quăng Đối Tượng Object Target Và Kẹp Tên Rót Số Tiền Bóp Cò Bằng `invoke`. In Màn Test Rực Báo Hốt Lõi Tên Hacker Hiện Ẩn!
  4. Lệnh Cuối Kéo Phá Hack Bọc Sai Giá Trị Quăng Test Để Sụp Ngắt Trải Nghiệm Mùi Thối Exception Kép Của Khẩu Đạn Bọc Của Bài Viết Học Lệch! (Nằm Ở Bao Lưới Cốt Đáy Lòi Vỏ Trượt Mạch InvocationTarget).

## 9. References & Cross References
- **See Also:** [147-Class-API.md](147-Class-API.md), [148-Field-API.md](148-Field-API.md).
- **Prerequisites:** [09-ClassLoader.md](../01-Java-Foundation/09-ClassLoader.md).
- **Official Documentation:** [Method API (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html).
