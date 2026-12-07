```yaml
Difficulty: Medium
Prerequisites:
  - 125-OutputStream
  - 126-Reader
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Medium
Production Importance: High (Xuất Báo cáo CSV, Ghi Log ra màn hình console)
Java Version:
  - Java 1.1
```

# 127 - Dòng Chảy Ký Tự Đầu Ra (Writer) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu muốn xuất lời chào "Xin chào Thế Giới" ra một File để người khác đọc, bạn không thể nhét nguyên khối `String` đó vào `OutputStream` được. `OutputStream` đòi Mảng Nhị Phân (Bytes), buộc bạn phải làm công đoạn `String.getBytes(UTF_8)` rất thủ công, rườm rà.
May thay, Java cung cấp cho bạn Cỗ máy In Ấn Chữ: **`java.io.Writer`**. Nó nhận trực tiếp Ký tự (`char`) hoặc Chuỗi (`String`) từ bạn, lẳng lặng gọi Cuốn Từ Điển để dịch đống chữ đó thành đống Mã Nhị Phân, rồi đổ xuống Ổ cứng hộ bạn.
Kết thúc bài học, bạn sẽ hiểu cách Lớp Cây Cầu (OutputStreamWriter) tống chữ thành Byte, biết được bản chất của `System.out.println()` - câu lệnh vỡ lòng bạn gõ đầu tiên trong đời thực ra hoạt động phức tạp như thế nào.

## 2. Anatomy of Writer (Cỗ Máy Ép Chữ)

Giống hệt `OutputStream`, `Writer` là Abstract Class, nhưng thay vì nhận Byte, nó nhận Character (Ký Tự 16-bit). Nó được trang bị 5 Khẩu súng Bắn Chữ:

- `write(int c)`: Bắn 1 ký tự (`char`).
- `write(char[] cbuf)`: Bắn một mảng ký tự.
- `write(char[] cbuf, int off, int len)`: Bắn một khúc của mảng ký tự.
- **`write(String str)`**: Súng Độc Quyền! Bắn nguyên một chuỗi String (Không cần xé lẻ mảng). Cực tiện lợi!
- `write(String str, int off, int len)`: Bắn một khúc của chuỗi.

Và dĩ nhiên, đã là Cỗ máy Đầu Ra (Xả Đáy), bạn LUÔN PHẢI GỌI **`flush()`** và **`close()`** để tránh thảm họa tắc Bồn Cầu như bài 125 đã cảnh báo!

## 3. The Bridge: Lớp Cây Cầu `OutputStreamWriter`

File trên hệ điều hành vật lý vĩnh viễn lưu bằng 0 và 1 (Byte). Chữ cái là một khái niệm Trừu tượng chỉ có trong Bộ nhớ RAM của Lập trình viên. Do đó, muốn Ghi Chữ xuống File, chữ bắt buộc phải bị băm nhỏ thành Byte.

Lớp **`OutputStreamWriter`** là cây cầu làm việc đó (Decorator Pattern):
1. Bạn đưa chữ 'A' cho nó.
2. Nó giở Bảng Mã (Ví dụ UTF-8) ra tra. Nó thấy chữ 'A' ứng với mã Byte là `0100 0001` (số 65).
3. Nó ném Byte `65` đó cho lớp `OutputStream` bọc bên trong để đẩy xuống đĩa cứng.

```java
try (OutputStream os = new FileOutputStream("loichao.txt");
     // Chế tạo Cầu Dịch Thuật ép chữ thành mã UTF-8
     Writer writer = new OutputStreamWriter(os, StandardCharsets.UTF_8)) {
     
    // Cực kỳ khỏe! Bắn nguyên cục String
    writer.write("Chào bạn, hôm nay trời đẹp nhỉ?");
}
```

*Lưu ý như Bài 126: Bạn có thể xài `FileWriter` cho lẹ, nhưng trước Java 11, nó sẽ âm thầm lấy Bảng mã của Hệ điều hành làm hỏng Font chữ. Luôn cẩn trọng!*

## 4. `PrintWriter`: Vị Vua Của Sự Định Dạng (Formatting)

Bạn thấy hàm `writer.write("Hello")` có vẻ chưa đủ "đã"? Khi bạn viết Log hệ thống, bạn muốn định dạng kiểu `%s`, muốn nối biến vào chuỗi một cách dễ dàng, bạn sẽ cần **`PrintWriter`**.

