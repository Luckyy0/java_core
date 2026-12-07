```yaml
Difficulty: Medium
Prerequisites:
  - 122-IO-Overview
  - 53-Try-With-Resources
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: High (Đặc biệt là câu hỏi Tại sao read() trả về kiểu int)
Production Importance: High (Nền tảng của việc tải file qua mạng, Upload ảnh/video)
Java Version:
  - Java 1.0
```

# 124 - Dòng Chảy Nhị Phân Đầu Vào (InputStream) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Máy tính chỉ hiểu một ngôn ngữ duy nhất: Dòng mã Nhị Phân (Các số 0 và 1). Dù đó là bức ảnh siêu nét, một bài nhạc MP3 hay một bộ phim 4K, bản chất sâu thẳm của nó chỉ là một chuỗi khổng lồ các Byte liền kề nhau.
**`InputStream`** là một Abstract Class, đóng vai trò như một chiếc "Ống hút đa năng". Nó chỉ làm một nhiệm vụ duy nhất: Hút TỪNG BYTE thô (Raw Byte) từ một Nguồn Nước (File, Mạng, Bộ Nhớ) mang vào RAM cho chương trình xử lý.
Kết thúc bài học, bạn sẽ hiểu được cơ chế Cờ Hiệu EOF (-1) kinh điển của C/C++ được truyền lại cho Java, sự khác biệt sống còn về hiệu năng giữa việc đọc 1 Byte và Đọc theo Khối (Chunk), và rèn luyện thói quen Khóa Ống Nước (Close Stream) để chống sập Server.

## 2. Anatomy of InputStream (Cỗ Máy Hút Byte)

Vì `InputStream` là một Abstract Class (Lớp trừu tượng), bạn không thể gọi `new InputStream()`. Bạn phải dùng các lớp con (Sub-classes) đại diện cho CÁC NGUỒN NƯỚC cụ thể:
- Nguồn từ Ổ đĩa Cứng: **`FileInputStream`**
- Nguồn từ Mạng (Socket): **`SocketInputStream`** (Nằm khuất trong thư viện java.net)
- Nguồn từ RAM (Mảng Byte): **`ByteArrayInputStream`**

Cho dù bóc từ nguồn nào, bạn vẫn được cấp 3 loại Vũ Khí cốt lõi sau:

### 2.1. Vũ khí 1: Hút từng giọt - `int read()`
Đây là cái Bơm cơ bản nhất. Nó hút đúng 1 Byte dữ liệu (Từ 0 đến 255).
Khi nó hút cạn sạch Nguồn Nước, và không còn gì để hút nữa (End Of File - EOF), nó sẽ trả về con số **`-1`**.

```java
try (InputStream is = new FileInputStream("data.bin")) {
    int data;
    // Hút liên tục cho tới khi gặp số -1 (EOF)
    while ((data = is.read()) != -1) { 
        System.out.println("Vừa đọc được Byte có mã số: " + data);
    }
}
```

### 2.2. Vũ khí 2: Hút Bằng Thùng - `int read(byte[] b)`
Nếu File của bạn nặng 1 Gigabytes (Tương đương 1 Tỷ Byte). Việc bạn gọi lệnh Bơm Hút 1 Tỷ lần sẽ khiến Máy tính treo cứng vì tốn kém Chi phí Giao tiếp Hệ Điều Hành (System Call Overhead).
Thay vì hút từng giọt, bạn tạo ra một cái Thùng (Mảng Byte). Bơm 1 phát đầy Thùng luôn!
Kết quả trả về là **Số lượng giọt nước thực tế hút được**.

```java
try (InputStream is = new FileInputStream("data.bin")) {
    byte[] thungChua = new byte[1024]; // Thùng chứa 1KB
    int soByteDaHut;
    
    // Mỗi lần bơm đầy thùng 1KB
    while ((soByteDaHut = is.read(thungChua)) != -1) {
        System.out.println("Vừa hút được " + soByteDaHut + " Bytes!");
    }
}
```

### 2.3. Vũ khí 3: Van Khóa - `close()`
Ống hút đâm vào File hoặc Mạng (Network) sẽ chiếm dụng Tài nguyên lõi của Hệ Điều Hành (File Descriptor/Handle). Hệ điều hành Windows hay Linux chỉ cấp cho App của bạn một số lượng Ống Hút giới hạn (Ví dụ 10,000 ống).
Nếu bạn mở Ống hút, đọc xong rồi bỏ đi (Không khóa Van). Hệ thống sẽ bị cạn kiệt ống hút (Resource Leak). Ứng dụng văng lỗi **"Too many open files"**.
👉 *Bắt buộc:* Luôn bọc Khởi tạo InputStream vào trong khối `try-with-resources` để Java tự động Vặn Khóa (Tự gọi hàm `close()`) khi xong việc, bất chấp có lỗi hay không.

