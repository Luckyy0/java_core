```yaml
Difficulty: Expert
Prerequisites:
  - 134-NIO-Overview
  - 139-Selector
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium đến High (So sánh Reactor NIO vs Proactor AIO vs Virtual Threads JDK 21+)
Production Importance: Medium (Quan trọng để hiểu ranh giới Linux epoll vs Windows IOCP và lý do Virtual Threads thắng thế)
Java Version:
  - Java 7+ (NIO.2 Asynchronous*Channel)
  - Java 21 LTS+ (So sánh với Virtual Threads)
```

# 140 - Đầu vào đầu ra bất đồng bộ (`Asynchronous I/O` - NIO.2)

## 1. Mục tiêu học tập (Learning Objective)

Trong mô hình `Selector` (mẫu thiết kế **Reactor**), luồng Event Loop vẫn phải tự gọi `select()` để hỏi kernel xem kênh nào sẵn sàng rồi tự thực hiện lệnh `read()`/`write()`. NIO.2 (Java 7) giới thiệu mô hình **Asynchronous I/O — AIO** (mẫu thiết kế **Proactor**): bạn gửi yêu cầu đọc/ghi cùng bộ đệm cho hệ điều hành, rồi tiếp tục việc khác; khi I/O hoàn tất thực sự, hệ điều hành hoặc nhóm luồng nền sẽ thông báo lại qua `Future` hoặc `CompletionHandler` (callback).

Sau bài học này, bạn sẽ nắm vững:
- Sự khác biệt giữa Blocking I/O, Non-Blocking Multiplexing (`Selector`), và Asynchronous I/O (`AIO`).
- Hai phong cách lập trình của AIO: `Future<V>` và `CompletionHandler<V, A>`.
- Thực tế triển khai ở tầng OS (**Windows IOCP** vs **Linux epoll thread-pool**) và lý do **Java 21+ Virtual Threads** trở thành lựa chọn ưu tiên hơn AIO cho đa số ứng dụng hiện đại.

---

## 2. Phân biệt 3 mô hình I/O

1. **Blocking I/O (`java.io`):** Luồng gọi bị chặn cho tới khi dữ liệu từ đĩa/mạng đã đọc xong hoàn toàn vào mảng RAM.
2. **Non-Blocking Multiplexing (NIO `Selector` — Reactor):** Luồng chờ nhiều kênh tại `select()`, khi OS báo kênh sẵn sàng đọc/ghi thì luồng tự gọi `read()`/`write()` để chép dữ liệu.
3. **Asynchronous I/O (NIO.2 AIO — Proactor):** Chương trình giao `ByteBuffer` và yêu cầu I/O xuống tầng thực thi; lệnh gọi trả về ngay tức thì. Toàn bộ việc sao chép vào `ByteBuffer` diễn ra bất đồng bộ, sau đó `CompletionHandler.completed(...)` (hoặc `Future`) được kích hoạt khi dữ liệu đã nằm sẵn trong `ByteBuffer`.

### Ba lớp kênh bất đồng bộ chính của NIO.2

- **`AsynchronousFileChannel`:** Đọc/ghi tệp bất đồng bộ (giải quyết hạn chế của `FileChannel` không gắn được vào `Selector`).
- **`AsynchronousSocketChannel`:** Kết nối TCP client bất đồng bộ.
- **`AsynchronousServerSocketChannel`:** Máy chủ TCP bất đồng bộ.

---

## 3. Hai cách dùng Asynchronous I/O (`Future` và `CompletionHandler`)

### 3.1. Phong cách `Future<Integer>`

```java
import java.nio.ByteBuffer;
import java.nio.channels.AsynchronousFileChannel;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.concurrent.Future;

try (AsynchronousFileChannel channel =
         AsynchronousFileChannel.open(Path.of("data.bin"), StandardOpenOption.READ)) {

    ByteBuffer buffer = ByteBuffer.allocate(4096);
    Future<Integer> future = channel.read(buffer, 0);

    // Thực hiện công việc tính toán khác trong khi I/O đang chạy...
    while (!future.isDone()) {
        // Hoặc làm việc độc lập khác
    }

    int bytesRead = future.get(); // Sẽ block nếu I/O vẫn chưa xong tại thời điểm gọi get()
    buffer.flip();
}
```

### 3.2. Phong cách Callback (`CompletionHandler<V, A>`)

