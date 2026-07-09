```yaml
Difficulty: Medium
Prerequisites:
  - 126-Reader
  - 127-Writer
Estimated Reading Time: 35 min
Estimated Practice Time: 15 min
Interview Frequency: High (Cực kỳ hay hỏi về lỗi bể Font Tiếng Việt và Emojis)
Production Importance: High (Nguyên nhân của 99% lỗi hiển thị Giao diện Người dùng)
Java Version:
  - Java 1.0 (Unicode Gốc 16-bit)
  - Java 9 (Compact Strings)
```

# 143 - Mã Hóa Ký Tự & Cú Lừa Lịch Sử Của Lớp String (Character Encoding) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Bạn có biết tại sao một cái Icon Cười (Emoji `😀`) lại có thể làm sập (Crash) vô số Hệ thống phần mềm Cũ trên Thế giới không? Tại sao `String.length()` của 1 cái Emoji Cười lại trả về kết quả là `2` chứ không phải là `1`?
Lịch sử Java mang trong mình một Nỗi Đau Hứa Hẹn sai lầm về kiểu `char`.
Kết thúc bài học, bạn sẽ phân biệt rõ ràng giữa Bảng Mã Unicode và Cách Viết Mã (UTF-8, UTF-16). Bạn sẽ giải mã được tại sao Tiếng Việt hay bị bể Font thành Ký tự Hành Tinh (Mojibake), và hiểu thuật toán siêu nén RAM (Compact Strings) giải cứu thế giới của Java 9.

## 2. Lịch Sử Bảng Mã (Từ ASCII Tới Hỗn Mang Unicode)

Máy tính CHỈ HIỂU SỐ 0 và 1 (Mã Nhị phân - Byte). Nó Không biết chữ 'A' là cái gì!
Con người lập ra **Bảng Chữ Cái (Bảng Mã)** để Gán mỗi Ký Tự Ứng Với 1 Con Số.

1. **ASCII:** Ra đời ở Mỹ. Bảng mã 7-bit (128 ký tự). Đủ chứa Chữ cái tiếng Anh A-Z, số 0-9 và vài Ký hiệu. (Chữ 'A' có mã số 65).
2. **Kỷ nguyên Mù Loà:** Các nước khác (Nga, Tàu, Việt) tự chế Bảng mã Riêng (VD: ISO-8859-1, VNI, TCVN3). File gửi từ Việt Nam sang máy Mỹ đọc sẽ bị Bể Nát Bét do sai Hệ Ánh Xạ. Hiện tượng này gọi là Mojibake.
3. **Chúa Tể Unicode:** Tổ chức Thế giới quyết định Gộp tất cả Chữ Cái trên Quả Đất (Và cả Emoji Hành Tinh) vào CHUNG 1 BẢNG MÃ DUY NHẤT có tên là Unicode. Mỗi chữ có 1 Tọa Độ (Code Point) ví dụ `U+0041` là chữ 'A', `U+1F600` là Emoji `😀`. Sức chứa lên tới Hơn 1 Triệu chữ cái.

## 3. Bản Án Thế Kỷ Của Java (Kiểu `char` 16-bit)

Năm 1995, khi Java ra đời, Bảng mã Unicode lúc đó Mới Chỉ Có Hơn 65,000 Chữ Cái.
Nhóm phát triển Java đã ra quyết định tự tin: *"Ok, Chúng ta sẽ cấp cho biến `char` kích thước 16-bit (2 Byte) Không Dấu. 16-bit chứa tối đa 65,535 ký tự, QUÁ ĐỦ ĐỂ CHỨA TOÀN BỘ CHỮ CÁI UNICODE RỒI!"*.

**Và Thế Là Java Đã Sai Hoàn Toàn!**
Vài năm sau, Unicode bùng nổ vượt con số 65,535 (Đạt Hơn 1 Triệu ký tự ở Hàng Mở Rộng, chứa Emoji, Tiếng Trung Quốc hiếm).
Cái biến `char` 16-bit nhỏ bé của Java (Vốn dĩ được định hình là chứa Đủ Mọi Ký Tự Trên Đời) BỊ VỠ TRẬN! Nó không đủ sức nuốt trôi cái Emoji có mã Vượt Qua con số 65535!

