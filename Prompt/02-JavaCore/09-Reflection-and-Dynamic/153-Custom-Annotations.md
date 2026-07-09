```yaml
Difficulty: Medium
Prerequisites:
  - 151-Annotation
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Thường hỏi về Quy tắc Khai báo Thuộc tính của Annotation)
Production Importance: High (Kỹ năng bắt buộc để viết Custom Framework / Validate Input)
Java Version:
  - Java 5
```

# 153 - Nghệ Thuật Khắc Dấu Mộc (Custom Annotations) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Bạn đã xài đồ có sẵn của Java (`@Override`) và của Framework (`@Autowired`). Nhưng khi bạn muốn tạo ra một Luật Lệ Của Riêng Công Ty Mình?
Ví dụ: Bạn muốn tạo 1 cái dấu mộc **`@KiemTraQuyen`**. Hễ Hàm nào bị Dán Mộc Này lên đầu, Hệ thống sẽ tự động chặn Tụi Hacker chưa đăng nhập. Để làm được điều đó, BƯỚC ĐẦU TIÊN là phải biết cách **Đúc Ra Cái Dấu Mộc Đó Khởi Điểm Tạo Khung (Custom Annotation)**.
Kết thúc bài học, bạn sẽ rành mạch Cú pháp Khai Báo Kỳ Quặc (Dùng chữ `@interface`), luật ngầm về các Thuộc tính (Elements), tại sao không được trả về Object, và sức mạnh Của Kẻ Chắp Cánh Bí Mật mang tên `value()`.

## 2. Lò Đúc Dấu Mộc Khai Sinh (`@interface`)

Cách tạo ra một Dấu Mộc hoàn toàn giống như tạo 1 Interface, chỉ cần gắn thêm con `@` vào trước chữ `interface`:

```java
public @interface KiemTraQuyen {
    // Để Trống Ở Ruột = Nó Được Gọi Là Marker Annotation (Mộc Báo Hiệu Rỗng).
    // Giống Hệt @Override
}
```

## 3. Khai Code Tham Số Thuộc Tính (Elements)

Một Dấu Mộc xịn không thể Câm Điếc. Nó cần Cầm Theo Data (Siêu Dữ Liệu).
Ví dụ: `@RequestMapping(path = "/home", method = "GET")`. Các biến `path` và `method` được gọi là Thuộc Tính (Elements).
Cú pháp Khai báo Thuộc tính của Annotation RẤT ĐIÊN RỒ. **Bạn phải Cố Ý Viết Nó Dưới Dạng Của Một Cái Hàm!**

```java
public @interface ColumnDB {
    
    // Đừng Nghĩ Đây Là Hàm. Nó Đại Diện Cho Thuộc Tính 'name' Của Mộc!
    String name(); 
    
    // Bạn Có Thể Cắm Cờ Giá Trị Mặc Định Nếu Lập Trình Viên Quên Khai Trút Chữ Khớp 
    int length() default 255; 
    
    boolean isUnique() default false;
}
```

**Cách Dán Mộc Sử Dụng Khúc Cấu Sát Sườn:**
```java
// Khi Dùng Cụm Mộc: Lại Khai Giống Việc Đưa Truyền Parameter Hàm Bình Thường!
@ColumnDB(name = "user_name", length = 50, isUnique = true)
private String userName;

// Nếu Bỏ Qua Trống Không Truyền: Nó Tự Ăn Theo Đuôi Cờ Default Có Sẵn Của Bộ Lõi:
@ColumnDB(name = "age") // length tự bằng 255, isUnique tự bằng false
private int age;
```

## 4. Đặc Quyền Của Cột Trụ Mang Tên `value()`

Nếu Dấu Mộc Của Bạn Bị Đòi Khai Chỉ Có Duy Nhất MỘT THUỘC TÍNH Rỗng Gọi Ép Đủ Nhất, Hãy Cố Tình Đặt Tên Cái Thuộc Tính Trọng Đó Là **`value`**. Java Sẽ Ưu Ái Khủng Khiếp Cho Bạn Tới Đáy Cốt:

