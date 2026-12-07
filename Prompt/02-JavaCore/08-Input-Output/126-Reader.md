```yaml
Difficulty: Medium
Prerequisites:
  - 124-InputStream
Estimated Reading Time: 35 min
Estimated Practice Time: 20 min
Interview Frequency: Medium (Tập trung vào phân biệt InputStream và Reader)
Production Importance: High (Xử lý Parsing file Text, XML, JSON, CSV)
Java Version:
  - Java 1.1
```

# 126 - Dòng Chảy Ký Tự Đầu Vào (Reader) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu bạn dùng `InputStream` để đọc một đoạn văn bản Tiếng Việt có dấu (Ví dụ: "Học Java"), bạn sẽ khóc thét khi in ra màn hình thấy toàn những ký hiệu ngoài hành tinh kiểu `HÃ´c Java`.
Nguyên nhân là do: `InputStream` bị mù chữ. Nó chỉ biết hút từng Byte nhị phân lên. Nhưng một chữ cái Tiếng Việt (chữ 'ọ' chẳng hạn) lại cần tới **3 Byte** (theo chuẩn UTF-8) mới ghép thành hình được. Nếu bạn dùng InputStream cắt vụn chữ 'ọ' ra làm 3 mảnh rời rạc, chữ đó sẽ bị hỏng hoàn toàn.
Để cứu vớt loài người khỏi kỷ nguyên vỡ Phông chữ (Mojibake), Java 1.1 tung ra **`java.io.Reader`**.
Nó là một cuốn Từ Điển Dịch Thuật sống. Kết thúc bài học, bạn sẽ hiểu cách Lớp Cây Cầu (InputStreamReader) hoạt động, cách đọc văn bản chuẩn xác, và tại sao `char` trong Java lại rộng 16-bit.

## 2. Anatomy of Reader (Cỗ Máy Dịch Chữ)

`Reader` là Abstract Class gốc của mọi luồng Văn Bản (Character Stream). Nó không hút Byte nữa, nó hút **Character (Ký tự `char`)**.

Ba phương thức hút chữ kinh điển (Giống hệt InputStream, nhưng là `char` thay vì `byte`):
- **`int read()`:** Đọc 1 Ký Tự (Lưu ý: Nó tốn tới 16 bit, chứ không phải 8 bit như InputStream). Trả về `-1` khi kết thúc file (EOF).
- **`int read(char[] cbuf)`:** Đọc 1 nùi Ký Tự đắp vào Mảng (Buffer). Rất nhanh!
- **`int read(char[] cbuf, int off, int len)`:** Đọc 1 phần vào mảng đệm.
- **`close()`:** Đóng cuốn từ điển lại, giải phóng tài nguyên.

## 3. The Bridge: Lớp Cây Cầu `InputStreamReader` (Trái Tim Hệ Thống)

Đây là Class Quan Trọng Nhất trong toàn bộ hệ sinh thái `Reader`. Mọi luồng Văn Bản thực chất đều đứng trên vai luồng Nhị Phân.

**Cách nó hoạt động (Decorator Pattern):**
1. Nó nhận vào một chiếc ống hút `InputStream` (Byte Stream).
2. Nó nhận vào MỘT BẢNG MÃ (Charset/Encoding) ví dụ: "UTF-8", "Windows-1252".
3. Nó bọc lấy `InputStream`. Lấy Byte từ ống hút, dùng Bảng Mã DỊCH THUẬT các byte đó ghép lại thành Chữ Cái, rồi mới đưa cho bạn.

```java
try (InputStream is = new FileInputStream("vn.txt");
     // Dựng cây cầu Dịch Thuật từ Byte sang Chữ (Quy định rõ Bảng Mã)
     Reader reader = new InputStreamReader(is, StandardCharsets.UTF_8)) {
     
    int data;
    // Hút TỪNG CHỮ (Không phải hút Từng Byte)
    while ((data = reader.read()) != -1) {
        // Ép kiểu ép số int thành chữ cái để xem bằng mắt
        System.out.print((char) data); 
    }
}
```

