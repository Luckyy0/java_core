```yaml
Difficulty: Medium
Prerequisites:
  - 124-InputStream
  - 125-OutputStream
  - 126-Reader
  - 127-Writer
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: High (Tập trung vào Decorator Pattern và Hệ điều hành)
Production Importance: Extreme (99.9% code I/O thực tế phải có nó để không bị chậm rì)
Java Version:
  - Java 1.0 (Buffered InputStream/OutputStream)
  - Java 1.1 (BufferedReader/BufferedWriter)
```

# 128 - Kỹ Thuật Đệm Dữ Liệu (Buffered Streams) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu bạn gọi hàm `read()` 1 triệu lần trên một chiếc Ổ cứng Cơ học (HDD), bạn đang bạo hành chiếc máy tính của mình. Mỗi lần bạn Hút 1 Giọt nước (1 Byte), Hệ điều hành phải thực hiện quá trình Trao Quyền (Context Switch), con trỏ từ tính của Ổ cứng phải quay tốn 5 mili-giây. Bạn sẽ phải mất 5000 giây (Hơn 1 tiếng) chỉ để chép 1 file MP3 nặng 1MB!
Để giải cứu tốc độ, Java cung cấp Bộ tứ Vệ Binh Đệm (Buffered Streams). 
Kết thúc bài học, bạn sẽ hiểu thấu đáo cơ chế "Tích Tiểu Thành Đại", phân tích chi tiết hiệu năng Tăng Gấp 100 Lần, và thành thạo phép thuật Đọc Theo Dòng (`readLine()`) vĩ đại của BufferedReader.

## 2. Anatomy of Buffering (Cỗ Máy Tích Trữ)

Các Lớp Đệm này KHÔNG BAO GIỜ tự mình nói chuyện với Ổ đĩa hay Mạng. Chúng CHỈ NÓI CHUYỆN VỚI RAM. Chúng là Lớp Trang Trí (Decorator Pattern) bọc ngoài một Stream gốc rễ (Như FileInputStream).

Bộ Tứ Vệ Binh gồm:
- **`BufferedInputStream`** (Bọc InputStream)
- **`BufferedOutputStream`** (Bọc OutputStream)
- **`BufferedReader`** (Bọc Reader)
- **`BufferedWriter`** (Bọc Writer)

### 2.1. Cách Bộ Đệm Hoạt Động Kín Đáo (Under the hood)
Khi bạn gọi lệnh `new BufferedReader(new FileReader("data.txt"))`:
1. `BufferedReader` âm thầm tạo ra 1 Mảng (Thùng Rác) trong bộ nhớ RAM. Mặc định cỡ mảng này là **8192 phần tử (8KB)**.
2. Khi bạn gọi lệnh `read()` MỘT CHỮ CÁI. Nó nhận thấy Thùng của nó đang Rỗng.
3. Thay vì bảo đĩa cứng hút 1 chữ, Nó tàn bạo bảo đĩa cứng: *"HÚT MỘT PHÁT 8192 CHỮ ĐỔ ĐẦY THÙNG CHO TAO!"* (Tốn đúng 1 lần System Call).
4. Nó lấy Chữ Cú đầu tiên (Vị trí 0) đưa cho bạn. 8191 chữ còn lại NẰM CHỜ trong RAM.
5. Lần thứ 2, thứ 3... thứ 8000 bạn gọi lệnh `read()`, nó KHÔNG GỌI Ổ CỨNG nữa. Nó nhặt trực tiếp từ RAM ném cho bạn. Tốc độ ánh sáng!

## 3. Huyền Thoại `BufferedReader.readLine()`

Đọc nguyên một File Log dài hàng vạn dòng bằng vòng lặp `while(read())` rất đau khổ vì bạn phải tự rà soát xem lúc nào gặp Ký tự Xuống dòng (`\n` hoặc `\r\n`).
`BufferedReader` tặng bạn một phép thuật Vô Song: `readLine()`.

Nó sẽ nhặt từng chữ cái trong Thùng Đệm (Trên RAM), ghép thành String, cho tới khi đụng trúng ký tự Xuống dòng. Rồi trả nguyên cái Cấu trúc Câu (String) đó cho bạn. Trả về `null` nếu hết File.

```java
// CODE ĐỌC FILE LOG CHUẨN MỰC NHẤT JAVA
try (BufferedReader br = new BufferedReader(new FileReader("server.log"))) {
    String line;
    // Đọc theo Từng Dòng, gỡ bỏ gánh nặng ngắt dòng của OS
    while ((line = br.readLine()) != null) {
        if (line.contains("ERROR")) {
            System.out.println("Cảnh báo phát hiện: " + line);
        }
    }
}
```

