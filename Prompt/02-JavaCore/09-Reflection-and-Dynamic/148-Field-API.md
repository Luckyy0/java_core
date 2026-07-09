```yaml
Difficulty: Medium
Prerequisites:
  - 146-Reflection
  - 147-Class-API
Estimated Reading Time: 30 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Thường xoay quanh câu hỏi chọc phá Private và Lấy Generic Type)
Production Importance: High (Nền tảng của các công cụ Sinh JSON, ORM Database Mapping)
Java Version:
  - Java 1.1
```

# 148 - Kẻ Trộm Cửa Sổ Mở (Field API) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu Lớp `Class` là Bức Tranh Tổng Thể (X-Quang), thì Lớp **`java.lang.reflect.Field`** chính là Cánh Tay Robot có thể Chọc Thẳng vào từng Tế Bào (Biến, Thuộc Tính) trên bức tranh đó.
Mỗi Object `Field` đại diện cho MỘT Biến (Member Variable) duy nhất của một Lớp. Nó cho bạn quyền năng Rà Soát (Tên biến là gì, Kiểu dữ liệu gì), và Sức Mạnh Hắc Ám: Rút trộm Dữ Liệu hoặc Ghi đè Dữ liệu bất chấp Quyền riêng tư (Private).
Kết thúc bài học, bạn sẽ rạch ròi được sự khác nhau chết người giữa `getFields()` và `getDeclaredFields()`, nắm vững chiêu bài `setAccessible`, và học được Cú Trick bóc tách Generic Type (Tham số Cấu trúc) - Điều mà Compile-time Java đã xóa sổ.

## 2. Tìm Rà Radar Biến (Getting Fields)

Từ đối tượng `Class`, bạn sẽ gọi Radar để quét ra các Biến. Có 2 Chế độ Quét Hoàn Toàn Khác Nhau:

**1. Chế Độ Quét Public Khắp Nhà Cha Con (`getFields`)**
- `clazz.getFields()`: Trả về Mảng tất cả các Biến **`public`** của Lớp đó, VÀ MỌI BIẾN `public` CỦA TẤT CẢ CÁC LỚP CHA TỔ TIÊN kế thừa. (Nó Không bao giờ nhìn thấy Private).
- `clazz.getField("tenBien")`: Lấy chính xác 1 biến `public` theo tên.

**2. Chế Độ Quét Tổng Lực Của Riêng Mình (`getDeclaredFields`) - Hắc Ám Thường Dùng Nhất**
- `clazz.getDeclaredFields()`: Trả về Mảng TẤT CẢ các Biến của Lớp Này (`public`, `private`, `protected`, Không Từ Một Ai). NHƯNG NÓ KHÔNG QUÉT LÊN LỚP CHA! Nó chỉ soi đúng Đứa Con hiện tại.
- `clazz.getDeclaredField("tenBien")`: Chỉ điểm thẳng đầu 1 Biến bất kỳ bằng tên.

```java
Class<?> clazz = User.class;
// Bắt Gọn Biến Private Khóa Kín:
Field passwordField = clazz.getDeclaredField("password"); 
```

## 3. Nội Soi Cấu Trúc Biến (Inspecting Field Metadata)

Một khi đã Kẹp Cổ được biến `Field`, Khảo Tra Nguồn Gốc Nó Bằng Code Mạch:

```java
Field f = clazz.getDeclaredField("age");

System.out.println("Tên Biến: " + f.getName()); // age

// Trả về Object Class của Kiểu Dữ Liệu:
Class<?> type = f.getType(); 
System.out.println("Kiểu của biến: " + type.getSimpleName()); // int

// Khảo Sát Tính Chất (Static, Final, Transient...)
int modifiers = f.getModifiers();
System.out.println("Có Dấu Cấm Đổi Final Không? " + Modifier.isFinal(modifiers));
```

## 4. Hành Vi Đoạt Chữ Sửa Mạng Đè (Reading & Writing Values)

Phần này là Kỹ thuật Mấu Chốt của Hibernate ORM (Chép dữ liệu SQL Trút vào Model Không Cần Setter).
Lưu ý Sinh Tử: Đối Tượng `Field` Nó Chỉ Là Tờ Giấy Đại Diện Của Cấu Trúc Xương (Nó Chẳng Chứa Data Của Ai Cả). Nên Lệnh Get/Set Bắt Buộc Bạn Phải Ném Cho Nó 1 Object Thực Thể Xác Nhận Cần Lấy Của Thằng Cụ Thể Nào!