## 4. `FileReader` - Cú Lừa Tiện Ích

Java cung cấp một Class tên là `FileReader`. Nó giúp code ngắn đi trông thấy:
```java
// Code siêu ngắn
Reader reader = new FileReader("data.txt");
```
**SỰ THẬT TÀN NHẪN:** `FileReader` thực chất kế thừa từ `InputStreamReader`. Và nó gọi hàm `super(new FileInputStream())` một cách lén lút.
- **Nhược điểm chết người trước Java 11:** `FileReader` mặc định SỬ DỤNG BẢNG MÃ HỆ ĐIỀU HÀNH (Default Charset). Nghĩa là nếu code của bạn chạy trên Windows (bảng mã CP1252), nó đọc chữ Tiếng Việt sẽ bị lỗi. Chạy trên Linux (bảng mã UTF-8) thì lại đọc ngon lành. Sự lấp liếm này gây ra lỗi bể chữ lúc Triển khai (Deploy) Server.
- Khắc phục: Phải xài Cây Cầu `InputStreamReader` ở trên để Fix cứng Bảng mã.
- *Tin vui:* Từ Java 11, Oracle nhận ra lỗi lầm và cho phép truyền Bảng mã vào `FileReader`: `new FileReader("data.txt", StandardCharsets.UTF_8)`.

## 5. Tại Sao Hàm Read Lại Trả Về `int` Mặc Dù Hút Ký Tự?

Ở `InputStream`, `read()` trả về `int` (từ 0-255) vì nó cần né con số `-1` (EOF).
Ở `Reader`, `read()` vẫn trả về `int`. Nhưng giải dữ liệu của nó KHỦNG KHIẾP HƠN NHIỀU: **Từ `0` đến `65,535`**.
Tại sao? Vì kiểu `char` trong Java là số nguyên Không Dấu 16-bit. Sức chứa khổng lồ lên tới 65,535 ký tự Unicode. Do đó, để phân biệt một Chữ Cái Có Mã Số Nguyên (Từ 0-65535) với cái CỜ HẾT FILE (`-1`), hàm read buộc phải trả về kiểu bọc ngoài là `int` (rộng 32 bit). 

## 6. Time & Space Complexity
- **Time Complexity:** Giải mã (Decoding) từ Byte sang Char tiêu tốn Thêm CPU so với việc đọc Byte thô (InputStream). Việc tra bảng chữ cái mất chi phí thời gian tuyến tính `O(N)`. Đọc `read(char[])` sẽ nhanh hơn cực nhiều do giảm số lần tra cứu.
- **Space Complexity:** Một phần tử kiểu `char` chiếm **2 Byte** trong RAM Java. Nếu bạn đọc 1 File Text Tiếng Anh (Chỉ tốn 1 byte trên đĩa cứng), khi bốc vào RAM qua Reader, File đó sẽ PHÌNH TO GẤP ĐÔI trên bộ nhớ Heap. (Trừ khi xài cờ nén String CompactString của Java 9+).

## 7. Interview Questions

**1. [Kiến Trúc] Sự khác nhau giữa `InputStream` và `Reader`?**
- **Mục đích:** Khái niệm cốt lõi của I/O.
- **Giải thích / Trả lời:** `InputStream` đọc dữ liệu theo Dòng Nhị phân (Stream of Bytes - 8 bits). Nó dành cho đọc File ảnh, PDF, MP3. Không quan tâm bảng mã. `Reader` đọc dữ liệu theo Dòng Ký tự (Stream of Characters - 16 bits). Nó dành riêng để đọc File Văn bản (TXT, XML). Nó phải trải qua bước Giải Mã (Decode) dựa trên một Bảng Mã Charset để lắp ghép nhiều Byte thành 1 Ký tự con người đọc được.