```java
import java.nio.ByteBuffer;
import java.nio.channels.AsynchronousFileChannel;
import java.nio.channels.CompletionHandler;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.concurrent.CountDownLatch;

CountDownLatch done = new CountDownLatch(1);

try (AsynchronousFileChannel channel =
         AsynchronousFileChannel.open(Path.of("data.bin"), StandardOpenOption.READ)) {

    ByteBuffer buffer = ByteBuffer.allocate(4096);

    // Attachment ("REQ-01") giúp truyền ngữ cảnh nghiệp vụ sang luồng callback
    channel.read(buffer, 0, "REQ-01", new CompletionHandler<Integer, String>() {
        @Override
        public void completed(Integer bytesRead, String attachment) {
            System.out.printf("[%s] Đã đọc %d bytes trên luồng %s%n",
                attachment, bytesRead, Thread.currentThread().getName());
            buffer.flip();
            done.countDown();
        }

        @Override
        public void failed(Throwable exc, String attachment) {
            System.err.printf("[%s] Lỗi đọc I/O: %s%n", attachment, exc.getMessage());
            done.countDown();
        }
    });

    // Luồng main phải đợi thao tác nền hoàn tất trước khi thoát khối try-with-resources!
    done.await();
}
```

**Lưu ý tài nguyên:** Với mạng, ta có thể truyền một `AsynchronousChannelGroup` tự quản lý `ExecutorService` thay vì dùng group mặc định toàn cục của JVM, giúp kiểm soát số lượng thread xử lý callback tốt hơn.

---

## 4. Thực tế hệ điều hành và lý do ít dùng AIO trong Java hiện đại

Mặc dù nghe lý thuyết rất hấp dẫn, AIO (`java.nio.channels.Asynchronous*`) lại **ít được sử dụng trong production** hơn hẳn NIO `Selector` (Netty) và **Java 21+ Virtual Threads**:

1. **Khác biệt giữa Windows và Linux:**
   - **Windows** có hỗ trợ native **IOCP (I/O Completion Ports)** nên AIO ánh xạ rất sát kiến trúc Proactor của phần cứng.
   - **Linux** (nơi chạy đại đa số server Java) truyền thống không có API kernel AIO đồng nhất cho cả socket lẫn buffered file (trước thời `io_uring`), nên JDK trên Linux thực chất triển khai `AsynchronousSocketChannel` bằng `epoll` + thread pool nội bộ và triển khai `AsynchronousFileChannel` bằng các worker thread chặn trên pool nền. Hệ quả là trên Linux, AIO không nhanh hơn NIO `Selector` mà lại khó kiểm soát batching/backpressure hơn.
2. **Sự phức tạp của "Callback Hell":** Việc xâu chuỗi nhiều bước đọc/parse/gọi DB qua `CompletionHandler` làm stack trace bị đứt gãy, khó đọc, khó try-catch và dễ lỗi đóng channel sớm trước khi callback chạy xong.
3. **Hiện tại (Java 21–25 LTS):** **Virtual Threads (JEP 444)** kết hợp `StructuredTaskScope` (hoặc `CompletableFuture`) cho phép viết mã đọc tuần tự tự nhiên mà vẫn mở rộng hàng trăm nghìn kết nối dựa trên poller non-blocking tích hợp sẵn trong JVM.

---

## 5. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: So sánh mô hình Reactor (`Selector`) và Proactor (`Asynchronous*Channel`) trong Java NIO / NIO.2?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết kiến trúc tầng I/O ở mức kỹ sư thiết kế hệ thống.
- **Giải thích / Trả lời:**
  - **Reactor (`Selector`):** Kernel thông báo "kênh đã **sẵn sàng** cho đọc/ghi"; luồng ứng dụng sau đó tự gọi `read()`/`write()` để chép dữ liệu giữa kernel buffer và user `ByteBuffer`.
  - **Proactor (`Asynchronous*Channel`):** Ứng dụng gửi trước `ByteBuffer` và lệnh I/O; tầng dưới tự thực hiện toàn bộ việc đọc/ghi vào `ByteBuffer`, rồi mới báo cho ứng dụng qua `CompletionHandler` rằng "I/O đã **hoàn tất**".
