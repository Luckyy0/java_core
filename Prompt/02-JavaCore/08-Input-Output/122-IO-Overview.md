```yaml
Difficulty: Basic
Prerequisites:
  - 53-Try-With-Resources
Estimated Reading Time: 30 min
Estimated Practice Time: 15 min
Interview Frequency: High (Tập trung vào phân biệt IO và NIO)
Production Importance: Extreme (Mọi ứng dụng đều phải đọc/ghi file hoặc giao tiếp mạng)
Java Version:
  - Java 1.0 (java.io)
  - Java 1.4, Java 7 (java.nio)
```

# 122 - Tổng Quan Về Input/Output (I/O Overview) (Bản Bách Khoa Toàn Thư)

## 1. Learning Objective (Mục Tiêu Học Tập)
Nếu máy tính chỉ biết tính toán trong bộ nhớ RAM, khi cúp điện, mọi dữ liệu sẽ bốc hơi. Để dữ liệu sống sót (Persistence) hoặc truyền đi cho máy tính khác, chúng ta cần **Input/Output (I/O - Nhập/Xuất)**.
Tuy nhiên, I/O là thứ chậm chạp nhất trong toàn bộ hệ thống máy tính. Tốc độ ghi xuống Ổ cứng (Disk) hoặc truyền qua Mạng (Network) chậm hơn tốc độ CPU hàng triệu lần.
Để giải quyết bài toán "Chờ Đợi" này, Java cung cấp 2 trường phái hoàn toàn khác biệt: **Standard I/O (`java.io`)** và **New I/O (`java.nio`)**.
Kết thúc bài học này, bạn sẽ nhìn được bức tranh toàn cảnh về Hệ sinh thái Nhập/Xuất của Java, hiểu triết lý Dòng chảy (Stream) vs Vùng Đệm (Buffer), và sự ảo diệu của Decorator Pattern (Mẫu thiết kế trang trí) áp dụng trong I/O.

## 2. Standard I/O (java.io) - Trường Phái Cổ Điển

Ra mắt từ Java 1.0 (năm 1995), `java.io` được xây dựng dựa trên khái niệm **Dòng chảy (Stream)**.

### 2.1. Stream là gì?
Tưởng tượng dữ liệu là nước trong hồ. Bạn cắm một cái ống hút vào hồ, dữ liệu sẽ chảy TỪ TỪ, TỪNG GIỌT MỘT qua cái ống hút đó vào miệng bạn.
- **Tính tuần tự (Sequential):** Nước đã hút vào miệng thì không thể trôi ngược lại xuống hồ. Bạn chỉ có thể đọc dữ liệu đi tới, không thể lùi lại xem cái trước đó.
- **Tính đồng bộ và Chặn (Synchronous & Blocking):** Trong lúc hút nước, mồm bạn bận rộn. Bạn không thể nói chuyện. Nếu ống hút bị kẹt, bạn sẽ đứng chờ (Block) mãi mãi cho đến khi có giọt nước tiếp theo. Thread của Java cũng vậy, khi gọi lệnh `read()`, nó sẽ ĐÓNG BĂNG chờ dữ liệu, không làm được việc gì khác.

### 2.2. Sự Phân Chia Stream
Vì "Nước" trong máy tính có 2 loại nên Java cắt I/O ra làm 2 hệ thống độc lập:
1. **Byte Streams (Nhị phân):** Làm việc với dữ liệu thô `0101` (Ảnh, Video, File zip, Âm thanh). Tận cùng tên class thường có chữ `InputStream` hoặc `OutputStream`.
2. **Character Streams (Văn bản):** Làm việc với Con chữ con người đọc được (File TXT, XML, JSON). Nó tự động lo việc Dịch mã (Encoding/Decoding) như UTF-8. Tận cùng tên class thường là `Reader` hoặc `Writer`.

## 3. Decorator Pattern (Mẫu Thiết Kế Trang Trí)

Đây là điều gây ức chế nhất cho người mới học I/O Java. Bạn thường xuyên phải viết những đoạn code bọc nhau lố bịch như thế này:
```java
BufferedReader br = new BufferedReader(new InputStreamReader(new FileInputStream("data.txt")));
```
Tại sao không tạo ra một class `BufferedReaderFromFileInputStream` luôn cho khỏe?
**Trả lời:** Vì sự bùng nổ tổ hợp! Nếu có 10 nguồn dữ liệu (File, Mạng, RAM) và 10 chức năng (Đệm, Nén, Mã hóa), bạn sẽ phải viết 100 Class.
Bằng cách dùng **Decorator Pattern**, Java chỉ cần 10 Class Nguồn (Core) và 10 Class Chức năng (Wrapper/Decorator). Bạn mua một cái Lõi (FileInputStream), sau đó bạn bọc nó vào cái Áo Giáp thứ nhất để dịch chữ (InputStreamReader), rồi bọc vào cái Áo Giáp thứ hai để chạy nhanh hơn (BufferedReader). Mã nguồn cực kỳ uyển chuyển.

