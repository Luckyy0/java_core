```yaml
Difficulty: Advanced
Prerequisites:
  - 134-NIO-Overview
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium
Production Importance: High (Trái tim của việc Truyền tải File cực nhanh và Giao tiếp Mạng)
Java Version:
  - Java 1.4
```

# 137 - Đường Hầm Song Hướng (Channel) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Bạn đã hiểu bức tranh tổng quan của NIO ở Bài 134. Giờ là lúc chúng ta đi sâu vào Cột Trụ đầu tiên: **Kênh (Channel)**.
Nếu coi Ứng dụng Java của bạn là một Tòa Thành, thì Kênh (Channel) chính là những Cống Ngầm Xuyên Tường nối ra Thế Giới Bên Ngoài (Ổ Cứng, Internet). 
Không giống như Dòng Chảy (Stream) chỉ đi được 1 chiều. Kênh là Song Hướng (Bạn có thể Vừa Hút vừa Xả trên cùng 1 Kênh).
Kết thúc bài học, bạn sẽ phân loại được 4 loại Đường Hầm chủ lực trong Java, biết cách mở Kênh, cách Bơm và Hút dữ liệu từ Kênh sang Thùng (Buffer), và chạm ngõ Siêu kỹ năng "Truyền thẳng không qua RAM" (Zero-Copy) của máy chủ hiện đại.

## 2. 4 Loại Đường Hầm Cốt Lõi

Giao diện `Channel` là Giao diện Gốc. Tuy nhiên thực chiến ta dùng 4 Class con tương ứng với 4 Đích Đến Vật Lý:

1. **`FileChannel`**: Đường Hầm Nối Ổ Đĩa Cứng (Đọc/Ghi File vật lý). *Luôn luôn bị Chặn (Blocking).*
2. **`DatagramChannel`**: Đường Hầm Bắn Tốc Độ Mạng UDP (Không cần phản hồi, dùng cho Game, Video Stream).
3. **`SocketChannel`**: Đường Hầm TCP Client. (Máy bạn gọi lên Server TCP).
4. **`ServerSocketChannel`**: Kênh Mẹ TCP Server. (Máy bạn Há Miệng Chờ Hàng Triệu Client khác chui vào).

## 3. Cách Mở Khóa Đường Hầm (FileChannel)

Kênh không thể tự đứng một mình, nó thường Sinh Ra (Móc nối) từ Lớp NIO.2 Cũ hoặc IO Cũ.

```java
// Cách 1: Mở từ Lớp Cổ Đại IO
RandomAccessFile file = new RandomAccessFile("data.txt", "rw"); // Read-Write Mode
FileChannel channel = file.getChannel();

// Cách 2: Mở từ Lớp Đường Dẫn Hiện Đại (NIO.2)
FileChannel channel2 = FileChannel.open(Path.of("data.txt"), StandardOpenOption.READ, StandardOpenOption.WRITE);
```
*(Lưu ý: Bạn phải luôn Bọc việc mở Kênh trong `try-with-resources` để Máy Ảo gọi hàm `channel.close()` xập hầm khi dùng xong, chống Giam Tài Nguyên Hệ Điều Hành).*

## 4. Quá Trình Hút Và Nhả (Giao tiếp với Buffer)

Channel Rất Chảnh Chọe! Khác với `InputStream` cho phép bạn gọi lệnh `.read()` để Bốc Trực Tiếp Từng Byte. **Channel Từ Chối Trả Về Trực Tiếp Dữ Liệu!**
Nó bắt buộc bạn phải Mang Đến Một Cái Thùng Chứa (Buffer). Kênh Sẽ Xả Data Vào Trong Cái Thùng Chứa Đó.

```java
// 1. Mở Hầm
try (FileChannel channel = FileChannel.open(Path.of("hello.txt"), StandardOpenOption.READ)) {
    
    // 2. Chế Tạo Thùng Chứa (Năng lực chứa 48 Bytes)
    ByteBuffer buffer = ByteBuffer.allocate(48);
    
    // 3. Bảo Hầm: "Hút Data Đổ Vào Thùng Này Giùm Tao"
    // Lệnh này trả về SỐ LƯỢNG BYTES ĐÃ RÓT VÀO THÙNG (Hoặc -1 nếu hết Đĩa)
    int bytesRead = channel.read(buffer); 
    
    // Khúc sau: Bạn tự thò tay vào Buffer để lấy dữ liệu (Học ở Bài 138).
}
```

Tương Tự, nếu bạn muốn Ghi Xuống Đĩa: Bạn nhồi Data vào Buffer, sau đó gọi **`channel.write(buffer)`**, Hầm sẽ Hút sạch nước trong Thùng đổ xuống đĩa.

