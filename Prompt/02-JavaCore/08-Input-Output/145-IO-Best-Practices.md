```yaml
Difficulty: Hard
Prerequisites:
  - 122-IO-Overview đến 144-Charset
Estimated Reading Time: 30 min
Estimated Practice Time: 20 min
Interview Frequency: Extreme (Trọng tâm chọn công cụ I/O theo ngữ cảnh, try-with-resources & Virtual Threads)
Production Importance: Extreme (Tổng kết nguyên tắc vận hành an toàn và hiệu năng cao trong Java 21–25 LTS)
Java Version:
  - Java 7+ (NIO.2, try-with-resources)
  - Java 21 LTS (Virtual Threads JEP 444)
  - Java 22–25 LTS (FFM MemorySegment JEP 454)
```

# 145 - Thực hành tốt nhất về Java I/O và NIO (`I/O Best Practices`)

## 1. Mục tiêu học tập (Learning Objective)

Qua 23 bài học từ `java.io` cơ bản đến NIO, AIO, Zero-Copy và Memory-Mapped Files, điều quan trọng nhất ở góc độ kỹ sư phần mềm không phải là dùng công nghệ phức tạp nhất, mà là **chọn đúng công cụ cho đúng bài toán và tránh các lỗi rò rỉ tài nguyên / bảo mật trên production**.

Bài tổng kết này hệ thống hóa:
- Cây quyết định lựa chọn công nghệ I/O cho đĩa cứng và mạng trên **Java 21–25 LTS**.
- Sáu nguyên tắc vàng về quản lý tài nguyên, bảng mã, bảo mật đường dẫn và hiệu năng.
- Các tình huống phỏng vấn tổng hợp giúp bạn bảo vệ quyết định kiến trúc trước đội ngũ kỹ thuật.

---

## 2. Cây quyết định lựa chọn công nghệ I/O (Java 21–25 LTS)

### 2.1. Bài toán đọc / ghi tệp trên đĩa

| Kịch bản thực tế | Lựa chọn khuyến nghị | Lý do kỹ thuật |
| :--- | :--- | :--- |
| **Tệp cấu hình, văn bản nhỏ** (`< vài MB`) | `Files.readString(path)` / `Files.writeString(path, text)` (Java 11+) | Ngắn gọn, tự đóng tài nguyên bên trong, mặc định UTF-8 |
| **Tệp văn bản rất lớn** (`hàng trăm MB – hàng chục GB`) đọc tuần tự | `try (var lines = Files.lines(path))` hoặc `BufferedReader` | Xử lý lười từng dòng, tiêu thụ RAM ổn định $O(1)$ theo kích thước bộ đệm |
| **Sao chép tệp lớn hoặc truyền tệp tĩnh ra socket** | `FileChannel.transferTo(...)` trong vòng lặp `while (pos < size)` | Zero-Copy cấp kernel (`sendfile`/DMA), bỏ qua JVM Heap |
| **Truy cập ngẫu nhiên tốc độ rất cao trên tệp nhị phân lớn / IPC** | `FileChannel.map(..., arena)` (`MemorySegment`, JEP 454 — Java 22+/25) hoặc `MappedByteBuffer` cắt chunk `<= 2 GB` | Tương tác trực tiếp OS Page Cache, hỗ trợ `unmap` tức thì qua `Arena.close()` |
| **Duyệt cây thư mục lớn, cần bỏ qua nhánh như `.git`/`node_modules`** | `Files.walkFileTree(root, visitor)` | Tránh tốn I/O đi vào thư mục loại trừ nhờ `SKIP_SUBTREE` và kiểm soát lỗi qua `visitFileFailed` |

### 2.2. Bài toán kết nối mạng chịu tải cao (Network I/O)

