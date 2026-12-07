```yaml
Difficulty: Advanced
Prerequisites:
  - 134-NIO-Overview
Estimated Reading Time: 35 min
Estimated Practice Time: 25 min
Interview Frequency: Medium (Trọng tâm Channel vs Stream, FileChannel blocking và transferTo)
Production Importance: High (Nền tảng của truyền tải tệp hiệu năng cao và I/O mạng)
Java Version:
  - Java 1.4+ (NIO Channels)
  - Java 7+ (FileChannel.open với Path & StandardOpenOption)
```

# 137 - Kênh truyền dữ liệu hai chiều (`Channel`)

## 1. Mục tiêu học tập (Learning Objective)

Trong mô hình `java.io` truyền thống, `InputStream` và `OutputStream` chỉ chảy theo một chiều cố định. Sang `java.nio`, **`Channel`** đóng vai trò là cầu nối hai chiều trực tiếp tới thiết bị I/O (tệp tin trên đĩa hoặc socket mạng).

Sau bài học này, bạn sẽ nắm vững:
- Bốn lớp `Channel` cốt lõi trong JDK và sự phân biệt ranh giới giữa kênh tệp và kênh mạng.
- Cách mở `FileChannel` an toàn theo chuẩn NIO.2 (`FileChannel.open`) kết hợp `try-with-resources`.
- Quy tắc giao tiếp bắt buộc giữa `Channel` và `Buffer`.
- Cơ chế truyền thẳng cấp nhân hệ điều hành (`transferTo` / `transferFrom`) và **lưu ý vòng lặp truyền đủ byte**.

---

## 2. Bốn loại `Channel` chủ lực

Interface gốc `java.nio.channels.Channel` chỉ khai báo `isOpen()` và `close()`. Trong thực tế, các hiện thực phổ biến nhất gồm:

1. **`FileChannel`:** Kênh đọc/ghi/ánh xạ tệp trên hệ thống tệp. **Luôn hoạt động ở chế độ chặn (blocking)** và không hỗ trợ `Selector`.
2. **`SocketChannel`:** Kênh kết nối TCP phía client (hỗ trợ cả blocking và non-blocking).
3. **`ServerSocketChannel`:** Kênh lắng nghe kết nối TCP phía server (hỗ trợ non-blocking với `Selector`).
4. **`DatagramChannel`:** Kênh truyền gói tin UDP không kết nối (thường dùng cho game, telemetry, streaming độ trễ thấp).

---

## 3. Khởi tạo và đọc/ghi qua `Buffer`

Từ Java 7+, ưu tiên dùng `FileChannel.open(Path, OpenOption...)` thay cho `RandomAccessFile.getChannel()` cũ, và luôn đóng trong `try-with-resources` để giải phóng File Descriptor:

```java
import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.charset.StandardCharsets;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

public class FileChannelExample {
    public static void main(String[] args) throws IOException {
        Path path = Path.of("sample.txt");

        try (FileChannel channel = FileChannel.open(path, StandardOpenOption.READ)) {
            ByteBuffer buffer = ByteBuffer.allocate(64);

            // Channel chỉ đọc dữ liệu đổ VÀO Buffer, trả về số byte đọc được hoặc -1 nếu EOF
            while (channel.read(buffer) != -1) {
                buffer.flip(); // Đảo từ chế độ ghi sang chế độ đọc (xem bài 138)
                System.out.print(StandardCharsets.UTF_8.decode(buffer));
                buffer.clear(); // Đặt lại con trỏ để chuẩn bị cho lượt đọc tiếp theo
            }
        }
    }
}
```

Tương tự, khi ghi dữ liệu xuống kênh, ta nạp dữ liệu vào `buffer`, gọi `buffer.flip()`, rồi gọi `while (buffer.hasRemaining()) { channel.write(buffer); }` vì một lần gọi `write()` trên kênh (đặc biệt là kênh mạng) không bảo đảm ghi hết toàn bộ buffer ngay lập tức.

---

