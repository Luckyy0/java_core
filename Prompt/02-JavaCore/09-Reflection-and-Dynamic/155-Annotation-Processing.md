```yaml
Difficulty: Hard
Prerequisites:
  - 151-Annotation
  - 154-Meta-Annotations
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Dành cho Senior/Architect, chuyên sâu về tối ưu hiệu năng)
Production Importance: High (Công nghệ cốt lõi đứng sau Lombok, MapStruct, Dagger)
Java Version:
  - Java 6 (Pluggable Annotation Processing API - JSR 269)
```

# 155 - Cỗ Máy Sinh Code Compile-Time (Annotation Processing) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Chúng ta đã biết Reflection dọn đường cho Framework bằng cách Quét Dấu Mộc lúc Runtime (Lúc app đang chạy). Nhược điểm chí tử của Reflection là **Quá Chậm!** Tốn CPU, ném lỗi `Exception` lèm nhèm lúc đang phục vụ Khách hàng thay vì bắt lỗi ngay lúc Code.
Vậy làm sao Lombok có thể Tự động sinh ra Hàm `get/set` MÀ KHÔNG LÀM CHẬM APP ĐI MỘT NANO-GIÂY NÀO? Làm sao MapStruct sinh ra Code Đổi Dữ Liệu mượt mà?
Họ dùng **Annotation Processing (Trình Xử Lý Chú Thích Lúc Biên Dịch)**.
Kết thúc bài học, bạn sẽ hiểu được Cơ chế Móc Nối (Hook) vào Trình Dịch `javac`, Vòng đời xoay tua sinh File Động (Rounds), và Quyền Năng Tối Thượng: Chuyển toàn bộ Gánh nặng CPU từ Lúc Chạy (Runtime) Về Lúc Build (Compile-time).

## 2. API Pluggable Processing Là Gì? (JSR 269)

Từ Java 6, Oracle cung cấp một "Cửa Hậu" hợp pháp cho Trình biên dịch `javac`. Khi bạn gõ phím `javac` (hoặc Bấm Nút Build trên IDE), thay vì dịch cái rụp ra `.class` luôn, Máy dịch sẽ dừng lại hỏi:
*"Ê, có Anh Thợ Máy (Processor) nào muốn Đọc các Ký Tự `@` trên Code Không? Đọc xong các anh Cứ Viết Ra Thêm Code Mới Đi, Viết Xong Tui Biên Dịch Nốt Cho!"*.

**Cơ chế hoạt động (Vòng Lặp Rounds):**
1. **Round 1:** Trình dịch gom TẤT CẢ các Annotation có trong Source Code của bạn. Giao cho Bộ xử lý Processor của Framework.
2. **Processor làm việc:** Nó Đọc thấy chữ `@Builder`, Nó Lấy Kính Phân Tích (Elements API - Tương tự Reflection nhưng dùng lúc dịch) quét cấu trúc Class. Rồi Nó Tạo ra một File Java mới toanh tên là `UserBuilder.java` Lưu Xuống Đĩa!
3. **Round 2:** Trình dịch Dịch Nốt cái File Mới Đẻ Đó.
Quá trình này Lặp Đi Lặp Lại cho đến khi Không có File Mới nào được sinh ra nữa.

**Luật Thép Giới Hạn Của Bộ API Chính Quy:**
Bạn **CHỈ ĐƯỢC TẠO RA FILE MỚI** (Generate new files). Bạn **KHÔNG ĐƯỢC PHÉP SỬA CHỮA CODE CŨ** trong file hiện tại (Không được nhảy vào file `User.java` để chèn thêm hàm `setAge()`).
*(Đó là lý do MapStruct hay Dagger2 bắt bạn dùng Interface, rồi nó Tự Sinh ra 1 file Impl Khác mới toanh chứa logic. Vậy Lombok làm sao Xóa Luật Thép này mà nhét hàm `get/set` Trực Tiếp Vào File Gốc? Đọc Mục 4 Phân tích Lỗ Hổng Hắc Ám Của Lombok!)*.

## 3. Khởi Dựng Một Processor (AbstractProcessor)

Để làm Thợ Máy Đứng Chặn Cửa Trình Dịch, bạn kế thừa Lớp `AbstractProcessor`:

