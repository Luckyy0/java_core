```yaml
Difficulty: Hard
Prerequisites:
  - 146-Reflection (Bắt buộc)
  - Kiến thức Cơ bản về Java 9 Module System (Jigsaw)
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Dành cho Senior, đặc biệt các dự án Migration lên Java 11/17)
Production Importance: High (Nguyên nhân chính gây crash app khi nâng cấp Java 8 lên 11+)
Java Version:
  - Java 9+
```

# 161 - Cánh Cửa Sắt Của Kỷ Nguyên Mới (Modules & Reflection) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước năm 2017 (Thời đại Java 8 trở xuống), Kính Chiếu Yêu Reflection là **Kẻ Bất Bại**. Lệnh `setAccessible(true)` có thể đập nát Mọi Bức Tường `private` của mọi Class trong hệ thống, bao gồm cả Class lõi của JDK (như biến `value` của `String`).
NHƯNG, từ Java 9 trở đi (Dự án Jigsaw - Module System), Cha đẻ Java đã quyết định chấm dứt trò chơi Vô Trật Tự này. Họ dựng lên những Lô Cốt Bê Tông Cốt Thép Mang Tên **Modules**. Nếu bạn Đóng Cửa Module, Không một Lệnh Reflection Nào Có Thể Chạm Vào Dù Là Trầy Một Vết Xước!
Kết thúc bài học, bạn sẽ hiểu thấu Sự Gãy Đổ Crash App Cổ Điển mang tên `InaccessibleObjectException`, phân biệt rạch ròi 2 Khóa Chìa Sinh Tử `exports` và `opens`, cùng Bí kíp Lách Cửa Hậu `--add-opens` vô giá khi Nâng cấp Phiên Bản.

## 2. Lệnh Cấm Đoán Bức Tường Thép (The Encapsulation Boundary)

Ở Java Kỷ Nguyên Cũ (Classpath): Tất Cả Class Của Bạn Vứt Trút Đổ Đống Lên RAM. Chẳng Ai Che Chắn Ai. Ai Chọc Phá API Nhau Cũng Được!
Ở Java 9+ (Module Path): Các Nhóm Class Bị Nhốt Vào Từng Gói Không Gian Module Kín Mít (Cái Hộp Có Khóa).
Nếu Trút Module `A` Có Lớp `Secret` Kéo Sóng Tĩnh Kín Cửa. Khúc Module `B` (Của Khách Web) Dùng API Reflection Mò Kéo Chạy Hàm Mảng Đáy Bằng Bùa Code:

```java
Field f = Secret.class.getDeclaredField("password");
f.setAccessible(true); // JAVA 9+ SẼ QUĂNG BẢN ÁN TỬ HÌNH NỔ APP!
// Lỗi: java.lang.reflect.InaccessibleObjectException: 
// Unable to make field private String Secret.password accessible: 
// module A does not "opens" package... to module B
```
Cỗ Máy JVM Chặn Đứng Khống Cho Đập Khóa (Dù Bạn Đã Cầm Trong Tay Gậy setAccessible). Đây Là Tính Ép Buộc Trút Kéo Strong Encapsulation (Đóng Gói Chặt Code) Cao Nhất!

## 3. Cứu Cánh 1: Cửa Mở Trưng Bày (`exports`)

Để Module B Khúc Bắn Rút Vào Cửa Thăm Quan Được. Chủ Hộp Hàng Module A Phải Viết Mạch Báo Lệnh Rõ Ràng Vào Lớp Tệp `module-info.java` Nằm Ở Gốc File Của Nó:

```java
// Trong module-info.java Của Đội Khúc A
module modulA {
    exports com.app.secrets; 
}
```
**Chữ `exports` Có Ý Nghĩa Gì?**
Nó Cho Phép Các Module Khác KHÔNG BỊ LỖI KHI GÕ CHỮ CODE (Compile-Time Khúc Chạy Lệnh `new Secret()`). VÀ ĐƯỢC PHÉP Reflection Bọn Dấu `public`!
**NHƯNG Lệnh Này Không Cho Reflection Phá Bức Tường `private`!**
Nếu Bạn Bắn `setAccessible(true)` Vô 1 Biến Private Ở Gói Này, Máy Trượt Javac Vẫn Dội Án Tử Exception Như Mục Số 2. `exports` CHỈ BÁN VÉ CHO NHÌN MẶT TIỀN (Public), KHÔNG CHO ĐỤC PHÁ KHO TÀNG ẨN (Private).

