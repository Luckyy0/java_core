```yaml
Difficulty: Advanced
Prerequisites:
  - 122-IO-Overview
  - Kiến thức cơ bản về đa luồng (Thread)
Estimated Reading Time: 45 min
Estimated Practice Time: 30 min
Interview Frequency: Extreme (Trọng tâm phỏng vấn hệ thống chịu tải cao & tiến hóa tới Virtual Threads)
Production Importance: Extreme (Nền tảng của Netty, Tomcat, và cơ chế poller bên dưới Virtual Threads JDK 21+)
Java Version:
  - Java 1.4 (NIO gốc)
  - Java 7 (NIO.2)
  - Java 21 LTS (Virtual Threads kết hợp NIO Poller)
```

# 134 - Tổng quan về Java NIO (New I/O) và tiến hóa đến Virtual Threads

## 1. Mục tiêu học tập (Learning Objective)

Trước khi có Java NIO (Java 1.4), mô hình I/O truyền thống (`java.io`) gắn mỗi kết nối mạng với một luồng hệ điều hành đứng chờ chặn (`Thread-per-Connection`). Khi số lượng kết nối đồng thời tăng lên hàng chục nghìn, ứng dụng dễ cạn kiệt bộ nhớ cho thread stack và suy giảm hiệu năng nghiêm trọng vì chi phí chuyển ngữ cảnh (context switch).

Java NIO và NIO.2 (Java 7) ra đời nhằm giải quyết nút thắt I/O này, đồng thời trở thành lớp hạ tầng bên dưới cho hầu hết web server hiệu năng cao (Netty, Tomcat NIO) — và ngày nay là nền tảng cho **Virtual Threads (Java 21 LTS)**.

Sau bài học này, bạn sẽ nắm được:
- Điểm nghẽn của mô hình Blocking I/O cổ điển (Thread-per-Connection).
- Ba thành phần cốt lõi của NIO: **Channel**, **Buffer**, và **Selector**.
- Bước nâng cấp **NIO.2 (`java.nio.file`)** với `Path`, `Files`, và `AsynchronousChannel`.
- Bức tranh hiện đại **Java 21+ Virtual Threads (JEP 444)**: mối liên hệ giữa lập trình tuần tự dễ đọc và cơ chế NIO non-blocking ở tầng hệ điều hành.

---

## 2. Điểm nghẽn của I/O chặn truyền thống (`java.io`)

So sánh cách xử lý 10.000 kết nối socket đồng thời:
- **Mô hình I/O cổ điển (Blocking / Thread-per-Connection):** Mỗi kết nối client buộc phải gán cho một OS Platform Thread đứng đợi dữ liệu trên `InputStream.read()`. Phần lớn thời gian mạng ở trạng thái nhàn rỗi chờ gói tin tới, nhưng OS Thread vẫn chiếm stack (~1 MB mặc định) và lịch lập lịch của nhân hệ điều hành.
- **Mô hình NIO Non-Blocking (I/O Multiplexing):** Một hoặc một nhóm nhỏ luồng (Event Loop Thread) sử dụng **`Selector`** đăng ký theo dõi hàng nghìn `SocketChannel`. Khi hệ điều hành báo kênh nào sẵn sàng đọc/ghi (qua `epoll` trên Linux, `kqueue` trên macOS, IOCP trên Windows), luồng Event Loop mới xử lý chính kênh đó rồi chuyển sang kênh sẵn sàng tiếp theo.

---

## 3. Ba trụ cột cốt lõi của Java NIO

### 3.1. `Channel` — Kênh truyền dữ liệu hai chiều

- Khác với `InputStream`/`OutputStream` chỉ chảy một chiều (đọc hoặc ghi tách biệt), một **`Channel`** (như `FileChannel`, `SocketChannel`, `DatagramChannel`) có thể vừa đọc vừa ghi trên cùng một đối tượng kênh.
- Kênh mạng (`SocketChannel`, `ServerSocketChannel`) hỗ trợ cấu hình `configureBlocking(false)` để làm việc bất đồng bộ với `Selector`.

### 3.2. `Buffer` — Bộ đệm dữ liệu trung gian

