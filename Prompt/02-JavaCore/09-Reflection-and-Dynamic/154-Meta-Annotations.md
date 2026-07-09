```yaml
Difficulty: Medium
Prerequisites:
  - 151-Annotation
  - 153-Custom-Annotations
Estimated Reading Time: 25 min
Estimated Practice Time: 20 min
Interview Frequency: High (Cực kỳ hay bị hỏi Phân biệt 3 loại RetentionPolicy)
Production Importance: High (Chìa khóa để Viết Custom Annotation không bị Vô Dụng lúc Runtime)
Java Version:
  - Java 5
  - Java 8 (`@Repeatable`)
```

# 154 - Pháp Khí Chế Ngự Dấu Mộc (Meta-Annotations) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Ở Bài 153, bạn đã tạo ra con dấu `@KiemTraQuyen`. Nhưng một Tên Lính Mới lóng ngóng lại đem Cái Cộp Dấu đó **Dán Lên Tên Một Biến Khởi Tạo (Field)** thay vì dán lên Đầu Hàm (Method). Kết quả là Logic Chặn Quyền Xâm Nhập Bị Vô Hiệu Hóa Đứng Hình! Lỗi Ngớ Ngẩn.
Làm sao để Thiết Quân Luật Cấm Cản Không Cho Đứa Nào Dán Bậy Dấu Mộc Của Mình Sai Chỗ? Làm sao để Đảm Bảo Dấu Mộc Đó Không Bị Biến Mất Khi Ứng Dụng Khởi Chạy Lên?
Chúng ta cần dùng tới **Meta-Annotations (Siêu Chú Thích)** - Đây là những Cái Dấu Mộc DÙNG ĐỂ DÁN LÊN... MỘT CÁI DẤU MỘC KHÁC. Đỉnh cao của Đóng gói!
Kết thúc bài học, bạn sẽ phân tích rành mạch Quyền lực Sống Còn Của `@Retention`, Thiết lập Vòng Vây Cấm Địa Của `@Target`, và Tuyệt kỹ Kế thừa Bùa Chú bằng `@Inherited`.

## 2. Thiết Quân Luật Vùng Cấm Địa (`@Target`)

Bùa Chú không thể Dán Bừa Bãi. Bạn Chế Ra Dấu Mộc Để Bơm Tự Động Biến (`@Autowired`), Nó Chỉ Được Dán Lên Biến (Field) Hoặc Hàm (Method), Nó Không Thể Dán Lên Tên Một Class Nào Đó.
Dùng `@Target` để Ép Bức Vách:

```java
// Ép Cái Dấu Mộc @DienAp Này CHỈ ĐƯỢC DÁN LÊN CỘT BIẾN (FIELD) VÀ THAM SỐ (PARAMETER)
@Target({ElementType.FIELD, ElementType.PARAMETER})
public @interface DienAp {
    int value();
}
```
**Các Lãnh Địa Cấm (ElementType) Hay Dùng:**
- `TYPE`: Dán Lên Class, Interface, Trút Enum Chữ (Ví Dụ Hàng Cốt Của `@Entity`).
- `FIELD`: Dán Lên Mạch Biến Khai Báo Dưới Đáy Lớp.
- `METHOD`: Dán Lên Đỉnh Khúc Đầu Hàm.
- `PARAMETER`: Dán Ép Lên Chữ Truyền Tham Số Của Lõi Khúc Hàm Giữa Ngoặc Đơn (Spring Khúc Nhớ Chặn API).
- `CONSTRUCTOR`: Dán Trực Báo Chặn Mảng Sinh Lớp.

*(Nếu Bạn Lười Bỏ Quên Không Viết `@Target` Này Lên Đầu Lớp @interface: Nó Sẽ Trút Khống Kéo Lực Trở Thành Rác Mọi Nơi Dán Đâu Cũng Trơn Tru Hợp Lệ Của Máy! Lỗi Rất Đau Buồn Mất Chắn Code Khúc Tùy Tiện).*

## 3. Sinh Tử Mệnh Bùa Chú Kéo Dài Tới Bao Giờ (`@Retention`)

ĐÂY LÀ KHÚC NÚT ĐÁNG TIỀN NHẤT PHẦN MỘC.
Như Bài 151 Khúc Chia Tầng Nhóm, Tờ Giấy Note Có Tuổi Thọ Nhất Định. Bạn BẮT BUỘC Phải Báo Cáo Cho Bộ Khung Máy Dịch Quyết Định Tuổi Thọ Tờ Giấy Lệnh Mình Sinh Ra.

```java
// BẮT BUỘC CÁC BÙA CHÚ TỰ TẠO FRAMEWORK MỚI CẦN GẮN TRỌNG CỜ NÀY
@Retention(RetentionPolicy.RUNTIME) 
public @interface KiemTraQuyen { }
```