## 4. Truyền dữ liệu trực tiếp kênh-sang-kênh (`transferTo` / `transferFrom`)

Với bài toán sao chép tệp hoặc gửi tệp tĩnh ra `SocketChannel`, thay vì đọc từng khối vào `ByteBuffer` trên JVM Heap rồi ghi lại xuống đích, `FileChannel` cung cấp:
- `srcChannel.transferTo(position, count, targetWritableChannel)`
- `destChannel.transferFrom(srcReadableChannel, position, count)`

Khi hệ điều hành hỗ trợ (như lời gọi hệ thống `sendfile()` trên Linux khi đích là `SocketChannel`), dữ liệu có thể đi trực tiếp từ OS Page Cache sang bộ đệm thiết bị mạng (DMA) mà **không cần sao chép qua không gian người dùng (JVM Heap)** — tạo nên kỹ thuật **Zero-Copy**.

### Cạm bẫy sản xuất: `transferTo()` có thể truyền ít hơn số byte yêu cầu!

Hợp đồng của `FileChannel.transferTo(...)` trả về số byte *thực sự đã truyền được* ở lượt gọi đó — con số này có thể nhỏ hơn `count` (ví dụ truyền qua `SocketChannel` non-blocking, hoặc giới hạn truyền mỗi lượt của OS/Windows):

```java
try (FileChannel src = FileChannel.open(Path.of("video.mp4"), StandardOpenOption.READ);
     FileChannel dst = FileChannel.open(Path.of("video_copy.mp4"),
         StandardOpenOption.CREATE, StandardOpenOption.WRITE, StandardOpenOption.TRUNCATE_EXISTING)) {

    long position = 0;
    long size = src.size();
    while (position < size) {
        long transferred = src.transferTo(position, size - position, dst);
        if (transferred <= 0) {
            break; // Hoặc xử lý yield/chờ nếu đích là SocketChannel non-blocking
        }
        position += transferred;
    }
}
```

---

## 5. Kênh Blocking vs Non-Blocking (`SelectableChannel`)

Chỉ các kênh kế thừa `SelectableChannel` (`SocketChannel`, `ServerSocketChannel`, `DatagramChannel`, `Pipe.*Channel`) mới có thể gọi `configureBlocking(false)` để đăng ký với `Selector`. `FileChannel` kế thừa `AbstractInterruptibleChannel` nên không có chế độ non-blocking theo `Selector`.

*(Lưu ý thêm: `FileChannel` cung cấp cơ chế khóa tệp ở mức hệ điều hành `tryLock()` / `lock()` để điều phối truy cập giữa các **tiến trình OS khác nhau**, không dùng để khóa giữa các thread trong cùng một JVM vì khóa gắn theo tiến trình OS.)*

---

## 6. Câu hỏi phỏng vấn (Interview Questions)

### Câu hỏi 1: Trong Java NIO, vì sao `Channel` bắt buộc phải làm việc thông qua `Buffer` thay vì cho phép đọc từng byte trực tiếp như `InputStream`?
- **Mục đích của câu hỏi:** Đánh giá hiểu biết về mô hình Block-oriented I/O của NIO so với Stream-oriented I/O.
- **Giải thích / Trả lời:** `Channel` là cầu nối truyền dữ liệu hai chiều tới OS/phần cứng, còn `Buffer` là vùng đệm có cấu trúc con trỏ (`position`, `limit`, `capacity`). Thiết kế bắt buộc đi qua `Buffer` giúp gom thao tác thành từng khối dữ liệu (giảm mạnh số lượng system call tốn kém xuống OS kernel) và tạo điều kiện sử dụng **`DirectByteBuffer`** (bộ nhớ off-heap mà mã native của OS có thể đọc/ghi thẳng mà không phải sao chép qua lại trên JVM Heap).
- **Sai lầm hay gặp (Điểm trừ):** Cho rằng `Channel` chậm hơn nếu không có `Buffer` mà không giải thích được giảm system call và vai trò vùng nhớ off-heap/native.
- **Điểm cộng:** Chỉ rõ tính hai chiều của `Channel` (một `FileChannel` mở với `READ` + `WRITE` vừa đọc vừa ghi ngẫu nhiên tại bất kỳ offset nào bằng `read(buf, position)` và `write(buf, position)`).