## 5. Phép Màu Dịch Chuyển (TransferTo / TransferFrom)

Tưởng tượng Bạn muốn Copy File Phim từ Thư Mục A sang Thư Mục B.
Theo logic Thông thường (Của Lớp Cổ Đại):
Đĩa Cứng (A) -> Hút Lên RAM (Làm Tràn RAM) -> Đổ Từ RAM Xuống Đĩa Cứng (B).

Java NIO Cung cấp một Vũ Khí Có Thể Thay Đổi Thế Giới: **Chuyển Trực Tiếp Kênh Qua Kênh (Channel-to-Channel Transfer)**.
Nó Bảo Hệ Điều Hành (OS): *"Mày lấy Đĩa A Ghi Thẳng Sang Đĩa B dưới Tầng Phần cứng luôn đi, Khỏi Lôi Dữ liệu Mắc Công lên Mặt Đất (RAM) làm gì cho tốn Bộ Nhớ!"*

```java
FileChannel srcChannel = FileChannel.open(Path.of("phimA.mp4"), StandardOpenOption.READ);
FileChannel destChannel = FileChannel.open(Path.of("phimB.mp4"), StandardOpenOption.CREATE, StandardOpenOption.WRITE);

// KHÔNG CẦN TẠO MẢNG THÙNG (BUFFER)! COPY TRỰC TIẾP!
// 0 là Vị trí Bắt đầu, srcChannel.size() là Copy tới hết File.
srcChannel.transferTo(0, srcChannel.size(), destChannel);
```
*(Đây chính là thuật toán lõi của Kỹ Thuật Siêu Cấp `Zero-Copy` mà Mọi Web Server khủng đều dùng để tải File mượt mà Không Tốn CPU/RAM).*

## 6. Lời Nói Dối Của FileChannel (Blocking vs Non-blocking)

NIO Nổi Tiếng vì cái mác **Non-Blocking (Không Bị Chặn, Tự Do, Bất Đồng Bộ)**. 
Nhiều Kỹ sư lầm tưởng rằng Đã Lấy Lớp Gì Có Chữ Channel ra xài thì Mặc Định Là Bất Đồng Bộ. Lớ Ngớ lấy `FileChannel` ra xài trong Server Bất Đồng Bộ.

**SỰ THẬT ĐAU LÒNG:** `FileChannel` LUÔN LUÔN VÀ VĨNH VIỄN LÀ BLOCKING. Nó Không Thể Đăng Ký Vào Bộ Lọc (Selector) được! 
Chỉ có các Giao thức Mạng (Network): `SocketChannel`, `DatagramChannel`... là có quyền năng Bật/Tắt Chế Độ Bất Đồng Bộ.

```java
SocketChannel socketChannel = SocketChannel.open();
// PHÉP MÀU XẢY RA: Tắt Chế độ Nghẽn (Bật Mode Bất Đồng Bộ)
socketChannel.configureBlocking(false);
```

## 7. Time & Space Complexity
- **Time Complexity:** Thao tác Ghi Bằng Hầm (Channel) Nhanh Chóng Hơn rất nhiều (Nếu Dùng DirectBuffer) nhờ việc Bypass được Bộ nhớ Đệm Ảo của Máy Ảo Java. Lệnh `transferTo` Đạt Đỉnh Của Tốc Độ Giao Tiếp Mức Phần Cứng (OS DMA - Direct Memory Access).
- **Space Complexity:** Channel Cực Nhẹ `O(1)`. Thùng Buffer Mới Tốn RAM. Lệnh `transferTo` Có Không Gian `O(1)` Tối Ưu Triệt Để Chống RAM Leak.

## 8. Interview Questions

**1. [Kiến Trúc] Trong Lập Trình Java NIO, Sự Phụ Thuộc Lẫn Nhau Giữa Kênh (Channel) Và Bộ Đệm (Buffer) Là Gì? Tại Sao Phải Ép Nhau Như Vậy?**
- **Mục đích:** Khảo sát tư duy Giao tiếp Gián tiếp (Indirection).
- **Giải thích / Trả lời:** Channel không chứa Dữ liệu, nó Khớp Nối (Connection) tới Thiết Bị. Buffer là Không Gian Lưu Trữ Ký Ức trên RAM. Sự Phụ Thuộc Là Bắt Buộc: Data CHỈ Chảy Từ Channel VÀO Buffer, Hoặc Từ Buffer VÀO Channel. 
Tại sao ép? Kiến Trúc Hệ điều hành làm việc với Cục Khối Dữ Liệu Lớn (Block Data) cực tốt. Kỹ sư Java Cấm Không Cho Lập Trình Viên Đọc 1 Ký tự Thô từ Channel để ÉP HỌ PHẢI Đọc 1 Block Nhét Vào Buffer, Qua Đó Khóa Chặt Thiết Kế Giúp Hiệu Năng Luôn Ở Mức Đỉnh Điểm. Hạn Chế Ngu Ngốc Của IO Cũ.