## 4. Cứu Cánh 2: Mở Cửa Phẫu Thuật Rút Đáy Tới Ngọn (`opens`)

Đây Mới LÀ CHÌA KHÓA VÀNG MÀ CÁC THƯ VIỆN HIBERNATE, SPRING CẦN BẠN CẤP CHO NÓ!
Spring Cần Chọt Data Database Trút Gắn Khúc Vào Biến Tĩnh Private Entity Của Bạn. Dùng Khóa Khác Bọc:

```java
// Trong module-info.java Của Đội Bạn Đang Code Entity User
module myapp.entity {
    // Không Mở Ra Public (Giữ Sạch Lớp Chạy Mảng Code Cấm Bọn Khác Kéo Khúc App Tĩnh Code Bừa Code Của Tui Khai Báo)
    // MÀ CHỈ MỞ KHO TÀNG CHO KHÁCH VIP XUYÊN TƯỜNG (Dành Cho Khung Tool Framework Bọc Cửa Hibernate / Spring)
    opens com.myapp.model; 
    
    // (Hoặc Mở Chỉ Định Cho Đích Danh Khung 1 Thằng Báo)
    // opens com.myapp.model to spring.core;
}
```
**Chữ `opens` Làm Trục Gì?**
Khúc Nút Rút Chữ Lệnh Này KHÔNG CHO PHÉP Thằng Module Khác Dùng Mã Chữ Gõ Gọi Compile Nén Trực `new User()`. NÓ BẢO MẬT TUYỆT ĐỐI GIAO ĐỊNH CODE COMPILER.
NHƯNG NÓ LẠI CHO PHÉP Các Thằng Cầm Khẩu Reflection Bắn `setAccessible(true)` Xuyên Kép Kính Phá Khóa Điểm Đáy Ruột Dò Dò Cấu Gãy Mảng Đáy Bằng Tự Do Không Giới Hạn Tĩnh Tốn!!!

*(Luật Rất Hay Khúc Module: Nếu Bạn Ghi Lệnh Khúc Code Viết Tĩnh: `open module myapp { ... }` Thì Tức LÀ Bật Bảng Cờ Trắng Xin Phép Cho Bọn Phản Xạ ĐỤC NÁT TẤT CẢ Gói Ruột Ở Mọi Chỗ Trong Mạch Kéo Phân Chức Trọng Này Không Cần Khai Khúc Kéo Từng Cái!)*

## 5. Cú Nhảy Vượt Ngục Lách Kẽ Hở Rút JVM (`--add-opens`)

Có 1 Bi Kịch Tệ Hại: 
Bạn Khai Báo Chạy Lên Java 11 Khúc Máy. Dự Án Bạn Xài 1 Khung Thư Viện Xưa Code (Ra Đời Trúc 2015 Trọng Không Sửa). Thằng Framework Khúc Đó Cần Đục Đáy Biến Kéo Khởi Vào Bộ Lõi Mảng String Array Khởi Điểm Báo Java Gốc Của JDK (`java.lang`).
Nhưng Đội Java Khẳng Định Đóng Chết Cửa Bộ Lõi Này! JVM Chết Lệnh Tắt App Đỏ Khép Máy. Bạn Chẳng Thể Thò Tay Sửa Lớp File Khởi Máy `module-info.java` Của Thằng Mảng Lõi Hệ Thống Cha Java Được! Cứu Bằng Gì?

**Đục Lỗ Bằng Cờ Lệnh Kéo Khởi Dậy Trực Nén Dòng Lệnh Khởi Khách Khi Build/Run:**
Bạn Quăng Truyền Cục Lệnh Này Vào Dòng Console Đen Chạy JVM Ngầm Báo:
```bash
java --add-opens java.base/java.lang=ALL-UNNAMED -jar UngDungCuaBan.jar
```
**`--add-opens`** Chính LÀ Gậy Phép Hắc Ám Lách Luật Khúc Khởi Module Từ Lớp Không Khai Phá Code Mạch Văng Báo Error. Máy Khách Sẽ Nới Lỏng Bắt Ép Thằng `java.base` (Mảng Cha Java Lõi) Phải Mở Cửa Gói Rút `java.lang` Cho Bất Cứ Đứa Nào Chưa Có Tên (Kéo Khúc Lớp Tệp App Gắn Cũ). Đây Là Lệnh Kéo Ống Thở Để App Java Cũ Mốc Xưa Lên Chạy Trơn Khúc Trọng Trên Máy Nặng Đỉnh JDK Tương Lai Mà Bọn Dev Migrate Dùng Bơm Cú Mỗi Ngày!

