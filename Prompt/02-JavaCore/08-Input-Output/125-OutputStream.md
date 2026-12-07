```yaml
Difficulty: Medium
Prerequisites:
  - 124-InputStream
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High (Tập trung vào hàm flush và cơ chế Ghi đè)
Production Importance: High (Dùng để Tải file cho user, Ghi log nhị phân)
Java Version:
  - Java 1.0
```

# 125 - Dòng Chảy Nhị Phân Đầu Ra (OutputStream) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu `InputStream` là một cái Bơm hút nước từ Hồ (Ổ cứng) vào RAM, thì **`OutputStream`** là một cái Vòi xả nước. Nó nhận dữ liệu Nhị phân thô (Byte) từ chương trình Java của bạn, và phun thẳng xuống một Đích Đến (Sink). Đích đến này có thể là một File trên ổ cứng, hoặc một Máy tính bên kia vòng trái đất thông qua Đường truyền Mạng (Network Socket).
Tưởng chừng việc Ghi dữ liệu rất đơn giản, nhưng vô số Lập trình viên đã gặp phải thảm họa "Dữ liệu bị thiếu đuôi", "File trống rỗng", hoặc "Dữ liệu cũ bị xóa sổ".
Kết thúc bài học, bạn sẽ hiểu được Cơ chế Mất Trí Nhớ của OutputStream, cách kích hoạt Chế Độ Ghi Nối (Append Mode), và thủ thuật Xả Bồn Cầu `flush()` để cứu mạng dữ liệu.

## 2. Anatomy of OutputStream (Cỗ Máy Xả Byte)

`OutputStream` là Abstract Class. Muốn xả đi đâu, bạn phải gọi lớp Con của nó:
- Xả xuống Ổ đĩa Cứng: **`FileOutputStream`**
- Xả qua Mạng (Gửi ảnh cho User): **`SocketOutputStream`**
- Xả vào RAM (Tạo file ẩn trong bộ nhớ): **`ByteArrayOutputStream`**

Nó cung cấp cho bạn 3 Khẩu Súng để bắn Byte đi:

### 2.1. Súng Lục: `write(int b)` - Bắn 1 viên
Nhận vào một số `int` (32-bit), nhưng nó SẼ CẮT BỎ 24 bit đầu tiên. Nó CHỈ BẮN 8 BIT CUỐI CÙNG (1 Byte) xuống ổ cứng. Rất chậm chạp nếu bắn file 1 GB.
```java
try (OutputStream os = new FileOutputStream("out.bin")) {
    os.write(65); // Mã ASCII của chữ 'A'
}
```

### 2.2. Súng Máy: `write(byte[] b)` - Bắn Cả Băng Đạn
Ném nguyên một mảng Byte (Thùng chứa) cho OutputStream. Nó sẽ đổ sập toàn bộ mảng đó xuống đĩa cứng bằng 1 lệnh duy nhất. Siêu nhanh!

### 2.3. Súng Bắn Tỉa: `write(byte[] b, int off, int len)` - Bắn Một Phần
Bài 124 (InputStream) có nói: Đôi khi Thùng Hút Nước của bạn chỉ được đổ đầy MỘT NỬA (Nhất là khúc chót của File). 
Nếu bạn cầm cả cái thùng đó đem đi xả (Bằng lệnh 2.2), bạn sẽ xả luôn cả đống RÁC của lần hút trước.
Lệnh này cứu mạng bạn: "Chỉ bắn ra từ vị trí `off` (Offset), bắn đúng số lượng `len` (Length) viên đạn thôi. Phần dư bỏ lại".

```java
// CODE CHUẨN COPY FILE KINH ĐIỂN
try (InputStream in = new FileInputStream("in.jpg");
     OutputStream out = new FileOutputStream("out.jpg")) {
     
    byte[] buffer = new byte[8192];
    int bytesRead;
    
    while ((bytesRead = in.read(buffer)) != -1) {
        // Chỉ ghi RA đúng số Byte mà Vừa Đọc VÀO
        out.write(buffer, 0, bytesRead); 
    }
}
```

## 3. Lỗi Kinh Điển 1: Dữ Liệu Cũ Bị Tiêu Diệt (Append Mode)

**Tình huống:** Bạn viết 1 dòng Log lưu lại lịch sử Giao dịch xuống file `history.txt`. Chạy code lần 1, file có 1 dòng. Chạy code lần 2, mở file ra, Dòng số 1 BIẾN MẤT, chỉ còn Dòng số 2.

