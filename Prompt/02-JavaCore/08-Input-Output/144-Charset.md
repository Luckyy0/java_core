```yaml
Difficulty: Medium
Prerequisites:
  - 143-Character-Encoding
  - 138-Buffer
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Thường hỏi về Default Charset và cách trị Lỗi Bể Chữ)
Production Importance: High (Tránh Lỗi Font chữ trên các Môi trường Triển khai khác nhau)
Java Version:
  - Java 1.4 (NIO Charset)
  - Java 7 (StandardCharsets)
  - Java 18 (Cập nhật Mặc định UTF-8 Vĩ đại)
```

# 144 - Bộ Xử Lý Bảng Mã (java.nio.charset.Charset) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Ở Bài 143, chúng ta đã thấu hiểu nỗi đau rách nát của việc Sai Bảng Mã. Vậy trong Java, Lớp (Class) nào nắm giữ Quyền Lực Dịch Thuật giữa Thế Giới Nhị Phân (Bytes) và Thế Giới Ký Tự (Chars)?
Đó chính là Lớp **`java.nio.charset.Charset`**.
Kết thúc bài học, bạn sẽ vứt bỏ thói quen code String Tên Bảng Mã (ví dụ `"UTF-8"`) đầy rủi ro, nắm vững Lớp `StandardCharsets` thần thánh, và học cách Bẻ Gãy lỗi Chết Người khi Triển khai Code trên Đám Mây (Cloud) do sự lấp liếm của Hệ Điều Hành Khác Nhau sinh ra. Bạn cũng sẽ làm quen với Cặp Bài Trùng Encoder/Decoder dành riêng cho lập trình Mạng Mức Độ Thấp.

## 2. Kẻ Dịch Thuật (Charset) & Nỗi Đau Gõ Tên

Trước Java 7, nếu bạn muốn mở một File bằng Bảng mã UTF-8, bạn phải truyền MỘT CHUỖI TÊN (String) vào Constructor:
```java
// KỶ NGUYÊN BÓNG TỐI (TRƯỚC JAVA 7)
try {
    // Ép Chuỗi Ký tự thành Mảng Byte Bằng Tên Bảng Mã
    byte[] data = "Hello".getBytes("UTF-8"); 
} catch (UnsupportedEncodingException e) {
    // 💥 NỖI ĐAU: Bạn BẮT BUỘC phải Catch cái Lỗi chết tiệt này!
    // Vì Trình Biên Dịch Sợ bạn gõ nhầm chữ "UTF-8" thành "UTF_8" hay "UT-8".
    // Nó bắt bạn Xử lý Trường hợp Lỡ Máy ảo Không hỗ trợ Bảng mã đó.
}
```
Việc gõ Chuỗi (String Typo) cực kỳ Dễ Sai Lỗi Chính Tả. Và bắt buộc Try-Catch làm Code lồi lõm rườm rà.

**ÁNH SÁNG JAVA 7 (`StandardCharsets`):**
Oracle tạo ra một Lớp chứa Hằng Số Cứng (Constants). Đã là Hằng Số thì KHÔNG BAO GIỜ GÕ SAI CHÍNH TẢ ĐƯỢC (IDE sẽ báo Đỏ ngay). Và KHÔNG CẦN BẮT LỖI Exception nữa!
```java
// KỶ NGUYÊN ÁNH SÁNG (TỪ JAVA 7)
byte[] data2 = "Hello".getBytes(StandardCharsets.UTF_8); 
// Sạch Sẽ, Không Cần Try-Catch Dư Thừa!

// Lớp này còn Cung Cấp Đầy Đủ:
StandardCharsets.US_ASCII
StandardCharsets.ISO_8859_1
StandardCharsets.UTF_16
```
👉 *Luật Bất Di Bất Dịch: Từ nay về sau, TUYỆT ĐỐI KHÔNG dùng Chuỗi Cứng `"UTF-8"` trong Code I/O. Phải Dùng `StandardCharsets`!*

## 3. Thảm Họa `Charset.defaultCharset()`

Đây là Quả Bom Nổ Chậm Kéo Dài 20 Năm của Lịch Sử Lập Trình Java!
Nếu bạn xài các Lớp IO mà QUÊN không truyền Bảng Mã vào (Như `new FileReader("text.txt")` hay `"Hello".getBytes()`). Máy Ảo Java sẽ lén lút Chữa Cháy cho sự lười biếng của bạn bằng cách Đi Lấy **Bảng Mã Mặc Định Của Hệ Điều Hành (`Charset.defaultCharset()`)**.

