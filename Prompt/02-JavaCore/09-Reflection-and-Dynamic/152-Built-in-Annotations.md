```yaml
Difficulty: Basic
Prerequisites:
  - 151-Annotation
Estimated Reading Time: 20 min
Estimated Practice Time: 15 min
Interview Frequency: Low (Trừ FunctionalInterface hay hỏi khi nói về Lambda)
Production Importance: High (Chống Lỗi Chính Tả Ngớ Ngẩn)
Java Version:
  - Java 5 (`@Override`, `@Deprecated`, `@SuppressWarnings`)
  - Java 7 (`@SafeVarargs`)
  - Java 8 (`@FunctionalInterface`)
```

# 152 - Sắc Lệnh Vua Ban (Built-in Annotations) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước khi học cách tự tạo ra cái Dấu Mộc của riêng mình cho Framework. Ta cần học các "Thánh Chỉ" do đích thân Máy ảo Java (Gói `java.lang`) phát hành. Bất cứ Thằng Biên Dịch (Compiler) nào nhìn thấy các Thánh Chỉ này đều phải Răm Rắp Tuân Lệnh.
Kết thúc bài học, bạn sẽ biết tại sao `@Override` cứu sống hàng ngàn dự án tỷ đô khỏi Lỗi chính tả, cách bịt miệng Compiler lải nhải bằng `@SuppressWarnings`, và khóa miệng đàn em Không cho phá Cấu trúc Interface bằng `@FunctionalInterface`.

## 2. Thần Hộ Mệnh Code Lỗi Chính Tả (`@Override`)

Giả sử bạn Kế thừa 1 Class Cha, Cha có hàm `public void drawRectangle()`. 
Bạn muốn Đè (Override) lại hàm đó ở Lớp Con để tự vẽ Của Riêng Mình. Nhưng hôm đó Bác Sĩ Cận Đeo Kính Lệch, bạn gõ thành `public void drawRectagle()`. 

- **Nếu không có `@Override`:** Java Compiler VUI VẺ CHO QUA. Nó tưởng Bạn Đang Tạo Ra Một Hàm Mới Tinh Hoàn Toàn Tên Lạ Hoắc Kia Thuộc Lớp Con! Kết quả Runtime Bạn Kêu Gọi Hàm Máy Vẫn Chạy Mã Hàm Cha Cũ (Do Khúc Đa Hình Trượt Sóng). Bạn Sẽ Bứt Tóc Kêu Trời Xuyên Suốt Màn Đêm!
- **Nếu Gắn `@Override` lên trên Đầu Hàm:** Compiler Bị Ép Vào Trạng Thái Soi Mó. Nó Kéo Đáy Lên Cha Tìm: "Ủa Đâu Có Cái Hàm Nào Tên Này Dưới Cha Đâu Mà Đòi Đè Ngược Mày?". LẬP TỨC ĐẬP VĂNG BÁO LỖI BIÊN DỊCH TRƯỚC KHI BẤM CHẠY APP KỊP!
👉 *Luật Bất Thành Văn: Bất cứ khi nào Đè (Override) Hàm Của Cha Hay Implement Hàm Của Interface, BẮT BUỘC PHẢI GHI MỘC NÀY.*

## 3. Bản Án Xử Trảm Báo Trước (`@Deprecated`)

Công ty bạn có Hàm `tinhTienThueCu()` xài rất trơn tru 3 năm nay. Giờ Bạn Viết Ra Code Hàm Khúc Trọng Mới `tinhTienThue2024()`. Bạn không dám Bấm Xóa Chữ Cái Hàm Cũ Vì Sợ Nổ Tung Máy Khách Đang Xài Khúc Rễ API Phiên Bản Cũ.
Giải pháp Nằm Báo: Bạn Gắn Bảng Khóa Mã Báo Bỏ Bức Này Ngang Đầu Nó!