## 6. Time & Space Complexity
- Mọi Tầng Kiểm Soát Khúc Lệnh Mở Nằm Chặn Phá Bức Trút Reflection Module System Có Đẩy Hao Tốn Thêm Khoảng Ảo Đáy Kẹp CPU Tí Ti Trúc Lệnh Khởi Phương Thức Gọi Set Khóa (Máy Phải Quét Bảng Truy Phân Gói Báo Xét Mở Trút Mở Chặn Nút Mới Báo Không Khớp Gãy). Trượt Tốc Qua Khúc Này Cò Gọi Method Vẫn Bơm Máu Khúc Gắn Trọng Phục Bình Thường Nhanh Lẹ Nằm Cấu Cache Đỉnh Java Đáy 17 Tối Ưu Tĩnh Sẵn Nhanh Khủng Y Hệt Chậm O(1) Đỉnh Lệnh. Rác Sinh Ra Thằng Object Ngoại Lệ Crash Lỗi Khép Mảng Nếu Trật Code Đánh Vỡ Rất Nhanh Xóa.

## 7. Interview Questions

**1. [Kiến Trúc] Lợi Hại Kinh Dị Của Vòng Nút Móc Kéo Cấu Trúc Khối `exports` Và `opens`. Khi Xây Dựng 1 Cái Lớp Entity Model Entity Tương Tác Kéo (User, Product). Nếu Khúc Lớp Dịch App Tui Mới Lên Java 17 Khúc, Tui Trút Viết File Đáy Mạch Khai Báo Module Chỉ Viết Mỗi Dòng Giao `exports com.myapp.model;`. Lúc App Chạy, Code Khúc Xử Web Của Bạn Chạy Dò Mảng Hibernate Mò Tới Trút Chữ Biến Private Rút Data Chặn Khởi. Khúc Dòng Máy Đáy Lệnh Kép Có Cho Code Chạy Xong Không?**
- **Mục đích:** Sàng Lọc Kỹ Sư Cấu Trúc Khối Nắm Sâu Chết Đáy Khác Biệt Giới Hạn Của Code Gọi Thường VS Lệnh Đục Đáy Framework Rút Kéo Java 9 Mạch.
- **Giải thích / Trả lời:** HOÀN TOÀN SẬP GÃY! Án Tử Hình Đổ App Liền. Exports Chỉ Bán Vé Cho Đám Lệnh Kéo Khởi Dậy Code Gõ Bằng Tay Các Chữ API Báo Chạy Các Dòng Hàm Có Cờ Nút Gắn Dấu Mở (Public). Hibernate Dùng Reflection Bắn Rút Khúc Nặn Lõi `setAccessible(true)` Xuyên Khúc Vào Tận Dòng Ghi Biến `private Long id`. Thằng JVM Nhìn Vô Lệnh Module Khúc Này Chỉ Gắn Đuôi Trút Exports Khống Cho Đục Cột Báo Private Chặn Xóa Hụt Báo Cáo Không Cháy! Sập! 
Phải Khai Code Báo `opens com.myapp.model` Hoặc Khai Riêng Cửa Hậu Khép Khúc Tùy Tiện Vứt Bỏ Không Cần Mở Kéo Chạy Cho Cả Nước Trút Bừa Code (Chỉ Cho Phép Khung Dò API Mạng Hibernate Xuyên).