### Câu hỏi 2: `FileChannel.transferTo()` hoạt động ở tầng hệ điều hành như thế nào và khác gì sao chép thông qua `InputStream`/`OutputStream`?
- **Mục đích của câu hỏi:** Kiểm tra kiến thức tầng OS về **Zero-Copy** (`sendfile`, DMA, context switches).
- **Giải thích / Trả lời:** Cách sao chép truyền thống (`read` từ đĩa vào OS Page Cache -> copy vào buffer JVM user-space -> `write` từ user-space vào OS Socket Buffer -> NIC) tốn 4 lần sao chép dữ liệu và 4 lần chuyển ngữ cảnh (user/kernel mode switch). `transferTo()` ủy quyền cho hệ điều hành (như syscall `sendfile` trên Linux): kernel giữ dữ liệu trong Page Cache và chuyển trực tiếp descriptor tới socket buffer hoặc đĩa đích qua DMA, loại bỏ hoàn toàn bước sao chép lên JVM Heap, giảm tải CPU và bộ nhớ rác GC.
- **Sai lầm hay gặp (Điểm trừ):** Nghĩ `transferTo()` luôn chuyển xong toàn bộ tệp 10 GB chỉ trong đúng một lần gọi mà không kiểm tra giá trị trả về `transferred`.
- **Điểm cộng:** Nhấn mạnh quy tắc viết vòng lặp `while (position < size)` tích lũy `transferred` vì `transferTo` có thể trả về một phần (partial transfer) tùy OS (như giới hạn ~2 GB mỗi syscall `sendfile` trên Linux hoặc bộ đệm socket chưa nhận kịp).

### Câu hỏi 3: Nếu bật `serverSocketChannel.configureBlocking(false)` nhưng không dùng `Selector`, điều gì xảy ra khi gọi `accept()` hoặc `socketChannel.read(buf)` trong vòng lặp `while (true)`?
- **Mục đích của câu hỏi:** Kiểm tra hiểu biết về ngữ nghĩa *non-blocking return immediately* và lỗi busy-spinning CPU 100%.
- **Giải thích / Trả lời:** Ở chế độ non-blocking, lời gọi `accept()` trả về `null` ngay lập tức nếu chưa có kết nối mới, còn `read(buf)` trả về `0` ngay lập tức nếu bộ đệm mạng chưa có dữ liệu (chỉ trả `-1` khi kết nối đã đóng EOF). Nếu đặt trong vòng lặp `while (true)` mà không dùng `Selector` (hoặc cơ chế chờ hợp lý), luồng sẽ quay vòng hàng triệu lần mỗi giây (**busy-waiting / spin loop**), ngốn 100% một lõi CPU dù không có lưu lượng mạng nào.
- **Sai lầm hay gặp (Điểm trừ):** Trả lời `accept()` sẽ ném ngoại lệ nếu chưa có client tới, hoặc nhầm giá trị trả về `0` (chưa có dữ liệu) với `-1` (đã đóng kết nối EOF).
- **Điểm cộng:** Nêu rõ giải pháp chuẩn: kết hợp với `Selector` để luồng ngủ trong nhân OS (`epoll`/`kqueue`) cho đến khi thực sự có sự kiện sẵn sàng.

### Câu hỏi 4: Sự khác biệt giữa `channel.read(buf)` thông thường và `channel.read(buf, long position)` trên `FileChannel` là gì?
- **Mục đích của câu hỏi:** Đánh giá kinh nghiệm xử lý đọc/ghi tệp song song tại nhiều vị trí (positional I/O).
- **Giải thích / Trả lời:**
  - `read(ByteBuffer dst)` đọc từ vị trí con trỏ nội bộ hiện tại của kênh (`channel.position()`) và làm dịch chuyển con trỏ chung đó; nếu nhiều luồng cùng gọi trên một `FileChannel` sẽ tranh chấp vị trí.
  - `read(ByteBuffer dst, long position)` (và `write(src, position)`) sử dụng lệnh đọc/ghi theo offset tuyệt đối (`pread`/`pwrite` ở tầng POSIX) mà **không thay đổi con trỏ `position` chung của `FileChannel`**, cho phép nhiều luồng đọc/ghi đồng thời vào các phân đoạn tách biệt của cùng một tệp một cách an toàn hơn.