- **Dịch vụ nghiệp vụ / Web API / Microservices (Java 21–25 LTS):** Ưu tiên **Virtual Threads (`Executors.newVirtualThreadPerTaskExecutor()`, JEP 444)**. Bạn viết mã blocking I/O tuần tự dễ đọc và dễ debug, trong khi JVM tự động dùng poller NIO (`epoll`/`kqueue`) bên dưới để giải phóng OS Carrier Thread mỗi khi chờ mạng.
- **Hạ tầng truyền thông cực thấp (Custom TCP/UDP Proxy, Message Broker, Game Server):** Dùng thư viện **Netty** (xây dựng trên NIO `Selector` / native transport) thay vì tự viết lại Event Loop bằng tay trên `Selector` thô, để tận hưởng sẵn `ByteBuf` pooling, xử lý epoll spin bug và backpressure an toàn.

---

## 3. Sáu nguyên tắc vàng trong lập trình I/O

### Nguyên tắc 1: Luôn đóng tài nguyên bằng `try-with-resources` (kể cả `Files.lines`/`walk`/`list`)

Mọi tài nguyên `AutoCloseable` (Stream, Channel, `Selector`, `Files.lines(path)`, `Files.walk(dir)`, `Arena`) đều giữ tài nguyên OS như File Descriptor hoặc bộ nhớ native.
- Đừng quên đóng `Stream<Path>` và `Stream<String>` trả về từ `java.nio.file.Files`!
- Khi bọc nhiều Decorator (`BufferedReader` bọc `InputStreamReader` bọc `FileInputStream`), nếu hàm tạo lớp bọc ngoài có thể ném ngoại lệ giữa chừng trước khi trả tham chiếu về cho biến `try`, hãy khai báo tách từng biến độc lập trong phần đầu `try (...)` để bảo đảm lớp bên trong vẫn được đóng sạch sẽ!

```java
// Cách gọn và tránh lỗi Decorator khởi tạo dở dang: dùng Files.newBufferedReader(...)
try (BufferedReader reader = Files.newBufferedReader(path, StandardCharsets.UTF_8)) {
    String line;
    while ((line = reader.readLine()) != null) {
        process(line);
    }
}
```

### Nguyên tắc 2: Luôn chỉ định tường minh `StandardCharsets.UTF_8`

Dù từ **Java 18+ (JEP 400)** mặc định `Charset.defaultCharset()` đã là `UTF-8`, việc truyền tường minh `StandardCharsets.UTF_8` giúp code tự tài liệu hóa và an toàn tuyệt đối nếu từng phần mã chạy trên JDK 17 trở xuống hoặc JVM gắn cờ `-Dfile.encoding=COMPAT`. Với tệp CSV/JSON do phần mềm Windows tạo, lưu ý kiểm tra cắt bỏ UTF-8 BOM (`\uFEFF`) nếu cần.

### Nguyên tắc 3: Phòng chống lỗ hổng Path Traversal với `Path`

Khi ghép tên tệp từ đầu vào người dùng vào thư mục gốc lưu trữ, **luôn kiểm tra đường dẫn chuẩn hóa nằm bên trong thư mục gốc cho phép**:

```java
Path resolved = uploadRoot.resolve(userFilename).normalize();
if (!resolved.startsWith(uploadRoot)) {
    throw new SecurityException("Invalid file path outside upload root");
}
```

### Nguyên tắc 4: Tránh đệm chồng chéo và không lạm dụng `flush()`

- `Files.newBufferedReader` hoặc `BufferedInputStream` đã tự tạo vùng đệm hợp lý (mặc định 8 KB); không cần bọc nhiều lớp `Buffered*` chồng lên nhau.
- Chỉ gọi `flush()` tại điểm ranh giới thông điệp thực sự cần gửi đi ngay hoặc dùng `try-with-resources` tự flush lúc đóng; gọi `flush()` sau từng dòng nhỏ trong vòng lặp triệu dòng sẽ biến I/O có đệm thành hàng triệu system call chậm chạp.

### Nguyên tắc 5: Chuyển hẳn sang `Path` và `Files` (NIO.2) thay cho `java.io.File`

`Path` và `Files` tách rõ trách nhiệm chuỗi đường dẫn và I/O vật lý, ném ngoại lệ rõ ràng thay vì trả `boolean` mơ hồ, hỗ trợ tốt symbolic links, atomic move, và các phép kiểm tra quyền OS.