```java
// Báo Cho Javac Biết: "Tao Chỉ Quét Thằng Nào Dán Chữ @KiemTraQuyen Thôi Nha!"
@SupportedAnnotationTypes("com.project.KiemTraQuyen") 
// Báo Phiên Bản Đọc
@SupportedSourceVersion(SourceVersion.RELEASE_8)
public class KiemTraQuyenProcessor extends AbstractProcessor {

    @Override
    public boolean process(Set<? extends TypeElement> annotations, RoundEnvironment roundEnv) {
        
        // 1. Quét Cục Dò Tới Từng Khúc Trút Bị Dán Dấu Mộc
        for (Element element : roundEnv.getElementsAnnotatedWith(KiemTraQuyen.class)) {
            
            // Nếu Mảng Khúc Đáy Thằng Ngu Nào Dán Mộc @ Này Lên Class (Thay Vì Bắt Dán Field)
            if (element.getKind() != ElementKind.FIELD) {
                // BẮN LỖI ĐỎ CHÓT MÀN HÌNH BIÊN DỊCH TRỰC TIẾP TẠI DÒNG LỖI BẰNG MESSAGER
                processingEnv.getMessager().printMessage(
                    Diagnostic.Kind.ERROR, 
                    "Dấu Này Chỉ Được Dán Cột Field Chứ Gắn Vô Khung Này Bể Máy Ảo!", 
                    element
                );
            }
            
            // NẾU HỢP LỆ: DÙNG JAVAPOET (Thư viện) VIẾT SINH RA FILE .JAVA CỨNG LƯU ĐĨA CỨNG!
        }
        return true; // Khẳng định Chặn Đuôi Báo Cáo Xong Nhiệm Vụ!
    }
}
```

## 4. Bí Mật Đen Tối Trái Pháp Luật Của Lombok

Định Luật Vàng Java JSR 269 Khẳng Định: *Không Được Sửa File Source Cũ*. Vậy Bằng Phép Bùa Ngãi Nào Lombok Có Thể Đâm Chọt Các Hàm Báo Kéo Khúc `getter`, `setter` Ngầm Lặng Điền Thẳng Vào Cái Cấu Trúc Khối Code Lớp Cũ `User.class` Bằng Dấu Mộc `@Data`?
**Bởi Vì Lombok Dùng Phép Hack Xuyên Trục AST (Abstract Syntax Tree)!**
Khi Compiler Javac Quét Lớp File Bọc Đọc Lên Chữ Thành Một Cái Sơ Đồ Cây Cú Pháp (AST). Lombok Lợi Dụng Kẽ Hở Cấu Trúc Lõi Của 2 Trình Javac Khúc (Oracle) Và ECJ Khúc Nháy (Eclipse Compiler) Không Có Bức Tường Lửa Ngăn Bảo Vệ Cái Cây Này. Nó Lấy Công Cụ Type Của Chính Nội Bộ Trình Dịch Đắp Thêm Khúc Nút Rễ Cành Hàm Mới Vô Trực Tiếp Cái Cây Phôi Nháp Đó Lúc Chờ Dịch.
Điều Này LÀ TRÁI LUẬT HOÀN TOÀN (Non-Standard Hack). Nó Khiến Lombok Liên Tục Bị Gãy Bể Mỗi Khi Java Ra Bản 9, 10, 16 Trút Mới Vì Khung Rễ Compiler Nội Bộ Đổi Khớp Lõi Thay Dây Ống Áp Suất Buộc Nó Phải Mò Bản Vá Cập Nhật!

## 5. Time & Space Complexity (Quyền Năng Cắt Rỗng Tầng Chạy)