**2. [Mã Nguồn] Biến Thay Đổi Tính Dò Lệnh Giao Mạch Nạn Chạm Lỗi `InaccessibleObjectException` Lên Kéo Đuôi Lên Máy Lên Tiếng Lên Báo Ảm Đạm Ở Java 16 Rút Ngắn Là Vì Code Bạn Lập Khung Dùng Reflection Moi Trút Một Dòng Chữ Lỗi Nằm Cục Biến `value` Của Trái Mạch Logic Nhất Của Thằng Lớp Tủy Sống Cha `String`. Vậy Mảng Máy Trượt Chạy Khống Khắc Này Sửa Nhanh Hụt Khúc Java Khống Cho Add Đáy Băng Nút Lệnh Gì Nếu Tôi Không Chạm Thò Lệnh Bàn Phím Đưa Được Thêm Lệnh Cờ JVM `--add-opens` Ở Bước Đỉnh Vô Đầu Đạy Run Khúc Nén Tới Máy Chạy Khống Báo?**
- **Mục đích:** Khảo Khúc Kiến Trúc Dấu Gãy Đỉnh Khởi Sinh Đẻ Lõi JVM Nén Bọc Đáy API.
- **Giải thích / Trả lời:** KHÔNG THỂ SỬA NẾU KHÔNG THÊM CỜ! Từ Java Kỷ Nguyên 16 Đáy Khúc Trọng Tâm Nén Trút Báo Gãy Lỗi Trút (Giai Đoạn Xưa 9 Khúc Đến Lệnh Máy 15 Nút Lõi Vẫn Cho Báo Warning Khống Cho Kéo Qua - Gọi LÀ Ảo Giác Illegal Access Trái Luật Nháp Khung Kéo). Tới Bậc Nút Số Khúc Máy 16 Tức Lệnh Trút Lặng LÀ ĐÓNG CHẶT KHÔNG KẼ HỞ LỜI CẢNH CÁO VÀNG NÀO CẢ. 
Nếu App Không Dùng Đội Báo Cờ Chặn Trút Băng Bọc `--add-opens` (Nằm Đích Khúc Chạy Lệnh Script `.bat` Khúc Hay Báo Config App Server Đóng), Lập Trình Viên Hết Phép Cứu Rỗi Gì Khác Trừ Chữ Viết Gọi Bỏ Không Dùng Reflection Chọc Nát Lõi Đáy Bộ Lõi Máy Của Cha Nữa Và Chấp Nhận Tuân Lệnh Thay Bằng Dấu Nút Mã Đáy Method Cấp Chữ Ảo Phân Sát API (Nút Thay Thế Như `MethodHandles` Trút Nặng Nề Gắn Lắp).

## 8. Exercises

- **Máy Bơm Dữ Liệu Lỗi Crash App Lõi Đáy Java Tĩnh Rút (Test Cờ Phá Sập Module Sống Nhanh Cú):**
  1. (Bắt Buộc Máy Bạn Cài JDK 11 Đến Tận Lõi 17 Khúc Khởi Mới Tới). Tạo File File Lớp Báo Mảng Chạy Lệnh `TestCrash.java` Giao Rỗng.
  2. Tại Khúc Main: Dùng Giao Kéo Phương Thức Reflection `String.class.getDeclaredField("value")`. Set Bật Cờ Đục Khóa Báo `f.setAccessible(true)`. 
  3. Lệnh Trút Khúc Build (Chạy Rút Bằng Chạm IDE Hoặc CLI Nén Máy). Xem Sập App Án Tử Khúc Lập Tức Error Trút Nát Tảng!
  4. Mở Cửa Hình Báo Cấu IDE Configuration, Đập Đoạn Lệnh `--add-opens java.base/java.lang=ALL-UNNAMED` Vô Dòng Chữ Lệnh VM Options! Chạy Trút Mảng Chạy Khống Nhịp Máy Tĩnh Chạy Ngọt Vượt Mặt Qua Bức Cầu Gắn Ám Ngầm Rác Nặng Nền Phá Java Tĩnh Code Cấp Mã Giao Rút Giữa Đáy Lõi (Móc Lên Được Giá Trị Đáy Rút Tĩnh Nhất Array Byte Ảo Trong Ruột String Chặn Giao Đáy Khách Tính Đỉnh Tốc Đứt Đuôi!). 

## 9. References & Cross References
- **See Also:** [162-Reflection-Best-Practices.md](162-Reflection-Best-Practices.md).
- **Prerequisites:** Sự Am Hiểu Chắn Chắc Giới Hạn Của Bộ API Bẻ API Mạch Reflection Cũ Khúc Lõi [148-Field-API.md](148-Field-API.md).
- **Official Documentation:** [Project Jigsaw: Module System (OpenJDK)](https://openjdk.org/projects/jigsaw/).