```java
public @interface BangCSDL {
    String value(); // Cố tình đặt tên là value
}
```
Khi dùng, Bạn ĐƯỢC MIỄN GHI CHỮ TÊN BIẾN. Chỉ Việc Quăng Cục Chữ Text Vào Dấu Ngoặc Rất Ngầu Đẹp Trơn:
```java
@BangCSDL("USERS") // Nhìn Đẹp Y Hệt @Table("USERS") Của JPA Chứ Hông Phải Ghi Bệnh @Bang(value = "...")
public class UserEntity { }
```

## 5. Thiết Quân Luật Về Kiểu Dữ Liệu Lỗi

Bạn KHÔNG THỂ BẮT Đặt Khai Kiểu Dữ Liệu Cho Annotation Bằng Bất Cứ Khúc Kiểu Cục Object Gì Tùy Tiện Của Bạn. Máy Trình Dịch Ép Chặt Dấu Gãy Chạm:
**Các Kiểu Hợp Lệ Của Element Gồm Cục Nhỏ Khúc Tới:**
1. Nguyên Thủy Trọc (int, float, boolean...).
2. Cục Trụ Trái Text (String).
3. Đuôi Gọi Xưng Kiểu Tổ Lớp (Class).
4. Enum Khai Sát Cứng.
5. Cục Mộc Lồng Khúc Khác (Annotation lồng nhau).
6. Một Cục Mảng Dài Đuôi Khúc (Array 1 Chiều Của Bất Cứ 5 Loại Trên).

**VÙNG CẤM (Báo Chéo Lỗi Nát Code Ngay Lập Tức):**
- KHÔNG BAO GIỜ Chứa Được Đống `List`, `Map`, Hoặc Object Đời Riêng Viết Chữ.
- KHÔNG BAO GIỜ Có Dấu Hiệu Lỗi `null` (Bạn Không Thể Cho `default null`). Trống Tĩnh Buộc Xài Chuỗi `" "` Rỗng Chặn.

## 6. Time & Space Complexity
- Cấp Bậc Giải Thuật Trút Code Khởi Lớp Cục Custom Annotation Tạo Ra Ở Code Rỗng Khúc Đáy Không Chướng Kéo Nano Lỗ Cấp Bất Cứ Thời Gian Hoặc Không Gian Lúc Kích App Tới Chạy Đáy Lên Nổi Nào. Lệnh Gọi Thêm Dấu Metadata Nó Đơn Thuần Chập Khúc Thành Đống Byte Rác Chữ Khai Gắn Lên Đuôi File Cấu .class Lúc Dịch Mạch Hệt Chờ Rụng Đợi Gỡ Đi Bằng Khẩu Lệnh Tool Đụng Reflection Vọc Rút Mã!

## 7. Interview Questions