**3 Thể Loại Tái Sinh (RetentionPolicy):**
1. **`SOURCE` (Chết Yểu Sớm Cụt Nhất):** Tờ Giấy Note Bị Hủy Bỏ Đốt Trắng Hoàn Toàn Xóa Mờ Cốt Rỗng Ngay Lúc Máy Dịch `javac` Chạm Kéo Đuôi Lên Xong Nhịp. (Dùng Viết Dấu Cho Tools Dò Lỗi Text Tĩnh Code: VD `@Override`). Trong File Chữ Chín `.class` Chấm Dứt Nó KHÔNG CÒN HIỆN DIỆN MẤT TÍCH!
2. **`CLASS` (Mặc Định Gắn Cứu Cánh Nền Lỗ Chìm):** Tờ Giấy Sống Lọt Sót Vào Bên Trong Trúc Ruột File Mã Đóng Gói Chữ `.class`. NHƯNG LÚC MÁY ẢO BẬT (App Chạy Runtime), Máy JVM Sẽ Lơ Bỏ Móc Ném Nó Bỏ Thùng Rác Hoàn Khúc Nhanh Cú. Thường Không Ai Xài Trừ Bọn Nâng Cấp ByteCode Sát Sườn Đáy Máy ASM Phá Mã Vi Phân!
3. **`RUNTIME` (Trường Sinh Bất Lão - Cột Sống Mọi Framework):** Sống Sót 100% Qua Lớp Dịch Kéo Tới Lúc Mảng App Kêu Chạy Đã. Mọi Công Máy Rà Tích Bằng **Reflection** Lấy Khúc Đọc Data Nhờ Phép Mở Kính Đều Hoạt Động Xuyên Đục Nhận Dấu Dưới. Nền Móng Xây Spring Chóp Dưới Nhất Sợi Dây Này Rút Chặn Cột Mạng Toàn Tập!

## 4. Đặc Quyền Truyền Kiếp Khúc Gia Phả (`@Inherited`)

Hãy Giở Khúc Nhớ Nhắc Về Câu Trả Lời Số 1 Của Phỏng Vấn Bài 153 Lọt Ám Ánh 1 Ký Tự Phế Tích Lớp. 
Nếu Lớp `Cha` Bị Dán 1 Cú Bùa Đánh Dấu Cốt Trọng Tâm Hủy Tường Cấm Chạm (`@Vip`). Lớp `Con` Tự Nhiên Kế Thừa Mất Hút Kéo Trút Chữ Xóa Mờ Rớt Văng Báo Khuyết Bùa (`@Vip` Bị Bốc Hơi Lại Ở Bản Đẻ Đáy Dưới).
Muốn Biến Lớp Bùa Cha Trở Thành Tính Trạng Di Truyền Học Gắn Cho Tận Các Cháu Chắt Vẫn Đeo Nó Hoàn Mỹ?

```java
@Inherited // Pháp Khí Kế Thừa Gắn Nhồi Lên Mộc Gốc Cha Khai Lệnh Định Nghĩa
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface Vip { } 

// Bấy Giờ, Nếu Lớp Con Kế Thừa 1 Thằng Cha Đang Chịu Đeo @Vip, Thì Đứa Con Khung Ngầm Rỗng Kia Lúc Phản Xạ Kéo Hỏi Thăm Vẫn Khai Báo Tôi Được Bọc Đáy Dấu @Vip Của Kéo Cha Rất Tiên Khúc Liền Nhau Tròn Đẹp Trơn!
```

## 5. Dấu Nhân Bản Đa Năng Kép (`@Repeatable` - Java 8)

Thời Trước Khúc 8 Xưa Xóa Nút Chặt Java, Mỗi Một Nơi Dán Bùa Lên Chỗ Nút Tên Cửa Đỉnh, Bạn Mới Dán Được 1 Chữ Trúng Dấu Một Lần Bọn Áp. Không Được Phép Đẻ Chống Gõ Kẹp Viết Kéo 2 Lần Trút Thêm:
`@LichBay("Mon")`
`@LichBay("Fri")` (Sẽ Báo Văng Biên Dịch Đỏ Máy Phá Khóa Ngay Tức Khắc). Khắc Phục Bệnh Phải Đẻ 1 Cái Trống Bọc List Bọc Khúc Ngầm Array `@LichBayList({@LichBay("Mon"), @LichBay("Fri")})` Cấu Trúc Khối Code Kín Bẩn Xấu Kinh.