**Thuốc Giải Đau Đớn (Surrogate Pairs - Cặp Ghép):**
Để chứa 1 Cái Cười `😀` (Mã số quá to), Java bắt buộc phải CHÉM CÁI EMOJI ĐÓ RA LÀM 2 MẢNH. Mỗi Mảnh nhét vừa vào 1 biến `char`. Kỹ thuật này gọi là Cặp Ghép (Surrogate Pair).
👉 Đó là lý do Nếu Bạn gọi `"😀".length()`: Java sẽ báo Chuỗi Dài Bằng `2`! (Vì nó chứa 2 cục `char` lấp ghép lại). Cú lừa Vĩ Đại của Lớp String!

## 4. Cách Mã Hóa Thực Tế (Encoding UTF-8 vs UTF-16)

Dù Unicode cấp mã số cho mọi Chữ Cái. Nhưng lúc Lưu Ra Ổ Cứng hay Bơm Qua Mạng (Kéo Data Ghi File), ta phải dùng Cách Thức Đóng Gói Nhị Phân Nào?

1. **UTF-32:** Ngu ngốc nhất. Bất chấp Chữ Ngắn hay Emoji, Cứ Xả Đều Đặn Tròn 4 Byte ra Đĩa. Lưu file Tiếng Anh bị Phình Gấp 4 Lần dung lượng. KHÔNG AI DÙNG để Lưu Đĩa.
2. **UTF-16:** Mã Hóa Mở Rộng Của Java (Trước Java 9). Nếu là Chữ Thường (Dưới 65535), nó Ghi 2 Byte. Nếu là Emoji, nó Xả 4 Byte (Surrogate Pair).
3. **UTF-8 (Chúa Tể Web):** Vị Vua Của Sự Tiết Kiệm (Variable-Length).
   - Chữ Tiếng Anh (ASCII): Ép nhỏ xả ĐÚNG 1 BYTE Cực Kỳ Tiết Kiệm (Tương Thích Ngược Mượt Mà Lịch Sử Chạy Đẹp Kèm Mỹ Cũ Bảng Ký).
   - Chữ Tiếng Việt/Nga: Xả 2 Byte - 3 Byte.
   - Emoji Khó: Nở Ra 4 Byte.
👉 **Luật Thiết Kế Bất Di Bất Dịch:** TẤT CẢ FILE LƯU TRÊN TRÁI ĐẤT NÀY VÀ GỬI LÊN WEB ĐỀU BẮT BUỘC DÙNG `UTF-8`. KỂ CẢ BẠN ĐANG DÙNG JAVA, LÚC GHI FILE CŨNG PHẢI ĐỔI THÀNH `UTF-8`!

## 5. Dấu Mốc Lịch Sử Java 9 (Compact Strings)

Trước Java 9, Class `String` Trong Ruột của Nó Luôn Chứa 1 Cột Mảng Ký Tự `char[]` (UTF-16).
Nghĩa là Bạn Có Viết Cái Mảng Tiếng Anh Nhẹ Tênh `"Hello"`. Java Cũng Gồng Nó Lên Nhét Béo Xưng Bằng Chữ 16-bit (Mỗi Phép Chiếm 2 Bytes RAM), Bỏ Dư Đoạn Đầu Số 0 Khung Rỗng Ngu Ngốc -> Lãng Phí 50% Heap Memory Toàn Thế Giới!

**Java 9 Compact Strings Sinh Ra Cứu Rỗi:**
Oracle Xóa Sổ `char[]` Bên Trong `String`. Thay Bằng `byte[]`!
Kèm Thêm Một Cờ Đánh Dấu (Coder Flag):
- Nếu Chuỗi Chứa Toàn Ký Tự Latin-1 (Tiếng Anh Mực Nhỏ Mốc ASCII): Cờ Báo Nhỏ `(Coder = 0)`. Mỗi Chữ Chỉ Nằm Vào Khít Đẹp Đúng Tròn `1 Byte` Cực Kì Mỏng Manh Tiết Kiệm Nửa Đảo Không Gian RAM Khổng Lồ.
- Nếu Có Lọt Bất Kỳ Chữ Tiếng Việt Nào Có Dấu Chèn Bị Dính Lọt Vô: Lập Tức Bật Cờ Phồng (Coder = 1). Java Trở Lại Dùng Mạch Kép Ghép Lưỡng Byte (2 Byte - UTF16 Tương Tự) Để Trợ Chứa Chấp Data Lớn Phình Dấu Đẹp Chuẩn Chỉnh Hơn!