## 4. `BufferedWriter.newLine()`

Nếu ghi file trên Windows, ký tự xuống dòng là `\r\n`. Trên Linux lại là `\n`.
Nếu bạn Ghi cứng mã `\n` vào Text, đem qua Windows mở bằng Notepad nó sẽ bị dính liền một cục ngang phè.
Giải pháp: `BufferedWriter` có hàm `newLine()`. Nó sẽ Tự Hỏi Hệ Điều Hành đang chạy là HĐH gì, rồi tự chèn Ký hiệu Xuống dòng chuẩn xác của HĐH đó!

```java
try (BufferedWriter bw = new BufferedWriter(new FileWriter("report.txt"))) {
    bw.write("Dòng 1: Báo cáo Doanh thu");
    bw.newLine(); // Xuống dòng Đa Nền Tảng (Cross-platform)
    bw.write("Dòng 2: Tổng kết");
}
```

## 5. Khi Nào KHÔNG NÊN Dùng Buffered Streams?

Dù được mệnh danh là Thần Tốc, Bộ Đệm trở nên thừa thãi (Gây hại nhẹ tốn RAM) trong 2 trường hợp:

1. **Bạn đã tự tạo mảng `byte[] buffer = new byte[8192]` trong code của bạn (Như Bài 124, 125):** 
   - Lúc này, Code của bạn vốn dĩ đã Hút một cục lớn 8KB. Nếu bạn lại nhét nó qua `BufferedInputStream`, bạn đang bọc mảng của bạn vào trong một mảng khác của Java. Mất 2 lần chép RAM (Double Copy). Hoàn toàn vô nghĩa và làm chậm nhẹ ứng dụng.
2. **Nguồn Dữ Liệu Nằm Sẵn Trong RAM:**
   - Ví dụ `ByteArrayInputStream` hay `StringReader`. Dữ liệu vốn dĩ không nằm trên ổ đĩa vật lý, nó đang nằm trên RAM rồi. Việc Cấp phát thêm Thùng đệm RAM để bọc một cục Dữ liệu RAM là sự ngu ngốc tốn không gian.

## 6. Time & Space Complexity
- **Time Complexity:** Giảm thời gian giao tiếp vật lý từ `O(N)` vòng lặp I/O xuống còn `O(N / K)` với `K` là kích cỡ của Buffer (Mặc định 8192). Hiệu năng cải thiện tới 99% đối với đọc Byte-by-byte.
- **Space Complexity:** Đánh đổi Thời gian lấy Không gian. Tốn Cố định `O(K)` vùng nhớ Heap (Thường là 8KB cho Byte, và 16KB cho Char). Quá rẻ mạt so với lợi ích mang lại!

## 7. Interview Questions

**1. [Kiến Trúc] Lớp đệm `BufferedOutputStream` cải thiện tốc độ ghi dữ liệu bằng cách nào? Chuyện gì xảy ra nếu tôi quên gọi `flush()` trên Lớp đệm?**
- **Mục đích:** Sàng lọc kiến trúc Buffer I/O.
- **Giải thích / Trả lời:** `BufferedOutputStream` hứng các giọt dữ liệu (write từng byte) VÀO TRONG MỘT MẢNG RAM NỘI BỘ thay vì đẩy thẳng xuống Ổ đĩa. Nó chặn đứng hàng ngàn System Calls vô ích. Chỉ khi Mảng Nội Bộ ĐẦY (VD: 8192 bytes), nó mới gọi Đĩa Cứng để đổ ào 1 phát. 
Hậu quả nếu quên `flush()`: Rất nguy hiểm! Dữ liệu ở cuối ứng dụng (Khúc tàn dư chưa đầy Thùng) SẼ BỊ KẸT LẠI TRONG RAM. Ứng dụng kết thúc, dữ liệu đó bốc hơi mãi mãi, dẫn tới việc File bị Cụt Đuôi hoặc Mất trọn vẹn nếu File nhỏ hơn 8KB. (Nếu xài `try-with-resources` thì hàm `close()` sẽ tự `flush()` nên thoát chết).

**2. [Design Pattern] Decorator Pattern được áp dụng trong Lớp Đệm như thế nào? Lợi ích thiết kế là gì so với Inheritance (Kế thừa)?**
- **Mục đích:** Khảo sát tư duy Thiết kế phần mềm (Gang of Four).
- **Giải thích / Trả lời:** Decorator áp dụng bằng cách truyền Stream gốc vào Constructor: `new BufferedReader(new FileReader("..."))`. Nếu dùng Kế thừa, bạn sẽ phải đẻ ra 1 Class `BufferedFileReader`, 1 Class `BufferedSocketReader`, 1 Class `BufferedStringReader`... Hàng trăm class con bùng nổ tổ hợp. Bằng Decorator, ta Bóc Tách Chức Năng (Tính năng Đệm RAM) ra khỏi Nguồn Nước. Cái ống đệm này có thể cắm vào BẤT CỨ NGUỒN NƯỚC NÀO, giúp số lượng Class duy trì ở mức Cực Tiểu và Uyển Chuyển tuyệt đối.