```java
@Deprecated(since = "2.0", forRemoval = true) // Cáo Báo Kéo Bản (Từ Java 9 Cấp Đủ Rõ)
public void tinhTienThueCu() { ... }
```
Hệ quả: Các Đứa Khác Trong Nhóm Khi Gõ Trỏ `tinhTienThueCu()` Trong Màn Hình Intellj Nhìn Thấy Chữ Bị Gạch Chéo Ngang 1 Đường. Thấy Văng Cảnh Cáo Màu Khối Xám Lên Build Compile Khúc Nhắc: Chuẩn bị Cút Nút File Rồi Khách Chuyển Giao Hàm Mới Đi! Nhẹ Nhàng Chia Tay Dần Tránh Đứt Ruột Khúc Nghẽn Mạch Xóa Đột Tử Hết.

## 4. Cái Bịt Miệng Compiler Lải Nhải (`@SuppressWarnings`)

Đôi khi IDE Máy Build Dịch Cứ Ép Tụt Đè Code Của Bạn. Dù Bạn BIẾT CHẮC 100% Là Code Của Bạn Chạy Không Bể (VD Dùng Casting Ép Kiểu Object Chui Về List Ép Dữ). Bộ Khóa Máy Hiện Khung Chữ Vàng Ảm Đạm "Unchecked Cast Cẩn Thận Mảnh Bể Rác Generic Nổi Mất Rỗng". Bạn Ngứa Mắt Quá Bực Bội Khung Nhìn Vàng Mờ Cả Hàm:

```java
@SuppressWarnings("unchecked") // Bịt Mắt Chống Cảnh Cáo Ép Lép Máy!
public void epKieuLieuMang() {
    List<String> list = (List<String>) getDanhSachAo(); // Hết Báo Vàng Nhẹ Tênh Đầu!
}
```
*Lưu Ý Xương Máu: Đừng Tự Hào Rải Cái Dấu Này Văng Mọi Nơi Dưới Tầng Cú Mất Cảnh Báo Gốc Cần Báo Lỗi Nguy Cơ Bug Kéo Rớt Văng App Uncheck. Bịt Đáy Chỉ Dùng Trúng Điểm Lõm (Nghĩ Đi Điển Hình Khúc Của Khung Tool Gen Phân Tích).*

## 5. Ổ Khóa Kiến Trúc Functional (`@FunctionalInterface` - Java 8)

Khi Viết Giao Diện Hàm Rỗng Đặc Tính Bắn Functional Để Khai Nhập Biến Nút Lambda Expression, Giao Diện ĐÓ CHỈ ĐƯỢC PHÉP CÓ DUY NHẤT MỘT HÀM TRỪU TƯỢNG (Abstract Method).
Bạn Sợ Thằng Bạn Chung Team Kém Trình Độ Vô Tình Vứt Mảnh Thêm Báo Bứt Nát Vỡ Chuẩn Hàm Thứ 2 Gây Lỗi Code Hàm Chết Đứt Mạch Khúc Lambda Của Bạn Bắn Văng Đi? Dùng Cái Khóa Ép Rằng Buộc Kẹt Đảo Này Lên:

```java
@FunctionalInterface // Khóa Cờ Kẹp!
public interface ClickToaDo {
    void bam(int x);
    // Nếu Thêm Hàm abstract Thu2() -> Compiler Báo Cờ Khống Đập Code Trực Lõi Nhanh Kéo
}
```

## 6. Lời Cứu Cánh Nhồi Lỗ Generic Khó Khớp (`@SafeVarargs` - Java 7)

Cái Này Xài Hiếm Nhưng Lúc Xài Là Rất Trình Bậc Cận Chuyên Kỹ. Khi Hàm Bạn Đòi Xài Dấu Cực Ba Chấm Của Array Cấu List Generic Cụt Nát: `public final void lamGiDo(List<String>... lists)`. 
Compiler Dịch Rất Hoảng Loạn Cực Vì Dấu Đuôi `...` Cốt Là Array Mảng Biến Trượt Nén Khúc Chèn Kẹt Generic Rỗng Bị Erasure Gãy Rụng (Heap Pollution Array). Nó Khuyên Báo Nhấn Kéo Chữ Cảnh Lệnh Văng Báo Bẫy. 
Trút Cái `@SafeVarargs` Vào Trên Dòng Hàm Đảm Bảo: "Tui Thề Tui Không Phá Gãy Array Cục Trượt Của Bác Đâu Tui Dùng Kéo Khúc Đọc Chắc Đảm Lặn Đáy An Tĩnh Đừng Lải Nhải Khống".

