```yaml
Difficulty: Advanced
Prerequisites:
  - 122-IO-Overview
  - Cơ chế Đa luồng (Thread cơ bản)
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extreme (Hỏi liên tục ở vòng phỏng vấn Hệ thống lớn, scale)
Production Importance: Extreme (Netty, Tomcat, NodeJS đều dựa trên lõi kiến trúc này)
Java Version:
  - Java 1.4 (NIO gốc)
  - Java 7 (NIO.2)
```

# 134 - Cuộc Cách Mạng Hiệu Năng: Tổng Quan NIO (New I/O) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Trước năm 2002, Java bị chê cười là ngôn ngữ "Chậm Chạp, Tốn RAM". Nguyên nhân lớn nhất đến từ IO cũ: Nó bắt buộc 1 Client kết nối lên Server phải có **1 Thread đứng chờ (Blocking)**. Nếu Server có 10,000 Client, Java đẻ ra 10,000 Thread. RAM nổ tung, CPU quá tải vì Context Switch. Server chết tắc thở.
Java 1.4 tung ra đòn chí mạng thay đổi thế giới: **NIO (New I/O hay Non-Blocking I/O)**.
NIO đập bỏ khái niệm Ống hút 1 chiều (Stream). Thay vào đó, nó tạo ra Đường Hầm (Channel), Thùng Hàng (Buffer) và Người Soát Vé (Selector).
Kết thúc bài học, bạn sẽ thấu hiểu nguyên lý Non-Blocking, giải mã sự vĩ đại của kiến trúc Event-Loop (Vòng lặp Sự kiện) đã làm nên tên tuổi của NodeJS và Netty, và sẵn sàng chinh phục các dự án Server tải trọng cao.

## 2. Điểm Yếu Chết Người Của Java IO Cũ (Blocking)

Tưởng tượng Nhà hàng (Server) có khách gọi món (Đọc dữ liệu Mạng):
- **Kiến trúc IO Cũ (Thread-Per-Client):** Mỗi bàn khách có riêng 1 Người Phục Vụ (Thread). Khi khách suy nghĩ chưa biết gọi món gì (Dữ liệu mạng chưa tải tới), Phục vụ phải **ĐỨNG IM ĐÓ CHỜ (Blocking)**. Không được đi phục vụ bàn khác. Nhà hàng 10,000 khách cần 10,000 người phục vụ. Phá sản!
- **Kiến trúc NIO (Non-Blocking):** Cả nhà hàng chỉ có 1 Người Phục Vụ (Single Thread). Anh ta có 1 cái Chuông (Selector). Khách nào nghĩ xong món thì Bấm Chuông. Anh ta chạy lại ghi món, đưa cho bếp. Xong LẬP TỨC đi phục vụ bàn khác (Bấm chuông tiếp theo). 1 người cân được 10,000 khách!

## 3. Tam Giác Vàng Của NIO (3 Cột Trụ)

Kiến trúc NIO xoay quanh 3 đối tượng hoàn toàn mới:

### 3.1. Kênh (Channel) - Đường Hầm Song Hướng
- `Stream` cũ là Đường 1 Chiều. (InputStream chỉ Đọc, OutputStream chỉ Ghi).
- **`Channel`** là Đường Hầm 2 Chiều (Bi-directional). Nó nối thẳng tới File đĩa cứng hoặc Mạng. Bạn có thể Vừa Đọc, Vừa Ghi trên cùng 1 Kênh.

### 3.2. Bộ Đệm (Buffer) - Thùng Container Dữ Liệu
- Ở IO Cũ, bạn gọi `read()` nó trả về biến Trực Tiếp.
- Ở NIO, Data Không Bao Giờ Trả Trực Tiếp Cho Bạn. Máy ảo bơm Data từ Kênh (Channel) **VÀO TRONG THÙNG CHỨA (Buffer)**. Bạn phải thọc tay vào Thùng chứa đó lấy dữ liệu ra. Ngược lại, muốn Ghi File, bạn bỏ Data vào Thùng, Kênh sẽ tự đẩy Thùng đi.
- Lợi ích: Lấy dữ liệu trên RAM cực nhanh, tua tới tua lui thoải mái.