**Nguyên nhân:** Constructor `new FileOutputStream("history.txt")` mắc một chứng bệnh Hung Hãn ngầm định (Overwrite Mode). Mỗi khi bạn vừa khởi tạo lệnh `new`, nó lập tức **Xóa Trắng (Truncate)** File cũ trên Ổ cứng không cần hỏi.

**Cách khắc phục:** Truyền thêm cờ Nhượng Bộ (Append = `true`) vào Constructor.
```java
// Nối tiếp vào đuôi File, giữ nguyên dữ liệu cũ
OutputStream os = new FileOutputStream("history.txt", true);
```

## 4. Lỗi Kinh Điển 2: File Bị Cụt Đuôi (Sự Cần Thiết Của `flush()`)

Tại sao code chạy báo Bắn Dữ Liệu thành công, nhưng mở Ổ cứng ra File lại Trống Rỗng (0 byte)?

Ổ cứng vật lý quay bằng kim từ tính, nó chạy chậm hơn RAM hàng triệu lần. Nếu mỗi khi Java bắn 1 Byte, Hệ Điều Hành (OS) đều bắt Ổ cứng phải quay thì ổ cứng sẽ gãy kim.
Do đó, Hệ Điều Hành và Java ngầm định thiết lập một cái "Bồn Cầu" (Buffer Đệm) ở giữa. Java cứ bắn dữ liệu vào Bồn Cầu đó (Rất nhanh). Khi nào Bồn Cầu ĐẦY NƯỚC, nó mới Giật Nước (Flush) đẩy 1 cục khổng lồ xuống Ổ cứng vật lý.

**Thảm họa:** Bạn ghi 5KB dữ liệu. Bồn cầu của hệ thống to 8KB. Bồn chưa đầy nên hệ thống CHƯA GIẬT NƯỚC. Lúc này App của bạn tắt Đột Ngột (Crash) hoặc cúp điện. 5KB kia kẹt lại trong Bồn Cầu (Trên RAM) và bay màu vĩnh viễn! Ổ cứng rỗng tuếch.

**Khắc phục bằng `flush()`:**
Lệnh `os.flush()` là nút GIẬT NƯỚC CƯỠNG CHẾ. Kêu hệ thống: "Dù bồn chưa đầy, Đẩy ngay xuống đĩa cho tao!".
*(Lưu ý: Lệnh `os.close()` khi đóng Ống tự động gọi hàm `flush()` giùm bạn một lần cuối).*

## 5. Time & Space Complexity
- **Time Complexity:** Giống InputStream. Dùng súng lục `write(1_byte)` tốn `O(N)` System Calls (Chậm chết người). Dùng súng máy `write(buffer)` tốn 1 System Call `O(1)` giao tiếp, thời gian phụ thuộc tốc độ Ghi phần cứng (SSD/HDD).
- **Space Complexity:** Thao tác Ghi thô mất Memory Heap rất thấp `O(1)`. Tuy nhiên, cẩn trọng với `ByteArrayOutputStream`, nó tạo ra mảng Byte Lớn trong RAM. Cứ xả 100MB dữ liệu vào, nó ngốn 100MB Heap (OutOfMemory nguy cơ cao).

## 6. Interview Questions

**1. [Kiến Trúc] Lệnh `write(int b)` nhận tham số kiểu `int` (32 bit). Nhưng nó chỉ ghi 1 Byte (8 bit) xuống File. Chuyện gì xảy ra với 24 bit còn lại? Nó có bị thất thoát dữ liệu không?**
- **Mục đích:** Khảo sát thao tác Bitwise.
- **Giải thích / Trả lời:** Trình biên dịch Java sẽ Cắt Cụt (Truncate) bằng phép toán Bitwise AND ngầm định. Cụ thể nó chỉ giữ lại 8 bit thấp nhất (Least significant bits) và BỎ MẶC hoàn toàn 24 bit cao.
Ví dụ nếu bạn cố tình truyền số nguyên lớn `300` (Nhiều hơn 1 Byte). Nó không gây lỗi chương trình, nhưng dữ liệu rớt xuống đĩa cứng sẽ là số `44` (Vì 300 % 256 = 44). Đó là lý do bạn không bao giờ được dùng FileOutputStream để GHI KIỂU SỐ NGUYÊN (Integer), mà chỉ dùng để ghi MÃ ASCII hoặc dữ liệu Binary. Muốn ghi số Nguyên chuẩn, phải dùng `DataOutputStream`.