- Bạn Coder xài Macbook (Linux/Mac). MacOS dùng Bảng mã Mặc Định HĐH là **`UTF-8`**. Bạn Test code Thấy In Tiếng Việt Ra Đẹp Lung Linh. Chốt File!
- Cậu Bạn Khác Mang Code Của Bạn Về Máy Windows. Máy Windows Của Tỷ Phú Bill Gates Dùng Bảng Mã Cổ Đại Của Hãng Là **`Windows-1252`** (Hoặc CP-1258 cho tiếng Việt lồi lõm). Máy Java Chạy Lên, Gọi Bảng Mặc Định Khốn Nạn Đó Ra Dịch. BÙM! Toàn Bộ Ứng Dụng Bể Nát Lỗi Hình Ô Vuông Dấu Hỏi Ký Tự Rác Văng Đầy!

**Sự Cứu Rỗi Cuối Cùng (Java 18 JEP 400):**
Mãi Đến Tận Phiên Bản Java 18 (Năm 2022). Oracle Mới Chính Thức Thừa Nhận Sai Lầm Kéo Dài Này Bằng Cú Chốt Định Lịch Sử: **ÉP BUỘC DEFAULT CHARSET CỦA MỌI HỆ ĐIỀU HÀNH TRÊN JAVA 18 ĐỀU PHẢI LÀ UTF-8!** Nó Đè Bẹp Hoàn Toàn Tùy Chỉnh Của Hệ Điều Hành Dưới Gốc. Kỷ Nguyên Bể Chữ Do Quên Tham Số Kết Thúc!

## 4. Bộ Dịch Chuyên Sâu (CharsetEncoder & CharsetDecoder)

Với Lập Trình Viên Bình Thường, gọi `.getBytes(StandardCharsets.UTF_8)` là Đủ Hạnh Phúc.
Nhưng Với Kỹ Sư Lập Trình Mạng (Java NIO - Selector), Ta Bơm Lên Từ Card Mạng Là Một `ByteBuffer` Khổng Lồ. Ta Muốn Dịch Nó Sang Chữ Để Hiểu Khách Hàng Gửi Cái Gì (`CharBuffer`).

Trong quá trình Dịch, Khách Hàng Có Thể Cố Tình Gửi Mã Nhị Phân Lỗi (Malicious Bytes).
Lớp **`CharsetDecoder`** Cung Cấp Sự Kiểm Soát Sinh Sát Trực Tiếp Với Đống Rác Bị Lỗi Này.

```java
Charset charset = StandardCharsets.UTF_8;
CharsetDecoder decoder = charset.newDecoder(); // Máy Dịch

// Lập Trình Cờ Kiểm Soát Khi Gặp Lỗi (Quan Trọng Nhất Đám Máy Dịch Này)
// CodingErrorAction.REPLACE: Thay Ký Tự Lỗi Bằng Dấu Hình Vuông Dấu Chấm Hỏi Đen 
// CodingErrorAction.IGNORE: Lơ Đi, Vứt Bỏ Mảnh Lỗi
// CodingErrorAction.REPORT: Ngừng Mày Dịch Lại Ném Bắn Exception Ngay Tức Khắc Để Ngăn Hacker (Bảo Mật Max).
decoder.onMalformedInput(CodingErrorAction.REPORT);
decoder.onUnmappableCharacter(CodingErrorAction.REPORT);

ByteBuffer byteBuffer = ByteBuffer.wrap(new byte[]{ (byte)0xFF }); // Mã Sinh Lỗi 
try {
    CharBuffer result = decoder.decode(byteBuffer);
} catch (CharacterCodingException e) {
    System.out.println("Tóm Cổ Được Chữ Bể! Bỏ Qua Cấm Đọc Phá RAM!");
}
```