### Nguyên tắc 6: Tránh dùng `java.io.Serializable` cho dữ liệu trao đổi dài hạn

Ưu tiên **JSON, Protocol Buffers, Avro hoặc Java `record` kèm schema rõ ràng** thay cho `Serializable` truyền thống (vốn chậm, nhạy cảm với thay đổi tên lớp/trường và tiềm ẩn lỗ hổng bảo mật deserialization gadget chain). Nếu bắt buộc dùng Java Serialization ở hệ thống cũ, phải khóa bằng **`ObjectInputFilter`** (JEP 290/415).

---

## 4. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Một kỹ sư đề xuất dùng `MappedByteBuffer` để đọc một tệp CSV 10 GB nhằm tìm các dòng chứa mã khách hàng cho báo cáo tháng. Đánh giá đề xuất này thế nào?
- **Mục đích của câu hỏi:** Kiểm tra tư duy thực tế và tránh lạm dụng kỹ thuật phức tạp (over-engineering).
- **Giải thích / Trả lời:** Đây là lựa chọn không phù hợp vì hai lý do:
  1. `MappedByteBuffer` bị giới hạn tối đa ~2 GB (`Integer.MAX_VALUE`) mỗi lần map, nên với tệp 10 GB bạn phải tự chia thành nhiều đoạn rồi xử lý các dòng CSV bị cắt ngang ranh giới giữa hai lát MMap — rất phức tạp và dễ sinh bug. (Dù Java 22+ có `MemorySegment` vượt 2 GB, bài toán đọc **tuần tự một lượt** vẫn không cần ánh xạ cả tệp!).
  2. Thao tác tìm kiếm tuần tự chỉ đọc mỗi dòng một lần rồi bỏ, không truy cập ngẫu nhiên lặp đi lặp lại. Dùng **`try (var lines = Files.lines(path, StandardCharsets.UTF_8))`** (hoặc `BufferedReader`) vừa chỉ tốn vài KB RAM, vừa xử lý gọn gàng từng dòng hoàn chỉnh bất kể tệp 10 GB hay 100 GB.
- **Sai lầm hay gặp (Điểm trừ):** Đồng ý dùng MMap chỉ vì nghe "MMap nhanh hơn I/O thường" mà không xét đến kiểu truy cập (sequential vs random) và bẫy ranh giới dòng CSV.
- **Điểm cộng:** Chỉ ra chính xác trường hợp *thực sự* phù hợp với MMap/`MemorySegment` (chỉ mục tìm kiếm nhị phân ngẫu nhiên nhiều lần, cấu trúc bản ghi độ dài cố định hoặc log IPC).

### Câu hỏi 2: Với đoạn code `try (BufferedReader br = new BufferedReader(new InputStreamReader(new FileInputStream("a.txt"), StandardCharsets.UTF_8)))`, có cần khai báo tách cả `FileInputStream` và `InputStreamReader` trong phần đầu `try(...)` không?
- **Mục đích của câu hỏi:** Kiểm tra sự hiểu biết tinh tế về Decorator teardown vs Constructor failure trong `try-with-resources`.
- **Giải thích / Trả lời:**
  - Nếu các constructor bên trong chạy thành công, khi đóng `br.close()` nhờ mẫu thiết kế **Decorator**, `br` sẽ tự động gọi `close()` xuống `InputStreamReader` và xuống `FileInputStream` nên **không rò rỉ khi đóng**.
  - **Tuy nhiên**, theo góc độ phòng thủ tuyệt đối: nếu `new InputStreamReader(...)` ném ngoại lệ (ví dụ một lớp wrapper phức tạp khác ném lỗi trong constructor) **sau khi** `new FileInputStream(...)` đã mở File Descriptor thành công, thì biến `br` chưa từng được gán xong nên `try-with-resources` không gọi `close()` cho `FileInputStream` bên trong! Do đó với I/O đọc tệp văn bản hiện đại, cách sạch và an toàn nhất là dùng thẳng `Files.newBufferedReader(Path.of("a.txt"), StandardCharsets.UTF_8)`, hoặc khai báo tách biến trong `try (...)` khi tự ghép nhiều stream phức tạp.