## 7. Time & Space Complexity
- Mọi Built-in Của Trọng Compiler Đều Là Dấu Không Khúc Runtime. Thời Gian Biên Dịch (Compile Time) Có Trễ Không Khúc Mili Giây Chờ Xét X-Quang So Khớp Cấu Lệnh (O(1)). Bất Chấp Quá Trình Nhổ Ứng Dụng Khởi Run Lên, Mọi Code Trút Hút Biến Trở Nên Vô Dấu Không Gây Ép Mất Nano-Second Hụt RAM Hay Chậm CPU! Đó Là Cốt Nút Tuyệt Mỹ Trọng Tối Ưu Compile-Check Kéo Cảnh Lỗi Hỏng!

## 8. Interview Questions

**1. [Mã Nguồn] Biến Hàm Chức Chặn Rút Lệnh @Override Có Thực Sự BẮT BUỘC Phải Ghi Không? Tui Hông Ghi Viết 1 Trăm Dự Án Vẫn Chạy Trơn Ngọt Mượt Code Phà Phà Tự Override Thằng Interface Bất Chấp? Hậu Quả Ám Ảnh Gì Không?**
- **Mục đích:** Sàng Lọc Kẻ Ngạo Mạn Phá Chóp Clean Code Rủi Ro Tiềm Tàng Cao Nhất.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG BẮT BUỘC. Trình Dịch Cấu JVM Vẫn Tự Đa Hình Nếu Tên Khớp Đẹp Mượt Hoàn Cốt. Hậu Quả Nó Là Vụ Văng Đập Lỗi Do Khớp Bẫy Khi Refactor Mạch Lớn:
Ví Dụ Cha Có Hàm `public void connect(String user)`. Con Kế Thừa Ghi Lại Hoàn Trọng. 3 Tháng Sau Cha Gốc Framework Cấp Sửa Khúc Súng Sửa Tham Số Thành `connect(String user, String pass)`. Hàm Cha Đổi! Mọi Khúc Gọi Đều Báo Lỗi Nhịp Vui, Tuy Nhiên Hàm Con Này Không Có `@Override`, Trình Javac Dịch Rất Lơ Bỏ Tưởng Con Viết Hàm Riêng Đột Phá Lạ Bọt Văng. Hậu Cứ Kéo Trượt Qua Compile Chấm Đậu. Xong Trúc Ứng Dụng Code Nhầm Hàm Bị Phân Khúc Sai Chạy Đa Hình Chạy Vô Hàm Mặc Định Ở Cha Thay Vì Cốt Nằm Con. Đập App Banh Bọt Ngập!

**2. [Kiến Trúc] Dấu Nút Bịch Mãnh Miệng @SuppressWarnings Của Máy Ép Có Vết Giới Hạn Khu Vực Vòng Sáng Phạm Vi (Scope) Không? Tôi Viết Nó Trút Nóc Lên Đầu Trọng Lớp Cha Nhất Class Thì Chuyện Bịt Loa Có Che Khuất Tầm Nguy Hiểm Rộng Bao Nhiêu Lớp Ảo?**
- **Mục đích:** Khảo Phạm Vi Ép Lệnh Mở Đóng Gói (Scope Của Annotation Nút Phím).
- **Giải thích / Trả lời:** Điểm Gốc Mấu Chốt! @SuppressWarnings Là Tờ Dán Rất Quyền Phủ Đáy Cột Nhịp. Bạn Đặt Nó Lên Cục Biến, Nó Che 1 Biến. Đặt Lên 1 Hàm, Khúc Nút Che 1 Hàm Đáy Khép Dòng. BẠN ĐẶT NÓ LÊN LỚP ĐẦU (Class Level) THÌ ĐỈNH ĐIỂM NGỌN BỊT MÕM HOÀN TOÀN MỌI THỨ Dưới Dòng Rễ Lớp Chấm Ngược Văng Báo Error Xám Warning Của Cả Một Khối Đại Lục Class!! Lệnh Đỉnh Kiến Trúc Là Dán Càng Khúc Thu Nhỏ Vuốt Dòng Ép Kích Đáy Lỗi Tới Nơi (Chỉ Gắn Trực Ký Hàm Đang Kẹt Cast) Chứ Chặn Trùm Nóc Lớp Sẽ Khóa Mù Tịt Che Đứt Rễ Mọi Cú Báo Nạn Quý Giá Khác Bị Gắn Chung (Bad Practice Kéo Sập Che Mắt Dọn Giấy Rác Sáng Kiến Tool).