```java
User thietMocLan = new User("Lan", 25);
Field ageField = User.class.getDeclaredField("age"); // Cây Kẹp Cổ

// 1. MỞ KHÓA PHÒNG RIÊNG (NẾU LÀ BIẾN PRIVATE)
ageField.setAccessible(true); // Bẻ Khóa Bất Bại OOP

// 2. LẤY TRỘM DỮ LIỆU (Đọc Rút Ra)
// Chọc Vào Bụng Bà "Lan", Bóc Khúc Tuổi Ra. 
Object value = ageField.get(thietMocLan); 
System.out.println("Tuổi Đang Bị Trộm: " + value); // 25

// 3. GHI ĐÈ TRỘN MẠNG DỮ LIỆU GIẢ (Ghi Vào)
// Bắt Ép Đổi Tuổi Bà Lan Lên Thành Khúc 18 Bất Chấp Hàm Set Khóa Chặn Trẻ Con.
ageField.set(thietMocLan, 18); 
System.out.println("Tuổi Thay Đổi Bị Hacker Sửa Khép: " + thietMocLan.getAge()); // Ra Bão Táp 18!
```

*(Lưu ý về Primitive: Nếu Đã Biết Rõ Biến Kiểu `int`, Hãy Dùng `ageField.setInt(obj, 18)` Thay Vì Set Object, Giúp HĐH Máy Tránh Được Quá Trình Bọc Ép Đóng Hộp Số Lên Box AutoBoxing Chậm Mạch Chướng Bụng RAM Tối Ưu Cực Định).*

## 5. Móc Lõi Dữ Liệu Bị Xóa Của Danh Nghĩa Generics

Compile-time (Lúc Gõ Chữ), Tính Năng Generics (Khuôn Đúc Danh Nghĩa) Của Java Rất Gắt.
Ví Dụ Biến Khai Báo Là: `List<String> danhsach;`.
Nhưng (Như Cấu Ở Phần 6 Generics Học Rồi), Khi Máy Ảo Chạy Trượt Tới Đích Runtime (Lúc Ứng Dụng Chạy), Cục `<String>` Sẽ Bị Tẩy Não Tẩy Xóa Xạch (Type Erasure), Dịch Xuống Đuôi Chỉ Còn Lại Đúng Cục Mảng Dài Đuôi `List` Thô Kệch!
Hỏi: Làm Sao Thư Viện Đọc File Jackson Biết Đây Là List Của Chữ `String` Chứ Không Phải List Của Hình Ảnh Để Ép Dữ Liệu Thành Text JSON Đúng?

**Cú Trick Tuyệt Sắc Nhờ API Reflection Lục Quá Khứ Ký Ức Biến Của Field:**

```java
// Khai Báo Ở Trong Lớp Data
// private List<String> userNames;

Field field = DataClass.class.getDeclaredField("userNames");
System.out.println("Kiểu Hiện Tại Bị Mờ: " + field.getType()); // Chỉ Trả Về Dáng Cuối Interface java.util.List

// MA THUẬT RÚT HỒ SƠ TYPE (Trích Xuất Chữ Xóa Mạch Erasure Trước Biên Dịch)
Type genericType = field.getGenericType();
if (genericType instanceof ParameterizedType) {
    ParameterizedType pType = (ParameterizedType) genericType;
    Type[] typeArgs = pType.getActualTypeArguments();
    System.out.println("Cục Kiểu Ruột Ở Trong Ruột List Lõi Bị Xóa Là Gì? " + typeArgs[0]); // java.lang.String
}
```
Nhờ API Gỡ Xác Đáy Ký Ức Khai Báo Biến Lưu `getGenericType()` Này Nhóm Lập Trình Framework Jackson JSON Hoàn Toàn Giải Ngược Chẻ Đôi Map Generics Rắc Rối Chống Type Erasure Ép Tự Sinh Trả. ĐỈNH CAO!

