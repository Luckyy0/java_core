```yaml
Difficulty: Basic
Prerequisites:
  - OOP Cơ bản
  - 146-Reflection (Tùy chọn, để hiểu cơ chế Runtime)
Estimated Reading Time: 20 min
Estimated Practice Time: 10 min
Interview Frequency: Medium (Thường hỏi về bản chất của Annotation là gì)
Production Importance: High (Chữ '@' xuất hiện dày đặc trong mọi Framework Java)
Java Version:
  - Java 5
```

# 151 - Dấu Mộc Đóng Dấu (Annotation Overview) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu bạn đã từng dùng Spring Boot, Hibernate, hay đơn giản là code Java Core, bạn chắc chắn đã nhìn thấy những từ bắt đầu bằng dấu `@` như `@Override`, `@Entity`, `@Controller`, `@Autowired`.
Chúng được gọi là **Annotation (Chú Thích / Đánh Dấu)**.
Nhưng nếu bạn nghĩ Annotation có khả năng "Thực thi Lệnh" (Ví dụ nghĩ rằng `@Autowired` tự biết đi lấy dữ liệu bơm vào) thì bạn ĐÃ SAI LẦM HOÀN TOÀN!
Kết thúc bài học, bạn sẽ hiểu thấu bản chất Đứng Im Của Annotation. Nó chỉ là 1 Dấu Mộc (Metadata). Bạn sẽ phân biệt được 3 Tầng Lớp những Kẻ Đứng Ra Xử Lý cái Dấu Mộc này (Compiler, Build Tool, và Runtime).

## 2. Annotation Bản Chất Là Gì? (Kẻ Vô Hại)

**Định Nghĩa Thép:** Annotation là Siêu Dữ Liệu (Metadata - Dữ liệu mô tả về Code). Nó CUNG CẤP THÔNG TIN VỀ CHƯƠNG TRÌNH, nhưng nó **KHÔNG PHẢI LÀ MỘT PHẦN CỦA LOGIC CHƯƠNG TRÌNH ĐÓ**.
Nghĩa là: **BẢN THÂN ANNOTATION KHÔNG THỰC THI BẤT CỨ MỘT HÀNH ĐỘNG NÀO CẢ!**

Hãy tưởng tượng Code của bạn là một Thùng Hàng.
Bạn dán lên thùng hàng một tờ Giấy Note (Annotation) ghi chữ: **`@Dễ_Vỡ`**.
Tờ giấy note đó CÓ TỰ ĐỘNG BẢO VỆ ĐƯỢC THÙNG HÀNG KHÔNG? Không!
Tờ giấy note chỉ Đứng Im. Phải CÓ MỘT ANH NHÂN VIÊN VẬN CHUYỂN (Công cụ Xử lý - Processor) ĐỌC được tờ note đó, anh ta mới ra quyết định Bê Nhẹ Nhàng.
Nếu không có anh vận chuyển, Tờ giấy note trở thành Đồ Vô Dụng.

Trong Java, Chữ `@Autowired` đặt trên một biến KHÔNG TỰ ĐỘNG BƠM DATA. Nó chỉ Đứng Im ở đó. Lúc máy ảo chạy lên, Thằng Máy Spring Boot (Anh vận chuyển) sẽ lấy Kính Chiếu Yêu (Reflection) Đi Quét Mọi Class. Thấy Chỗ Nào Có Dán Tờ Giấy `@Autowired`, Spring Boot Sẽ Lấy Dữ Liệu Bơm Khớp Vô Đè Chỗ Đó Bằng Lệnh `field.set()`.

## 3. Ba Nhóm Độc Giả Của Dấu Mộc (Ai Là Người Đọc Annotation?)

Tùy vào Mật Lệnh Đánh Dấu Của Từng Tờ Giấy Ký (@Retention - Học bài sau), Tờ Giấy Đó Sẽ Chỉ Tồn Tại Cho Tới Một Giai Đoạn Nhất Định Của Vòng Đời Mảng Chạy. Phân ra 3 Nhóm Người Thu Thập Kéo Ký Tự Phân Loại:

### Nhóm 1: Trình Biên Dịch (Compiler Gõ Đầu)
Những Annotation sinh ra chỉ để Báo Cáo Cho Bộ Máy Viết Dịch `javac` Của Máy Java Đọc Khi Lúc Compile Ấn Run Ở Phím.
Ví dụ: **`@Override`**.
Khi Compiler đọc thấy chữ `@Override`, nó sẽ Đi Dò Lên Lớp Cha Của Bạn Xem Có Hàm Nào Khớp Tên Chứ Không? Nếu Cha Không Có Hàm Đó Khớp. Bùm! Compiler Quăng Lỗi Chửi Trực Diện: Lập Trình Viên Đã Gõ Sai Tên Hàm Sửa, Không Có Hàm Đó Đâu!
*(Đọc xong, Compiler XÓA LUÔN Chữ `@Override` Này. Không Đem Bỏ Vào File ByteCode .class. Xong Nhiệm Vụ).*

### Nhóm 2: Các Thợ Máy Sinh Code Lõi (Build Tools / Annotation Processors)
Bạn xài thư viện Thần Thánh **Lombok** (`@Data`, `@Getter`, `@Setter`).
Bản Thân Lombok Không Chạy Ở Lúc Mảng Ứng Dụng Nổi Khởi Chạy (Runtime). Lombok Cắm Chặn Ở Lỗ Hổng Compilation. Khi Bạn Biên Dịch Dòng Dấu Báo, Trình Kéo Máy Khách Của Lombok Phân Giới Phát Hiện @Getter Bọc Mảng Khúc Mã Lớp Lên Nắm. Nó Tự Kéo Gõ Tự Viết Thêm Một Tảng Code Thô Răng Hàm Get Mới Tự Sinh Chèn Thẳng Vô File `.class`. Chứ Runtime Lúc Ứng Dụng Chạy Lên, Dấu Lệnh Đó Bay Màu Chìm Tan Đi Sạch Chẳng Thấy Mặt Đâu Mảng!

### Nhóm 3: Các Đại Cổ Máy Framework Xử Lý Động Thực (Runtime Reflection)
Nhóm Quyền Lực Nhất Xứ Dấu Tích: Tờ Note Dán Nó KHÔNG BỊ XÓA Ở Lớp `Compiler`. Nó Sống Sót Đóng Khung Chèn Bay Vào Tận ByteCode Của File `.class`. Lúc App Đang Chạy Tưng Bừng, Bộ Máy Spring Đi Dò Bằng API Quét Annotation Phản Xạ.
Ví dụ: `@Entity` Của Hibernate. `@Controller`, `@RequestMapping("/api")` Của Spring Mạng Web. Mảnh Mã Tìm Rà Này Trông Tròn To Kéo Sóng Khúc Reflection Giật Gọi Dây Ống Mới Dựng Đứng Spring Bean Báo Controller Nằm Giao API Đường HTTP!

## 4. Time & Space Complexity
- Cấp Bậc Giải Thuật Bôi Annotation Tĩnh Hoàn Toàn Tốn Space Cost Khung Text Rỗng `0` Khi Dịch Compile. Tốc Độ Dội Thời Gian Đọc Chỉ Lướt Chậm Khi Spring Vận Dụng Quét Khởi Động Reflection Bằng Khúc Kéo Chặn Mạch Lúc Khởi Đầu (App Booting Đứt Tốn 10 Giây Khởi Server Chỉ Vì Đi Dò Tìm @ Bọc Xóa). Lúc Hàm Web Chạy Thì Trục Map Quét Code Lặp Lại Gốc Tìm Controller Rất Chậm Lại Quét Reflection Tìm Hàm O(1) Tốc Cache Lưu Bộ Đệm. Không Mất Gánh Nặng Runtime Nhỏ Mòn.

## 5. Interview Questions

**1. [Khái Niệm] Khi Có Đứa Em Junior Nói Rằng: "Cái Annotation `@Transactional` Thần Thánh Gê, Nó Tự Động Kéo Bật Hàm Báo Transaction Trái Lên Start Dưới Cột Đáy DB Xong Commit Chặn Đứt Cấu Trúc Khối Chống Lỗi Giao Dịch, Tự Khắc Phục Sinh Khúc RollBack Bắt Ngoại Lệ Luôn!" Em Hãy Chỉnh Cho Cháu Nó Ngộ Giác Ngộ Ra Sự Thật Về Việc Lệnh Hoạt Động Khúc Ảo Annotation Là Sao Giúp Nó Giải Hiểu Vòng Code Chìm?**
- **Mục đích:** Đập Nát Tư Duy "Ma Thuật Tự Có Mảng Của Lính Mới Annotation".
- **Giải thích / Trả lời:** Annotation Nằm Đó Vô Dụng! Kẻ Thực Sự Mở Transaction, Try/Catch Văng Giao Dịch Ra Đĩa Là SPRING AOP (Aspect-Oriented Programming). Spring Đi Quét, Dò Trúng Bức Hàm Của Thằng Này Bị Đóng Cái Tờ Bùa `@Transactional`. Lập Tức Spring Lấy Vải Màn (Dynamic Proxy - Nhóm Sắp Học Sau) Đè Bọc Quanh Cái Lõi Code Thằng Hàm. Gắn Nối Mệnh Lệnh Khởi Lên Trên Đầu Hàm Trước Lệnh Và Kéo Phanh Lỗi Cột Xuống Chân Sau Hàm Cốt. Bùa Chú Chỉ Là Dấu Báo Cáo Yêu Cầu Cho Đội Quân Phía Sau Đứng Dậy Trút Code Bọc Giáp Nhồi Vô Chứ Tự Bùa Không Chặn Máu Đứt Lõi Kéo Code Tự Trải Lên Nó Tự Được! 