## 5. Time & Space Complexity
- Cấp Bậc Giải Thuật Của UTF-8 Giải Nén Bằng `CharsetDecoder` Hay Hàm Shortcut `String.getBytes()` Đều Tốn Kém Cấu Trúc Khối `O(N)` CPU Xử Lý. Sức Chạy Chầm Chậm Của Dây Chuyền Tra Bảng So Ký Là Gánh Nặng Dài Của Máy Chủ Web JSON/API Chuyển Số Text Lặp Đi Lặp Lại. Về Phần Không Gian Space, Lượng Tốn Lập Gấp Gấp Đôi Memory `O(2N)` Do Biến 1 Cục Char 16-Bit Qua Dữ Liệu String Ép Lại Mới Gửi Lên Đóng Mạch Phồng Biến Buffer Đôi Song Hành Lăn Ngang Nhau Trước Khâu Giải Ngủ Rác Dọn Đi Ngầm (Gắn Lỗi Memory Leak Cục Bộ Nhất Xứ)! 

## 6. Interview Questions

**1. [Kiến Trúc] Trong Khi Khởi Tạo Kết Nối Chuyển Database Bằng JDBC URL Mạng. Dân Pro Hay Gắn Kẹp Cờ Sóng `?useUnicode=true&characterEncoding=UTF-8` Bào Chặt Ở Đuôi Mảng Tên DB. Tầm Quan Trọng Chữ Bọc Khóa Này Bóp Mạch Bug Ở Bước Nào Kép Lồng Nhau 2 Hệ Cơ Sở Dữ Liệu SQL Và Java JVM?**
- **Mục đích:** Sàng Lọc Kỹ Sư Cấu Hình Cơ Sở Kết Nối Rớt Bể Rác Chữ Do Quên.
- **Giải thích / Trả lời:** Điểm Chết Tử Huyệt Giữa Driver Giao Nối Mạng. Do Máy MySQL Server Hay Xài Chuẩn Collation Mặc Định Swedish Rác Chết Lịch Sử ISO (Hoặc Lệch Đất Vùng Ngữ). Khi Trình Lưới Dịch Charset Máy Ảo Bốc Dữ Liệu Text (Ký Tự Việt Bọc JVM Chuẩn Xịn Xò UTF-16) Xong Gọi Nạp Xả Driver Socket Xuống Dữ Liệu Thường JVM Hay Dùng Default Để Tiện Băm Text Qua Đóng Khung Bắn Network Packet Tới MySQL. Lệch Cú Khựng Bảng Mã Ngầm Này, Rớt Rác Lên Khung Cột Table VDB Tồn Hại Sâu Không Khứ Gỡ, Chỉnh Ra Bị Hình Sọc Ngang (Mojibake Bẩm Sinh Gốc Tới Rễ Rách Table). Gắn Khóa Đó Lên URL Bẻ Ép Gắn Bắt JDBC Trùm Mền 1 Bảng Áp Đều Máng Giao Khớp UTF-8 Từ Đáy Socket Áp Vào!

**2. [Mã Nguồn] Biến Thay Đổi Tính Dịch Mã Động `CodingErrorAction.IGNORE` Đè Đất Lên `CharsetDecoder` Sẽ Gây Ra Tai Hại Im Lặng Thất Thoát Như Thế Nào Cho Chuỗi Ký Tự Văn Bản Giao Lưu?**
- **Mục đích:** Phân Nhánh Kỹ Năng Quyết Định Hành Vi Báo Chế Đứt Mạch.
- **Giải thích / Trả lời:** Mạch Ignore Rút Cuộc Có Chứa Hại Ngầm Đánh Cắp Trọn Tính Trọn Vẹn Dữ Liệu Dòng Chữ (Data Integrity). Tưởng Tượng Chuỗi Text Tên Ngân Hàng Bạn Gửi Là "Tập Đoàn Hỗ Trợ 100$" Trong Đó Mạch Ký `Đ` Bị Trôi Lạc Khớp Trượt Hư Lỗi Mảng Lúc Bơm Socket TCP Cú Khớp Bể Hạt Mẻ Gãy Nhị Phân Lõng. Chế Độ Lỗi IGNORE Cứ Thế Nhắm Mắt Xóa Mất Chữ Khuyết Đi Cho Xong Ổn Lẹ Code Im Màn Vứt Không Kèn Báo Lỗi Khúc Tù Trưởng (Swallow Exception Chặn Họng Nhét Kín). Chuỗi Hồi Trả Nhận Bọc Ngược Lại Đổi Sai Khuyết Nát Văn Ý Ra Khách Gây Mất Giá Trị Đơn Tiền Trầm Trọng Bể Data Ẩn Rất Nát. BẮT BUỘC Đa Phần Dự Án Đụng Ký Lỗi Khung Server Khuyên Xài Chế REPORT Đập Nát Ném Lỗi Không Nâng Bước Cho App Cứu Code!