## 6. Time & Space Complexity
- Cấp Bậc Giải Thuật Gọi Súng Ép `field.set()` Vắt Quá Đắt Đỏ Tầng Code. Vì Đè Ép Phải Xuyên Trải Vượt Cửa Ải Xét Tuyệt (Security Manager Check) -> Đập Xác Nhận Mạch Ký Cầm Ép Kiểu -> Mới Kéo. Tốc Độ Dội Chậm Dài Khốn Khổ Hơn Cấu Tốc Đề Hàm Gán 20 Tới 50 Lần CPU. Giải Pháp Các Framework Xịn Hiện Đại Là Dùng Cờ Lập Dụng Phép Thuật Code Mã Byte Động Ép Thành Phương Thức Code Mới Mảng Thẳng, Tránh Phản Xạ Kép Kẹt Trực Chạy Liên Tục Vòng Khách Lặp. 

## 7. Interview Questions

**1. [Kiến Trúc] Spring Framework Cung Cấp Tính Năng Quét Kéo @Value Lên Đầu Biến Của Đối Tượng Mạng Lưới Nhận Data Dây Cáp (Properties). Và Spring Tự Tích Cài Đặt Trị (Set) Thẳng Nó, Kể Cả Các Biến Ký Hiệu Dáng Final Bất Bại Trọng. Bằng Cách Gì Reflection Có Khả Năng Thao Túng Xoay Thay Trút Được Tảng Dấu Final Ở Runtime Phá Vỡ Ổ Khóa Hoàn Chỉnh Của Cỗ Máy Của Tổ Mảng?**
- **Mục đích:** Sàng Lọc Sự Phá Lệ Biến Bất Ngờ Nhất Của Ngôn Ngữ Bật Nút Kín Phản Xạ Cầm Đầu Máy Phá Khóa Reflection Sóng Lõng.
- **Giải thích / Trả lời:** Trái Mạch Logic Nhất Của Dấu Khóa Cắt Máy Ảo! Dấu Ấn Cứng `final` Ngăn Hàm Gán Đè Chữ `X = ...` Khống Bằng Code Bàn Phím, VÀ Sẽ Cấm Thẳng Phản Xạ Khi Phản Xạ Đi Dò Bằng Vòng Sáng Get Đè Lên Dấu Final Đó! Nhưng Để Lắp Giá Trị Biến Injection Lần Chóp Cốt, Các Thư Viện Chạy Thẳng 1 Cửa Ngầm Gỡ Mảng. 
Đầu Tiên Gọi Hàm `field.setAccessible(true)` Giật Xóa Biến Khóa Mật (Private), TIẾP TỤC BƯỚC ĐÁNH LỚN: Nó Đi Tìm Biến Lọc Phá Field Đại Diện Thuộc Tính Tên "modifiers" ẨN Ở TRONG CHÍNH CLASS Của Java Reflection. Và Chỉnh Lại Cái Sổ Modifiers Đó Loại Bỏ Con Chữ `final` Đi!! Bằng Trò Đổi Sổ Hack Ngay Sổ Lõi Của Field Khung Máy Áo, Cửa Ngõ Đứt Còi Báo Động, Nó Mượt Mà Ghi Gán `.set()` Khúc Value Chìm Khớp Nhu Cầu Final Tiện Cho Xài Hoàn Toàn Tuyệt Sát Bảo Mật Khóa Nhóm Singleton Bị Sợ!

**2. [Mã Nguồn] Biến API Bị Cảnh Cáo Ổ Khóa Mất Dấu `getDeclaredField()` CHỈ TÌM Biến Khai Ở Lớp Chính Hiện Khúc Object (Lớp Con). Nó Không Kéo Tới Các Biến Private Khai Ở Đỉnh Lớp Cha Được Truy Kế Thừa Trút Xuống Hút Đọng Dưới Object Của Lớp Này! Vậy Làm Sao Tui Rút Hút Nó Vô Mạch Trọng Kéo Cho Quét Trọn Object 2 Đời Này Bây Giờ?**
- **Mục đích:** Khảo Khúc Vấn Đề Lỗi Kẹt Tầng Bọc Mắc Bẫy Do Kế Thừa Gây Chướng Chạy Cho Tool Dò API Mạng Đụng Cột Phân Đời Kéo Tuột.
- **Giải thích / Trả lời:** Điểm Chết Hụt Thường Ngày Gây Thất Thoát Dò ORM Ghi. Bạn Không Thể Gửi Mệnh Lệnh 1 Lần Trút Thâu Được Ở Lớp Dòng Dò Chuyên `getDeclaredField`. Lập Trình Phải Bật Gọi Phép Lấy Mỏ Vòng Lặp. Đầu Tiên Móc Rút Căn Đáy Mảng Class Của Chính Chút Chạm Nút `.getDeclaredFields()`. Sau Lệnh Trích Ra Mảnh Lưu List Xong. Lấy Mã Lệnh Yêu Cầu Ép Tụt Đẩy Lớp `clazz = clazz.getSuperclass()` Vòng Trục Lộn Ngược Khúc Cha Móc Xả Dọc Cho Đến Đỉnh Bức Dội Vách Vô Nghĩa Kiểu Đụng (`Object.class` Hoặc Trúng Lớp Null Giới Đỉnh Hết Khúc) Xong Trút Nhóm Lại Tạo Thành Bảng Dò Rà Soát Siêu Chuẩn Cấu Trúc Nguyên Bức.