**3. [Thực Chiến] Framework Báo Khởi Hàm `@FunctionalInterface` Đòi Khống Chấp Interface Đúng Nghĩa 1 Abstract Gắn Cột Bắn. Vậy Tui Viết Thêm Một Tảng Code Đầy Kéo Dài Bên Trong Thuộc Mạch Các Dấu Bọc `default void ...` Lệnh Đỉnh Của Java 8 Thì Khóa Cờ Kẹp Có Phóng Quăng Ngoại Lệ Crash Lỗi Khép Mảng Cú Đổ Của Súng Khống Này Lên Rút Interface Xưa Gãy Không?**
- **Mục đích:** Sự Am Hiểu Chắn Chắc Khác Biệt Giữa Method Thường Abstract Trúc Và Khúc Method Khép Đáy Hiện Tượng Đã Định Đè Mạch Của API.
- **Giải thích / Trả lời:** KHÔNG HỀ LỖI NÁT! Rất Đẹp Vươn Khống Hoàn Toàn Tươi Mịn Lướt Java Cười Tươi Nhanh Cú. Định Nghĩa 1 Functional Tuyệt Nén Chỉ Báo Chấp 1 HÀM ABSTRACT (Không Có Xương Thể Body Khúc Ruột). Mọi Các Dòng Thêm Method Xương Đáy Code Thực Khúc Dấu Trút Kéo Nhau Là `default` Hay Là Gắn Trọng Tĩnh Hàm Mã Dấu Cấu Hàm Gọi `static` Đều Rẽ Đường Sống Rất Vui Vẻ Nằm Chung Ổ. Cờ Khóa Functional Hoàn Toàn Nhắm Mắt Cho Lọt Thùng Trống Tích Thoải Mái Lập Khung Helper Ngầm Khác (Ví Dụ Cái Cục Comparator Gốc Nổi Có 1 Lốc Hàm Khối Thêm Nhíp Cấu `thenComparing` Tỉnh Lành).

## 9. Exercises

- **Đố Bạn Viết Ra Kẻ Chống Lệnh Vòng Sáng (Code Trượt Đa Hình Trục Cố Tình Phá):**
  1. Tạo Ra Lớp Model Khuôn Cha `BaoVe` Có Hàm `public void khoaCua() { In Chữ Khóa Nút }`. 
  2. Bật Tạo Một Lớp Con `BaoVeSieuCap` Kế Thừa Mạch. Cố Ý Viết Dấu Mạch Hàm `public void KhoaCua() { In Chữ Khóa Rút Thông Minh }` (Chú Ý Gõ Cố Ý In Viết Hoa Lỗ Sát Dấu `K` Lỗ Mắt Không Báo Động). Khởi Bắn Gọi Tính Đa Hình Mảng Cha Khúc Ảo Bắn Hàm `khoaCua` Bình Thường Kéo In Kết Quả Phán Gặp Nhầm Cha Gọi Khúc Báo!
  3. Lắp Cái Bức Bùa Ngãi `@Override` Đặt Dập Xuống Nóc Hàm Con Cố Tình Sai Lỗ Trên Trái Chạm Và Bắt Hưởng Cú Tát Lỗi Xé Đỏ Chửi Vỡ Hạt Trình Biên Dịch! Hãy Đọc Thông Số Trình Báo Error Hiện Tự Tự Khắc Phục Bớt Xóa Lỗi Nút Để Cảm Nhận Phép Bịt Chặn Bảo Kê Của Javac Tới Đích Hoàn Mĩ.

## 10. References & Cross References
- **See Also:** [107-Lambda-Expressions.md](../07-Functional-Programming/107-Lambda-Expressions.md), [151-Annotation.md](151-Annotation.md).
- **Prerequisites:** OOP [38-Inheritance.md](../03-OOP/38-Inheritance.md).
- **Official Documentation:** [Predefined Annotations (Oracle)](https://docs.oracle.com/javase/tutorial/java/annotations/predefined.html).