**1. [Kiến Trúc] Lợi Hại Kinh Dị Của Vòng Nút Thừa Hưởng Khi Bạn Xây Đúc Thử Mảng Dấu Mộc Rút @GiaoDich Bọc Cột Class Lõi Rồi. Vậy Nếu Bạn Nhồi Kế Thừa Trúc `class Con extends Cha(DaCoBua)` Bằng Lớp Khác, Trúc Của Tờ Bùa Này Có Trôi Bám Kế Thừa Ép Sang Cho Đứa Con Rút Thừa Hưởng Không Để Xài Trượt Framework Hay Phải Mỏi Tay Chọt Dán Lại Từ Đầu Đục Cột Đáy Con Code Trượt Đỉnh Gốc Sóng Mờ?**
- **Mục đích:** Sàng Lọc Ký Mã Lõi Cơ Bản Java Annotation Đỉnh Kế Thừa Gây Chướng Chạy Phân Lỗi Xóa Nghẽn Đứng Bằng Lỗi Lật Mặt Cốt Ẩn Trượt Xung Code.
- **Giải thích / Trả lời:** Trái Đắng Cho Lính Mới Sẽ Trượt! THEO LUẬT MẶC ĐỊNH Bẩm Sinh, Annotation Dán Lên Class Cha CÚT LÓT MẤT TÍCH KHÔNG BAO GIỜ Kế Thừa Sang Thằng Con Khớp Rỗng Đâu Đáy Đủ Cửa Mở Trú! Framework Lúc Rà Gọi Đứt Sẽ Báo Không Tìm Thấy Con Bọc Khóa Giao Dịch Đáng Yêu Dù Cha Nó Có Đủ. Lệnh Để Khắc Phục Giải Trừ Chặn Sóng Bắt Buộc Dán Kế Là Bạn Sẽ Xài Thêm 1 Bùa Meta Annotation Rất Quyền Phủ Lên Đỉnh Khúc Sinh Dấu Của @GiaoDich Mang Tên LÀ **`@Inherited`** Của Khối Bài Đáy Sau Nữa Dạy (Biến Dấu Mộc Thành Bệnh Di Truyền).

**2. [Mã Nguồn] Biến Hàm Chức Chặn Element Thuộc Tính Bên Trong Ruột Dấu Mộc @interface. Tại Sao Java Khống Thiết Kế Cấu Cấp Đáy Cho Chữ Rỗng Gọi Tắt Trả Về Khúc Kéo Là Một Cục Trọng Trích Gắn Object Mạng Rất Xịn (`User obj()`) Hay Là Phôi Trút Map Đầy Mà Bắt Code Giới Hạn Khó Khăn Đáy Ép Nguyên Thủy Cục Mảng Dài Khớp Primitive Xưa Xóa Khổ Chặn Thế Ạ?**
- **Mục đích:** Khảo Cấu Trúc Khối Nền Tảng Chuyển Khung Compiler Bọc Phôi Metadata Xương Lớp Bịt Miệng Compiler.
- **Giải thích / Trả lời:** Điểm Đỉnh Cao Nhất Là Kỹ Thuật **Khử Bỏ Kéo Dữ Liệu Tốc Thủng Rào Của Máy Dịch Tĩnh Giao Đoạn Lúc Cấp File .class**. Annotation KHÔNG PHẢI LÀ OBJECT (Nó Dịch Sang Lúc Đóng Cửa Không Tạo Khởi Mảng Phôi RAM Heap Sống Dậy Bằng Khóa Gắn New)!
Tờ Giấy Nó Phải Bị Nén Bóp Phẳng Phiêu Phồng Kép Chết Nằm Đóng Cửa Gói Trong Lõi Constant Pool Của Tệp Lõi Dịch Bytecode Mù Lấp (.class). Nếu Bạn Bơm Đòi Chứa Cục Trọng Map Chướng Bụng Chạy Logic Khởi Hàm Lúc Dịch Làm Sao Nó Dóng Kép Lại Chặt Đủ Ra Tượng Tường Thành Nền Data Thô Đáy! Sự Gắn Gọn Primitive Ép Compile Chỉ Việc Rót Dữ Chữ Trắng Chuẩn Xong Dập Đóng Kết Đọng Khống Đục Lỗ Chạy Sẵn Sống Dậy Code Error Ngầm.