## 3. Câu Hỏi Triệu Đô: Tại Sao Hàm Read Lại Trả Về `int` Chứ Không Phải Kiểu `byte`?

Một Byte lưu giá trị từ `-128 đến 127` (Trong Java, byte có dấu - Signed).
Bây giờ, giả sử hàm `read()` trả về đúng kiểu `byte`.
Trong quá trình đọc 1 bài nhạc, nó vô tình đọc trúng 1 Byte mang giá trị là `-1` (Mã nhị phân `1111 1111`). Chuyện kinh dị xảy ra: Vòng lặp `while` của bạn tưởng rằng Đã Đọc Đến Cuối File (Cờ báo hiệu EOF của Java là `-1`), và VÒNG LẶP DỪNG LẠI DÙ FILE VẪN CÒN! File nhạc bị cắt đứt giữa chừng.

**Cách giải quyết thiên tài của Gosling (Cha đẻ Java):**
- Ép kiểu `byte` thành kiểu `int` (rộng 32 bit).
- Lúc này, Byte có mã `-1` (1111 1111) sẽ được tự động đệm số 0 lên đằng trước (Zero-extension) biến thành số `255`.
- Do đó, Giá trị Hợp Lệ khi đọc file sẽ luôn nằm trong dải **từ 0 đến 255**. Cục dữ liệu `-1` biến thành `255`. Nó không còn làm hiểu nhầm vòng lặp.
- Chỉ khi nào File Thực Sự KẾT THÚC (End of File) và phần cứng Ổ cứng báo cạn. Hàm mới cố tình ném ra số Nguyên Thuỷ `-1` của kiểu int (`1111 1111 1111 1111 1111 1111 1111 1111`).
👉 Việc trả về số INT để Dành Dài Không Gian chứa tín hiệu -1 (Tín hiệu Ngoại lệ) mà không bị đụng hàng với Dữ liệu Gốc!

## 4. Các Hàm Ít Dùng (Skipping & Availability)
- `skip(long n)`: Nhảy cóc qua N byte không thèm đọc. (Dùng khi xem Phim bấm Tua tới).
- `available()`: Đoán xem trong Ống hút còn lại bao nhiêu nước có thể hút mà KHÔNG BỊ CHẶN (Block). Lệnh này siêu thiếu chính xác với Mạng Internet (Vì dữ liệu mạng bay trên trời). KHÔNG bao giờ dùng nó để tạo Cỡ Thùng chứa mảng (`new byte[is.available()]`). File quá to thì Nổ bộ nhớ (OutOfMemory)!

## 5. Time & Space Complexity
- **Time Complexity:** 
  - `read()` 1 byte: Cực kỳ chậm. TrCPU (System Call) mất O(N) giao tiếp (Trao quyền cho OS).
  - `read(byte[] buffer)`: Cực kỳ nhanh. Giảm số vòng lặp xuống N lần (Kích cỡ Buffer).
- **Space Complexity:** Mảng Buffer càng to càng ngốn Heap Memory, nhưng đọc càng nhanh (Ví dụ `new byte[8192]` tốn 8KB RAM, tỷ lệ hoàn hảo cho Disk I/O).

## 6. Interview Questions

**1. [Kiến Trúc] Trong Lập trình Java, InputStream và Reader khác biệt cơ bản về mặt dữ liệu xử lý là gì? Khi đọc một file Văn bản tiếng Nhật (Chứa ký tự Kanji), tôi nên dùng InputStream hay Reader?**
- **Mục đích:** Sàng lọc kiến trúc I/O. Phân biệt Byte và Char.
- **Giải thích / Trả lời:** `InputStream` xử lý cấp thấp ở tầng Nhị phân (Binary - Byte Stream), nó mù chữ, không biết bảng mã UTF-8 hay ASCII là gì. `Reader` xử lý cấp cao (Character Stream), nó có tích hợp một "Cuốn từ điển" để lắp ráp 2-3 Byte lại thành một Chữ cái tiếng người. Đọc File tiếng Nhật BẮT BUỘC phải dùng `Reader` (như InputStreamReader hoặc FileReader) để không bị hỏng chữ (Bể phông chữ / Mojibake).

**2. [Mã Nguồn] Tại sao chữ ký (Signature) của hàm đọc một byte lại là `int read()` chứ không phải là `byte read()`?**
- **Mục đích:** Khảo sát kinh nghiệm làm việc với dữ liệu nhị phân cấp thấp.
- **Giải thích / Trả lời:** Vì nó cần một giá trị đặc biệt không nằm trong dải dữ liệu của 1 byte (Từ 0 đến 255 theo Unsigned Byte) để làm DẤU HIỆU BÁO HẾT FILE (End Of File - EOF). Dấu hiệu đó được Java chọn là số `-1`. Nếu hàm trả về kiểu `byte` (Signed từ -128 đến 127), dữ liệu gốc mang số -1 sẽ bị lầm tưởng là Cờ báo EOF, khiến tiến trình đọc bị đứt đoạn sớm. Trả về kiểu `int` giúp dữ liệu thực luôn dương (0-255), tách biệt hoàn toàn với `-1` (EOF).