- **Sai lầm hay gặp (Điểm trừ):** Tạo nhiều `FileChannel` mới hoặc tự đặt `synchronized` bao quanh cặp `channel.position(pos); channel.read(buf);` (dễ race condition nếu quên khóa toàn bộ khối).
- **Điểm cộng:** Biết đặt tên chính xác ưu điểm tương ứng với syscall `pread`/`pwrite` của hệ điều hành.

### Câu hỏi 5: Cơ chế `FileChannel.tryLock()` dùng để đồng bộ giữa hai `Thread` trong cùng một tiến trình Java được không?
- **Mục đích của câu hỏi:** Tránh nhầm lẫn phổ biến khi sử dụng `java.nio.channels.FileLock`.
- **Giải thích / Trả lời:** **Không.** Javadoc của `FileLock` cảnh báo rõ: file lock được cấp ở mức **toàn bộ tiến trình JVM (operating system process level)** chứ không phải từng thread riêng lẻ. Hai luồng khác nhau trong cùng một JVM mở cùng tệp và cùng xin lock có thể gặp `OverlappingFileLockException` (nếu qua các channel khác nhau trong cùng JVM) hoặc không chặn được nhau theo kỳ vọng. `FileLock` sinh ra để điều phối giữa các tiến trình OS độc lập; trong cùng một JVM hãy dùng `ReentrantLock` / `ReadWriteLock`.
- **Sai lầm hay gặp (Điểm trừ):** Dùng `FileLock` thay cho `synchronized`/`ReentrantLock` để bảo vệ một tệp ghi log giữa hai thread cùng ứng dụng.
- **Điểm cộng:** Nhớ đúng ngoại lệ **`OverlappingFileLockException`** và phân biệt thêm: `FileLock` là advisory lock trên phần lớn hệ thống Linux/Unix (chỉ có tác dụng nếu các tiến trình hợp tác đều gọi `lock`/`tryLock`).

---

## 7. Bài tập thực hành (Exercises)

1. **Sao chép an toàn với `transferTo`:** Viết chương trình sao chép một tệp nhị phân (~50 MB) bằng vòng lặp `while (pos < size) pos += src.transferTo(pos, size - pos, dst);`, sau đó dùng `Files.mismatch(srcPath, dstPath)` (Java 12+) để xác nhận hai tệp khớp nhau 100% từng byte (`-1L`).
2. **Đọc tệp bằng bộ đệm nhỏ:** Tạo `ByteBuffer.allocate(16)` và dùng `FileChannel` đọc một tệp văn bản dài 200 ký tự UTF-8 (có lưu ý trường hợp cắt nửa ký tự đa byte tiếng Việt khi đọc theo chunk nhỏ — thử quan sát và xử lý với `CharsetDecoder`!).
3. **Đọc ghi song song theo offset (`pread`/`pwrite`):** Mở một `FileChannel` và dùng 2 luồng ghi vào hai đoạn offset không chồng lấn `[0..99]` và `[1000..1099]` bằng `channel.write(buf, position)`, sau đó kiểm tra lại nội dung tệp.

---

## Tài liệu tham khảo

- [Oracle JDK 21 Documentation: Interface Channel](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/Channel.html)
- [Oracle JDK 21 Documentation: Class FileChannel](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/FileChannel.html)
- [Oracle JDK 21 Documentation: Class FileLock](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/FileLock.html)
- Xem thêm: [NIO Overview](134-NIO-Overview.md), [Buffer](138-Buffer.md), [Selector](139-Selector.md), [Zero-Copy](142-Zero-Copy.md)