### 3.3. Bộ Chọn Lọc (Selector) - Người Gác Cổng (Trái Tim Non-Blocking)
- Nó cho phép **MỘT Thread Duy Nhất** đứng canh gác Hàng Ngàn Channel.
- Kênh Mạng (SocketChannel) nào có Dữ Liệu truyền tới, nó "Báo Cáo" cho Selector. Thread lôi nó ra xử lý. Kênh nào im ắng, Thread bỏ qua đi làm việc khác. 
- Nhờ nó, Căn bệnh Tràn RAM do mở chục ngàn Thread được chữa khỏi hoàn toàn!

## 4. Cuộc Tấn Công Lần 2 (NIO.2 - Java 7)

Dù NIO năm 2002 rất xịn, nhưng Kỹ năng Quản Lý File (Lớp `java.io.File`) vẫn quá tệ nát (Như đã phân tích ở Bài 123: Thiếu Exception, Giao diện tù túng).
Năm 2011, Java 7 tung ra Gói Cập Nhật **NIO.2 (java.nio.file)**.
- Phế truất hoàn toàn lớp `File` cũ.
- Sinh ra lớp **`Path`** cực kỳ linh hoạt (Đại diện đường dẫn).
- Sinh ra lớp Hỗ Trợ Đỉnh Cao **`Files`** (Files.copy, Files.delete, Files.readAllLines). Hỗ trợ xử lý Cây Thư Mục (FileTree), truy vấn Quyền (Permissions) của HĐH.
*(Các bài sau sẽ đào sâu vào nhóm NIO.2 này).*

## 5. Time & Space Complexity (Cuộc Cách Mạng Không Gian)
- **Time Complexity (Tốc độ):** Channel kết hợp Buffer giao tiếp Mức Hệ Điều Hành (OS-Level) cực nhanh `O(1)` System Call. Chế độ Direct Buffer ép dữ liệu chạy Không Cần Thông Qua Heap (Off-heap) giúp tăng độ chớp nhoáng của Network lên đỉnh điểm.
- **Space Complexity (RAM):** 
  - IO Cũ: 10,000 Kết nối = 10,000 Thread. 1 Thread OS tốn 1MB RAM -> Tốn 10 Gigabytes RAM. Chết máy.
  - NIO Mới: 10,000 Kết nối = 1 Thread duy nhất + 10,000 Socket Channels (Vài chục KB). Tốn khoảng 50MB RAM. Hệ thống Mạng được Hồi Sinh!

## 6. Interview Questions

**1. [Kiến Trúc] Lợi ích khổng lồ nhất của kiến trúc Selector (Non-blocking) so với Thread-Per-Connection của Java cũ là gì?**
- **Mục đích:** Sàng lọc Tư duy Kiến trúc Microservices.
- **Giải thích / Trả lời:** Đó là sự Khử Tải RAM (Space Optimization) và Chống Chuyển Mạch Bối Cảnh (Context Switch Overhead). Ở kiến trúc cũ, ngàn Kết nối (như Web Server, Chat Socket) bắt hệ thống đẻ ra ngàn Thread. CPU dành 80% thời gian chỉ để Lật qua lật lại giữa các Thread (Context Switch) thay vì làm việc thật sự. Lượng RAM Cấp phát cũng khổng lồ. Kiến trúc Selector chỉ dùng 1 (hoặc một số ít) Thread để Quản lý Tất cả (Multiplexing). CPU được tập trung 100% để xử lý Data có sẵn, không luồng nào bị Ngủ (Blocking) để chờ mạng. Hệ thống có khả năng Scale (Mở rộng) phục vụ hàng Triệu user.