**2. [Mã Nguồn] `InputStreamReader` đóng vai trò gì trong kiến trúc I/O của Java?**
- **Mục đích:** Hiểu về Thiết kế Cây Cầu (Bridge).
- **Giải thích / Trả lời:** Nó là một Lớp Chuyển Đổi (Cầu nối). Nó nhận luồng Byte từ `InputStream`, dịch mã (Decode) các byte đó theo chuẩn Bảng mã cung cấp (như UTF-8), và trả về kết quả là các Ký tự `char` hợp lệ cho luồng `Reader`. Thiếu nó, thế giới Nhị phân và Văn bản không thể giao tiếp với nhau.

**3. [Bẫy Thực Chiến] Tôi dùng `FileReader` để mở file `config.json` lúc code dưới máy Win, chữ hiển thị bị vỡ Font. Khi tôi đẩy code đó lên Docker (Linux), chạy lại ngon lành chả bị vỡ chữ. Chuyện ma quỷ gì vậy?**
- **Mục đích:** Kỹ năng xử lý Character Encoding (Lỗi kinh điển nhất nghề Lập trình).
- **Giải thích / Trả lời:** Hàm Constructor của `FileReader` (trước Java 11) ngầm định sử dụng `Charset.defaultCharset()` của Hệ điều hành đang chạy code. Trên Windows, máy thường dùng mã `Windows-1252`, không hiểu được Unicode. Trên Docker/Linux, nó dùng UTF-8 chuẩn. Vì File json lưu chuẩn UTF-8 nên Win đọc sai, Linux đọc đúng. Cách duy nhất để code chạy chuẩn đa nền tảng là Vứt `FileReader` đi, dùng `new InputStreamReader(..., StandardCharsets.UTF_8)` (hoặc xài API mới của Java 11+). 

**4. [Khái Niệm] Charset UTF-8 là gì? Tại sao gọi nó là Bảng mã Có độ dài thay đổi (Variable-length)?**
- **Mục đích:** Tư duy hệ thống mã hóa.
- **Giải thích / Trả lời:** UTF-8 là bảng mã phổ biến nhất thế giới Web. Variable-length nghĩa là nó không lãng phí 3 Byte cho mọi chữ cái. Nếu là Chữ Tiếng Anh chuẩn (như A, B, C), nó ép nhỏ lại chỉ mất đúng **1 Byte** y như bảng ASCII cũ. Nhờ đó File cực nhẹ. Nhưng nếu nó gặp Ký tự phức tạp (Chữ Việt, Trung, Nhật, Emoji), nó tự nở ra chiếm **2 đến 4 Byte**. Bảng mã cực kỳ tiết kiệm bộ nhớ cho Ổ cứng. Lớp `Reader` có thuật toán để tự động gom cho đủ Byte của UTF-8 trước khi nhả ra thành hình Chữ!

## 8. Exercises

- **Mojibake Test:** 
  1. Hãy tự tạo bằng tay (Click chuột phải -> New Text Document) một file txt chứa chữ "Học Lập Trình Thật Vui". Save lại.
  2. Dùng code Java mở `new InputStreamReader(new FileInputStream("..."), StandardCharsets.US_ASCII)`.
  3. Duyệt vòng lặp và in kết quả ra màn hình. (Bạn đang ép Java đọc chữ Tiếng Việt bằng bảng mã Bảng chữ cái kiểu Mỹ, hãy chiêm ngưỡng sự nát bét của phông chữ).
  4. Đổi lại `StandardCharsets.UTF_8` và chạy lại. Thưởng thức.
- **Performance Read:** Tạo 1 file Text khoảng 1MB. Dùng vòng lặp gọi `read()` từng chữ cái một, in ra tổng thời gian bằng `System.currentTimeMillis()`. Kế tiếp, tạo mảng đệm `char[] buffer = new char[4096];` và dùng `read(buffer)`. So sánh thời gian chênh lệch.

## 9. References & Cross References
- **See Also:** [127-Writer.md](127-Writer.md), [128-Buffered-Streams.md](128-Buffered-Streams.md).
- **Prerequisites:** [124-InputStream.md](124-InputStream.md), [143-Character-Encoding.md](143-Character-Encoding.md).
- **Official Documentation:** [Class Reader (Oracle)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/Reader.html).