Đây là con quái vật Decorator kinh điển nhất lịch sử Java. Nó cung cấp các hàm `print()`, `println()`, `printf()` giống hệt C/C++.
Đặc biệt, nó có tính năng **TỰ ĐỘNG GIẬT NƯỚC (Auto-Flush)**. Nếu cấu hình bật, mỗi lần bạn gọi hàm `println()` (kết thúc bằng dấu Enter), nó tự động flush khối dữ liệu xuống Đĩa không cần bạn gọi lệnh tay.

```java
// Bọc FileWriter bằng PrintWriter, bật cờ autoFlush = true
try (PrintWriter pw = new PrintWriter(new FileWriter("report.txt", true), true)) {
    String name = "Lucky";
    double score = 9.5;
    
    // Ghi định dạng cực kỳ mượt mà
    pw.printf("Student: %s - Score: %.2f%n", name, score);
    pw.println("----- END OF REPORT -----");
    // Không cần gọi flush() vì đã có Auto-Flush
}
```

**Sự Hồi Tưởng Kinh Điển:**
Bạn có biết lệnh `System.out.println()` mà bạn gõ mòn bàn phím từ hồi năm 1 Đại học là cái gì không?
`out` là một biến Static (Hằng số Toàn cục) thuộc lớp `System`. Kiểu dữ liệu của biến `out` CHÍNH LÀ một Lớp Kế Thừa từ Cấu trúc In ấn (Cụ thể là `PrintStream` - người anh em ruột của `PrintWriter`). Bằng cách gọi `println()`, bạn đang bắn luồng Ký Tự ra màn hình Console (Màn hình đen) của Hệ điều hành.

## 5. Time & Space Complexity
- **Time Complexity:** Quá trình Chuyển đổi (Encoding) từ String xuống Mảng Bytes bằng UTF-8 tốn thêm chi phí CPU so với Ghi Nhị Phân thô. `O(N)` với N là số lượng ký tự chuỗi.
- **Space Complexity:** Ghi mảng String dài tốn RAM vì Java phải khởi tạo một Mảng Byte trung gian ngầm (Internal Buffer) chứa kết quả sau giải mã trước khi đổ xuống Hệ điều hành.

## 6. Interview Questions

**1. [Kiến Trúc] Lệnh `write(String)` của Writer tốn kém Tài nguyên như thế nào đằng sau hậu trường?**
- **Mục đích:** Sàng lọc kỹ năng tối ưu bộ nhớ Memory Management.
- **Giải thích / Trả lời:** `String` trong Java là Immutable (Bất biến) và mã hóa nội bộ bằng UTF-16 (Hoặc Latin-1/CompactString). Khi bạn xả nó bằng luồng Writer (ví dụ OutputStreamWriter mã UTF-8). JVM phải duyệt toàn bộ chuỗi String, tra bảng ánh xạ, rồi đẻ ra một `byte[]` khổng lồ chứa kết quả đã tra mã, cấp phát lên Heap Memory. Sau đó nó đẩy mảng này vào `OutputStream`. Nếu String của bạn nặng 50MB (VD như Dump JSON), quá trình Ghi nó sẽ cấp phát thêm hàng chục MB RAM rác (Garbage), gây áp lực cực lớn lên Garbage Collector (GC). Đó là lý do khi Ghi File lớn, người ta thường dùng Thư viện băm nhỏ JSON ra Ghi Từng Cục, thay vì Nối Chuỗi Khổng Lồ rồi ghi 1 phát!

**2. [Mã Nguồn] Trong Java, tại sao người ta tạo ra `PrintWriter` rồi, mà vẫn giữ lại `PrintStream` (Dùng trong System.out)? Hai cái này khác gì nhau?**
- **Mục đích:** Khảo sát Lịch sử phát triển và phân biệt Char/Byte.
- **Giải thích / Trả lời:** `PrintStream` (Ra đời trước ở Java 1.0) là đồ đệ của Nhị Phân (`OutputStream`). Nó có lỗi thiết kế là xử lý Tiếng Việt/Unicode kém vì bị bám dính vào Bảng mã hệ điều hành mặc định, hay gây lỗi nát Font chữ khi in ra màn hình ở nhiều hệ điều hành. Đến Java 1.1, Oracle đẻ ra `PrintWriter` (Đồ đệ của luồng Văn Bản `Writer`) để giải quyết vấn đề đó một cách triệt để. Tuy nhiên, `System.out` đã lỡ nằm trong hàng tỷ dòng code legacy trên toàn thế giới rồi, không thể đổi kiểu biến của nó từ `PrintStream` sang `PrintWriter` vì sẽ gây lỗi biên dịch (Backwards Compatibility). Do đó, `PrintStream` bị bỏ tù vĩnh viễn ở lại để bảo tồn sự tương thích.