**2. [Mã Nguồn] `Channel` trong NIO có thể dùng để làm việc với cả Đĩa Cứng (FileChannel) và Mạng (SocketChannel). Liệu FileChannel có hỗ trợ Non-Blocking (Không Chặn) bằng Selector không?**
- **Mục đích:** Bẫy kinh điển cực khó của NIO.
- **Giải thích / Trả lời:** KHÔNG HỀ! Lớp `FileChannel` của đĩa cứng vật lý KHÔNG hỗ trợ cấu hình Non-blocking (`configureBlocking(false)`), và hoàn toàn không thể Đăng Ký (Register) vào Selector! 
Lý do đến từ cấp độ Hệ Điều Hành (OS Level): Hệ điều hành Unix/Linux thiết kế File Đĩa là tài nguyên Luôn Sẵn Sàng (Always Ready), việc Đọc đĩa luộn luộn là Blocking. Selector CHỈ XÀI ĐƯỢC CHO Các cổng Mạng (Network Socket - `SocketChannel`, `ServerSocketChannel`, `DatagramChannel`). Đây là Nhầm lẫn lớn nhất của người dùng NIO!

**3. [Thực Chiến] Tôi đang viết Tool Đọc File 100MB phân tích văn bản nội bộ. Chạy 1 mình tôi xài. Tôi có nên lôi kiến trúc NIO (Channel, Buffer, Selector) ra viết cho ngầu và nhanh không?**
- **Mục đích:** Tránh Bệnh Lạm dụng Công nghệ Phức tạp (Over-engineering).
- **Giải thích / Trả lời:** KHÔNG. Viết mã NIO vô cùng lằng nhằng, dễ sinh lỗi (Đặc biệt là quản lý Buffer lật qua lật lại Flip, Rewind). Kiến trúc NIO được sinh ra để Giải quyết bài toán Nghẽn Mạng Đồng Thời (Concurrency Network Tải Cao). Đối với bài toán Đọc 1 File Tuần Tự trên 1 Máy Cá Nhân, dùng Java IO cũ với lớp `BufferedReader` đã Đạt Đỉnh Hiệu Năng và Code cực kỳ Clean, dễ đọc. (Có thể dùng API Mới `Files.lines` của NIO.2 cho tiện, nhưng KHÔNG TỰ VIẾT Channel/Buffer).

**4. [Phân Biệt] So sánh trực diện Java Stream cũ (VD: FileInputStream) và Java NIO Channel (VD: FileChannel)?**
- **Mục đích:** Tổng hợp khái niệm ranh giới.
- **Giải thích / Trả lời:**
  - `Stream` là Luồng 1 Chiều (Đọc riêng, Ghi riêng). `Channel` là Luồng 2 Chiều (Trên 1 FileChannel có cả hàm Đọc lẫn Ghi).
  - `Stream` cung cấp API bốc trực tiếp từng Byte/Array. `Channel` KHÔNG cho bốc trực tiếp, mọi Tương tác Đọc Ghi bắt buộc phải Thông qua một Vùng đệm trung gian Lớp `Buffer`.
  - `Stream` luôn luôn bị Chặn (Blocking). `Channel` (Của Network) có chế độ Asynchronous / Non-blocking.

## 7. Exercises

- **Tư duy Giấy/Bút:** Hãy vẽ một Sơ đồ Hoạt động của một Quán Trà Sữa (Trân Châu). Khách vào quầy gọi món (Client Connect). Nếu quán dùng Java IO Cũ, Quá trình từ lúc Gọi Món -> Pha Trà -> Trả Nước sẽ diễn ra thế nào? (Ai phải đứng đợi Ai?). Nếu quán Dùng thẻ Rung Điện Tử (Java NIO Selector), sơ đồ sẽ Thay đổi ra sao?
- **Khám Phá Source Code Netty:** (Dành cho siêu nhân). Hãy lên mạng tìm kiếm Kiến Trúc của "Netty Framework" - Máy chủ lõi mạnh nhất thế giới Java. Xem bài viết giải thích của họ về chữ "Event Loop" và "Selector". Đó chính là Tương lai của bạn!

## 8. References & Cross References
- **See Also:** [137-Channel.md](137-Channel.md), [138-Buffer.md](138-Buffer.md), [139-Selector.md](139-Selector.md).
- **Prerequisites:** [122-IO-Overview.md](122-IO-Overview.md).
- **Official Documentation:** [Java NIO (Oracle)](https://docs.oracle.com/javase/8/docs/technotes/guides/io/nio.html).