## 6. Time & Space Complexity
- Cấp Bậc Giải Thuật Của UTF-8 Giải Nén (Decode) Vào UTF-16 (Cho String Java Mới Hiểu) Tốn Khá Bộn `O(N)` CPU Xử Lý Dò Đoạn Code Mạch Chống Lỗi Ký Tự Hỏng (Replacement Ký Cục Hình Hỏi Dấu Đen Đầu ``). Time Này Phải Trả Cho Thư Viện IO Khi Ghi Text Xuyên Giao Mạng Ngôn Ngữ Khác.
- Mảng Bộ Nhớ JVM Của Bản Java 9 Compact Trở Lên Vắt Kiệt Tới Từng Khúc 50% RAM Máy Chủ Tầng Tiết Kiệm Dọn Rác Giảm Sức Ép Quá Giỏi Giúp Game Java Bớt Sưng Bộ Nhớ Áp Đảo Trông Rõ Giành Giựt Với Mảng Ký Trống Không Có Nghĩa Lịch Sử.

## 7. Interview Questions

**1. [Kiến Trúc] Lỗi Font Tiếng Việt Bể Chữ Hình Ô Vuông Dấu Chấm Hỏi Khó Chịu (Mojibake) Có Cơ Chế Hình Thành Từ Đâu? Cách Khắc Phục Sinh Tử Trong Dự Án Web Cũ Bằng Java Servlet Thế Nào?**
- **Mục đích:** Khảo Lý Thuyết Tách Gói Mạch Ký Encoding/Decoding Không Đồng Bộ Xuyên Nền.
- **Giải thích / Trả lời:** Nó Sinh Ra Do Hiện Tượng **Râu Ông Nọ Cắm Cằm Bà Kia** Giữa Chuỗi Mã Hóa.
Phía Server Bạn Dùng Bảng Mã UTF-8 Để Nặn Ra File Trang Web Cực Rõ (Chữ Mẹ Ví Dụ Bị Ép Dạt Ra Mảng Mã Nhị Là Lốc Byte: `C3 81`). Bạn Truyền Tới Trình Duyệt Hoặc Trạm Ổ Cứng Thư Máy Lấy Cũ Lại (Trình Chặn Nghĩ Rằng Đây Là Bảng Mã ISO-8859-1 Của Máy Tính Bàn Tầng Mỹ). Trình Duyệt Bốc Rãnh Kép `C3` Trả Trúng Chữ Của Nó Ra 1 Hình Ô Vuông Rác, Chữ `81` Ra Hình Bể Rác Chấm Hỏi! 
Khắc Phục: Lập Trình Viên Phải Liên Tục Định Rõ Chuẩn Giao Ước Bằng Kênh (Header Tức Header HTTP Kèm Explicit Mã): `response.setContentType("text/html; charset=UTF-8");`. Đừng Bao Giờ Viết Hàm Trống Không Mà Kèm Mong Máy Đứa Nào Cũng Chung Phông Mạch Giải Nén Dịch.

**2. [Mã Nguồn] Biến Biểu `char` Trong Ngôn Ngữ Bậc Lập Trình Tự Do Hướng C Có 1 Byte Mà Sang Mảnh Đất Java Sao Lại Nhảy Chỉnh Bự Tròn Mập Lên 2 Byte (16-bit)? Nó Gấp Đôi Lợi Thế Gì Xưa Cũ?**
- **Mục đích:** Cạm Bẫy Sàng Tranh Luận Lịch Sử Công Nghệ C++ Vs Java.
- **Giải thích / Trả lời:** Ngôn Ngữ Gốc Tông (C/C++) Đi Theo Chuẩn ASCII (Mỹ Thuần Chủng 7bit 8bit Nhẹ Chèn Vừa Khít 1 Byte Nâng Kép).
Thời Năm Ngàn 1995 Java Nhắm Mũi Bành Trướng Cả Vũ Trụ Tích Hợp Cho Quốc Tế Đa Châu (Nhật, Tàu Rộng Tiếng), Nên Quyết Theo Chân Bảng Đóng Mạch Unicode Trưởng Ban Đầu Ra Đời Sớm (UCS-2 Bịch To Đều 16-bit) -> 1 Char Tròn 2 Bytes Đủ Rinh Chứa Chữ Á Đông Dùng Cho Dễ. Lỗi Tiếc Sai Do Bùng Nổ Chữ Unicode Lỗ Dội Ngược Nhưng Cái Thiết Kế Bẩm Sinh Gắn Liền Máu Thịt Trọng Tâm API String Chậm Gỡ Hoài Tới Tận Bản Bức Lọc Cặn 9 Mới Quét Được Nhựa Thừa Bãi ASCII Của Máy!