## 4. New I/O (java.nio) - Cuộc Cách Mạng Hiệu Năng

Vào thập niên 2000, khi máy chủ phải phục vụ Hàng triệu kết nối mạng (Ví dụ Server Chat), mô hình Blocking của `java.io` sụp đổ. Mỗi kết nối đòi 1 Thread đứng chờ (Block), làm Server cạn kiệt RAM và sập.
Năm 2002 (Java 1.4), Oracle ra mắt `java.nio`. 

### 4.1. Khái niệm Kênh (Channel) và Bộ Đệm (Buffer)
Thay vì cắm ống hút (Stream) hút từng giọt. `NIO` xây dựng một đường hầm xe lửa (**Channel**).
Dữ liệu không chảy từng giọt nữa, mà nó phải được gom vào một cái Thùng Container (**Buffer**). Container đầy thì Tàu hỏa mới chở qua đường hầm Channel. 
👉 *Khác biệt:* Vì dữ liệu nằm trong Container (Bộ nhớ tạm), bạn có thể thoải mái đọc lùi lại, đọc nhảy cóc, dò tìm tới lui bên trong Buffer. Rất linh hoạt.

### 4.2. Khái niệm Non-Blocking (Không Chặn)
Tàu hỏa chạy trong Channel không cần bạn phải đứng đợi. Khi Container chưa đầy, bạn có thể chạy đi làm việc khác. 
Nó được quản lý bởi Bộ Sàng Lọc (**Selector**). Một người soát vé (1 Thread) có thể đứng trông coi hàng ngàn con tàu (Channels). Khi nào tàu báo đầy hàng, ông ta mới chạy tới xử lý.
👉 Cứu vớt toàn bộ máy chủ khỏi thảm họa quá tải Thread!

*(Chi tiết về NIO sẽ được học sâu ở nửa sau của Chương này).*

## 5. Bảng So Sánh IO vs NIO

| Tính chất | Java IO (Cổ điển) | Java NIO (Hiện đại) |
| :--- | :--- | :--- |
| **Đơn vị xử lý** | Stream (Dòng chảy) - Từng byte | Block/Buffer - Từng khối dữ liệu lớn |
| **Cơ chế chờ đợi** | Blocking (Bị chặn cứng) | Non-blocking (Không chặn) |
| **Truy xuất ngẫu nhiên**| Không (Chỉ đi tới) | Có (Truy cập thoải mái trong Buffer) |
| **Đa luồng tối ưu** | 1 Kết nối = 1 Thread (Tốn tài nguyên) | 1 Thread = Hàng ngàn Kết nối qua Selector |
| **Ứng dụng chính** | Đọc ghi File, Tool nhỏ cá nhân | Máy chủ Web, Database, Server Chat |

## 6. Time & Space Complexity (Chi Phí Của Việc Đọc Ổ Cứng)
- **Time Complexity:** Ổ cứng cơ học (HDD) mất vài mili-giây để quay kim từ tính. Ghi 1 Byte bằng IO hay ghi 1 Megabyte bằng NIO cũng tốn chung 1 khoảng thời gian Delay vật lý đó. Nên NIO (Buffer) nhanh hơn hàng triệu lần nhờ Gom Cục Dữ Liệu ghi 1 lần.
- **Space Complexity:** `java.io` ngốn luồng (Threads), mỗi luồng tốn 1MB RAM của Hệ điều hành. Quá tải mạng -> Tràn RAM. `java.nio` ngốn bộ đệm (Buffer RAM) trực tiếp (Off-heap Memory).

## 7. Interview Questions

**1. [Kiến Trúc] Sự khác biệt cơ bản nhất giữa I/O truyền thống và NIO là gì?**
- **Mục đích:** Đánh giá hiểu biết về Kiến trúc Hệ thống.
- **Giải thích / Trả lời:** Điểm khác biệt lớn nhất là mô hình Xử lý luồng dữ liệu và Đồng bộ. `I/O` dựa trên luồng (Stream-oriented), đọc tuần tự từng byte và mang tính chất Chặn (Blocking) khiến Thread bị treo. `NIO` dựa trên khối bộ đệm (Buffer-oriented) kết hợp với kênh truyền (Channel). Nó hỗ trợ Không Chặn (Non-blocking), cho phép 1 Thread quản lý hàng ngàn kết nối cùng lúc thông qua `Selector`.