- Mọi dữ liệu đọc từ `Channel` đều phải đổ vào một **`Buffer`** (phổ biến nhất là `ByteBuffer`), và mọi dữ liệu ghi xuống `Channel` cũng phải xuất phát từ `Buffer`.
- Việc thao tác trên vùng nhớ đệm mang lại hai lợi ích lớn: đọc/ghi theo khối (block-oriented) giảm số lần gọi hệ thống (system call), và hỗ trợ **`DirectByteBuffer`** (vùng nhớ off-heap) để giảm bớt bước sao chép thừa giữa vùng nhớ OS và JVM Heap.

### 3.3. `Selector` — Bộ đa hợp sự kiện I/O (I/O Multiplexer)

- Cho phép **một luồng duy nhất** giám sát trạng thái sẵn sàng (`OP_ACCEPT`, `OP_CONNECT`, `OP_READ`, `OP_WRITE`) của hàng nghìn `SelectableChannel`.
- Chỉ khi sự kiện thực sự xảy ra ở tầng OS kernel, `selector.select()` mới trả về các `SelectionKey` cần xử lý, giảm gần như tối đa tình trạng luồng nằm ngủ lãng phí.

---

## 4. Bước nâng cấp NIO.2 (Java 7+)

Dù NIO 1.4 mạnh mẽ về mạng và hiệu năng thô, API thao tác tệp `java.io.File` lúc đó vẫn còn nhiều hạn chế (trả về `boolean` thiếu chi tiết lỗi, thiếu hỗ trợ symbolic link và thuộc tính POSIX). Java 7 bổ sung **NIO.2 (`java.nio.file`)**:
- Tách bạch rõ **`Path`** (biểu diễn và chuẩn hóa đường dẫn trên RAM) và **`Files`** (thực thi thao tác đĩa ném ngoại lệ cụ thể như `NoSuchFileException`, `AccessDeniedException`).
- Bổ sung duyệt cây tệp hiệu quả bộ nhớ (`Files.walkFileTree`, `Files.walk`), `WatchService` theo dõi thay đổi thư mục, và nhóm kênh bất đồng bộ `AsynchronousFileChannel` / `AsynchronousSocketChannel`.

---

## 5. Góc nhìn hiện đại: NIO Event-Loop vs Java 21+ Virtual Threads (JEP 444)

| Tiêu chí | Blocking I/O + Platform Thread | NIO Selector / Event-Loop (Netty, Reactive) | Virtual Threads (Java 21 LTS+) |
| :--- | :--- | :--- | :--- |
| **Cách viết code** | Tuần tự, dễ đọc, dễ debug stack trace | Phức tạp (callback, state machine, buffer lifecycle) | **Tuần tự, quen thuộc** như I/O truyền thống |
| **Số kết nối đồng thời** | Thấp/Trung bình (tốn ~1 MB stack/OS thread) | Rất cao (hàng trăm nghìn kết nối trên ít luồng) | **Rất cao** (Virtual Thread chỉ tốn vài KB heap khi unmount) |
| **Cơ chế bên dưới** | OS Thread bị block tại kernel | Event loop gọi `Selector` (`epoll`/`kqueue`) | JDK tự dùng **NIO Poller (`epoll`/`kqueue`)** ngầm để **unmount** Virtual Thread khi chờ I/O |
| **Khi nào ưu tiên dùng** | Ứng dụng nhỏ, ít kết nối | Khi cần kiểm soát sát bộ nhớ off-heap, zero-copy, custom protocol tốc độ cực hạn | Đa số dịch vụ web/API hiện đại cần throughput cao mà vẫn giữ code dễ bảo trì |

> **Điểm mấu chốt:** Java 21 Virtual Threads không làm NIO trở nên lỗi thời — ngược lại, **Virtual Threads sử dụng chính cơ chế NIO non-blocking (`Poller` dựa trên `epoll`/`kqueue`) bên trong JVM** để giải phóng OS Carrier Thread mỗi khi code của bạn gọi `InputStream.read()` hoặc `Socket` blocking I/O.

---