- **Sai lầm hay gặp (Điểm trừ):** Hoặc khẳng định hoàn toàn không bao giờ có rủi ro gì, hoặc không biết `BufferedReader.close()` vốn tự đóng chuỗi stream bên trong.
- **Điểm cộng:** Phân tích được cả hai mặt: Decorator `close()` truyền xuống dưới khi chạy bình thường, và trường hợp ngoại lệ ngay tại constructor của lớp bọc ngoài.

### Câu hỏi 3: Ứng dụng Java trên server Linux chạy vài ngày thì bị lỗi `java.io.IOException: Too many open files`. Bạn nghi ngờ nguyên nhân nào trong mảng Java I/O và hướng kiểm tra ra sao?
- **Mục đích của câu hỏi:** Kiểm tra kỹ năng điều tra sự cố production (resource leak / file descriptor leak).
- **Giải thích / Trả lời:** Lỗi `Too many open files` xảy ra khi tiến trình vượt ngưỡng `ulimit -n` số File Descriptor mở đồng thời (một file, một directory stream, hay một socket đều tốn 1 FD). Các thủ phạm phổ biến nhất trong Java I/O gồm:
  1. Quên bọc `try-with-resources` quanh **`Files.lines(path)`**, **`Files.walk(dir)`**, hoặc **`Files.list(dir)`** (những `Stream` này giữ mở file/directory handle cho tới khi `.close()` được gọi!).
  2. Mở `InputStream`/`OutputStream`/`FileChannel`/`Selector` ngoài `try-with-resources` hoặc đóng sót trong nhánh exception.
  3. Để lộ rò rỉ HTTP client connection / Socket không đóng đúng cách.
  Hướng kiểm tra nhanh trên Linux: dùng `lsof -p <pid>` hoặc xem `/proc/<pid>/fd` để phát hiện loại tệp/socket nào đang bị giữ mở bất thường, kết hợp kiểm tra code quanh `Files.*` Stream và các khối I/O.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ tìm `new FileInputStream` mà quên bẫy cực phổ biến của `Files.walk(...)` / `Files.lines(...)` không được đóng!
- **Điểm cộng:** Nêu chính xác câu lệnh điều tra `/proc/<pid>/fd` hoặc `lsof -p <pid>` cùng quy tắc mọi `Stream` trả về từ `java.nio.file.Files` đều phải đóng.

### Câu hỏi 4: Khi xây dựng một service Java 21+ tải và xử lý hàng nghìn tệp từ API/Storage bên ngoài đồng thời, nên chọn Blocking IO trên Virtual Threads hay NIO `Selector` thuần?
- **Mục đích của câu hỏi:** Đánh giá khả năng áp dụng **Java 21–25 LTS Virtual Threads** vào bài toán I/O thực tế.
- **Giải thích / Trả lời:** Với dịch vụ ứng dụng thông thường, **Virtual Threads (`Executors.newVirtualThreadPerTaskExecutor()`)** kết hợp `StructuredTaskScope` hoặc `Files`/`HttpClient` mang lại sự cân bằng tốt nhất: mã nguồn tuyến tính dễ hiểu, `try-with-resources` tự nhiên, xử lý ngoại lệ rõ ràng, trong khi khi chờ I/O mạng thì JVM tự động dùng NIO poller bên dưới để unmount Virtual Thread khỏi OS Carrier Thread. Chỉ cần chú ý: trên Java 21–23 tránh giữ `synchronized` quanh thao tác blocking I/O lâu (dễ ghim Carrier Thread; vấn đề này đã được khắc phục từ Java 24+ với JEP 491, hoặc thay bằng `ReentrantLock` trên Java 21), và sử dụng `Semaphore` nếu cần giới hạn số lượng kết nối mở đồng thời ra hệ thống ngoài (rate limiting/concurrency limit).
- **Sai lầm hay gặp (Điểm trừ):** Hoặc cố tự viết `Selector` bằng tay cho một REST service bình thường, hoặc thả hàng chục nghìn Virtual Threads cùng lúc mở file/kết nối DB mà quên `Semaphore` giới hạn FD / DB connection pool!
- **Điểm cộng:** Nhắc tới **`Semaphore`** để giới hạn số file/kết nối mở đồng thời khi dùng Virtual Threads (vì Virtual Thread rất rẻ nhưng File Descriptor của OS và Connection Pool vẫn hữu hạn!).