**3. [Khái Niệm] Đồ Thị Tiêu Điểm Xoay Đèn (Byte Order Mark - BOM) Đầu Khúc Các Tập Tệp Chứa Đuôi Code .TXT Sinh Ra 3 Cái Kí Tự Lạ Ngoằn Nghèo Dưới Màn Hình Đầu Đọc. Đó Là Bảng Ký Hóa Hiện Tượng Gì? Có Cách Nào Gỡ Khỏi Java String Không Cho Nuốt Hút Rác Vào List Thơ Đọc Nạp Code Đầu Dòng Máy Báo Lỗi Logic Format Json Lùi Bị Hổng Vách?**
- **Mục đích:** Đặc Tính Tiềm Năng Mạch Khúc Ảo Bắt Mắt Ám Ánh 1 Ký Tự Phế Tích Hệ WIN.
- **Giải thích / Trả lời:** Đó Là Trò Mèo Ác Ý Của Notepad Windows Tỷ Phú Cũ Lắp Gắn Lên Đầu Mọi Chữ Khúc Ánh Sáng Nhận Biết Dấu Hiệu Phân Biên UTF-8 Độc Đáo `EF BB BF` Vài Byte Vô Hình Sống Ký Tự Rác Đè Khúc Tiền Môn Đầu File Cửa Mở Trú! Java Dùng FileReader Hoặc Cả Files.readAllLines Đọc Lên Chả Nể Nang Gì Kéo Luôn Cả Cục Byte Lạ Ngoằn Ngèo Chui Lên Khúc Char Của String Đầu Gây Văng Tê Liệt JSON Parse Lệch Nát Header. Khắc Phục Sinh Khúc Xoá Ngược: Mở Đọc Lên, Code Trượt 1 Phép Nén Lọc Xem Cờ `\uFEFF` Đánh Rớt Nó Cắt Hàm Chém Nhựa Rút (SubString(1)) Phẩy Chữ Đầu Dọn Rác. Xài Lâu Dần Rút File Note Tắt BOM Đi Bằng App IDE Cao Cấp Trú Thay Cho Mức Windows Chạy Giấy.

## 7. Exercises

- **Bùa Chú Bẻ Gãy Tiếng Gió (The Mojibake Generator & Corrector):**
  1. Tạo Đoạn Nén Bơm String Trái Phép Tích Đầy Gió Chữ Áp Lực Đảo `"Thử Nghiệm Mật Lệnh Đập Vỡ RAM Đẹp Mắt Nhất Tới Bến Cùng Hầm Java!!"`. Dùng Code `.getBytes(StandardCharsets.ISO_8859_1)` Phá Hoại Tạo Lỗi Bể Rác Khung Tái. Bất Ngờ Tới Khúc Quăng In Chữ Trả Ngược Xem Cục Nát Nhị Phân Ô Vuông Hiện Có Cửa Trên Màn Chắn Máy Mất Tích Không Trượt Nẻo Sóng.
  2. Dùng Tướng Đạo Cụ Giải Khúc Nhúng `new String(MảngByteNát_Ở_Bước_Trên, StandardCharsets.UTF_8);`. Chiêm Ngưỡng Cái Hàm Sai Dịch Khớp Mã Nhầm Phá Hư Dấu Khó Chữa Cứu Chút Trả Rác Lập!
  3. Từ Khóa Gỡ Phá Bí Kíp Kẹp Sửa Code Xoay Nghịch Rẽ Dẫn Chỉnh Standard Cột: Nhúng Kép Nút Char Trượt UTF_8 Đúng Rót Mạch Đầu Phá Rào Trả Chữ Hoàn Trái Lại Tinh Luyện Rực Sáng! 

## 8. References & Cross References
- **See Also:** [143-Character-Encoding.md](143-Character-Encoding.md).
- **Prerequisites:** [124-InputStream.md](124-InputStream.md), Mở Hiểu Tầm Gấp Giới Thiết Kế Chữ API Xưa Của Lịch Đạo Core String Xa Xưa.
- **Official Documentation:** [java.nio.charset.Charset (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/nio/charset/Charset.html).