**2. [Mã Nguồn] Hàm `channel.transferTo()` hoạt động ảo diệu thế nào ở Tầng Hệ Điều Hành mà không cần kéo dữ liệu lên RAM JVM? Kỹ thuật đó gọi là gì?**
- **Mục đích:** Kỹ năng phân tích System Level.
- **Giải thích / Trả lời:** Kỹ thuật Đó Có Tên LÀ **`Zero-Copy`**. Ở IO Cổ Điển, Data Đi Từ Đĩa -> RAM HĐH -> Bị Copy lên RAM Máy Ảo Java -> Kéo Xuống RAM HĐH Của Mạng -> Cạc Mạng. (Mất Tới 4 Lần Copy Nhảm Nhí).
Lệnh `transferTo()` Trò Chuyện Trực Tiếp Bằng Lệnh `sendfile()` Trong Linux OS. Nó Bảo Phần Cứng (CPU Controller): Hãy Gắn Mạch Trực Tiếp Từ Ổ Đĩa Cứng Xuyên Sang Ổ Đĩa Mới (Hoặc Card Mạng). Dữ Liệu KHÔNG HỀ BAY LÊN Mặt Đất (JVM Heap Memory). CPU Rảnh Tay.

**3. [Bẫy Thực Chiến] Trong Code Cũ, Anh Bạn Đồng Nghiệp Gọi Lệnh `serverSocketChannel.configureBlocking(false)`. Khi Tới Lệnh `.accept()` (Hứng Lấy 1 Thằng Client Gọi Tới), Chương Trình Lướt Đi Luôn Bỏ Qua Thằng Client, Cấu Hình Bị Phá Nát Lỗi Mạng. Lý Do Gì?**
- **Mục đích:** Trải nghiệm Sự Nguy Hiểm Của Non-blocking.
- **Giải thích / Trả lời:** Khi Kênh Ở Chế Độ Không Chặn (Non-blocking = true), Các Hàm Yêu Cầu Giao Tiếp Như Bắt Khách (`accept()`), Hay Đọc Data (`read()`) SẼ LẬP TỨC TRẢ VỀ Giá Trị Ngay (VD: Trả về NULL Hay -1) NẾU NHƯ CHƯA CÓ Khách Nào Tới! Vòng Lặp Sẽ Quay Với Tốc Độ Ánh Sáng (Bào mòn 100% CPU). Bắt Buộc Nếu Đã Tắt Blocking, Người Lập Trình Phải Gắn Cổ Thằng Channel Đó Vào 1 Sợi Dây Chuyền Có Tên Là **SELECTOR** (Kẻ Đứng Canh - Sẽ Học Bài 139) Để Nó Tạm Nghỉ Ngơi Cứu CPU Khi Không Có Khách. Đừng Tắt Blocking Nếu Bạn Không Có Selector Xử Lý!

## 9. Exercises

- **Zero-Copy Challenge:** Lấy Lại Code Tạo File 5MB (Bằng IO Cũ Dùng Thùng Buffer `new byte[8192]`). Đo Thời Gian Copy. Bây giờ, Mở 2 Cái FileChannel Bằng Lớp Cũ (`RandomAccessFile.getChannel()`). GỌI LỆNH `srcChannel.transferTo(0, src.size(), destChannel)`. Dùng System Tự Đo Thời Gian Dòng Đó. Cảm Nhận Sự Khác Biệt Giữa 1 Cú Click Mũi Tên và Vòng Lặp.
- **Fake Buffer Panic:** Viết Mã Hút File `FileChannel.open(Path.of("A.txt"))`. Chế Tạo `ByteBuffer.allocate(10)` (Thùng Chứa Chỉ Cầm Được 10 Chữ). File A.txt Thì Có 15 Chữ. Viết Vòng Lặp While Gọi `channel.read(buffer)` Cho Tới Lúc Trả Về `-1`. Nhìn Code Của Bạn Cố Gắng Hút Nước Làm 2 Nhát (Vì Nước Tràn Khỏi Thùng).

## 10. References & Cross References
- **See Also:** [138-Buffer.md](138-Buffer.md), [139-Selector.md](139-Selector.md), [142-Zero-Copy.md](142-Zero-Copy.md).
- **Prerequisites:** [134-NIO-Overview.md](134-NIO-Overview.md).
- **Official Documentation:** [Channel (Oracle)](https://docs.oracle.com/javase/8/docs/api/java/nio/channels/Channel.html).