- **Sai lầm hay gặp (Điểm trừ):** Nhầm cả `Selector` và AIO đều là một thứ, hoặc nghĩ dùng AIO nghĩa là bỏ qua hoàn toàn `ByteBuffer`.
- **Điểm cộng:** Nêu được thực tế triển khai trên Linux của OpenJDK khiến AIO dùng worker pool mô phỏng phía dưới thay vì kernel true-async toàn phần như IOCP của Windows.

### Câu hỏi 2: Tại sao trên Linux, phần lớn server hiệu năng cao (như Netty, Kafka, Tomcat) vẫn chọn `Selector` (`epoll`) hoặc `kqueue` thay vì `AsynchronousSocketChannel`?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức thực tế về nền tảng triển khai Linux server và khả năng đánh giá công nghệ.
- **Giải thích / Trả lời:** Trước hết, Windows hỗ trợ IOCP tự nhiên cho Proactor, còn trên Linux (nhân chủ đạo cho server Java), OpenJDK cài đặt `AsynchronousSocketChannel` bằng lớp bao bọc trên `epoll` kèm hàng đợi callback, cộng thêm chi phí chuyển đổi luồng và cấp phát `Future`/completion context cho mỗi I/O nhỏ. Thứ hai, `Selector` (hoặc native `epoll`/`io_uring` transport của Netty) cho phép tối ưu sâu: gộp đọc/ghi (write batching), kiểm soát áp lực ngược (backpressure) và tái sử dụng buffer pool trực tiếp trên luồng Event Loop mà không nhảy thread thừa thãi.
- **Sai lầm hay gặp (Điểm trừ):** Khẳng định Netty xây dựng bên trên `AsynchronousServerSocketChannel` của Java 7 (sai — Netty dùng `Selector` NIO hoặc JNI `epoll`/`kqueue`/`io_uring` trực tiếp!).
- **Điểm cộng:** Biết giải thích thêm góc nhìn **Java 21+ Virtual Threads** giúp lập trình viên ứng dụng không phải tự đụng cả `Selector` lẫn `CompletionHandler` phức tạp trong đa số dịch vụ nghiệp vụ.

### Câu hỏi 3: Tham số `attachment` trong `channel.read(buffer, position, attachment, handler)` dùng để làm gì?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về truyền ngữ cảnh (context passing) trong lập trình hướng callback bất đồng bộ.
- **Giải thích / Trả lời:** Vì `channel.read(...)` trả về ngay lập tức và hàm `completed(...)` sẽ được thực thi sau đó trên một luồng khác thuộc `AsynchronousChannelGroup`, các biến cục bộ ở phương thức gọi ban đầu có thể không còn nằm trên call stack của callback nữa. `attachment` là đối tượng ngữ cảnh (ví dụ `Session`, `RequestId`, hay chính `ByteBuffer` / trạng thái tích lũy) được gắn theo yêu cầu đó để hàm `completed(result, attachment)` và `failed(exc, attachment)` nhận lại chính xác ngữ cảnh của đúng yêu cầu tương ứng giữa hàng nghìn thao tác đồng thời.
- **Sai lầm hay gặp (Điểm trừ):** Dùng một biến dùng chung cấp lớp (instance field) thay cho `attachment`, dẫn tới race condition ghi đè dữ liệu giữa nhiều thao tác async song song.
- **Điểm cộng:** Nhấn mạnh vấn đề liên quan với `try-with-resources`: không được để luồng gọi thoát khỏi khối `try (channel)` làm đóng `channel` trước khi `CompletionHandler` chạy xong!

### Câu hỏi 4: Tại sao đoạn code `AsynchronousFileChannel` dùng `CompletionHandler` nhưng không có `CountDownLatch` hay chờ đợi lại thường kết thúc chương trình ngay trước khi callback kịp in ra kết quả?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về **daemon thread** và vòng đời đóng tài nguyên bất đồng bộ.
- **Giải thích / Trả lời:** Lời gọi bất đồng bộ trả quyền điều khiển về luồng `main` ngay tức thì. Có hai lý do khiến callback không kịp chạy hoặc lỗi: (1) Nếu dùng `try-with-resources`, luồng `main` chạy hết khối `try` ngay lập tức và gọi `channel.close()`, làm thao tác nền bị hủy với **`AsynchronousCloseException`**; (2) Thread pool mặc định của AIO sử dụng các **daemon thread**, nên nếu luồng `main` thoát luôn và không còn non-daemon thread nào khác, JVM sẽ tắt ngay lập tức trước khi I/O hoàn thành. Vì vậy phải đồng bộ hoàn thành (như `CountDownLatch`, `CompletableFuture`) trước khi đóng channel và kết thúc `main`.
- **Sai lầm hay gặp (Điểm trừ):** Chỉ nói "do thread main chạy nhanh hơn I/O" mà quên tác động kép của `try-with-resources` tự động gọi `close()` gây `AsynchronousCloseException` và trạng thái **daemon** của nhóm thread nền mặc định.
- **Điểm cộng:** Nhớ chính xác tên ngoại lệ `AsynchronousCloseException`.