**2. [Mã Nguồn] Biến API Bị Gạch Tội Kéo Lỗi Nếu Em Xài Đóng Gói `@Deprecated` (Cáo Phó Bỏ Đi Tới). Dấu Mộc Này Của Cha Gốc Java Có Thuộc Dạng Nào Trong 3 Kẻ Thù Trình Độ Xử Lý Trọng Code Nhất Nằm Báo Lệnh Nhau Ở Đầu Lúc Dò Phân Trúc Bảng? Cầm Báo Trả Lỗi Gì Khi Gõ?**
- **Mục đích:** Sàng Lọc Ký Mã Lõi Cơ Bản Java Annotation Build-in Gắn Xưa.
- **Giải thích / Trả lời:** Đó LÀ Kẻ Của Nhóm 1: Trình Dịch Compiler Javac Rà Kéo Đánh.
Khi Compiler Quét Thấy Dòng Của Bạn Chọt Gọi Đến Thằng Object Bất Hạnh Bị Treo Bảng Đòi Cắt Hết Chết Code (Deprecated). Compiler Javac Không Sát Hại Ứng Dụng Code Văng Báo Error (Vì Hàm Đang Chưa Xóa Nằm Đâu Đó Kịp). Nó Chỉ Phóng Cột Một Phát Tia Cảnh Cáo Khống Mạch Vàng Dội Màn (Compiler Warning). Đội Kỹ Sư Phát Triển Nhìn Biển Kháng Code Cần Đè Sửa Tương Lai Gần Khác Đỡ Cút Lỗi Rớt API Mạng Xóa Rỗng Cũ. IDE Intellj Nó Dựa Bảng Compiler Này Đè Bút Xóa Gạch Ngang Nút Tên Báo Bồi Màu Khung Gạch Mờ Xám Lệnh Bạn Biết Nguy Trút Khống Cú Dùng Trật Ống.

## 6. Exercises

- **Hãy Cầm Dấu Mộc Đè Hàm Dẹp (Code Vô Vi Hành Thiện Khúc Tự Trọng):**
  1. Tạo Ra Text Dưới Ổ Đĩa Tên Một File Lớp `HackerCode`. Viết 1 Hàm `public void runSuperFast()`. Lấy Cây Bút Gõ Nhẹ Nhàng Bảng Phép Thuật Gắn Bùa Hụt `@Deprecated` Đè Lên Trán Của Hàm Đó.
  2. Tại Khối Lệnh Hàm Main Chỗ Lõi Ngoài Kêu Trút Khởi Đầu Gọi `HackerCode hc = new HackerCode(); hc.runSuperFast();`. Lập Tức Thấy Trình Gõ Text Code Báo Văng Cái Đóng Sát Hình Báo Chữ Chéo Rút Bị Đánh Hủy! Lệnh Code Code Xưa Warning Compile Nhưng Run Chạy Máy Phép Vẫn Bắn Ra Dấu Rực Rỡ Giao Chữ Test Chữ Bình Bình Ổn Ngầm Bất Chấp Cảnh Lập Trình Lời Nguyện!

## 7. References & Cross References
- **See Also:** [152-Built-in-Annotations.md](152-Built-in-Annotations.md), [153-Custom-Annotations.md](153-Custom-Annotations.md).
- **Prerequisites:** OOP [38-Inheritance.md](../03-OOP/38-Inheritance.md) Hiểu Hàm Đè Override Lập Rút.
- **Official Documentation:** [Annotations (Oracle Tutorials)](https://docs.oracle.com/javase/tutorial/java/annotations/index.html).