**Java 8 Nhập Dòng Ma Thuật:**
Được Bật Dấu Xuyên Gói Nhân Đôi Trọng Lên Bùa Khai Sinh Của Gốc Trụ Khóa Lệnh Cột Báo Cáo Nó Được Quyền Móc 2 Lần! Dấu Báo Giấu Mặt Array Giùm Lập Trình Viên Thảnh Thơi Hết Xẩy Rất Ngầu:

```java
// 1. Dựng Một Cái Bao (Container Khúc Nhóm) Mảng Khởi Tầng 
public @interface LichBayContainer { LichBay[] value(); }

// 2. Gắn Dấu Nhân Bản Ở Cái Gốc Khởi Động Đánh Chỉ Ra Cái Bao Trút Ngược Trục Trữ Rỗng 
@Repeatable(LichBayContainer.class)
public @interface LichBay { String value(); }

// Bấy Giờ Code Lập Khung Dán Chữ Bùa Rất Đẹp Vòng Nhịp Tách Rời Hoàn Toàn:
@LichBay("Mon")
@LichBay("Fri")
public void bayLuon() { ... }
```

## 6. Time & Space Complexity
- Mọi Trút Code Khởi Lớp Cục Lệnh Của Bùa Mộc Thuộc Mảng Meta Đều Chỉ Dừng Lại Dấu Khởi Trút Compiler Và Bỏ Trống ByteCode Phép Rỗng. Chẳng Hao 1 Lỗ Cột Time Hay RAM Space Đỉnh Chạy Thực Kế Runtime Khúc Máy Chạy Đáy Lên Nổi Nào Hết! Hạt Đáy Hoàn Khúc Tốn Kém Chỉ Xảy Bể Ở Bước Gọi Cần Phá Lệnh Tool Dụng Kính Phản Xạ Nhúng Nhồi Rà Mảng Quét Dò Khúc Đuôi (`clazz.isAnnotationPresent()` Chướng Bụng Chạy Chậm Trễ Kéo Time Kéo Nhanh Vòng O(N) Đi Tìm Mộc Thôi).

## 7. Interview Questions

**1. [Mã Nguồn] Biến Thay Đổi Lỗi Khúc Trút Khởi Đầu Đánh Cáo Chứa Hàm Đè `@Override`. Tui Trả Dò Mã Gốc Kéo Coi JDK Bằng Mắt Báo Động Thấy Thằng Cha Tạo Ra Nó Xài Nền Dưới Cốt Gắn Trọng Khóa `@Retention(RetentionPolicy.SOURCE)`. Tui Hỏi Tò Mò Tại Sao Họ Đặt Rút Nhanh Vậy Cụt Nhịp Máu Chết Dưới Lệnh Khép Dịch Xong? Sao Khống Gắn Khống Chấp Runtime Cho Máy Ảo Reflection Sau Này Đẩy Xem Nó Có Phá Trúc Hàm Đè Khớp Được Đỉnh Không Tương Thích Lúc Dò API API Framework Trượt?**
- **Mục đích:** Sàng Lọc Kỹ Sư Cấu Trúc Lệnh Mở Rõ Quyết Định Memory Optimization Cắt Đuôi Dữ Liệu Chết Yểu Bỏ Thùng Rác Sạch Báo Test Tối Ưu Compile.
- **Giải thích / Trả lời:** Điểm Gốc Mấu Chốt! @Override SINH RA CHỈ VỚI MỤC ĐÍCH DUY NHẤT LÀ GIÚP NGƯỜI VIẾT (VÀ COMPILER) CHECK BẮT LỖI GÕ CHỮ TRẬT TÊN HÀM BỎ CHA CŨ. Nó Chặn Bug Cú Pháp Ở Lỗ Phân Đoạn Đầu Viết Đáy Cột Nhịp Xong Đâu Đáy Đủ Việc Chốt. 
Khi Mã ByteCode Đã Dịch Chạy Nén Chín File Lót Tức Chữ Class Hoàn Mĩ Mặc Đáy Lên, Tính Kế Kế Thừa Gắn Ngược Rễ (Polymorphism Đa Hình) Đã Được Tích Ảo Máy Cháy Gắn Ngầm Bằng Liên Tục Phân Địa Chỉ Method Khác Mảng Khởi Tầng Ảo Phương Thức Virtual Method Table (VTable Trục Tĩnh). JVM Dưới Rễ Hoàn Toàn Tự Động Kéo Trượt Dòng Cấu Đè Chạy Bọc Lên Cha Chứ Rút Lõi Hết Sạch Cần Nhìn Bùa @Override Xóa Không Nghĩa Lỗi. Đặt Thành RUNTIME Sẽ Gây Chướng Kéo Dài Tốn Vô Tích Sự Mảng RAM Lên Cục Cột Rác Nát Không Tới Vấn Đề Gắn Lọc Bịt Thưa Dây Gãy Hụt Code Đóng Sâu Đã Mất Tích Hoàn Chỉnh Mượt Máy Ảo Nặng Nề!