## 6. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Lợi ích lớn nhất của kiến trúc `Selector` (Non-Blocking I/O) so với mô hình `Thread-per-Connection` là gì?
- **Mục đích của câu hỏi:** Kiểm tra tư duy mở rộng hệ thống (scalability) ở tầng I/O và hệ điều hành.
- **Giải thích / Trả lời:** Lợi ích kép nằm ở **bộ nhớ** và **chi phí chuyển ngữ cảnh CPU (context switch)**. Với `Thread-per-Connection`, 10.000 kết nối cần 10.000 OS thread (~10 GB stack memory) và OS phải liên tục chuyển ngữ cảnh giữa các luồng phần lớn đang ngủ chờ mạng. Với `Selector`, một lượng nhỏ luồng (thường tương ứng số nhân CPU) giám sát toàn bộ kênh kết nối; mỗi `SocketChannel` chỉ tốn một phần nhỏ cấu trúc trạng thái và hệ điều hành chỉ đánh thức luồng khi thực sự có dữ liệu sẵn sàng đọc/ghi.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời NIO khiến tốc độ xử lý **một** request đơn lẻ luôn nhanh hơn I/O blocking (thực chất độ trễ một request riêng lẻ có thể ngang hoặc hơi nhỉnh hơn một chút do qua Selector; ưu thế của NIO nằm ở **tổng thông lượng (throughput) khi đồng thời rất cao**).
- **Điểm cộng:** Phân tích thêm ranh giới sang **Java 21 Virtual Threads**: giúp đạt khả năng mở rộng kết nối tương đương NIO nhờ cơ chế unmounting trên Poller nội bộ mà không đánh đổi độ phức tạp của callback/Selector.

### Câu hỏi 2: `FileChannel` có hỗ trợ cấu hình `configureBlocking(false)` và đăng ký vào `Selector` giống `SocketChannel` không?
- **Mục đích của câu hỏi:** Kiểm tra bẫy kiến thức kinh điển về phân biệt I/O đĩa cứng và I/O mạng trong NIO.
- **Giải thích / Trả lời:** **Không.** `FileChannel` chỉ kế thừa `AbstractInterruptibleChannel`, không kế thừa `SelectableChannel`, nên không có `configureBlocking(false)` và không thể đăng ký vào `Selector`. Nguyên nhân bắt nguồn từ cơ chế nhân hệ điều hành POSIX/Linux: các giao diện như `select`/`poll`/`epoll` giả định file trên đĩa cứng luôn "sẵn sàng" nên `FileChannel` truyền thống luôn mang bản chất blocking (nếu muốn thao tác file không chặn luồng gọi, NIO.2 cung cấp `AsynchronousFileChannel` dùng thread pool hoặc IOCP, hoặc chạy trên Java 21+ / FFM / `io_uring` tùy nền tảng).
- **Sai lầm hay gặp (Điểm trừ):** Tin rằng mọi lớp `*Channel` trong `java.nio.channels` đều gắn được vào `Selector`.
- **Điểm cộng:** Nhớ đúng lớp cha `SelectableChannel` chỉ bao gồm các kênh mạng/pipe như `SocketChannel`, `ServerSocketChannel`, `DatagramChannel`, `Pipe.SourceChannel`/`SinkChannel`.

### Câu hỏi 3: Nếu chỉ cần đọc tuần tự một tệp log cục bộ dung lượng 200 MB trên ứng dụng batch, có nên tự viết `Socket`/`FileChannel` + `ByteBuffer` với `Selector` không?
- **Mục đích của câu hỏi:** Đánh giá khả năng tránh thiết kế quá phức tạp không cần thiết (over-engineering).
- **Giải thích / Trả lời:** Không cần tự viết mô hình phức tạp nếu không có yêu cầu đặc biệt như zero-copy truyền thẳng ra socket (`FileChannel.transferTo`) hoặc ánh xạ bộ nhớ cực lớn (`FileChannel.map`). Để đọc dòng văn bản tuần tự, `Files.lines(path)` (nhớ đóng trong `try-with-resources`) hoặc `BufferedReader` vừa sạch code, ít lỗi quản lý trạng thái `flip()`/`compact()` của `ByteBuffer`, vừa đạt tốc độ gần sát giới hạn phần cứng đĩa vì đã có bộ đệm sẵn bên trong.
- **Sai lầm hay gặp (Điểm trừ):** Cố ép mọi tác vụ đọc ghi tệp thông thường sang `ByteBuffer` thủ công vì nghĩ "NIO lúc nào cũng nhanh hơn IO".
- **Điểm cộng:** Phân biệt được các tình huống thực sự cần `FileChannel`: cần `transferTo` (zero-copy gửi tệp lớn qua mạng), cần `FileLock` cấp hệ điều hành, hoặc `map` vào bộ nhớ ảo (`MemorySegment` từ Java 22+).