**2. [Design Pattern] Bạn giải thích thế nào về đoạn code `new BufferedReader(new FileReader(file))`? Mẫu thiết kế nào đang được sử dụng ở đây?**
- **Mục đích:** Hiểu về Decorator Pattern.
- **Giải thích / Trả lời:** Nó đang sử dụng **Decorator Pattern (Mẫu trang trí)**. `FileReader` là lớp cốt lõi làm nhiệm vụ nói chuyện trực tiếp với Ổ cứng để bốc từng chữ cái. Nhưng bốc từng chữ rất chậm. Ta bọc nó vào bên trong `BufferedReader` (Lớp trang trí). Lớp trang trí này không tự đọc ổ cứng, nó gọi `FileReader` đọc một cục lớn nhét vào bộ nhớ đệm (RAM), rồi sau đó nhả ra từ từ cho chương trình. Việc bọc nhau giúp thêm tính năng (Buffering) mà không cần phải thay đổi mã nguồn gốc của FileReader.

**3. [Thực Chiến] Nếu ứng dụng của tôi chỉ thỉnh thoảng mới đọc một file cấu hình Config khoảng 10KB khi khởi động. Tôi nên dùng IO hay NIO?**
- **Mục đích:** Tránh lạm dụng công nghệ.
- **Giải thích / Trả lời:** Hãy dùng **I/O truyền thống (`java.io`)** hoặc các hàm tiện ích mới của thư viện NIO2 (`Files.readAllLines`). Tuyệt đối không cần tự khởi tạo Channel, Buffer hay Selector cho bài toán này. NIO mang lại hiệu năng cho "Hàng ngàn kết nối đồng thời" (Concurrency) chứ không phải để đọc 1 file 10KB. Việc setup NIO tốn rất nhiều dòng code lố bịch và dễ sinh Bug bộ nhớ rò rỉ. Keep it simple!

**4. [Phân Loại] Stream nào để đọc Hình ảnh, Stream nào để đọc File văn bản TXT?**
- **Mục đích:** Hiểu mục đích của Byte và Char.
- **Giải thích / Trả lời:** Để đọc Hình Ảnh, ta phải dùng **Byte Stream** (Các lớp kế thừa từ `InputStream / OutputStream`) vì dữ liệu ảnh là nhị phân thô, nếu cố dịch nó thành chữ sẽ làm hỏng file. Để đọc File TXT, ta phải dùng **Character Stream** (Các lớp kế thừa từ `Reader / Writer`) vì nó tích hợp sẵn Bảng Mã (Encoding như UTF-8) giúp Java hiểu được các ký tự Unicode nhiều byte (như Tiếng Việt có dấu).

## 8. Exercises

- **Tư duy Kiến trúc:** Tưởng tượng bạn đang xây dựng một Game Server. Có 10,000 người chơi. Cứ mỗi 1/10 giây, Client gửi vị trí tọa độ (X, Y) lên Server. Nếu bạn dùng Java IO cũ, server của bạn cần bao nhiêu Thread để phục vụ? Hệ quả là gì? Nếu dùng Java NIO, số Thread cần là bao nhiêu?
- **Khám phá API:** Vào trong IDE của bạn, gõ `InputStream in;` rồi ấn Ctrl+Space (hoặc Cmd+Space) để xem danh sách các Lớp con kế thừa từ nó (VD: FileInputStream, ByteArrayInputStream). Nhìn xem sự đa dạng của "Lõi" nguồn dữ liệu.
- **Thiết kế Pattern (Giấy/Bút):** Bằng giả mã (Pseudocode), hãy thử viết một Class `UpperReader` bọc lấy 1 đối tượng `Reader`. Hàm `read()` của bạn sẽ gọi `read()` của lớp gốc, sau đó biến ký tự đó thành CHỮ IN HOA trước khi trả về cho người dùng. (Đây chính là cách Decorator hoạt động!).

## 9. References & Cross References
- **See Also:** [123-File.md](123-File.md), [134-NIO-Overview.md](134-NIO-Overview.md).
- **Prerequisites:** [53-Try-With-Resources.md](../04-Exceptions/50-Try-With-Resources.md).
- **Official Documentation:** [Basic I/O (Oracle Tutorials)](https://docs.oracle.com/javase/tutorial/essential/io/index.html).