### Câu hỏi 5: Giữa `AsynchronousFileChannel` với `CompletionHandler` và **Virtual Threads + `FileChannel` / `StructuredTaskScope`** trên Java 21–25 LTS, mô hình nào dễ bảo trì hơn?
- **Mục đích của câu hỏi:** Cập nhật tư duy kiến trúc hiện đại (Project Loom vs Callback AIO).
- **Giải thích / Trả lời:** Với tác vụ bất đồng bộ trong ứng dụng Java 21+, **Virtual Threads** kết hợp `StructuredTaskScope` (JEP 453/505) hoặc `CompletableFuture` dễ đọc, dễ bảo trì hơn hẳn: code viết tuần tự từng dòng, giữ nguyên `try-with-resources` hợp lệ trong suốt thời gian chờ, stack trace rõ ràng khi debug, và dễ hủy/timeout theo phạm vi cấu trúc. Lưu ý thêm một chi tiết kỹ thuật quan trọng: trên Linux/macOS hiện tại, việc đọc/ghi file trên `FileChannel` không hỗ trợ non-blocking poller cấp socket nên OS thread vẫn bị block lúc chạm đĩa (JDK tự dùng cơ chế bù worker pool khi cần cho một số trường hợp), trong khi I/O mạng trên Virtual Threads thực sự unmount qua NIO poller. Dù vậy, về mô hình lập trình ứng dụng, `CompletionHandler` kiểu NIO.2 hiếm khi được lựa chọn mới ngày nay.
- **Sai lầm hay gặp (Điểm trừ):** Tưởng mọi thao tác đĩa trên Virtual Threads đều non-blocking cấp OS giống socket mạng mà không phân biệt giới hạn của POSIX file I/O.
- **Điểm cộng:** Nắm vững cả tính năng `StructuredTaskScope` lẫn sự khác nhau giữa unmount I/O mạng vs file I/O ở tầng kernel.

---

## 6. Bài tập thực hành (Exercises)

1. **Đọc tệp với `CompletionHandler` và `CountDownLatch`:** Viết chương trình đọc một tệp văn bản qua `AsynchronousFileChannel`, truyền một `record ReadContext(String taskId, ByteBuffer buffer)` làm `attachment`, đợi bằng `CountDownLatch` trước khi thoát khối `try-with-resources` để tránh `AsynchronousCloseException`.
2. **Thử nghiệm lỗi đóng kênh sớm:** Bỏ `done.await()` khỏi khối `try (AsynchronousFileChannel ch = ...)` (nhưng giữ `Thread.sleep(1000)` ở bên ngoài khối `try`) để quan sát chính xác `AsynchronousCloseException` gửi vào hàm `failed(...)`.
3. **So sánh độ sạch của mã:** Viết cùng bài toán "đọc đồng thời 3 tệp cấu hình và ghép kết quả" bằng (a) `AsynchronousFileChannel` + `Future.get()`, và (b) `Executors.newVirtualThreadPerTaskExecutor()` + `Files.readString()`, rồi đánh giá khả năng đọc hiểu và xử lý lỗi giữa hai cách.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Class AsynchronousFileChannel](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/AsynchronousFileChannel.html)
- [Oracle JDK 21 Documentation: Interface CompletionHandler<V,A>](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/CompletionHandler.html)
- Xem thêm: [NIO Overview](134-NIO-Overview.md), [Selector](139-Selector.md), [ThreadPoolExecutor](../10-Concurrency-Multithreading/175-ThreadPoolExecutor.md), [CompletableFuture](../10-Concurrency-Multithreading/171-CompletableFuture.md), [Virtual Threads](../19-Virtual-Threads-Project-Loom/400-Virtual-Threads.md)