### Câu hỏi 5: Kể ra 3 lỗi phổ biến nhất khi xử lý upload/lưu trữ tệp từ người dùng trong ứng dụng Web Java và cách phòng tránh?
- **Mục đích của câu hỏi:** Kiểm tra ý thức an toàn ứng dụng (Application Security + Reliability) xoay quanh I/O.
- **Giải thích / Trả lời:**
  1. **Path Traversal:** Tin tưởng trực tiếp `file.getOriginalFilename()` chứa `../../...` để ghi đè tệp hệ thống -> phòng bằng `uploadRoot.resolve(safeName).normalize().startsWith(uploadRoot)` (và tốt nhất tự sinh UUID cho tên lưu đĩa!).
  2. **Đọc toàn bộ tệp lớn vào RAM (`readAllBytes` / `MultipartFile.getBytes()`):** Vài request upload tệp hàng trăm MB đồng thời sẽ làm OOM JVM Heap -> luôn stream qua luồng đệm hoặc transfer trực tiếp ra đĩa/Object Storage (S3) kèm giới hạn kích thước tối đa.
  3. **Chậm đóng hoặc rò rỉ tệp tạm / File Descriptor:** Quên xóa tệp tạm sau xử lý hoặc không dùng `try-with-resources` -> luôn bọc trong `try-with-resources` và dọn tệp tạm trong khối `finally`.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nêu kiểm tra đuôi `.jpg`/`.png` mà bỏ qua Path Traversal và tràn RAM `readAllBytes()`.
- **Điểm cộng:** Đề xuất dùng tên ngẫu nhiên (`UUID`) trên đĩa thay vì dùng nguyên tên người dùng gửi lên, kết hợp kiểm tra magic bytes (không chỉ tin phần mở rộng tên tệp).

---

## 5. Bài tập thực hành (Exercises)

1. **Xây dựng bộ tiện ích đọc tệp an toàn tổng hợp:** Viết lớp `SafeFileReader` hỗ trợ: (a) xác thực `Path` chống Path Traversal với thư mục gốc, (b) chọn `Files.readString(path, StandardCharsets.UTF_8)` nếu kích thước tệp `< 5 MB`, (c) chuyển sang `try (var lines = Files.lines(path, StandardCharsets.UTF_8))` nếu tệp lớn hơn, và (d) tự động loại bỏ UTF-8 BOM `\uFEFF` nếu tồn tại.
2. **Kiểm tra rò rỉ File Descriptor trên lab:** Viết một vòng lặp thử gọi `Files.walk(Path.of(".")).findFirst()` **không** đóng `Stream` rồi quan sát cảnh báo IDE/Static Analyzer (Sonar/SpotBugs) và sửa lại chuẩn bằng `try (var walk = Files.walk(...))`.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Package java.nio.file](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/package-summary.html)
- [Oracle JDK 21 Documentation: Essential I/O Tutorials](https://docs.oracle.com/javase/tutorial/essential/io/)
- Xem thêm: [NIO Overview](134-NIO-Overview.md), [Path](135-Path.md), [Files](136-Files.md), [Memory-Mapped File](141-Memory-Mapped-File.md), [Zero-Copy](142-Zero-Copy.md), [Charset](144-Charset.md), [Virtual Threads](../19-Virtual-Threads-Project-Loom/400-Virtual-Threads.md)