- **Runtime Complexity (Lúc App Chạy):** SỰ SANG TRỌNG VƯỢT BẬC! Tốc Độ `O(1)`. Chẳng Khác Gì Bạn Tự Gõ Tay Những Dòng Code Đó. Không Khúc Đi Chậm Tra Phản Xạ Nào Nhận Khúc Tầng Gọi Code Đều Nằm Thẳng Cánh Mượt Trơn Tuyệt Đối Chống Lỗi. Gánh Nặng Space Memory Hoàn Toàn 0 Lỗ (Không Đẻ Biến Reflection Rác Cấu Tạo Memory Leak Nổi Ám).
- **Compile-Time Complexity (Lúc Build Nén):** Bị Đẩy Kéo Lùi Giảm Sút Do Javac Phải Khởi Dậy Trực Kéo Quét Nén Chữ Các Đóng Lặp Trục Round Vòng Quanh Đợi Code Sinh Viết Trả Ngược Xuống Ổ Đĩa Phân Dịch Hồi Mới Lần 2 Kéo Lượt Nút O(N * Số Lượng Mộc Báo Lấp Sinh Code). Thời Gian Build App Khởi Dậy Báo Tốn Lâu Hơn Tí Kịp Dễ Hụt.

## 6. Interview Questions

**1. [Kiến Trúc] Trong Khúc System Design Báo API Chuyển Mạng (DTO Mapping), Theo Em Nên Cấu Khuyên Chọn Dùng Thằng Framework MapStruct Hay Thằng ModelMapper Để Nặn Chép Dữ Liệu Giữa Khúc Entity Database Trút Lên DTO Kéo Web Trả Khách Hàng Nhanh Lẹ Nhất Trục Bọc Bảo Vệ Nhịp? Tại Sao?**
- **Mục đích:** Sàng Lọc Kỹ Sư Cấu Trúc Kiến Thức Hiệu Năng Ảo Kéo Lõi Và Mã Code Sinh Tĩnh Cứng Thép.
- **Giải thích / Trả lời:** Điểm Chết Tử Huyệt Phân Ranh Giới Chọn MapStruct 100%! ModelMapper Bọc Chạy Dựa Trọn Mạch Kéo Bằng Reflection Lúc Runtime Dò Tìm Gắn Biến Dấu Tên Rút. Tốc Độ Rất Ảm Đạm Khi Chạy Tới 1 Triệu Transaction Map Hút Lệch Bể Kéo Cú Lỗi Đụng Exception Cấu Dây Hụt Rất Mệt Rủi Chảy Lệ. MapStruct Xây Dựng Rễ Lắp Thuộc Tính Bằng **Annotation Processing**. Nó Quét Xong Tự Dựng Code Sinh 1 File Lớp Lõi Dịch Viết Cứng Cụ Thể (Toàn Hàm Trút Thủ Công Biến Set Gọi Hàm Khống Tên Bằng Phím Tĩnh Rõ Rệt O(1) Tốc Độ Nhanh Gấp 10 Tới 20 Lần Reflection Hủy Tầng Chạm Văng Lỗi). Vừa Build Thấy Gõ Chữ Typo Cái Báo Lỗi Ngay Cấu Khúc Đục Mất Nền Code Compile Khỏi Đợi Lên Runtime Rác Rụng Chết.

**2. [Mã Nguồn] Biến API Bị Gạch Báo Rác Của Khúc Annotation Processor, Lúc Em Gọi Dùng Công Cụ In Log Thông Thường Bằng `System.out.println("Quét Thấy Lỗi Rút")`. Kết Quả Em Thấy Màn Hình Báo Build Nặng Đóng Ru Ru Im Lặng Khúc Dịch Kéo Tới Không Lên Tiếng Khúc Gì Hụt. Sai Điểm Thất Thoát Ở Đâu Để In Chữ Phun Báo Cáo Trong Màn Javac Mù Đen Này?**
- **Mục đích:** Đập Trúng Vết Khắc Phân Phối Dụng Cụ Bọc Dưới Vùng Kernel Rỗng Trình Dịch Khác Báo Màn Khách.
- **Giải thích / Trả lời:** Trái Mạch Sự Dịch Chuyển Ánh Sáng Màn Hình Giao Diện! Lúc Bạn Viết Cái Mảng Javac Lệnh Trút Nó Đang Nằm Dưới Ruột Không Khởi Mạch Bắn Vào Ống Xả Màn JVM Bình Thường Lớp Gọi Out Nữa Khúc Cấp Bể Code Mất Mắt Dõi Máy. Lập Trình Phân Bộ Processor Phải Dùng Khúc Gọi Tool Môi Trường Dịch `processingEnv.getMessager().printMessage(...)`. Kéo Mảnh Lệnh Gọi Này Dùng Bơm Cú Lỗi Báo Tia Ngắn Mực Vàng Chéo Khắc Dòng (Warning Khống Báo Code Hay Lỗi Khóa Báo Error Ngưng Đứt Mạch Chết Ngang Compile Cụt Máy Cảnh Ảo Sụp Đỏ Màn Chặn Hụt!).