**3. [Hiệu Năng] Bạn của tôi tạo một mảng bộ đệm `byte[] buf = new byte[is.available()];` rồi lấy mảng đó cho vào hàm `read(buf)`. Code này có vấn đề rủi ro Nghiêm trọng nào không?**
- **Mục đích:** Đánh giá khả năng chặn Memory Leak (OutOfMemory).
- **Giải thích / Trả lời:** QUÁ NGUY HIỂM VÀ LỖI THIẾT KẾ. Hàm `available()` trên mạng Internet trả về rất nhỏ giọt (Chỉ vài bytes đang có sẵn trong cạc mạng). Nếu xài qua Mạng, mảng buffer quá nhỏ không có tác dụng. Nếu xài File Ổ cứng (FileInputStream), `available` thường trả về tổng Size file. Nếu File nặng 10 Gigabytes, máy ảo sẽ lập tức gọi lệnh `new byte[10 Tỷ]` và sập RAM ngay lập tức bằng lỗi `OutOfMemoryError: Java heap space`. Buffer CHỈ ĐƯỢC PHÉP cố định kích cỡ (Thường từ 4KB đến 16KB).

**4. [Bẫy] Nếu hàm `read(byte[] buffer)` đọc một mảnh cuối cùng của File chỉ có kích cỡ là 500 Byte, trong khi cái Thùng `buffer` to 1024 Byte. Thì 524 Byte dư của cái thùng sẽ chứa cái gì? Chứa số 0 hay chứa gì?**
- **Mục đích:** Kỹ năng xử lý Array Tàn Dư (Stale Data).
- **Giải thích / Trả lời:** Java KHÔNG LÀM SẠCH THÙNG RÁC. 524 Byte dư đó CHỨA RÁC TỪ LẦN BƠM TRƯỚC! Hàm `read(byte[])` chỉ CHÉP ĐÈ 500 Byte lên phần đầu của mảng. Phần đuôi vẫn y nguyên dữ liệu vòng lặp trước. Đó là lý do bạn TUYỆT ĐỐI phải bắt lấy biến độ dài `int bytesRead = is.read(buf)`, và khi Ghi ra (Hoặc convert String), phải báo với hàm Ghi là: *"Chỉ lấy từ vị trí số 0 đến vị trí số `bytesRead` mà thôi!"*. Ví dụ: `new String(buffer, 0, bytesRead)`. Nếu không sẽ tạo ra file rác bị lỗi đuôi.

## 7. Exercises

- **Basic 1:** Lên mạng tải 1 tấm ảnh `.jpg` bất kỳ (Hoặc copy 1 tấm để chung thư mục project). Dùng `FileInputStream` đọc từng byte một bằng hàm `read()` và đếm xem tấm ảnh có bao nhiêu Byte. Thử in mã nhị phân của Byte ĐẦU TIÊN bức ảnh ra màn hình (Sử dụng lệnh `Integer.toHexString(data)`). Nếu là ảnh chuẩn JPG, bạn sẽ thấy nó in ra `ff` và `d8` (Mã nhận diện File JPG - Magic Number).
- **Performance (Bài tập Bắt buộc):** Tạo một File to tầm 5MB. Viết một hàm `copySlow()` dùng `read()` đọc từng byte và ghi xuống `/dev/null` (hoặc chả làm gì). Đo thời gian bằng `System.currentTimeMillis()`. Kế tiếp, viết `copyFast()` xài thùng chứa `byte[] buf = new byte[8192]`. Đo thời gian. Nhìn vào tốc độ chênh lệch để kinh sợ trước uy lực của Cục Buffer 8KB.
- **Resource Leak Test:** Viết một vòng lặp Vô Tận (while true). Trong vòng lặp đó gọi lệnh `InputStream is = new FileInputStream("test.txt");` NHƯNG CỐ TÌNH ĐỪNG GỌI HÀM `close()` và cũng KHÔNG dùng Try-With-Resources. Bật Task Manager lên xem RAM có phình không? Chờ một lúc xem máy tính văng lỗi Crash gì? (Đóng máy hoặc Crash IDE). Đây là cái giá của Resource Leak.

## 8. References & Cross References
- **See Also:** [125-OutputStream.md](125-OutputStream.md), [128-Buffered-Streams.md](128-Buffered-Streams.md).
- **Prerequisites:** [122-IO-Overview.md](122-IO-Overview.md).
- **Official Documentation:** [Class InputStream (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/InputStream.html).