**3. [Thực Chiến] Tôi viết Log ra File bằng `PrintWriter` với chức năng `autoFlush=true`. Hệ thống File Log của tôi lớn cực kỳ nhanh, nhưng Tốc độ của Server thì chậm như sên. Tôi mở Profiller lên thì thấy Hệ thống đang nghẽn cổ chai ở `I/O Wait`. Lý do là gì?**
- **Mục đích:** Bắt Bug Hiệu năng hệ thống (Cực kỳ quan trọng).
- **Giải thích / Trả lời:** Việc bạn bật `autoFlush=true` kết hợp với lệnh `println()` sinh ra một thảm kịch kinh khủng. Mỗi một dòng Log được ghi xong, Hệ điều hành BẮT BUỘC phải xả toàn bộ Buffer bộ đệm và Rút Khóa vật lý (Lock) của Ổ Cứng Cơ Học để Ghi Trực Tiếp Đĩa. Nếu bạn có 1000 người dùng, tạo ra 10,000 dòng log 1 giây. Ổ cứng sẽ phải "Giật Nước" 10,000 LẦN MỘT GIÂY. Nó sụp đổ là đương nhiên! Tắt ngay `autoFlush`, để Bồn cầu đệm (Buffer) tích đủ 8KB - 16KB rồi nó tự xả một lần (Ghi Khối). Đừng tin tưởng các hàm Convenience (Thuận tiện) quá mức khi làm Server tải nặng.

**4. [Khái Niệm] Hàm `flush()` làm gì? Điều gì khác biệt giữa `flush()` và `close()`?**
- **Mục đích:** Hiểu Vòng đời I/O.
- **Giải thích / Trả lời:** `flush()` ép buộc JVM đẩy hết dữ liệu còn kẹt trong Bộ nhớ đệm (RAM) xuống Thiết bị Ngoại vi (Ổ đĩa, Mạng) NGAY LẬP TỨC. Nhưng Ống nước (Stream) vẫn Đang Mở. Bạn có thể Ghi tiếp dữ liệu vào. Còn `close()` là ĐÓNG VAN CẤP NƯỚC vĩnh viễn, giải phóng bộ nhớ. Mặc định `close()` sẽ TỰ ĐỘNG GỌI `flush()` một lần cuối cùng trước khi tự hủy. Gọi `write()` sau khi đã `close()` sẽ ném ra lỗi `IOException: Stream closed`.

## 8. Exercises

- **Basic 1:** Sử dụng `PrintWriter` để in một bảng Cửu chương (Từ 2 đến 9) ra một File có tên `cuuchuong.txt`. Sử dụng lệnh `pw.printf("%d x %d = %d%n", i, j, i*j)`.
- **Cầu Nối Dịch Thuật (Pitfall Test):** Tạo `OutputStreamWriter(new FileOutputStream("utf16.txt"), StandardCharsets.UTF_16)`. Viết vào đó chữ `Xin Chào`. Sau đó dùng File Explorer của Windows mở file đó lên bằng Notepad. Bạn thấy chữ bị vỡ Font không? Vì sao? Tại vì bạn vừa ép Java ghi bằng bảng mã UTF-16 (1 ký tự luôn là 2 byte), trong khi Notepad mặc định dịch bằng UTF-8. Muốn xem đúng chữ, phải mở Notepad, chọn "Save As" và đổi chế độ đọc sang UTF-16 LE. Trải nghiệm để hiểu Nỗi Đau Bảng Mã.

## 9. References & Cross References
- **See Also:** [126-Reader.md](126-Reader.md), [128-Buffered-Streams.md](128-Buffered-Streams.md).
- **Prerequisites:** [125-OutputStream.md](125-OutputStream.md).
- **Official Documentation:** [Class Writer (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/Writer.html).