### Câu hỏi 4: So sánh trực diện `InputStream`/`OutputStream` (`java.io`) với `Channel`/`Buffer` (`java.nio`)?
- **Mục đích của câu hỏi:** Tổng hợp mô hình khái niệm cốt lõi giữa Stream-oriented IO và Buffer-oriented NIO.
- **Giải thích / Trả lời:**
  - **Chiều truyền:** `Stream` là một chiều (`InputStream` chỉ đọc, `OutputStream` chỉ ghi); `Channel` là hai chiều (có thể vừa đọc vừa ghi trên cùng một đối tượng kênh như `FileChannel` hay `SocketChannel`).
  - **Cách truy cập dữ liệu:** `Stream` đọc thẳng byte tuần tự, không lùi lại dễ dàng; `Channel` luôn đi qua `Buffer`, cho phép di chuyển con trỏ đọc tới lui trong vùng đệm RAM (`flip`, `rewind`, `mark`).
  - **Hỗ trợ non-blocking & zero-copy:** `Stream` truyền thống luôn blocking và đi qua mảng byte trên Heap; `Channel` hỗ trợ non-blocking cho socket, `DirectByteBuffer` off-heap và truyền thẳng cấp kernel (`transferTo`/`transferFrom`).
- **Sai lầm hay gặp (Điểm trừ):** Quên mất vai trò bắt buộc của `Buffer` đứng giữa chương trình và `Channel`.
- **Điểm cộng:** Nhắc được rằng `Channels.newInputStream(channel)` và `Channels.newChannel(stream)` cho phép chuyển đổi cầu nối qua lại giữa hai thế giới API khi tích hợp thư viện.

### Câu hỏi 5: Khi Java 21+ đã có Virtual Threads, tại sao các framework như Netty hoặc các hệ thống hạ tầng vẫn giữ lõi NIO Event-Loop trực tiếp?
- **Mục đích của câu hỏi:** Kiểm tra cái nhìn cân bằng, thực tế giữa Virtual Threads và NIO truyền thống.
- **Giải thích / Trả lời:** Virtual Threads giúp code blocking đơn giản mở rộng tốt ở đa số ứng dụng doanh nghiệp (web API, gRPC, gọi DB), nhưng NIO thuần vẫn giữ lợi thế ở tầng hạ tầng cực thấp khi cần kiểm soát chi tiết tuyệt đối: tái sử dụng bể bộ đệm trực tiếp (`ByteBuf` pooling / off-heap giảm áp lực GC tới gần 0), gộp batch hàng loạt gói tin trên một sự kiện đọc/ghi (`write-coalescing`), zero-copy cấp kernel với `transferTo`, hoặc tránh hoàn toàn phân bổ đối tượng mỗi kết nối.
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định cực đoan rằng Virtual Threads thay thế 100% Netty/NIO trong mọi tình huống, hoặc ngược lại phủ nhận vai trò của Virtual Threads trên Java 21–25 LTS.
- **Điểm cộng:** Nhận thức được cả hai sử dụng chung một chân lý của hệ điều hành (non-blocking polling qua `epoll`/`kqueue`/`IOCP`); khác nhau ở lớp trừu tượng lộ ra cho lập trình viên.

---

## 7. Bài tập thực hành (Exercises)

1. **Phân tích kiến trúc kết nối:** Vẽ sơ đồ so sánh đường đi của một yêu cầu HTTP từ lúc socket mở kết nối, chờ dữ liệu từ mạng đến khi trả phản hồi theo 3 mô hình: (a) Blocking IO với 200 thread pool, (b) NIO `Selector` Event-Loop với 2 thread, và (c) Virtual Threads trên Java 21+ khi gọi API mạng qua `Socket`.
2. **Kiểm tra khả năng cầu nối `Channels`:** Viết một đoạn code nhỏ tạo `FileChannel` mở một tệp văn bản bất kỳ, sau đó thử bọc thành `InputStream` bằng `Channels.newInputStream(channel)` để đọc thử từng dòng — hiểu cách `java.io` và `java.nio` giao tiếp với nhau.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Package java.nio](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/package-summary.html)
- [Oracle JDK 21 Documentation: Virtual Threads (JEP 444 Overview)](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- Xem thêm: [IO Overview](122-IO-Overview.md), [Channel](137-Channel.md), [Buffer](138-Buffer.md), [Selector](139-Selector.md), [Virtual Threads](../19-Virtual-Threads-Project-Loom/400-Virtual-Threads.md)