**2. [Mã Nguồn] Tại sao gọi hàm `.close()` lại sinh ra một Exception (`IOException`)? Làm sao tôi xử lý nó khi mà hàm close lại nằm trong khối block `finally` (Trước Java 7)?**
- **Mục đích:** Kỹ năng Error Handling.
- **Giải thích / Trả lời:** Hàm `close()` ngầm định thực hiện lệnh `flush()` trước khi nó đóng Cổng (Socket/File descriptor). Vì `flush()` bắt buộc phải bắn khối dữ liệu tàn dư xuống Thiết Bị Ngoại Vi (Mạng/Đĩa), Thiết bị đó hoàn toàn có thể gặp sự cố vật lý (Đứt cáp, Rút USB) ĐÚNG VÀO LÚC ĐÓ, nên nó ném `IOException`.
Trước Java 7, bọc `try-catch` bên trong `finally` là địa ngục. Nếu try chính nổ lỗi, finally cũng nổ lỗi, Lỗi ở Finally sẽ ĐÈ NÁT LỖI GỐC (Shadowing Exception). Java 7 sinh ra `Try-With-Resources` giải quyết triệt để vấn đề này, nó biến Lỗi của hàm Close thành Lỗi Phụ (Suppressed Exception) đính kèm vào Lỗi chính.

**3. [Thực Chiến] Bạn nhận được khiếu nại: Khi tải File Excel từ Web Server do bạn code, một số khách hàng nhận được File bị Mất Dữ Liệu ở dòng cuối cùng (Hoặc báo lỗi File Corrupt). Khách khác tải lại mượt mà. Lỗi do đâu?**
- **Mục đích:** Debug Production rò rỉ I/O.
- **Giải thích / Trả lời:** 100% lỗi do Cúp điện ngầm (Chưa Flush). Bạn đang dùng cơ chế Ghi ra luồng phản hồi mạng (`ServletOutputStream`). Khi bạn chép xong dữ liệu bằng vòng lặp, do luồng phản hồi bị Cache bởi Web Container (như Tomcat) hoặc Lớp đệm (BufferedOutputStream), Mảng dữ liệu cuối cùng chưa đủ lớn nên bị kẹt ở RAM. Bạn quên gọi lệnh `out.flush()` và hệ thống bị ngắt kết nối (Client tự đóng trình duyệt sớm, Timeout). Dữ liệu bị treo, dẫn đến File Excel cụt đuôi. Chữa cháy: Gọi `flush()` ở cuối hàm!

**4. [Hiệu Năng] Sử dụng `FileOutputStream` với cờ `append=true` liên tục để tạo File Log. Có cách nào nhanh hơn không?**
- **Mục đích:** Kiến trúc Ghi dữ liệu.
- **Giải thích / Trả lời:** Dùng FileOutputStream nguyên thủy cho File Log rất chậm vì mỗi dòng Log, File System của HĐH phải can thiệp để di chuyển Con Trỏ Ghi (File Pointer) xuống cuối file. Cách nhanh hơn 100 lần là sử dụng `java.nio.channels.FileChannel` hoặc các thư viện Log chuyên dụng như Log4j/Logback. Chúng dùng kỹ thuật Bộ đệm khổng lồ và Async File Write (Ghi gián tiếp, không treo Main Thread).

## 7. Exercises

- **Basic 1:** Hãy viết một hàm nhận tham số kiểu `String data`. Chuyển String đó thành mảng Nhị phân bằng lệnh `data.getBytes()`. Ném mảng nhị phân đó vào `FileOutputStream` để lưu thành file `message.txt`. Mở thư mục ra kiểm tra file.
- **Append Test:** Cập nhật hàm ở trên. Cho nó chạy đệ quy vòng lặp 5 lần với tham số truyền vào là `Hello 1`, `Hello 2`... Dùng cờ Append `new FileOutputStream("msg.txt", true)`. Chạy thử. Sau đó xóa chữ `true` đi, chạy lại. Kiểm tra sự khác biệt của nội dung file sau khi vòng lặp dừng.
- **File Copy Tool:** Viết một công cụ copy File Nhị Phân (Nhạc / Ảnh) chuẩn xác như bài học phần 2.3 (Bắn Một Phần). Nhớ khởi tạo `byte[] buffer = new byte[8192]`. Sau đó thử TĂNG buffer lên `1MB` (1024*1024), dùng System.currentTimeMillis() đo xem Cục Thùng Chứa bự bao nhiêu thì tốc độ là Đỉnh Nhất đối với ổ cứng SSD của bạn.

## 8. References & Cross References
- **See Also:** [124-InputStream.md](124-InputStream.md), [128-Buffered-Streams.md](128-Buffered-Streams.md).
- **Prerequisites:** [122-IO-Overview.md](122-IO-Overview.md).
- **Official Documentation:** [Class OutputStream (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/OutputStream.html).