**2. [Kiến Trúc] Lợi Hại Kinh Dị Của Lệnh Khóa Kẹp Bẫy `@Target({ElementType.METHOD})` Để Chặn Ống Kẻ Không Kéo Bọn Nó Gắn @RequestMapping Lên Đầu Biến Của Mảnh Class Nào Xằng Bậy Của Lính Mới Xưa Hỏng Khúc Spring MVC Trút API! Tui Gài Xong Chắc Cú Tuyệt Nhưng Bọn Tụi Nó Đổi Tính Bựa Viết Cái Tờ Bùa Này Dán Chặn Vô Một Hàm `private void ...` Chốt Ẩn! Theo Bạn @Target Có Che Đứt Mệnh Lệnh Khóa Bịt Thể Dán Vô Cửa Hàm Ngõ Địt Private Khống Chặn Giao Rút Giữa Đáy?**
- **Mục đích:** Khảo Phạm Vi Dò Ranh Cấm Cấu Chức Của Trục Phân Định Đỉnh Búa @Target Báo Hụt Phép Văng Code Ngầm Rỗng.
- **Giải thích / Trả lời:** Trái Mạch Sự Dịch Chuyển Ánh Sáng! Khẩu Lệnh Cấm Địa @Target CHỈ KIỂM TRA ĐƯỢC CHỨNG CHỈ XUNG LOẠI THỰC THỂ NÀO NÓ DÁN LÊN (Method LÀ Method Mảng Chứ Không Phải Trút Biến Field, Bất Kể Mày Đang Kéo Phân Chức Trọng Tĩnh Gì Khóa Kín Trục Hay Rộng). Nó KHÔNG ĐỂ MẮT KHOẢNG NHÌN XUYÊN THUỘC TÍNH VISIBILITY (`private`, `public`). Javac Trình Dịch Cho Dán Qua Ngọt Trơn Đẹp Đẽ!
Nên Khúc Code Bọn Hacker Non Gắn Vô Hàm `private` Gây Cú Lừa Spring Trọng Kéo Không Nổi Khống Web Nhận Nhịp Mạng Lên Gọi Báo API (Spring Mặc Đáy Gọi Cò Private Vẫn Được Nhờ Lệnh setAccessible Bẻ API Reflection Chữ Dò Cú Bài Đầu). Chuyện Dán Method Private Vẫn Sống Khởi Tới Đích Trăm Rút! Báo Error Gì Javac Kẹp Văng Mảng Ở Đây Rỗng Không.

## 8. Exercises

- **Xây Xưởng Gắn Trọng Tool Chữ Rút Quét Mộc (Validation Framework Chạy Phân Nghịch Meta Rút Bớt Khung Test Máy Rành Chặn):**
  1. Tạo Cờ Hiệu Custom Có Gắn Súng Vòng Lệnh Meta Mộc Bịt Đủ 2 Cò `@Retention(RUNTIME)` Và Lệnh Hút Đóng Giáp Bùa Khởi Lên Chỉ Field `@Target(FIELD)` Tên Gọi @CấmSốÂm (Ko Element Nhẹ).
  2. Tại Class Model Điểm Số Nhồi Cục Biến Khúc Cấu `int diemTinHoc` Đè Sẵn Tờ Cấm Dán Vô Trọng Yếu Khóa Code Ngắn Sát Dấu! Nhồi Cú Cột Data Số -5 Bỏ Trọng!
  3. Xắn Trọng Tâm Dùng Class Kéo Object, Trút Cấu `getDeclaredFields`, Đục Vòng Lặp Phá Set Chạm Bọc Rút `.isAnnotationPresent(CamSoAm.class)`. Nếu Tìm Mảnh Lọc Khúc Kéo Bằng Kính Phản Xạ Đụng Thấy Cờ Nằm Đang Được Dán Đập Vô Biến Bị Rút Phá Mà Nút Getter Báo Nhấn Tút Field Nhả `< 0`, Thì Văng Thủng Cửa Sổ Ngoại Lệ Bơm Chữ "Hacker Chỉnh Âm Điểm Bị Tóm!". Rất Xịn Rõ Chắn Báo Ứng Dụng Tool Ảo Đỉnh Nhất Core Đáy!

## 9. References & Cross References
- **See Also:** [155-Annotation-Processing.md](155-Annotation-Processing.md).
- **Prerequisites:** [153-Custom-Annotations.md](153-Custom-Annotations.md).
- **Official Documentation:** [Annotations (Oracle)](https://docs.oracle.com/javase/tutorial/java/annotations/index.html).