**3. [Khái Niệm] Khi Khai Rút Bùa Đáy Tịch Biên Dịch Dọn Giấy Sinh Code Này, Em Chốt Phải Khai Khóa Cờ Tuổi Thọ @Retention Bằng Gì Khống Để Phá Sáng Đánh Trúng Nhiệm Vụ Nó? Có Cần Kẹp RUNTIME Không Hay Mất Lợi?**
- **Mục đích:** Tích Hợp Kéo Chuẩn Kiến Thức Giao Lớp Bài 154 Vừa Dạy Chạy Dưới Ảo Rỗng Đáy Màn Tối Ưu Code Cấu Tĩnh.
- **Giải thích / Trả lời:** HOÀN TOÀN KHÔNG CẦN CHẤT THÊM RUNTIME Khúc Gì Cả. Vị Thần Diệu Cốt Đóng Trọn Quyền Thống Trị Sinh Code Kéo Dòng Này Hoạt Động Xong Mạch Khép Ở Tầng Khác Phủ Compiler Quét Dò Khởi Dậy Trực Diện Lắp Sinh Class Đi Thẳng! Lệnh Tối Ưu Đẹp Nhất Là Căn Giá Kéo Cột Lưu Lớp `@Retention(RetentionPolicy.SOURCE)`. Tờ Giấy Tự Bốc Cháy Tàn Lụi Liền Khúc Dịch Rút Xong. Nó Giải Quyết Mọi Áp Dụng Lấp Kéo ByteCode Ám Ngầm Rác Nặng Nền Trút Gọn Chữ Chết Ảo! Trừ Phi Mạch Annotation Này Đội Bức Dấu Trọng Lót Cần Vừa Sinh Code Vừa Lúc Rung Lên Cục Cột Hút Runtime Mới Đành Ép Giao Sống Dài Kiếp Trải Khúc.

## 8. Exercises

- **Xây Xưởng Trút Khởi Đầu Đánh Cáo Chứa Hàm Đè Sinh Mạch Kép Builder (Mini Lombok Builder Tĩnh Cứng Khống Thép):**
  1. Tạo Ra Text Dưới Ổ Đĩa Tên Một File Annotation Sáng Gắn Bùa Hụt `@TaoBuilder` Rỗng Element.
  2. Bật Tạo Khúc Lớp Trình Xử Lý `BuilderProcessor extends AbstractProcessor`. Xắn Khúc Khắc Trút Đáy `process`. Gỡ Sợi Dây Element Đi Tìm Thằng Class Bị Dán Chữ Mã Dấu. Moi Tên Khúc Các Biến Bên Trong.
  3. Dùng Trí Óc Viết Nặn Sống Bằng String (Hoặc Cài JavaPoet Khuyên Dùng Cắt Dòng Văng Error). Đóng Câu Dòng Chữ File Chứa Đoạn Gõ: `public class TênLớpBuilder { private int age; public TênLớpBuilder age(int val) {this.age = val; return this;} }`. Trút Kéo Nhả Lưu Vào Khúc API Viết Xuống Mạch Ổ Cứng Sẵn Dọn Code Mới Gấp Gọn Mảnh Mới.
  4. Lệnh Khống Bật Javac Tích Code Chạy Trút Nhận Ra Máy Vừa Dịch Xong Có Khúc Class Builder Rơi Rớt Thừa Ra Sẵn Mạch Ngọt Trơn Đẹp Đẽ Xài Trượt O(1)! Đỉnh Cao Làm Tool.

## 9. References & Cross References
- **See Also:** [154-Meta-Annotations.md](154-Meta-Annotations.md).
- **Prerequisites:** Sự Am Hiểu Chắn Chắc Chướng Ngại Phân Vòng Đời Trình Dịch Compiler JVM Tĩnh Compile-time VS Runtime Chảy Code Đáy.
- **Official Documentation:** [Annotation Processing Tool (Oracle)](https://docs.oracle.com/javase/8/docs/api/javax/annotation/processing/Processor.html).