**3. [Thực Chiến] Tôi viết Tool Crawl Dữ Liệu Web, mỗi dòng HTML tôi lại xả xuống đĩa qua hàm `bw.write(line)`. Tại sao thỉnh thoảng file có dấu hiệu bị "Rác" (Corrupted) nếu máy bị mất mạng giữa chừng?**
- **Mục đích:** Hiểu về Flush Behavior khi Crash.
- **Giải thích / Trả lời:** Khi mất mạng (Crash Exception bắn ra), khối block `try` bị bẻ gãy. Dữ liệu đang nằm ngoan ngoãn trong bụng `BufferedWriter` (VD 4KB) chưa kịp tới điểm Xả (Flush point). Dù Java cố gắng `close()`, nó có thể gặp trạng thái hỗn loạn hoặc Lock chết không ghi kịp. 
Giải pháp: Cứ sau khoảng 100 dòng ghi, Lập trình viên nên THỦ CÔNG gọi `bw.flush()` một lần làm điểm lưu trữ (Checkpoint). Đánh đổi chút hiệu năng để đảm bảo File Dữ liệu Không rỗng.

**4. [Hiệu Năng] `BufferedReader.readLine()` đọc dữ liệu cho tới khi gặp ký tự Xuống dòng. Lỡ Hacker gửi cho tôi 1 File Văn Bản nặng 10GB mà TOÀN FILE KHÔNG CÓ BẤT CỨ KÝ TỰ XUỐNG DÒNG NÀO THÌ SAO?**
- **Mục đích:** Bảo mật hệ thống & Quản trị Rủi ro (Rất hay hỏi ở công ty lớn).
- **Giải thích / Trả lời:** Đây là cách Tấn công Tự sát (OOM Denial of Service). Hàm `readLine()` rất "ngu ngốc", nó cứ đọc liên tục và NỐI CHUỖI (Cộng dồn vào 1 cái StringBuffer ẩn trên RAM) cho đến khi gặp dấu Enter mới ngưng. Nếu File dài 10GB không có Enter, nó sẽ cố nén cả 10GB đó thành 1 biến String khổng lồ. Và Kết quả là Server Java văng Lỗi `OutOfMemoryError` và chết máy ngay lập tức!
Khắc phục (Production): KHÔNG dùng `readLine()` cho luồng dữ liệu LẠ không đáng tin cậy. Nếu bắt buộc đọc, hãy đếm số ký tự giới hạn độ dài của String (VD: Maximum 4096 ký tự 1 dòng, hơn thì Cắt Đứt mạch và ném Exception).

## 8. Exercises

- **Decorator Sandbox:** Hãy thử thách bản thân bọc 3 tầng. `new BufferedReader(new InputStreamReader(new FileInputStream("data.txt"), StandardCharsets.UTF_8))`. Đây là "Con Gà Tây nhồi Vịt nhồi Gà" chuẩn mực nhất của I/O Java. Bạn vừa Hút từ Ổ cứng -> Dịch mã UTF-8 -> Tích trữ bộ đệm -> Nhả ra String có dấu.
- **Performance Test 2.0:** Quay lại bài tạo file 5MB. Viết hàm đếm Số Dòng (Line count) của file bằng cách gọi `FileReader.read()` liên tục để tìm đếm số lượng ký hiệu `\n` thủ công (Không có Buffer đệm RAM, nhớ KHÔNG khai báo mảng `byte[]` bằng tay nhé!). Sau đó, xài `BufferedReader` để đếm xem số lượng dòng bằng hàm `readLine()`. Chạy thử xem cái nào nhanh hơn bao nhiêu lần! Mức chênh lệch sẽ làm bạn giật mình (Vì cái gọi HĐH 5 triệu lần, cái gọi HĐH 610 lần).

## 9. References & Cross References
- **See Also:** [124-InputStream.md](124-InputStream.md), [126-Reader.md](126-Reader.md).
- **Prerequisites:** Đọc hết 4 bài Cơ bản về I/O.
- **Official Documentation:** [Buffered Streams (Oracle Tutorials)](https://docs.oracle.com/javase/tutorial/essential/io/buffers.html).