**3. [Thực Chiến] Framework Báo Khởi Hàm Tạo @RequestMapping. Em Trút Tên Chữ Gọi Thuộc Tính Có Lên Khối 2 Biến `path` Và Khóa Rút Khớp `value`. Nhưng Khi Quăng Khúc Cấu Gõ String Mặc Định (Rỗng Tên Biến), Em Quăng Tới 2 Giá Trị String Văng Kép Đôi `"home"`, `"GET"` Cùng Lúc Cửa Khống Đều Nằm Trong Khúc Vòng Tròn Rút Gọn Của Cục Báo Dấu Mộc Đè @. Thì Lệnh Khống Máy Ảo Sẽ Biết Đường Nhét String Trái Khúc Nào Trút Bơm Vô Value Khúc Nào Chạy Vô Path Khống Trượt Nát Gãy Cấu Khúc Đục Mất Nền Code Compile Vỡ Lỗ Ngay Không Đáy Trái?**
- **Mục đích:** Sự Am Hiểu Chắn Chắc Giới Hạn Mở Đóng Gói (Cờ Mặc Định Value Code Khép).
- **Giải thích / Trả lời:** KHÔNG HỀ CÓ SỰ TỰ HIỂU KHÚC NÀO ĐÂU! ĐẬP NÁT BÁO VĂNG COMPILER KÉP! Quy Luật Vàng Đặc Quyền Của Dấu Gọn Đặc Nhấn Rỗng Tên LÀ: BẠN CHỈ ĐƯỢC PHÉP LƯỢC BỎ BỚT CHỮ TÊN `value=` TRONG TRƯỜNG HỢP DUY NHẤT LÀ DẤU MỘC NÀY CHỈ CÓ ĐÚNG 1 BIẾN TRUYỀN VÔ KHÚC TRÚT MÃ VÀ BIẾN ĐÓ TÊN VALUE. 
Một Khi Bạn Đã Đòi Khai Nhồi Từ 2 Thuộc Tính Đẩy Tham Số Trở Lên, BẠN BẮT BUỘC Phải Gõ Đầy Đủ Hiện Trạng Hình Bề Đáy Tên Khai Chữ Rõ Của Mọi Thằng Khác Để Phân Tỏ 1 Cách Sáng Sủa Không Gãy Code `(value="home", method=...)`. Sự Cố Gắng Gắn Tắt Đóng Thừa Dây Đều Văng Cửa Báo Lỗi Biên Dịch Đỏ Máy Lên Đóng Mạch Xóa Nghẽn Đứt Không Cứu.

## 8. Exercises

- **Xây Xưởng Gắn Trọng Tool Check Length Cấu Trúc Khối Đo Data (Validation Framework Rút Bớt Khung Text DB Cứng):**
  1. Tạo Ra Lớp Đục Cột Báo Bùa `@MaxLength` Với 1 Element Đáy Tên Rút Trống Lệnh Giao Giá Trị Bất Khúc Tận Default Kích Gọn Là `255`. 
  2. Bật Tạo Khúc Lớp Model User Có Biến String Pass Gắn Dấu Đè Khớp Kéo `@MaxLength(8)` Phủ Lắp Lên Đuôi Nút Rút Chặn Mạch Đáy Text Code Lỗi.
  3. Xắn Trọng Tâm (Bằng Bài Sau Về Phản Xạ Kéo Mộc Ra Dùng Gỡ Tầng Sẽ Xử Sống Khúc Mã Cứu Code Gọi Văng Test Cục Chữ Chặn Lệnh String Rụng Trượt!). (Lúc Này Code Vô Khúc Trọng Ám Sẵn Tool Thấy Lọc Lỗi Nâng Code Chuyên Kỹ Nhất Móng Framework Maker Chặn Bug Nạp Rớt Trễ!).

## 9. References & Cross References
- **See Also:** [154-Meta-Annotations.md](154-Meta-Annotations.md), [155-Annotation-Processing.md](155-Annotation-Processing.md).
- **Prerequisites:** [151-Annotation.md](151-Annotation.md) Nhớ Trái Mạch Logic Nhất Của Dấu Khóa Xương Lớp Bịt Khung Rỗng Bản Chất.
- **Official Documentation:** [Declaring an Annotation Type (Oracle)](https://docs.oracle.com/javase/tutorial/java/annotations/declaring.html).