**3. [Thực Chiến] Tôi Đếm Rõ Cái Hàm In Đảo Biến Đo `System.out.println("Gấu Vĩ Đại 🐻".length());` Hiện Ra Kết Quả Là 12 Ký Tự Mặc Dù Tui Đếm Cả Khoảng Trắng Là Có 11 Ký Tự! Trái Mạch Logic Lập Khối Gây Ra Vụ Giả Tạo Tràn Con Đếm Lệch Ở Đâu Vô Hình Này Ra Vậy?**
- **Mục đích:** Sửa Code Cứng Sốc Tình Đời Với Character Kéo Dài.
- **Giải thích / Trả lời:** Cái Lừa Tình Cổ Điển Nhất Lịch Sử 16-Bit Của JVM API Length Code Trượt! Cái Hình Emoji 🐻 Thuộc Tầng Mặt Vượt Trội Astral Plane Gắn Trên Két Khung Unicode (U+1F43B Dài Phình Kéo Bự Max Khung Số Lẻ Vượt 65535 Của Chuẩn Char). Máy Ảo Sẽ Chia Bẻ Mảnh Bức Cưa Thảm Con Gấu Rớt Vào Khớp Ghép 2 Lần Của Java Surrogate Lồng Chèn Băng Đôi Character Lên Lưng. Thế Nên Lỗi Đếm Hiện Ra Đứt Cụt Gấp Tăng Lên: `length() = Khúc Mảng Char`. Đừng Kêu Code Ngu! Dùng Cái Khác Bù Vào Đỉnh Cao Hơn Kế Toán Hủy Diệt Code Lọc Sai Số Dài Này Bằng Cửa Lệnh Tiên Phong: `str.codePointCount(0, str.length())` Đếm Ký Tự Theo Mắt Người Nhìn Không Thể Trượt Phát Nào Kể Cả Tảng Emoji.

## 8. Exercises

- **Mojibake Kẻ Lừa Đảo Ánh Nhìn Đẹp:**
  1. Tạo Ra Text Dưới Ổ Đĩa Tên `Target.txt` Có Chứa Cụm `"Tiếng Việt Dấu Rất Hay"`. (Giữ Bảng Encode Save As Bằng UTF-8 Đang Dùng Mực In Lên Notepad).
  2. Bật Chương Trình Java Tạo Đánh Dấu Lên `InputStreamReader` Bọc Gọi Tên Bảng Lệch Cổ Đại `StandardCharsets.ISO_8859_1`.
  3. Kéo Nước In Từng Lát Dòng In Chữ System Lên Tivi Thấy Sự Điên Rồ Sụp Đổ Font Bằng Ma Trận Ngoại Nhân Trúng Máy Hành Tinh Kéo Tới Dây Nhợ Trượt Vỡ Đứt Sâu Tận Tủy Của Trái Nổi Giận Phá Đáy Rắc Rối Đời Thật Trọn Trình Sinh Ra Giữa Máy Khác Nhau Mép! 
  4. Đổi Trả `StandardCharsets.UTF_8` Vào Cục Lệnh Nằm Của Nhịp Trên Và Hoàn Chỉnh Vị Kỷ Dịch Nhả Font Ngọt Trơn Đẹp Đẽ!

## 9. References & Cross References
- **See Also:** [126-Reader.md](126-Reader.md), [144-Charset.md](144-Charset.md).
- **Prerequisites:** [124-InputStream.md](124-InputStream.md), Mở Hiểu Tầm Gấp Giới Thiết Kế Chữ API Xưa Của Lịch Đạo Core String Xa Xưa.
- **Official Documentation:** [Character Encodings in Java (Oracle)](https://docs.oracle.com/javase/tutorial/i18n/text/index.html).