**3. [Thực Chiến] Bạn Lệnh Truy Rút Một Biến Tĩnh Gọi Ký Danh Chung Có Dấu `static` Bằng Gỡ Súng Field. Kéo Bắn `.get(obj)`. Tui Hỏi Có Cần Nhất Quyết Phải Ném Thực Thể Cầm Xác Cục `obj` (Lúc Get/Set Dữ Liệu Mảng) Vô Khúc Truyền Tham Số Hay Không Khi Mà Cái Đống Kia Là Biến Của Tập Lớp Chung Rồi Gì Đâu Chứa Dính Thằng Nào Dài Dòng Mà Yêu Lọc Kênh Nhập Cái Đích Ngắn?**
- **Mục đích:** Độ Nhạy Cảm Ngành Giao Tiếp Tĩnh Ảo Cấu Cấp Đời Bật.
- **Giải thích / Trả lời:** Điểm Khác Biệt Rõ Chốt Bậc Kép Ở Cấu Trúc Khối `static`! Máy Tính Thiết Lập Biến Nằm Không Thuộc Trọn Dính Đỉnh Vô Khu Xác Thực Nào (`Instance`) Mà Mảnh Gắn Vô Đầu Class! Do Thế, Trọng Tuyến Code Rẽ Nhánh Bạn Sẽ Truyền Ném Kéo Giá Trị Khống `null` Vô Vị Trí Đó Vừa Đẹp (VD: `field.get(null)` Móc Tuốt Khúc Hoàn Hảo Nhả Mạng Data Tĩnh Ra Nền Không Sợ Rớt Văng Sai Xác Đối Tượng Lệnh Lỗi Gì)! Lệnh Bỏ Xác Nhận Mạch Vô Khớp Thích Hợp. Rất Sạch Báo Test.

## 8. Exercises

- **Máy Bơm Dữ Liệu Tự Động (Auto-Injector Fake Spring):**
  1. Tạo Ra Text Dưới Đầu 1 Lớp Model Bất Kì `class SinhVien { private String hoTen; private int diemSo; }` KHÔNG CÓ HÀM GET SET NÀO CẢ. 
  2. Bật Tạo Một Hàm Khác Chứa Trí Tuệ Khung Framework Bơm Đổ Bằng Reflection Xây Có Tên LÀ Hàm: `public static void napData(Object obj, Map<String, Object> dataBaseMap)`
  3. Xắn Mã Code Trong Khung: Lấy Lớp `obj.getClass()`, Quét Duyệt Từng Field Trong Đám `getDeclaredFields()`. Gỡ Khóa `setAccessible(true)` Xong Ép Hàm Set Data Từ Mã Chữ Trọng Tâm Nạp Kéo Vô Nếu Tên Nó Trùng Key Map Bỏ Vô Khớp Giá Trị Kéo (Giả Thiết Không Lỗi Chữ Cứng Nhấn Box Tùy Loại) Đập Đè Set Sát Dấu!
  4. Test Dòng Kêu Gọi Đóng Nhập Sinh Ra Đẹp Lõi Đổ Dữ Liệu Ra Biến In Băng Rộng Console Chạy Code Siêu Cứng Kép!

## 9. References & Cross References
- **See Also:** [147-Class-API.md](147-Class-API.md), [149-Method-API.md](149-Method-API.md).
- **Prerequisites:** [100-Recursive-Type-Bounds.md](../06-Generics/100-Recursive-Type-Bounds.md) Xem Hiểu Lại Type Erasure Đỉnh Xóa Ở Quá Khứ Bài Field Generics Trị Căn Này.
- **Official Documentation:** [Field API (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Field.html).
